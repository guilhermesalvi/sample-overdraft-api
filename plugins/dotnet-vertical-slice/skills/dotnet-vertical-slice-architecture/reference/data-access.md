# Acesso a dados

## Conteúdo
- Onde mora o quê
- Registro do DbContext
- DbContext
- Mappings
- Invariantes são constraints
- Escrita
- Leitura e paginação
- Migrations
- Design-time factory

## Onde mora o quê

| Artefato | Local |
|---|---|
| `Aggregate` | `<Slice>/Aggregates/` |
| `DbContext` | `CrossCutting/Database/Context/` |
| `IEntityTypeConfiguration` | `CrossCutting/Database/Mappings/` |
| Migrations | `CrossCutting/Database/Migrations/` |

O mapping fica em `CrossCutting`, não no slice, porque descreve o schema de um banco único e
compartilhado: manter os mappings juntos é o que permite ver relacionamentos e índices sem abrir
seis pastas. O `Aggregate` continua no slice — o slice é dono do modelo, `CrossCutting` é dono da
persistência dele. Ver [ADR 0004](../adr/0004-ef-mappings-location.md).

## Registro do DbContext

Use o componente Aspire, **igual em todos os hosts** do serviço:

```csharp
builder.AddSqlServerDbContext<OrderingDbContext>("ordering-db",
    configureDbContextOptions: options => options
        .UseQueryTrackingBehavior(QueryTrackingBehavior.NoTracking)
        .EnableSensitiveDataLogging(builder.Environment.IsDevelopment()));

builder.Services.AddHealthChecks()
    .AddDbContextCheck<OrderingDbContext>(tags: ["ready"]);
```

O componente já traz retry de conexão, instrumentação e integração com o orquestrador. Registrar
`AddDbContext` à mão em um host e o componente em outro produz comportamento diferente de resiliência
entre API e job — a mesma falha transitória derruba um e não o outro.

A tag `ready` no health check é obrigatória. Sem ela o check não roda em endpoint nenhum. Ver
[observability-defaults.md](observability-defaults.md).

## DbContext

```csharp
namespace Ordering.CrossCutting.Database.Context;

public class OrderingDbContext(DbContextOptions<OrderingDbContext> options) : DbContext(options)
{
    public DbSet<Order> Orders => Set<Order>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(OrderingDbContext).Assembly);
    }
}
```

`NoTracking` é o default global: a maioria esmagadora das queries é leitura, e tracking em leitura
custa memória e comparação de snapshot sem benefício. `Add` e `Update` continuam funcionando — eles
marcam a entidade explicitamente.

## Mappings

Um `IEntityTypeConfiguration` por agregado, com tipo de coluna explícito:

```csharp
public class OrderMap : IEntityTypeConfiguration<Order>
{
    public void Configure(EntityTypeBuilder<Order> builder)
    {
        builder.ToTable("Orders").HasKey(x => x.Id);

        builder.HasIndex(x => x.CustomerId);
        builder.HasIndex(x => x.Status);

        builder.Property(x => x.Id).HasColumnType("uniqueidentifier");
        builder.Property(x => x.CustomerId).HasColumnType("uniqueidentifier");
        builder.Property(x => x.Status).HasColumnType("int");
        builder.Property(x => x.TotalAmount).HasColumnType("decimal(19,4)");
        builder.Property(x => x.CreatedAt).HasColumnType("datetimeoffset");
    }
}
```

- **Não crie índice sobre a chave primária.** A PK já é um índice; um `HasIndex(x => x.Id)` duplica
  a estrutura, ocupa espaço e é mantido a cada escrita sem nunca ser usado.
- O tipo de coluna tem que casar com o tipo CLR. Um `enum : short` mapeado como `int` desperdiça
  espaço e mente sobre a faixa; um `decimal` sem precisão explícita vira `decimal(18,2)` por default
  e trunca valor sem avisar.
- Valor monetário sempre `decimal` com precisão declarada. Nunca `float` ou `double`.

## Invariantes são constraints

Regra de unicidade vive no banco:

```csharp
builder.HasIndex(x => x.ExternalReference).IsUnique();
```

Validar unicidade com uma leitura antes da escrita é TOCTOU: dois requests simultâneos leem "não
existe" e ambos gravam.

Não conforme — não impede duplicata sob concorrência:

```csharp
RuleFor(x => x.ExternalReference)
    .CustomAsync(async (reference, ctx, ct) =>
    {
        if (await context.Orders.AnyAsync(o => o.ExternalReference == reference, ct))
            ctx.AddFailure("ExternalReference", "Already used.");
    });
```

O caminho correto é gravar e traduzir a violação de constraint em 409, no exception handler global
(ver [validation-and-errors.md](validation-and-errors.md)). Uma pré-checagem de leitura só é
aceitável como conveniência de mensagem — nunca como a garantia.

## Escrita

```csharp
context.Orders.Add(order);
await context.SaveChangesAsync(ct);
```

Use `Add`, não `AddAsync`. A versão assíncrona só existe para geradores de valor que consultam o
banco, como `HiLo`; com `Guid` gerado na aplicação ela apenas adiciona uma máquina de estado
assíncrona sem I/O.

## Leitura e paginação

```csharp
var offset = Math.Max(0, request.Offset ?? 0);
var limit = Math.Clamp(request.Limit ?? 100, 1, 500);

var query = context.Orders.AsNoTracking();

if (request.CustomerId is { } customerId)
    query = query.Where(x => x.CustomerId == customerId);

var total = await query.CountAsync(ct);

var orders = await query
    .OrderBy(x => x.Id)
    .Skip(offset)
    .Take(limit)
    .Select(x => OrderResponse.From(x))
    .ToListAsync(ct);

return TypedResults.Ok(new GetOrdersResponse(orders, total, offset, limit));
```

- `Limit` sempre com `Clamp`: sem teto, um cliente pede tudo e derruba o serviço.
- `OrderBy` sempre presente. Paginação sem ordenação determinística repete e omite registros entre
  páginas, porque o banco não garante ordem estável.
- Resposta paginada é envelope com `total`, `offset` e `limit`. Devolver um array cru não permite ao
  cliente saber se há mais páginas.
- Nomeie a variável pelo que ela é: `offset` é deslocamento em registros, não número de página.

## Migrations

Geradas pela CLI e versionadas junto do código:

```bash
dotnet ef migrations add AddOrderExternalReference \
  --project src/Ordering \
  --output-dir CrossCutting/Database/Migrations
```

Nunca edite o arquivo gerado à mão para "consertar" o modelo — ajuste o mapping e gere de novo.
Aplicação das migrations é do job, nunca do startup da API (ver
[solution-topology.md](solution-topology.md)).

## Design-time factory

O `IDesignTimeDbContextFactory` existe só para a CLI conseguir instanciar o contexto ao gerar
migration. A connection string dele aponta para um banco local e **nunca** contém segredo: qualquer
credencial ali vai para o repositório.

```csharp
public sealed class OrderingDbContextFactory : IDesignTimeDbContextFactory<OrderingDbContext>
{
    public OrderingDbContext CreateDbContext(string[] args)
    {
        const string connectionString =
            "Server=localhost,1433;Database=Ordering;Integrated Security=true;TrustServerCertificate=True";

        var options = new DbContextOptionsBuilder<OrderingDbContext>()
            .UseSqlServer(connectionString)
            .Options;

        return new OrderingDbContext(options);
    }
}
```
