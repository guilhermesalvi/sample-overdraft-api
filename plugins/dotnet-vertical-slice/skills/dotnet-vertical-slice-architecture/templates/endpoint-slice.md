# Template: caso de uso

Substitua os placeholders e apague o que não se aplica.

| Placeholder | Significado | Exemplo |
|---|---|---|
| `<Service>` | projeto da API | `Ordering` |
| `<Slice>` | área de negócio, plural | `Orders` |
| `<UseCase>` | verbo + substantivo | `CreateOrder` |
| `<Aggregate>` | agregado do slice | `Order` |
| `<resource>` | recurso na rota, kebab plural | `orders` |
| `<use-case>` | `WithName`, kebab | `create-order` |

Caminho: `src/<Service>/<Slice>/Endpoints/<UseCase>/`

## `<UseCase>Endpoint.cs`

```csharp
using System.Diagnostics;
using <Service>.CrossCutting.Database.Context;
using <Service>.CrossCutting.Diagnostics;
using <Service>.CrossCutting.Filters;
using Microsoft.AspNetCore.Http.HttpResults;

namespace <Service>.<Slice>.Endpoints.<UseCase>;

public static class <UseCase>Endpoint
{
    private const string LogCategory = "<Service>.<Slice>.<UseCase>";

    public static void Map<UseCase>Endpoint(this RouteGroupBuilder builder) =>
        builder
            .MapPost("", <UseCase>Async)
            .AddEndpointFilter<ValidationFilter<<UseCase>Request>>()
            .Accepts<<UseCase>Request>("application/json")
            .ProducesValidationProblem()
            .ProducesProblem(StatusCodes.Status409Conflict)
            .ProducesProblem(StatusCodes.Status500InternalServerError)
            .WithName("<use-case>")
            .WithSummary("<one sentence in English describing the operation>");

    private static async Task<Created<<UseCase>Response>> <UseCase>Async(
        <Service>DbContext context,
        ILoggerFactory loggerFactory,
        ActivitySource activitySource,
        <UseCase>Request request,
        CancellationToken ct)
    {
        var logger = loggerFactory.CreateLogger(LogCategory);

        using var activity = activitySource.StartActivity(SpanNames.<Slice><Operation>);
        activity?.SetTag("<service>.<entity>_id", request.<Id>);

        var <aggregate> = request.To<Aggregate>();

        context.<Slice>.Add(<aggregate>);
        await context.SaveChangesAsync(ct);

        <UseCase>Log.<Aggregate>Created(logger, <aggregate>.Id);
        <Service>Metrics.<Slice><Operation>.Add(1);

        return TypedResults.Created(
            $"/api/v1/<resource>/{<aggregate>.Id}",
            <UseCase>Response.From(<aggregate>));
    }
}
```

Para leitura, troque o corpo pelo padrão de query paginada de
[../reference/data-access.md](../reference/data-access.md) e o retorno por `Ok<<UseCase>Response>`.

## `<UseCase>Request.cs`

```csharp
using <Service>.<Slice>.Aggregates;

namespace <Service>.<Slice>.Endpoints.<UseCase>;

public record <UseCase>Request(/* inbound contract fields */)
{
    public <Aggregate> To<Aggregate>() => new()
    {
        // explicit field-by-field mapping
    };
}
```

## `<UseCase>Response.cs`

```csharp
using <Service>.<Slice>.Aggregates;

namespace <Service>.<Slice>.Endpoints.<UseCase>;

public record <UseCase>Response(/* outbound contract fields */)
{
    public static <UseCase>Response From(<Aggregate> <aggregate>) => new(
        // explicit projection; never return the Aggregate
    );
}
```

## `<UseCase>RequestValidator.cs`

```csharp
using FluentValidation;

namespace <Service>.<Slice>.Endpoints.<UseCase>;

public class <UseCase>RequestValidator : AbstractValidator<<UseCase>Request>
{
    public <UseCase>RequestValidator()
    {
        RuleLevelCascadeMode = CascadeMode.Stop;

        RuleFor(x => x.<Property>)
            .NotEmpty().WithMessage("<Property> must be provided.");
    }
}
```

Unicidade não se valida aqui: é unique index no banco mais 409 no exception handler.

## `<UseCase>Log.cs`

```csharp
namespace <Service>.<Slice>.Endpoints.<UseCase>;

internal static partial class <UseCase>Log
{
    [LoggerMessage(EventId = <id>, Level = LogLevel.Information,
        Message = "<Aggregate> {<Aggregate>Id} created")]
    public static partial void <Aggregate>Created(ILogger logger, Guid <aggregate>Id);
}
```

`EventId` único no serviço, dentro da faixa do slice.

## Registro

Em `src/<Service>/<Slice>/<Slice>Extensions.cs`:

```csharp
// em Add<Slice>
builder.Services.AddScoped<IValidator<<UseCase>Request>, <UseCase>RequestValidator>();

// no JsonSerializerContext
[JsonSerializable(typeof(<UseCase>Request))]
[JsonSerializable(typeof(<UseCase>Response))]

// em Map<Slice>Endpoints
routerV1.Map<UseCase>Endpoint();
```

Em `src/<Service>/CrossCutting/Diagnostics/SpanNames.cs`:

```csharp
public const string <Slice><Operation> = "<Aggregate>.<Operation>";
```

## Checklist

```
- [ ] Cinco arquivos criados na pasta do caso de uso
- [ ] Validator registrado em Add<Slice>
- [ ] Request e Response no JsonSerializerContext
- [ ] Rota mapeada em Map<Slice>Endpoints
- [ ] Span name declarado em SpanNames
- [ ] EventId único, dentro da faixa do slice
- [ ] Invariantes refletidas no mapping e migration gerada
- [ ] Testes de validator e de mapeamento
- [ ] dotnet build e dotnet test limpos
```
