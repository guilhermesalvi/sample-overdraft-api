# Anatomia de um Endpoint

## Conteúdo
- Os cinco arquivos
- O arquivo de Endpoint
- Request
- Response
- Validator
- Log
- Ordem canônica do handler
- Tipos de retorno
- Metadados OpenAPI

## Os cinco arquivos

Um caso de uso é uma pasta com cinco arquivos, cada um com uma responsabilidade única:

| Arquivo | Responsabilidade |
|---|---|
| `<UseCase>Endpoint.cs` | mapeamento da rota e o handler |
| `<UseCase>Request.cs` | contrato de entrada e conversão para o `Aggregate` |
| `<UseCase>Response.cs` | contrato de saída e projeção a partir do `Aggregate` |
| `<UseCase>RequestValidator.cs` | regras de forma do request |
| `<UseCase>Log.cs` | os `[LoggerMessage]` do caso de uso |

## O arquivo de Endpoint

Classe estática com o método de mapeamento público e o handler privado:

```csharp
namespace Ordering.Orders.Endpoints.CreateOrder;

public static class CreateOrderEndpoint
{
    private const string LogCategory = "Ordering.Orders.CreateOrder";

    public static void MapCreateOrderEndpoint(this RouteGroupBuilder builder) =>
        builder
            .MapPost("", CreateOrderAsync)
            .AddEndpointFilter<ValidationFilter<CreateOrderRequest>>()
            .Accepts<CreateOrderRequest>("application/json")
            .ProducesValidationProblem()
            .ProducesProblem(StatusCodes.Status409Conflict)
            .ProducesProblem(StatusCodes.Status500InternalServerError)
            .WithName("create-order")
            .WithSummary("Creates an order for a customer.");

    private static async Task<Created<CreateOrderResponse>> CreateOrderAsync(
        OrderingDbContext context,
        ILoggerFactory loggerFactory,
        ActivitySource activitySource,
        CreateOrderRequest request,
        CancellationToken ct)
    {
        var logger = loggerFactory.CreateLogger(LogCategory);

        using var activity = activitySource.StartActivity(SpanNames.OrdersCreate);
        activity?.SetTag("ordering.customer_id", request.CustomerId);

        var order = request.ToOrder();

        context.Orders.Add(order);
        await context.SaveChangesAsync(ct);

        CreateOrderLog.OrderCreated(logger, order.Id, order.CustomerId);
        OrderingMetrics.OrdersCreated.Add(1);

        return TypedResults.Created(
            $"/api/v1/orders/{order.Id}",
            CreateOrderResponse.From(order));
    }
}
```

Pontos que não são negociáveis:

- **Sem `try/catch`.** Falha de banco, conflito de unicidade e erro inesperado são do
  `IExceptionHandler` global. Um `catch (Exception)` aqui trata cancelamento do cliente como erro
  500 e produz log de erro para request que o usuário abortou. Ver
  [validation-and-errors.md](validation-and-errors.md).
- **Sem validação.** O `ValidationFilter<T>` roda antes do handler; quando o handler executa, o
  request já é válido.
- **`CancellationToken` sempre por último** e propagado a toda chamada assíncrona.
- **Serviços entram por parâmetro**, sem `[FromServices]`: Minimal APIs resolve por DI o que não é
  rota, query ou corpo.
- **A categoria de log é `const string`**, não `typeof(...).FullName`. A classe é estática, então
  `ILogger<CreateOrderEndpoint>` não compila — tipo estático não pode ser argumento genérico. Ver
  [structured-logging.md](structured-logging.md).

## Request

Record com o contrato de entrada e a conversão para o `Aggregate`:

```csharp
namespace Ordering.Orders.Endpoints.CreateOrder;

public record CreateOrderRequest(Guid CustomerId, decimal TotalAmount)
{
    public Order ToOrder() => new()
    {
        CustomerId = CustomerId,
        Status = OrderStatus.Pending,
        TotalAmount = TotalAmount
    };
}
```

A conversão mora no request, não no handler: fica testável sem subir host nem banco.

Para `GET` com filtros, use um record com `[AsParameters]` no handler, em vez de uma lista de
parâmetros soltos:

```csharp
public record GetOrdersRequest(Guid? CustomerId, int? Offset, int? Limit);
```

## Response

Contrato de saída explícito. **Nunca devolva o `Aggregate`.**

```csharp
namespace Ordering.Orders.Endpoints.CreateOrder;

public record CreateOrderResponse(
    Guid Id,
    Guid CustomerId,
    string Status,
    decimal TotalAmount,
    DateTimeOffset CreatedAt)
{
    public static CreateOrderResponse From(Order order) => new(
        order.Id,
        order.CustomerId,
        order.Status.ToString(),
        order.TotalAmount,
        order.CreatedAt);
}
```

Devolver o `Aggregate` acopla o contrato HTTP ao modelo de persistência: adicionar uma coluna interna
vaza para todos os clientes, e renomear um campo vira breaking change silencioso.

## Validator

Regras de forma, com `CascadeMode.Stop` para não acumular mensagens redundantes:

```csharp
public class CreateOrderRequestValidator : AbstractValidator<CreateOrderRequest>
{
    public CreateOrderRequestValidator()
    {
        RuleLevelCascadeMode = CascadeMode.Stop;

        RuleFor(x => x.CustomerId)
            .NotEmpty().WithMessage("CustomerId must be provided.");

        RuleFor(x => x.TotalAmount)
            .GreaterThan(0).WithMessage("TotalAmount must be greater than zero.");
    }
}
```

Mensagens em inglês, começando pelo nome da propriedade. Validator não consulta banco para garantir
unicidade — ver [data-access.md](data-access.md).

## Log

```csharp
namespace Ordering.Orders.Endpoints.CreateOrder;

internal static partial class CreateOrderLog
{
    [LoggerMessage(EventId = 1001, Level = LogLevel.Information,
        Message = "Order {OrderId} created for customer {CustomerId}")]
    public static partial void OrderCreated(ILogger logger, Guid orderId, Guid customerId);
}
```

## Ordem canônica do handler

Sempre nesta ordem, sem passos extras:

1. Obter o logger.
2. Abrir o span e marcar os atributos de entrada.
3. Converter request em `Aggregate` ou montar a query.
4. Executar a operação de dados.
5. Registrar log de negócio e métrica.
6. Devolver o resultado tipado.

Handler que cresce além disso está com regra de negócio no lugar errado: mova para o `Aggregate`.

## Tipos de retorno

Declare o tipo mais específico que descreve os desfechos **do handler**:

| Situação | Retorno |
|---|---|
| Um único desfecho de sucesso | `Task<Created<T>>`, `Task<Ok<T>>`, `Task<NoContent>` |
| Recurso pode não existir | `Task<Results<Ok<T>, NotFound>>` |
| Dois sucessos distintos | `Task<Results<Created<T>, Ok<T>>>` |

Nunca `Task<IResult>`: o tipo concreto é o que gera o schema do OpenAPI e o que permite ao
compilador impedir um retorno fora do contrato.

Desfechos produzidos **fora** do handler não entram na união: o 400 vem do `ValidationFilter`, o 409
e o 500 vêm do exception handler global. Eles são declarados como metadado.

## Metadados OpenAPI

Declare apenas o que o tipo de retorno não expressa:

```csharp
.Accepts<CreateOrderRequest>("application/json")   // corpo esperado
.ProducesValidationProblem()                       // 400, do ValidationFilter
.ProducesProblem(StatusCodes.Status409Conflict)    // 409, do exception handler
.ProducesProblem(StatusCodes.Status500InternalServerError)
.WithName("create-order")                          // kebab-case, unique in the API
.WithSummary("Creates an order for a customer.")   // one sentence
```

Não repita `.Produces<CreateOrderResponse>(201)` quando o retorno já é `Created<CreateOrderResponse>`:
a duplicação vira divergência assim que um dos dois mudar.
