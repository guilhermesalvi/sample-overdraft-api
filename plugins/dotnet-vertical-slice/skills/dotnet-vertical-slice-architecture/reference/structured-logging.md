# Structured Logging

## Conteúdo
- Por que LoggerMessage
- O arquivo de Log do caso de uso
- Categoria de log
- Faixas de EventId
- Níveis
- O que logar
- PII e dados sensíveis
- Correlação com traces
- Scopes e baggage
- Providers

## Por que LoggerMessage

Todo log da aplicação sai de um método `[LoggerMessage]` gerado em tempo de compilação. O source
generator produz código que não faz boxing dos argumentos nem formata a mensagem quando o nível está
desabilitado, e o template fixo garante que o mesmo evento sempre gere a mesma estrutura no backend.

Conforme:

```csharp
CreateOrderLog.OrderCreated(logger, order.Id, order.CustomerId);
```

Não conforme — a interpolação destrói a estrutura, e o backend recebe uma mensagem diferente por
request:

```csharp
logger.LogInformation($"Order {order.Id} created for customer {order.CustomerId}");
```

## O arquivo de Log do caso de uso

Um `<UseCase>Log.cs` por caso de uso, `internal static partial`, com `ILogger` como primeiro
parâmetro:

```csharp
namespace Ordering.Orders.Endpoints.CreateOrder;

internal static partial class CreateOrderLog
{
    [LoggerMessage(EventId = 1001, Level = LogLevel.Information,
        Message = "Order {OrderId} created for customer {CustomerId}")]
    public static partial void OrderCreated(ILogger logger, Guid orderId, Guid customerId);

    [LoggerMessage(EventId = 1002, Level = LogLevel.Warning,
        Message = "Order creation rejected for customer {CustomerId}: duplicate request")]
    public static partial void DuplicateRejected(ILogger logger, Guid customerId);
}
```

Regras do template:

- Placeholders em `PascalCase`: `{OrderId}`, não `{orderId}` nem `{order_id}`. É esse nome que vira
  atributo estruturado no backend.
- Mensagem em inglês, sem ponto final, sem interpolação, sem concatenação.
- Um `EventId` único dentro do serviço.
- `Exception` entra como último parâmetro e não aparece no template — o provider já a serializa.

## Categoria de log

Classes de endpoint são estáticas, então `ILogger<CreateOrderEndpoint>` **não compila**: tipo
estático não pode ser argumento genérico. Também não use `loggerFactory.CreateLogger(typeof(X).FullName!)`
— a categoria passa a depender do nome do tipo, e uma renomeação quebra silenciosamente todo filtro e
alerta que apontava para ela.

Declare a categoria como `const string` no endpoint:

```csharp
private const string LogCategory = "Ordering.Orders.CreateOrder";
// ...
var logger = loggerFactory.CreateLogger(LogCategory);
```

Formato: `<Service>.<Slice>.<UseCase>`. Isso dá filtro por serviço, por slice ou por caso de uso
mudando só a profundidade do prefixo em `appsettings.json`.

Em classes **não** estáticas (exception handler, hosted services, filtros), injete `ILogger<T>`
normalmente.

## Faixas de EventId

Reserve uma faixa por slice para não haver colisão:

| Faixa | Slice |
|---|---|
| 1000–1999 | primeiro slice |
| 2000–2999 | segundo slice |
| 9000–9099 | infraestrutura (exception handler, migrations) |

Dentro da faixa, um bloco de 10 por caso de uso.

## Níveis

| Nível | Uso |
|---|---|
| `Critical` | o processo não consegue continuar |
| `Error` | operação falhou por causa do serviço, e alguém precisa olhar |
| `Warning` | request rejeitado por regra de negócio, ou degradação recuperável |
| `Information` | fato de negócio: recurso criado, estado alterado, operação concluída |
| `Debug` | detalhe de diagnóstico, desligado em produção |
| `Trace` | nunca em código versionado |

Validação que falha é `Warning`, não `Error`: o serviço funcionou corretamente ao recusar. Cliente
que abortou o request não gera log de erro nenhum.

## O que logar

Logue **fatos de negócio**, não fluxo de execução:

Conforme — um fato que alguém pode querer auditar ou contar:

```csharp
CreateOrderLog.OrderCreated(logger, order.Id, order.CustomerId);
```

Não conforme — o span já registra início, fim e duração com mais precisão:

```csharp
logger.LogInformation("Entering CreateOrderAsync");
logger.LogInformation("Query finished");
```

Entrada e saída de método, duração e sequência são responsabilidade do tracing. Ver
[tracing-activities.md](tracing-activities.md).

## PII e dados sensíveis

Nunca em template de log: nome, e-mail, telefone, documento, endereço, dado de cartão, token,
senha, cabeçalho de autorização ou corpo bruto de request.

Identificador técnico pode: `OrderId`, `CustomerId`, `CorrelationId`. Eles permitem correlacionar sem
expor a pessoa.

Cuidado com `EnableSensitiveDataLogging()` do EF Core: ele coloca os valores dos parâmetros de query
no log. Só em `Development`, nunca condicionado a algo que possa ser verdadeiro em produção.

## Correlação com traces

O provider OpenTelemetry de logs anexa `TraceId` e `SpanId` automaticamente a todo log emitido dentro
de um `Activity`. Não adicione esses campos ao template manualmente.

Para o correlation ID de borda, gere-o quando ausente e publique-o nos três lugares em um middleware
único:

```csharp
app.Use(async (context, next) =>
{
    var correlationId = context.Request.Headers["X-Correlation-ID"].FirstOrDefault()
                        ?? Guid.CreateVersion7().ToString();

    context.Response.Headers["X-Correlation-ID"] = correlationId;
    Activity.Current?.SetTag("app.correlation_id", correlationId);

    using (logger.BeginScope(new Dictionary<string, object> { ["CorrelationId"] = correlationId }))
        await next();
});
```

Propagar o header para chamadas de saída exige `AddHeaderPropagation` **e**
`.AddHeaderPropagation()` em cada `IHttpClientBuilder`. Registrar só o middleware não propaga nada.

## Scopes e baggage

`IncludeScopes = true` no provider OpenTelemetry. Use scope para o que vale para todo o request
(correlation id, tenant), nunca para valor de uma operação isolada — para isso existe o parâmetro do
`[LoggerMessage]`.

## Providers

Mantenha o console **junto** com o OTLP:

```csharp
builder.Logging.AddOpenTelemetry(options =>
{
    options.IncludeFormattedMessage = true;
    options.IncludeScopes = true;
    options.AddOtlpExporter();
});
```

`builder.Logging.ClearProviders()` remove o console e, com ele, a única saída disponível em
`kubectl logs`, `docker logs` ou quando o collector está fora do ar — exatamente o momento em que se
precisa do log.
