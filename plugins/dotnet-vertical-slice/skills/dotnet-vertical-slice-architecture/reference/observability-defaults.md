# ServiceDefaults e observabilidade

## Conteúdo
- Os dois métodos de extensão
- Configuração
- Resource
- Traces, metrics e logs
- Exporters
- Health checks
- Program.cs completo

## Os dois métodos de extensão

`ServiceDefaults` expõe **dois** pontos de entrada com escopos diferentes:

| Método | Recebe | Configura |
|---|---|---|
| `AddObservability()` | `IHostApplicationBuilder` | traces, metrics, logs, health checks básicos |
| `AddApiDefaults()` | `WebApplicationBuilder` | JSON, ProblemDetails, versionamento, OpenAPI |

A separação existe porque um worker também precisa de telemetria, mas não de configuração de
serialização HTTP. Colocar `ConfigureHttpJsonOptions` dentro de `AddObservability` faz um job de
migration configurar serialização de resposta HTTP que ele nunca vai produzir — e amarra a
biblioteca de telemetria ao `Microsoft.AspNetCore.App`.

## Configuração

Toda leitura passa por `IConfiguration` com default explícito e validação. Nunca
`Environment.GetEnvironmentVariable("X")!`.

```csharp
internal sealed record ObservabilityOptions
{
    public required string ServiceName { get; init; }
    public required string ServiceVersion { get; init; }
    public required double SamplingRatio { get; init; }
    public string? OtlpEndpoint { get; init; }

    public static ObservabilityOptions From(IHostApplicationBuilder builder)
    {
        var configuration = builder.Configuration;

        var ratio = double.TryParse(
            configuration["OTEL_HEAD_RATIO"],
            NumberStyles.Float,
            CultureInfo.InvariantCulture,
            out var parsed)
            ? Math.Clamp(parsed, 0d, 1d)
            : builder.Environment.IsDevelopment() ? 1d : 0.1d;

        return new ObservabilityOptions
        {
            ServiceName = configuration["OTEL_SERVICE_NAME"] ?? builder.Environment.ApplicationName,
            ServiceVersion = configuration["OTEL_SERVICE_VERSION"] ?? "0.0.0",
            SamplingRatio = ratio,
            OtlpEndpoint = configuration["OTEL_EXPORTER_OTLP_ENDPOINT"]
        };
    }
}
```

O `!` em variável de ambiente é uma promessa que o compilador aceita e o runtime quebra: fora do
orquestrador a variável não existe, e o serviço morre no startup com `NullReferenceException` antes
de logar qualquer coisa.

**Variável definida no perfil do orquestrador não é contrato de deploy.** Ela chega ao processo filho
por herança de ambiente durante o `dotnet run` local e desaparece em container, Kubernetes ou
qualquer host que não seja aquele. Toda variável que o serviço lê precisa de default no código ou de
declaração explícita no manifesto de deploy.

## Resource

Fixe `service.name` e `service.version` em vez de torcer para o orquestrador injetá-los:

```csharp
static void ConfigureResource(ResourceBuilder resource, ObservabilityOptions options) =>
    resource
        .AddService(
            serviceName: options.ServiceName,
            serviceVersion: options.ServiceVersion,
            autoGenerateServiceInstanceId: true)
        .AddAttributes([
            new KeyValuePair<string, object>("deployment.environment", environmentName)
        ]);
```

Sem `service.name` explícito, o backend agrupa a telemetria sob `unknown_service`.

## Traces, metrics e logs

```csharp
builder.Services.AddOpenTelemetry()
    .ConfigureResource(resource => ConfigureResource(resource, options))
    .WithTracing(tracing => tracing
        .AddAspNetCoreInstrumentation(o =>
        {
            o.RecordException = true;
            o.Filter = context => !context.Request.Path
                .StartsWithSegments("/health", StringComparison.OrdinalIgnoreCase);
        })
        .AddHttpClientInstrumentation(o => o.RecordException = true)
        .AddSqlClientInstrumentation()
        .AddSource(Telemetry.ServiceName)
        .SetSampler(new ParentBasedSampler(new TraceIdRatioBasedSampler(options.SamplingRatio))))
    .WithMetrics(metrics => metrics
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddRuntimeInstrumentation()
        .AddMeter("System.Runtime")
        .AddMeter(Telemetry.ServiceName));
```

O filtro de trace deve listar **as rotas que existem**. Filtrar `/alive` e `/metrics` em um serviço
cujos endpoints são `/health/live` e `/health/ready` não exclui nada, e o ruído de health check
continua consumindo a cota de sampling.

## Exporters

O exporter OTLP só entra quando há endpoint configurado:

```csharp
if (!string.IsNullOrWhiteSpace(options.OtlpEndpoint))
    tracing.AddOtlpExporter();
else if (builder.Environment.IsDevelopment())
    tracing.AddConsoleExporter();
```

`AddOtlpExporter()` incondicional assume `http://localhost:4317`. Sem coletor ali, a exportação falha
em silêncio a cada intervalo de batch: nenhuma telemetria chega e nenhum erro aparece.

## Health checks

Duas rotas, com predicados por tag:

```csharp
public static void MapHealthEndpoints(this WebApplication app)
{
    app.MapHealthChecks("/health/live", new HealthCheckOptions
    {
        Predicate = registration => registration.Tags.Contains("live"),
        ResponseWriter = HealthChecksResponseWriter.WriteJsonAsync
    });

    app.MapHealthChecks("/health/ready", new HealthCheckOptions
    {
        Predicate = registration => registration.Tags.Contains("ready"),
        ResponseWriter = HealthChecksResponseWriter.WriteJsonAsync
    });
}
```

O contrato:

| Rota | Significa | Pode tocar dependência? |
|---|---|---|
| `/health/live` | o processo está vivo; reiniciar resolveria | **Não** |
| `/health/ready` | o serviço aceita tráfego | **Sim, e deve** |

**Toda health check declara tag.** Como os dois endpoints filtram por tag, um check registrado sem
tags não roda em lugar nenhum:

Não conforme — o check nunca executa:

```csharp
builder.Services.AddHealthChecks().AddDbContextCheck<OrderingDbContext>();
```

Conforme:

```csharp
builder.Services.AddHealthChecks().AddDbContextCheck<OrderingDbContext>(tags: ["ready"]);
```

O sintoma é traiçoeiro: `/health/ready` responde `Healthy` com o banco fora do ar, o orquestrador
manda tráfego, e todo request falha com 500.

Liveness tocando banco é o erro simétrico: uma instabilidade momentânea do banco faz o orquestrador
matar e recriar réplicas saudáveis, transformando degradação em indisponibilidade.

## Program.cs completo

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.AddObservability();
builder.AddApiDefaults();
builder.AddDatabase();
builder.AddOrders();

builder.Host.UseDefaultServiceProvider(options =>
{
    options.ValidateOnBuild = true;
    options.ValidateScopes = true;
});

var app = builder.Build();

app.UseExceptionHandler();

if (app.Environment.IsProduction())
    app.UseHttpsRedirection();

app.UseCorrelationId();
app.MapHealthEndpoints();
app.MapOrderEndpoints();

if (app.Environment.IsDevelopment())
    app.MapOpenApi();

app.Run();
```

`ValidateOnBuild` e `ValidateScopes` são obrigatórios: eles transformam erro de registro de DI em
falha de startup, em vez de exceção no primeiro request que exercita aquele caminho.
