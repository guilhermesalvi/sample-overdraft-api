# Validação e erros

## Conteúdo
- As três camadas
- ValidationFilter
- Fronteira com a validação nativa do .NET 10
- Exception handler global
- Tabela de status codes
- Cancelamento
- JSON malformado

## As três camadas

Cada tipo de falha tem um dono. Não misture:

| Falha | Dono | Resposta |
|---|---|---|
| Payload malformado (JSON inválido, tipo incompatível) | exception handler global | 400 `ValidationProblemDetails` |
| Regra de forma (campo faltando, valor fora de faixa) | `ValidationFilter<T>` | 400 `ValidationProblemDetails` |
| Invariante de negócio (unicidade, estado inválido) | banco + exception handler global | 409 `ProblemDetails` |
| Erro inesperado | exception handler global | 500 `ProblemDetails` |

Um handler de endpoint nunca produz resposta de erro. Se você escreveu `return TypedResults.Problem(...)`
dentro de um handler, a regra está no lugar errado.

## ValidationFilter

Um filtro genérico, em `CrossCutting/Filters/`, aplicado por endpoint que tem request:

```csharp
public sealed class ValidationFilter<TRequest>(IValidator<TRequest>? validator) : IEndpointFilter
    where TRequest : class
{
    public async ValueTask<object?> InvokeAsync(
        EndpointFilterInvocationContext ctx,
        EndpointFilterDelegate next)
    {
        if (validator is null)
            return await next(ctx);

        var request = ctx.Arguments.OfType<TRequest>().FirstOrDefault();
        if (request is null)
            return await next(ctx);

        var result = await validator.ValidateAsync(request, ctx.HttpContext.RequestAborted);
        if (!result.IsValid)
            return TypedResults.ValidationProblem(result.ToDictionary());

        return await next(ctx);
    }
}
```

O filtro **não** abre span próprio. Validação é parte do request e já aparece no span do servidor;
um span por validação multiplica volume de telemetria sem responder nenhuma pergunta nova.

Aplicação no endpoint:

```csharp
.AddEndpointFilter<ValidationFilter<CreateOrderRequest>>()
```

## Fronteira com a validação nativa do .NET 10

O .NET 10 traz validação nativa de Minimal APIs (`Microsoft.Extensions.Validation`, `AddValidation()`,
com source generator sobre DataAnnotations).

**Use FluentValidation via `ValidationFilter<T>` em todos os endpoints.** Não habilite `AddValidation()`
no mesmo projeto. Com as duas ativas, um request inválido pode ser barrado por qualquer uma delas, e o
formato do 400 passa a depender de qual disparou primeiro — o cliente vê contratos de erro diferentes
para o mesmo tipo de falha. Ver [ADR 0006](../adr/0006-fluentvalidation-alongside-native-validation.md).

## Exception handler global

Um único `IExceptionHandler`, registrado por `AddExceptionHandler<T>()`. **Nunca registre dois
`UseExceptionHandler`**: o mais interno marca a exceção como tratada e o externo nunca roda, o que
produz 500 com corpo vazio.

```csharp
namespace Ordering.CrossCutting.ErrorHandling;

internal sealed class GlobalExceptionHandler(ILogger<GlobalExceptionHandler> logger)
    : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(
        HttpContext context,
        Exception exception,
        CancellationToken ct)
    {
        var problem = exception switch
        {
            BadHttpRequestException { InnerException: JsonException je } => Malformed(je.Path),
            JsonException je => Malformed(je.Path),
            DbUpdateException { InnerException: SqlException { Number: 2601 or 2627 } } => new ProblemDetails
            {
                Title = "Conflict",
                Detail = "The resource already exists.",
                Status = StatusCodes.Status409Conflict
            },
            _ => null
        };

        if (problem is null)
        {
            logger.LogError(exception, "Unhandled exception on {Path}", context.Request.Path);
            problem = new ProblemDetails
            {
                Title = "Internal Server Error",
                Status = StatusCodes.Status500InternalServerError
            };
        }

        context.Response.StatusCode = problem.Status!.Value;
        context.Response.ContentType = "application/problem+json";
        context.Response.Headers.CacheControl = "no-store";

        await context.Response.WriteAsJsonAsync(problem, ct);
        return true;
    }

    private static HttpValidationProblemDetails Malformed(string? jsonPath) => new(
        new Dictionary<string, string[]>
        {
            [FieldFrom(jsonPath)] = ["Invalid payload or incompatible data type."]
        })
    {
        Title = "Invalid request payload",
        Status = StatusCodes.Status400BadRequest
    };
}
```

Registro em `Program.cs`, uma vez só:

```csharp
builder.Services.AddProblemDetails();
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
// ...
app.UseExceptionHandler();
```

`Detail` nunca carrega `exception.Message` para o cliente: a mensagem pode conter nome de tabela,
trecho de query ou caminho de arquivo. A exceção completa vai para o log e para o span; o cliente
recebe título e status.

## Tabela de status codes

| Código | Quando |
|---|---|
| 200 | leitura bem-sucedida |
| 201 | recurso criado; `Location` sempre com o prefixo de versão (`/api/v1/orders/{id}`) |
| 204 | operação sem corpo de resposta |
| 400 | payload malformado ou regra de forma violada |
| 404 | recurso identificado na rota não existe |
| 409 | invariante de negócio violada (unicidade, transição de estado inválida) |
| 422 | não use — 400 cobre validação neste padrão |
| 500 | erro inesperado |

## Cancelamento

`OperationCanceledException` com o token já cancelado significa que o cliente desistiu do request.
Não é erro do serviço: não logue como `Error` e não conte na métrica de falha. Como o handler não tem
`try/catch`, isso é responsabilidade do exception handler global, que deve devolver o `switch` sem
match apenas para exceções reais e ignorar cancelamento quando `context.RequestAborted.IsCancellationRequested`.

## JSON malformado

Corpo inválido chega como `BadHttpRequestException` com `JsonException` interna, lançada na
associação do parâmetro — antes do handler. O `JsonException.Path` identifica o campo, e é ele que
vira a chave do `ValidationProblemDetails`, para o cliente receber o mesmo formato de erro que
receberia de uma falha de validação.
