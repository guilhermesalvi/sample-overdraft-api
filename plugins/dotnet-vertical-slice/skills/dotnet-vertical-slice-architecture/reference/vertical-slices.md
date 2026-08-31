# Vertical Slices

## Conteúdo
- O que é um slice
- Estrutura de diretórios
- O arquivo de registro do slice
- Aggregates
- CrossCutting
- Quando criar um slice novo

## O que é um slice

Um slice é uma área de negócio, com tudo que ela precisa junto: contrato HTTP, validação, modelo e
instrumentação. A pergunta que a estrutura responde é "onde mexo para alterar o cadastro de
pedidos?", e a resposta é uma pasta só.

Organização por camada técnica (`Controllers/`, `Services/`, `Repositories/`) responde à pergunta
oposta — "onde estão todos os controllers?" — que ninguém faz ao implementar uma feature. Ver
[ADR 0001](../adr/0001-vertical-slices-over-layers.md).

## Estrutura de diretórios

```
src/Ordering/
  Orders/                                   # o slice
    OrdersExtensions.cs                     # registro: Add + Map + JSON context
    Aggregates/
      Order.cs
      OrderStatus.cs
    Endpoints/
      CreateOrder/
        CreateOrderEndpoint.cs
        CreateOrderRequest.cs
        CreateOrderResponse.cs
        CreateOrderRequestValidator.cs
        CreateOrderLog.cs
      GetOrders/
        GetOrdersEndpoint.cs
        GetOrdersRequest.cs
        GetOrdersResponse.cs
        GetOrdersLog.cs
  CrossCutting/
    Database/
    Diagnostics/
    Filters/
  Program.cs
```

Regras de nomenclatura:

- Diretório do slice no plural, igual ao recurso HTTP: `Orders/` serve `/api/v1/orders`.
- Diretório do caso de uso é o nome do caso de uso em `PascalCase`: `CreateOrder/`.
- Todo arquivo do caso de uso começa com o nome do caso de uso. `CreateOrderRequest.cs`, nunca
  `Request.cs` — o nome do arquivo tem que ser único na busca do repositório.
- `GetOrdersRequest.cs` só existe se houver parâmetros; um `GET` sem filtro não tem request.
- `<UseCase>RequestValidator.cs` só existe se houver o que validar.

## O arquivo de registro do slice

Um `<Slice>Extensions.cs` por slice, com exatamente dois métodos públicos e o contexto de
serialização:

```csharp
namespace Ordering.Orders;

public static class OrdersExtensions
{
    public static void AddOrders(this WebApplicationBuilder builder)
    {
        builder.Services.ConfigureHttpJsonOptions(options =>
            options.SerializerOptions.TypeInfoResolverChain.Add(OrdersJsonContext.Default));

        builder.Services.AddScoped<IValidator<CreateOrderRequest>, CreateOrderRequestValidator>();
    }

    public static void MapOrderEndpoints(this WebApplication app)
    {
        var versionSet = app
            .NewApiVersionSet()
            .HasApiVersion(new ApiVersion(1, 0))
            .ReportApiVersions()
            .Build();

        var routerV1 = app
            .MapGroup("/api/v{version:apiVersion}/orders")
            .WithApiVersionSet(versionSet)
            .MapToApiVersion(1, 0);

        routerV1.MapCreateOrderEndpoint();
        routerV1.MapGetOrdersEndpoint();
    }
}

[JsonSourceGenerationOptions(
    PropertyNamingPolicy = JsonKnownNamingPolicy.CamelCase,
    UseStringEnumConverter = true)]
[JsonSerializable(typeof(CreateOrderRequest))]
[JsonSerializable(typeof(CreateOrderResponse))]
[JsonSerializable(typeof(GetOrdersResponse))]
internal partial class OrdersJsonContext : JsonSerializerContext;
```

`Program.cs` chama os dois, e nada mais sabe do slice:

```csharp
builder.AddOrders();
// ...
app.MapOrderEndpoints();
```

**Registro é sempre explícito.** Nada de assembly scanning para achar validators ou endpoints: com
registro explícito, esquecer de registrar quebra no build ou no primeiro request, e a lista de
dependências do slice cabe em uma tela.

Todo tipo que aparece em corpo de request ou de response entra no `JsonSerializable` — inclusive os
tipos de coleção usados na resposta.

## Aggregates

O `Aggregate` mora em `Aggregates/`, sempre — mesmo que o slice tenha um só. Um agregado solto na
raiz do slice quebra a previsibilidade que o padrão existe para dar.

```csharp
namespace Ordering.Orders.Aggregates;

public record Order
{
    public Guid Id { get; private init; } = Guid.CreateVersion7();
    public DateTimeOffset CreatedAt { get; private init; } = DateTimeOffset.UtcNow;

    public required Guid CustomerId { get; init; }
    public required OrderStatus Status { get; init; }
    public required decimal TotalAmount { get; init; }
}
```

Convenções: `record`; `Id` e `CreatedAt` com `private init` (a aplicação não escolhe esses valores);
o resto `required`; `Guid.CreateVersion7()` porque é ordenável no tempo e não fragmenta índice
clusterizado como um GUID aleatório.

## CrossCutting

`CrossCutting/` é infraestrutura usada por mais de um slice:

| Diretório | Conteúdo |
|---|---|
| `Database/` | `DbContext`, registro, mappings, migrations |
| `Diagnostics/` | `Telemetry` (ActivitySource e Meter), `SpanNames` |
| `Filters/` | `ValidationFilter<T>`, outros `IEndpointFilter` genéricos |
| `ErrorHandling/` | o `IExceptionHandler` global |

Nada aqui conhece um caso de uso. Mapear `Order` é infraestrutura; chamar `CreateOrderAsync` não.

## Quando criar um slice novo

Crie quando a área de negócio tem ciclo de vida próprio e agregado próprio. Não crie um slice por
endpoint — `CreateOrder` e `CancelOrder` são casos de uso do mesmo slice `Orders`.

Ao criar, crie a estrutura inteira de uma vez: `Aggregates/`, `Endpoints/`, `<Slice>Extensions.cs` e
as duas chamadas no `Program.cs`. Um slice pela metade é a origem de toda inconsistência de layout.
