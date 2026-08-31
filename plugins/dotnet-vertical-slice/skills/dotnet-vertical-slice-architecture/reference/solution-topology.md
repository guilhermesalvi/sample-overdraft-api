# Topologia da solution

## Conteúdo
- Estrutura de diretórios
- Papel de cada projeto
- Regras de dependência
- O job de migration

## Estrutura de diretórios

```
<Product>.slnx
global.json
Directory.Build.props
Directory.Packages.props
aspire/
  AppHost/                    # composição: recursos, dependências, ordem de subida
  ServiceDefaults/            # contrato compartilhado de telemetria e defaults de host
src/
  <Service>/                  # a API
    Program.cs
    <Slice>/                  # um diretório por área de negócio
    CrossCutting/             # infraestrutura compartilhada entre slices do serviço
  <Service>.Migrations/       # job que aplica as migrations e encerra
tests/
  <Service>.UnitTests/
  <Service>.IntegrationTests/
```

## Papel de cada projeto

**AppHost** declara os recursos (banco, cache, filas), as referências entre eles e a ordem de
subida. Não contém regra de negócio. É o único lugar que sabe que existe um SQL Server.

**ServiceDefaults** é uma biblioteca compartilhada com o contrato de observabilidade e os defaults
de host. **Não conhece domínio**: não referencia `<Service>`, não tem nome de slice, não sabe o que
é um `Order`. Se você precisa passar algo do domínio para lá, o desenho está errado. Contrato em
[observability-defaults.md](observability-defaults.md).

**`<Service>`** é a API. Cada slice é um diretório de topo; `CrossCutting/` guarda o que é
infraestrutura para mais de um slice (`Database/`, `Diagnostics/`, `Filters/`).

**`<Service>.Migrations`** é um worker que aplica migrations e encerra. Ver abaixo.

## Regras de dependência

Verificáveis por leitura dos `using`:

| Origem | Pode referenciar |
|---|---|
| `<Slice>` | `CrossCutting`, `ServiceDefaults`, pacotes |
| `CrossCutting` | `ServiceDefaults`, pacotes, e os `Aggregates` que precisa mapear |
| `ServiceDefaults` | apenas pacotes |
| `AppHost` | os projetos executáveis, para compô-los |
| `<Service>.Migrations` | `<Service>` (pelo `DbContext`), `ServiceDefaults` |

Proibições que decorrem disso:

- **Slice não referencia slice.** `Orders` não faz `using Ordering.Shipments`. Se precisa de dado do
  outro slice, é chamada por contrato (HTTP, evento) ou o modelo está errado.
- **`CrossCutting` não referencia lógica de slice.** Mapear um `Aggregate` é permitido; chamar um
  handler de caso de uso não.
- **`ServiceDefaults` não referencia o serviço.** Dependência nessa direção é sempre inversão.

## O job de migration

Migrations **não** rodam no startup da API. Um serviço que migra ao subir torna deploy paralelo
perigoso: duas instâncias competem pelo schema.

O job é um `BackgroundService` que aplica as migrations, define o exit code e encerra:

```csharp
protected override async Task ExecuteAsync(CancellationToken ct)
{
    using var activity = Telemetry.ActivitySource.StartActivity(SpanNames.DatabaseMigrate);

    try
    {
        await using var scope = serviceProvider.CreateAsyncScope();
        var context = scope.ServiceProvider.GetRequiredService<OrderingDbContext>();
        await context.Database.MigrateAsync(ct);
    }
    catch (Exception ex)
    {
        activity?.AddException(ex);
        activity?.SetStatus(ActivityStatusCode.Error, ex.Message);
        Environment.ExitCode = 1;
        throw;
    }
    finally
    {
        hostApplicationLifetime.StopApplication();
    }
}
```

`Environment.ExitCode = 1` é obrigatório: sem ele o host encerra com código 0 e o orquestrador
entende que a migration funcionou, subindo a API contra um schema desatualizado.

No AppHost, a API espera a conclusão do job:

```csharp
var migrations = builder.AddProject<Projects.Ordering_Migrations>("migrations")
    .WithReference(orderingDb)
    .WaitFor(orderingDb);

builder.AddProject<Projects.Ordering>("ordering-api")
    .WithHttpHealthCheck("/health/ready")
    .WithReference(orderingDb)
    .WaitForCompletion(migrations);
```
