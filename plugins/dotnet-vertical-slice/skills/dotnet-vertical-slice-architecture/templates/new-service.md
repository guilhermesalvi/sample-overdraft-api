# Template: serviço novo

Ordem de execução. Não pule etapa: cada uma assume a anterior pronta.

```
- [ ] 1. Raiz da solution
- [ ] 2. ServiceDefaults
- [ ] 3. AppHost
- [ ] 4. Projeto da API
- [ ] 5. Job de migrations
- [ ] 6. Primeiro slice
- [ ] 7. Testes
- [ ] 8. Verificação
```

Placeholders: `<Product>` (produto), `<Service>` (serviço), `<Slice>` (primeira área de negócio).

## 1. Raiz da solution

```bash
dotnet new sln --name <Product>
```

Crie na raiz `global.json`, `Directory.Build.props`, `Directory.Packages.props` e `.editorconfig`
conforme [../reference/toolchain-and-versioning.md](../reference/toolchain-and-versioning.md).
Confirme as versões estáveis atuais no NuGet antes de fixá-las.

Estrutura final em [../reference/solution-topology.md](../reference/solution-topology.md).

## 2. ServiceDefaults

Biblioteca em `aspire/ServiceDefaults/`, com `FrameworkReference` para
`Microsoft.AspNetCore.App`. Expõe:

| Membro | Papel |
|---|---|
| `AddObservability()` | traces, metrics, logs, health checks básicos |
| `AddApiDefaults()` | JSON, ProblemDetails, versionamento, OpenAPI |
| `MapHealthEndpoints()` | `/health/live` e `/health/ready` |
| `UseCorrelationId()` | gera e publica o correlation id |

Não referencia o serviço nem conhece domínio. Implementação em
[../reference/observability-defaults.md](../reference/observability-defaults.md).

## 3. AppHost

```csharp
var builder = DistributedApplication.CreateBuilder(args);

var sql = builder
    .AddSqlServer("<product>-sql")
    .WithLifetime(ContainerLifetime.Persistent)
    .WithDataVolume("<product>-sql");

var db = sql.AddDatabase(name: "<service>-db", databaseName: "<Service>");

var migrations = builder.AddProject<Projects.<Service>_Migrations>("migrations")
    .WithReference(db)
    .WaitFor(db);

builder.AddProject<Projects.<Service>>("<service>-api")
    .WithHttpHealthCheck("/health/ready")
    .WithReference(db)
    .WaitFor(db)
    .WaitForCompletion(migrations);

builder.Build().Run();
```

Valide as APIs do AppHost contra a versão do Aspire que você fixou — a linha 13.x difere das
anteriores.

## 4. Projeto da API

`src/<Service>/`, SDK `Microsoft.NET.Sdk.Web`. Crie a estrutura de `CrossCutting/`:

```
CrossCutting/
  Database/Context/<Service>DbContext.cs
  Database/Mappings/
  Database/<Service>DatabaseExtensions.cs
  Diagnostics/Telemetry.cs          # ActivitySource e Meter, nome em const
  Diagnostics/SpanNames.cs
  Diagnostics/<Service>Metrics.cs
  ErrorHandling/GlobalExceptionHandler.cs
  Filters/ValidationFilter.cs
```

`Program.cs` conforme
[../reference/observability-defaults.md](../reference/observability-defaults.md). Registre
`AddProblemDetails()` e `AddExceptionHandler<GlobalExceptionHandler>()` uma única vez —
[../reference/validation-and-errors.md](../reference/validation-and-errors.md).

## 5. Job de migrations

`src/<Service>.Migrations/`, SDK `Microsoft.NET.Sdk.Worker`, referenciando `<Service>` e
`ServiceDefaults`. O worker aplica as migrations, define `Environment.ExitCode` em caso de falha e
encerra o host. Código em
[../reference/solution-topology.md](../reference/solution-topology.md).

Migrations nunca rodam no startup da API.

## 6. Primeiro slice

Crie `src/<Service>/<Slice>/` inteiro de uma vez: `Aggregates/`, `Endpoints/`,
`<Slice>Extensions.cs`. Estrutura em
[../reference/vertical-slices.md](../reference/vertical-slices.md); o primeiro caso de uso sai de
[endpoint-slice.md](endpoint-slice.md).

Gere a migration inicial depois que o mapping do agregado estiver escrito.

## 7. Testes

`tests/<Service>.UnitTests/` e `tests/<Service>.IntegrationTests/`, ambos com `ProjectReference` para
`<Service>`. Escopo em [../reference/testing.md](../reference/testing.md).

## 8. Verificação

```bash
dotnet build
dotnet test
dotnet run --project aspire/AppHost
```

Com o AppHost no ar, confirme:

- `/health/live` responde `Healthy`.
- `/health/ready` responde `Healthy` — e `Unhealthy` com o banco parado. Se continuar `Healthy` sem
  banco, a health check está sem tag.
- O endpoint criado responde 201 e devolve `Location` com `/api/v1/...`.
- Um payload inválido responde 400 em `application/problem+json`.
- O trace do request aparece no dashboard com o span de negócio **e** o span de banco.

Antes de expor o serviço, aplique
[../reference/security-baseline.md](../reference/security-baseline.md).
