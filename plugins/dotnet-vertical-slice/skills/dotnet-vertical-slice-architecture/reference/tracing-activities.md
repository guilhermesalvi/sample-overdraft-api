# Tracing e Activities

## Conteúdo
- Onde nasce o ActivitySource
- Span names
- Abrindo um span
- ActivityKind
- Atributos
- Status e exceções
- Events
- Instrumentação automática
- Sampling

## Onde nasce o ActivitySource

Um `ActivitySource` por serviço, com nome em **constante de compilação**, declarado em
`CrossCutting/Diagnostics/`:

```csharp
namespace Ordering.CrossCutting.Diagnostics;

public static class Telemetry
{
    public const string ServiceName = "Ordering";

    public static readonly ActivitySource ActivitySource = new(ServiceName);
    public static readonly Meter Meter = new(ServiceName);
}
```

E registrado no pipeline com a **mesma constante**:

```csharp
.WithTracing(tracing => tracing.AddSource(Telemetry.ServiceName))
```

Nunca derive esse nome de variável de ambiente:

Não conforme:

```csharp
var sourceName = Environment.GetEnvironmentVariable("OTEL_SERVICE_NAME")!;
builder.Services.AddSingleton(_ => new ActivitySource(sourceName));
```

Isso quebra de três formas: fora do orquestrador a variável é nula e `new ActivitySource(null)`
lança no startup; o nome muda entre ambientes, então dashboard e alerta feitos em staging não
encontram nada em produção; e o nome deixa de ser greppável no código.

`OTEL_SERVICE_NAME` continua sendo o nome do **recurso** para o backend — o que não pode é ser
também o nome do `ActivitySource`.

Serviço com mais de um host (API e job de migration) usa **a mesma constante** nos dois. Duas
convenções na mesma solution significam duas configurações de `AddSource` para manter.

## Span names

Formato `Aggregate.Operation`, em `PascalCase`, declarados em um único lugar:

```csharp
namespace Ordering.CrossCutting.Diagnostics;

public static class SpanNames
{
    public const string OrdersCreate = "Orders.Create";
    public const string OrdersGet = "Orders.Get";
    public const string DatabaseMigrate = "Database.Migrate";
}
```

O nome precisa ser de **baixa cardinalidade**: `Orders.Create`, nunca `Orders.Create.{id}`. O
identificador vai em atributo, não no nome — nome de span com id explode a agregação do backend.

Nunca deixe o nome ser inferido. `ActivitySource.StartActivity(ActivityKind.Client)` usa
`[CallerMemberName]` e produz spans chamados `ExecuteAsync`, que não dizem nada em uma lista de
traces.

## Abrindo um span

```csharp
using var activity = activitySource.StartActivity(SpanNames.OrdersCreate);
activity?.SetTag("ordering.customer_id", request.CustomerId);
```

`StartActivity` devolve `null` quando não há listener registrado — por isso **todo** acesso usa
`activity?.`. Um `activity.SetTag(...)` sem `?` lança `NullReferenceException` no primeiro ambiente
sem coletor configurado.

O `using` é obrigatório: sem ele o span nunca encerra e não é exportado.

## ActivityKind

| Kind | Quando |
|---|---|
| `Server` | request HTTP recebido — criado pela instrumentação, você não cria |
| `Client` | chamada de saída (HTTP, banco) — criado pela instrumentação |
| `Internal` | trabalho de negócio dentro do processo — **o seu caso**, e é o default |
| `Consumer` / `Producer` | mensageria |

Span de negócio é `Internal`. Marcar um handler como `Client` faz o backend classificá-lo como
dependência externa e distorce mapa de serviço e métrica de latência de dependência.

## Atributos

Chave em `snake_case` com prefixo do domínio da aplicação:

```csharp
activity?.SetTag("ordering.customer_id", request.CustomerId);
activity?.SetTag("ordering.order_status", order.Status.ToString());
```

- Prefixe sempre. Uma tag `feature` ou `status` sem namespace colide com atributos de outros
  serviços no mesmo backend.
- Não reinvente atributo que a convenção semântica do OpenTelemetry já define (`http.*`, `db.*`,
  `server.*`) — a instrumentação automática já os preenche.
- Baixa cardinalidade em atributo usado para agrupar; id de entidade pode entrar, mas como dado de
  busca, não como dimensão de métrica.
- Sem PII, pelas mesmas razões de [structured-logging.md](structured-logging.md).

## Status e exceções

```csharp
activity?.SetStatus(ActivityStatusCode.Error, ex.Message);
activity?.AddException(ex);
```

Em caminho de sucesso **não chame `SetStatus`**. O default é `Unset`, que a especificação do
OpenTelemetry define como "sem opinião" — o correto para uma operação que terminou normalmente.
Marcar `Ok` explicitamente impede que um backend ou um span pai classifique a operação depois.

Como o handler não tem `try/catch`, quem marca erro é o exception handler global, que roda com o
`Activity` ainda corrente e pode usar `Activity.Current`.

## Events

Evento serve para um fato pontual **dentro** do span que não cabe em atributo — um retry, um
fallback acionado, um limite atingido.

Não emita eventos que duplicam o que o span já registra:

Não conforme — o span já tem timestamp de início e de fim:

```csharp
activity?.AddEvent(new ActivityEvent("handler.start"));
activity?.AddEvent(new ActivityEvent("handler.end"));
```

Não conforme — isto é um span filho, não dois eventos:

```csharp
activity?.AddEvent(new ActivityEvent("query.start"));
await context.SaveChangesAsync(ct);
activity?.AddEvent(new ActivityEvent("query.end"));
```

Trabalho com duração própria é span filho. Para acesso a banco, a instrumentação de `SqlClient` já
cria esse span, com a query e a duração — melhor do que dois eventos manuais.

## Instrumentação automática

Habilite antes de instrumentar à mão:

```csharp
.WithTracing(tracing => tracing
    .AddAspNetCoreInstrumentation(options => options.RecordException = true)
    .AddHttpClientInstrumentation(options => options.RecordException = true)
    .AddSqlClientInstrumentation()
    .AddSource(Telemetry.ServiceName))
```

`AddSqlClientInstrumentation` vem de `OpenTelemetry.Instrumentation.SqlClient`, que é estável. A
instrumentação de EF Core só existe em beta e não é necessária: o span de `SqlClient` já cobre a
execução da query.

## Sampling

Head-based, com o pai respeitado:

```csharp
var sampler = new ParentBasedSampler(new TraceIdRatioBasedSampler(ratio));
```

A taxa vem de configuração com default explícito — `1.0` em desenvolvimento, algo entre `0.05` e
`0.1` em produção. Nunca `double.Parse` direto de variável de ambiente sem fallback.

Sampling head-based descarta o trace antes de saber se ele falhou, então **uma fração dos erros não
terá trace**. É por isso que log de erro e métrica de falha não podem depender do trace: eles são a
fonte completa, o trace é a amostra. Se precisar de todos os traces de erro, use tail sampling no
collector — não aumente a taxa da aplicação.
