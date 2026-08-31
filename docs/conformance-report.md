# Relatório de conformidade — sample-overdraft-api

Auditoria do código deste repositório contra o padrão do plugin `dotnet-vertical-slice`
(`plugins/dotnet-vertical-slice/`), usando o catálogo de anti-padrões
[`reference/antipatterns.md`](../plugins/dotnet-vertical-slice/skills/dotnet-vertical-slice-architecture/reference/antipatterns.md).

**Nenhum código foi alterado.** Este documento é o diagnóstico; a correção é trabalho separado.

Resumo: 22 achados — 7 de severidade alta, 10 média, 5 baixa.

## Conteúdo
- Severidade alta
- Severidade média
- Severidade baixa
- Ordem sugerida de correção

---

## Severidade alta

### AP-00 — Target framework fora de suporte
`Directory.Packages.props:3`

O TFM é `net9.0`. O .NET 9 era uma release STS e saiu de suporte em 12/05/2026: não recebe mais
correção de segurança. A árvore de pacotes acompanha — `Aspire.Hosting.AppHost` 9.4.2 contra a linha
13.5.x atual (`:17`), `Asp.Versioning.Http` 8.1.0 (`:16`), `OpenTelemetry.*` 1.12.0 (`:32`),
`xunit` 2.9.3 (`:35`).

**Correção:** migrar a solution inteira para `net10.0` (LTS) com as linhas de pacote da tabela em
`reference/toolchain-and-versioning.md`. É o pré-requisito de todas as demais correções.

### AP-01 — Configuração de telemetria sem fallback
`aspire/ServiceDefaults/ObservabilityExtensions.cs:178-182`

Três variáveis são lidas com o operador `!` e `OTEL_HEAD_RATIO` vai direto para `double.Parse`. Fora
do AppHost nenhuma delas existe: `double.Parse(null)` lança `ArgumentNullException` no startup, antes
de qualquer log ser emitido.

**Correção:** ler via `IConfiguration` com `TryParse` e default explícito por ambiente.

### AP-02 — ActivitySource nomeado por variável de ambiente
`ObservabilityExtensions.cs:184`, `:40`, `:146`

`sourceName` recebe o valor de `OTEL_SERVICE_NAME`, e é ele que nomeia o `ActivitySource` registrado
no DI (`:40`) e o `AddSource` do pipeline (`:146`). Sem a variável, `new ActivitySource(null)` lança.
Com ela, o nome muda por ambiente, então dashboard e alerta construídos em um ambiente não encontram
spans em outro. O nome também deixa de ser localizável por busca no código.

**Correção:** constante de compilação por serviço, usada nos dois pontos.

### AP-13 — Job de migration falha sem exit code
`src/DataMigration/Worker.cs:22-25`

O `catch` propaga a exceção sem definir `Environment.ExitCode`. O host encerra com código 0, e o
`WaitForCompletion(migrations)` do AppHost (`aspire/AppHost/AppHost.cs:22`) entende sucesso — a API
sobe contra um schema que não foi migrado.

**Correção:** `Environment.ExitCode = 1` antes do `throw`.

### AP-14 — Health check do banco não roda em endpoint nenhum
`src/CustomerEnrollment/CrossCutting/Database/DatabaseExtensions.cs:22`

`AddDbContextCheck<CustomerEnrollmentDbContext>()` é registrado sem `tags`. Os dois endpoints filtram
por tag (`ObservabilityExtensions.cs:47,53`), então o check nunca é avaliado. `/health/ready` só
executa o check `startup`, que devolve `Healthy` incondicionalmente.

Consequência concreta: com o banco fora do ar, `/health/ready` responde `Healthy`, o
`WithHttpHealthCheck("/health/ready")` do AppHost (`AppHost.cs:18`) considera o serviço pronto, o
tráfego é liberado e todo request falha.

**Correção:** `AddDbContextCheck<CustomerEnrollmentDbContext>(tags: ["ready"])`.

### AP-15 — Dois exception handlers aninhados
`src/CustomerEnrollment/Program.cs:26` e `:31`, com
`aspire/ServiceDefaults/JsonDeserializationProblemDetailsExtensions.cs:14`

`app.UseExceptionHandler()` registra o handler baseado em `ProblemDetails`. Em seguida,
`app.UseJsonDeserializationProblemDetails()` registra um **segundo** `UseExceptionHandler`, mais
interno. O `switch` interno (`:22-30`) trata apenas `JsonException` e
`BadHttpRequestException`; para qualquer outra exceção ele termina sem escrever, e o middleware ainda
assim considera a exceção tratada. O handler externo nunca é alcançado.

Resultado: exceção não prevista produz **500 com corpo vazio**, sem `ProblemDetails`.

**Correção:** um único `IExceptionHandler` registrado por `AddExceptionHandler<T>()`.

### AP-19 — Unicidade garantida apenas por leitura
`src/.../CreateOverdraftAccount/CreateOverdraftAccountRequestValidator.cs:17-21` e
`src/.../Database/Mappings/OverdraftAccountMap.cs:13`

O validator faz `AnyAsync` sobre `CustomerId` para rejeitar duplicata, mas o mapping não declara
unique index sobre essa coluna. Dois requests simultâneos para o mesmo `CustomerId` leem "não existe"
e ambos gravam.

No mesmo arquivo, `:13` cria `HasIndex(x => x.Id)` sobre a chave primária — índice duplicado, mantido
a cada escrita e nunca usado.

**Correção:** `HasIndex(x => x.CustomerId).IsUnique()`, tradução de `DbUpdateException` em 409, e
remoção do índice sobre a PK.

---

## Severidade média

### AP-03 — Variáveis do AppHost tratadas como contrato
`aspire/AppHost/Properties/launchSettings.json:14-15`

`OTEL_SERVICE_VERSION` e `OTEL_HEAD_RATIO` existem apenas no perfil de launch do AppHost. Elas
chegam aos projetos filhos por herança de ambiente do processo durante o `dotnet run` local, e
desaparecem em qualquer host que não seja esse — sem erro visível até o startup falhar (AP-01).

**Correção:** default no código e declaração explícita no manifesto de deploy.

### AP-04 — Console removido do pipeline de log
`ObservabilityExtensions.cs:89`

`builder.Logging.ClearProviders()` remove o console, deixando apenas o exporter OTLP. Sem o dashboard
do Aspire — em container, em `kubectl logs`, ou com o collector fora do ar — não sobra nenhuma saída
de log.

**Correção:** manter o console junto do OTLP.

### AP-05 — Exporter OTLP registrado sem verificar endpoint
`ObservabilityExtensions.cs:100`, `:113`, `:148`

`AddOtlpExporter()` é chamado incondicionalmente nos três pipelines. Sem
`OTEL_EXPORTER_OTLP_ENDPOINT`, o default é `http://localhost:4317`: a exportação falha a cada batch
sem erro visível e nenhuma telemetria chega.

**Correção:** registrar apenas quando o endpoint estiver configurado.

### AP-06 — Extensão de telemetria configura JSON de HTTP
`ObservabilityExtensions.cs:27-35`, consumida por `src/DataMigration/Program.cs:6`

`AddObservability` configura `ConfigureHttpJsonOptions`. O `DataMigration`, que é um worker, chama o
mesmo método e acaba configurando serialização de resposta HTTP que nunca vai produzir.

**Correção:** separar `AddObservability()` de `AddApiDefaults()`.

### AP-08 — service.name e service.version não fixados
`ObservabilityExtensions.cs:155-157`

A chamada `AddService(...)` está comentada; o resource só recebe `deployment.environment`. Fora do
Aspire, que injeta `OTEL_SERVICE_NAME`, a telemetria chega ao backend como `unknown_service`.

**Correção:** `AddService(serviceName, serviceVersion)` explícito.

### AP-09 — Eventos manuais no lugar de span de banco
`CreateOverdraftAccountEndpoint.cs:43,46` e `GetOverdraftAccountsEndpoint.cs:55,60`

`query.start` e `query.end` cercam as chamadas do EF. São dois eventos sem duração agregável, sem a
query e sem parâmetros, onde deveria haver um span filho. Nenhum projeto referencia instrumentação de
`SqlClient` ou EF Core.

**Correção:** `AddSqlClientInstrumentation()` e remoção dos eventos.

### AP-10 — Nenhuma métrica de negócio
Ausência em toda a solution.

Não existe `Meter` de aplicação: só há instrumentação automática. O serviço não consegue responder se
o volume de criação de contas caiu, porque CPU e latência seguem normais enquanto isso acontece.

**Correção:** `Meter` por serviço e instrumentos por evento de negócio.

### AP-11 — Naming e eventos de telemetria inconsistentes
`CrossCutting/Diagnostics/SpanNames.cs` e `EventNames.cs`;
`CreateOverdraftAccountEndpoint.cs:36,37,48,49`; `GetOverdraftAccountsEndpoint.cs:36,37`

Span names em `PascalCase` pontuado (`OverdraftAccounts.Create`) convivem com event names em
`snake_case` (`handler.start`). A tag `feature` (`Create:36`, `Get:36`) não tem namespace e colide
com atributos de outros serviços no mesmo backend. Os eventos `handler.start` e `handler.end`
duplicam o início e o fim do próprio span. `SetStatus(ActivityStatusCode.Ok)` é chamado no caminho
feliz, quando o correto é deixar `Unset`.

**Correção:** tag prefixada, remoção dos eventos redundantes, status `Unset` em sucesso.

### AP-12 — Duas convenções de ActivitySource
`src/DataMigration/Worker.cs:11-12` e `:16`

O worker declara um `ActivitySource` estático chamado `"Migrations"`, enquanto a API usa o
`ActivitySource` do DI. Além disso, `StartActivity(ActivityKind.Client)` não passa nome: o
`[CallerMemberName]` batiza o span de `ExecuteAsync`. O kind `Client` também está errado — uma
migration é trabalho interno, e marcá-la como `Client` faz o backend contá-la como dependência
externa.

**Correção:** a mesma constante nos dois hosts, nome de span explícito, `ActivityKind.Internal`.

### AP-17 — Logging ad hoc
`CreateOverdraftAccountEndpoint.cs:33` e `GetOverdraftAccountsEndpoint.cs:33`

Ambos os handlers fazem `loggerFactory.CreateLogger(typeof(X).FullName!)` a cada request. A categoria
passa a depender do nome do tipo: renomear a classe quebra silenciosamente qualquer filtro ou alerta
que aponte para ela. Não há nenhum `[LoggerMessage]` na solution, e os únicos logs existentes são de
erro — nenhum fato de negócio é registrado.

**Correção:** `[LoggerMessage]` em `<UseCase>Log.cs` e categoria em `const string`.

### AP-18 — Correlação incompleta
`src/CustomerEnrollment/Program.cs:9`

`AddHeaderPropagation` registra `X-Correlation-ID`, mas nenhum `IHttpClientBuilder` chama
`.AddHeaderPropagation()` — a propagação não acontece. O header também nunca é gerado quando ausente,
e não é anexado a span nem a log scope.

**Correção:** middleware que gera o id se ausente e o publica em resposta, tag e scope.

### AP-21 — DbContext registrado de duas formas
`CrossCutting/Database/DatabaseExtensions.cs:14` e `src/DataMigration/Program.cs:12`

A API registra `AddDbContext` à mão com a connection string; o worker usa o componente Aspire
`AddSqlServerDbContext`. Os dois hosts acabam com resiliência e instrumentação diferentes para o
mesmo banco.

**Correção:** o componente Aspire nos dois.

### AP-22 — Contrato da API acoplado à persistência
`CreateOverdraftAccountEndpoint.cs:19,51`; `GetOverdraftAccountsEndpoint.cs:17,45,57`

Os endpoints declaram e devolvem o agregado `OverdraftAccount` diretamente, sem tipo de resposta
próprio: qualquer coluna nova vaza para todos os clientes. O `Location` do 201 (`Create:51`) aponta
para `/overdraft-accounts/{id}`, sem o prefixo `/api/v1` — uma rota que não existe. A listagem
devolve array cru, sem total, então o cliente não sabe se há mais páginas; e a variável em `Get:45`
chama-se `page` mas é usada como offset em `Skip(page)` (`:57`).

**Correção:** `<UseCase>Response` dedicado, `Location` versionado, envelope de paginação.

---

## Severidade baixa

### AP-07 — Filtro de trace aponta para rotas inexistentes
`ObservabilityExtensions.cs:125-126`

O filtro exclui `/alive` e `/metrics`. O serviço expõe `/health/live` e `/health/ready`, ambas já
cobertas pelo prefixo `/health` da linha anterior. As duas condições não excluem nada.

### AP-16 — try/catch por endpoint
`CreateOverdraftAccountEndpoint.cs:53-62` e `GetOverdraftAccountsEndpoint.cs:67-75`

Cada handler tem seu `catch (Exception ex)` devolvendo `TypedResults.Problem`, duplicando o que o
handler global deveria fazer. Como captura `Exception`, um cliente que aborta o request gera log de
erro e resposta 500 para uma conexão que já não existe.

Classificado como baixa apenas porque, hoje, esse `catch` mascara o AP-15: sem ele, o corpo vazio de
500 apareceria em produção.

### AP-20 — Enum e coluna mal modelados
`OverdraftAccounts/Aggregates/CustomerType.cs:3` e `Database/Mappings/OverdraftAccountMap.cs:18`

`CustomerType` é marcado `[Flags]`, mas os valores são mutuamente exclusivos — um cliente é pessoa
física ou jurídica, não ambos. Com `[Flags]`, o `IsInEnum()` do validator
(`CreateOverdraftAccountRequestValidator.cs:25`) aceita qualquer combinação de bits, então a
validação deixa de rejeitar valor inválido. O enum é `short`, mas a coluna é `int`.

### AP-23 — Layout de slice inconsistente
`src/CustomerEnrollment/OverdraftContracts/OverdraftContract.cs`

O agregado `OverdraftContract` está na raiz do slice, e não em `Aggregates/` como o
`OverdraftAccount`. O slice também não tem `OverdraftContractsExtensions.cs`. Quem gerar código
copiando esse slice propaga a exceção.

### AP-24 — Source generator de JSON pela metade
`OverdraftAccountsExtensions.cs:38-45` e `ObservabilityExtensions.cs:31`

O `OverdraftAccountsJsonContext` não declara `List<OverdraftAccount>`, que é o tipo efetivamente
serializado por `GetOverdraftAccounts` — funciona porque o resolver por reflexão continua ativo, e
quebraria com AOT. Além disso, o conversor de enum como string é configurado duas vezes: via
`UseStringEnumConverter = true` no contexto (`:40`) e via `JsonStringEnumConverter` na lista global
de converters (`ObservabilityExtensions.cs:31`).

### AP-25 — Higiene de build
`Directory.Packages.props:2-8`; `Directory.Packages.bak`; `tests/UnitTests/`;
`CustomerEnrollment.csproj:4`; `Program.cs:11`

`TargetFramework`, `ImplicitUsings` e `Nullable` estão em `Directory.Packages.props`, arquivo cuja
função é declarar versões — funciona por acidente de importação. Não há `global.json`.
`Directory.Packages.bak` está versionado. `tests/UnitTests/` tem apenas o `.csproj`, sem nenhum teste
e sem `ProjectReference`, então a suíte reporta sucesso sem exercitar nada.
`CSharpFunctionalExtensions` é referenciado e nunca usado. `AddEndpointsApiExplorer()` é
desnecessário junto de `AddOpenApi()`. O `readme.md` está vazio.

### AP-26 — Sem baseline de segurança
Ausência em toda a solution.

Não há autenticação, autorização, rate limiting, CORS nem limite de payload. Aceitável enquanto o
projeto for uma amostra; bloqueante para exposição real.

---

## Ordem sugerida de correção

1. **AP-00** — migrar para `net10.0`. Pré-requisito dos demais, porque muda as APIs disponíveis.
2. **AP-14** e **AP-13** — health check com tag e exit code do job. Duas linhas cada, e ambos hoje
   fazem o orquestrador tomar decisão errada.
3. **AP-15** e **AP-16** — handler de exceção único, removendo os `try/catch` dos endpoints. Precisam
   ser feitos juntos: remover o `catch` antes de consertar o handler global expõe o 500 vazio.
4. **AP-19** e **AP-20** — constraints e modelagem do enum, com a migration correspondente.
5. **AP-01**, **AP-02**, **AP-03**, **AP-05**, **AP-08** — configuração de telemetria e resource.
6. **AP-09**, **AP-11**, **AP-12**, **AP-17**, **AP-18**, **AP-10** — instrumentação: spans, logs e
   métricas.
7. **AP-22**, **AP-04**, **AP-06**, **AP-21** — contrato de API e organização das extensões.
8. **AP-07**, **AP-23**, **AP-24**, **AP-25** — higiene.
9. **AP-26** — baseline de segurança, antes de qualquer exposição real.
