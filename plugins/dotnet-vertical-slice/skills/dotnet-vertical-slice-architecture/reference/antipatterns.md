# Catálogo de anti-padrões

## Conteúdo
- Como usar
- Plataforma (AP-00, AP-25)
- Telemetria (AP-01 a AP-12)
- Operação (AP-13, AP-14)
- Erros (AP-15, AP-16)
- Observabilidade de aplicação (AP-17, AP-18)
- Dados (AP-19 a AP-21)
- Contrato e estrutura (AP-22 a AP-24)
- Segurança (AP-26)

## Como usar

Cada entrada tem **sintoma** (o que se vê no código), **consequência** (o que quebra) e **correção**.
Ao revisar código, cite o ID. Ao escrever código, nenhum deles pode aparecer no diff.

Severidade: 🔴 quebra ou mascara falha em produção · 🟡 degrada operação ou diagnóstico · ⚪ higiene.

---

## Plataforma

### AP-00 🔴 — TFM fora de suporte
**Sintoma:** `TargetFramework` em uma versão STS já expirada, ou árvore de pacotes majors atrás.
**Consequência:** sem correção de segurança; o upgrade adiado vira urgência com breaking changes
acumulados de várias versões.
**Correção:** migrar para a LTS atual, subindo a solution inteira de uma vez. Ver
[toolchain-and-versioning.md](toolchain-and-versioning.md).

### AP-25 ⚪ — Arquivos de build desorganizados
**Sintoma:** propriedades MSBuild (`TargetFramework`, `Nullable`) dentro de
`Directory.Packages.props`; ausência de `global.json`; projeto de teste vazio ou sem
`ProjectReference`; arquivos `.bak` versionados; pacote referenciado e nunca usado.
**Consequência:** o TFM não está onde se procura por ele; máquina e CI compilam com SDKs diferentes;
suíte de testes reporta sucesso sem testar nada; dependência não usada sugere um padrão inexistente.
**Correção:** propriedades em `Directory.Build.props`, versões em `Directory.Packages.props`,
`global.json` na raiz, e remoção do que não é usado.

---

## Telemetria

### AP-01 🔴 — Configuração de telemetria sem fallback
**Sintoma:** `Environment.GetEnvironmentVariable("OTEL_SERVICE_NAME")!`, ou `double.Parse` direto do
valor de uma variável.
**Consequência:** fora do orquestrador a variável é nula; o serviço morre no startup antes de
conseguir logar o motivo.
**Correção:** `IConfiguration` com default explícito e `TryParse`. Ver
[observability-defaults.md](observability-defaults.md).

### AP-02 🔴 — ActivitySource nomeado em runtime
**Sintoma:** `new ActivitySource(Environment.GetEnvironmentVariable("OTEL_SERVICE_NAME")!)`.
**Consequência:** `new ActivitySource(null)` lança; o nome muda entre ambientes, então dashboard e
alerta feitos em staging não encontram nada em produção; o nome não é greppável.
**Correção:** constante de compilação em `Telemetry.ServiceName`, usada também no `AddSource`.

### AP-03 🟡 — Variável do orquestrador tratada como contrato
**Sintoma:** variáveis definidas apenas no perfil de launch do AppHost e lidas pelo serviço.
**Consequência:** funciona local por herança de ambiente do processo e desaparece em container ou
Kubernetes, sem erro visível.
**Correção:** default no código, e declaração explícita no manifesto de deploy.

### AP-04 🟡 — ClearProviders elimina o console
**Sintoma:** `builder.Logging.ClearProviders()` seguido apenas do provider OTLP.
**Consequência:** sem log em `kubectl logs` ou `docker logs`, e nada quando o collector está fora do
ar — exatamente quando se precisa do log.
**Correção:** manter o console junto do OTLP.

### AP-05 🟡 — Exporter OTLP sem endpoint
**Sintoma:** `AddOtlpExporter()` incondicional.
**Consequência:** assume `localhost:4317`; sem coletor ali, a exportação falha em silêncio a cada
batch e nenhuma telemetria chega.
**Correção:** só registrar quando o endpoint está configurado; console exporter em desenvolvimento.

### AP-06 🟡 — Telemetria compartilhada configurando HTTP
**Sintoma:** `ConfigureHttpJsonOptions` dentro do método de observabilidade usado também por workers.
**Consequência:** job de migration configura serialização de resposta HTTP que nunca vai produzir; a
biblioteca de telemetria fica presa ao framework web.
**Correção:** separar `AddObservability()` de `AddApiDefaults()`.

### AP-07 ⚪ — Filtro de trace apontando para rota inexistente
**Sintoma:** filtro exclui `/alive` e `/metrics` em um serviço cujas rotas são `/health/live` e
`/health/ready`.
**Consequência:** o filtro não exclui nada; ruído de health check consome cota de sampling.
**Correção:** filtrar os caminhos que o serviço realmente expõe.

### AP-08 🟡 — Resource sem service.name
**Sintoma:** `service.name` e `service.version` comentados ou deixados para o orquestrador injetar.
**Consequência:** o backend agrupa tudo sob `unknown_service`.
**Correção:** `AddService(serviceName, serviceVersion)` explícito.

### AP-09 🟡 — Eventos manuais no lugar de instrumentação de banco
**Sintoma:** `AddEvent("query.start")` e `AddEvent("query.end")` ao redor de uma chamada EF.
**Consequência:** dois eventos sem duração agregável, sem a query e sem parâmetros, onde deveria
haver um span filho.
**Correção:** `AddSqlClientInstrumentation()` e remoção dos eventos. Ver
[tracing-activities.md](tracing-activities.md).

### AP-10 🟡 — Nenhuma métrica de negócio
**Sintoma:** nenhum `Meter` de aplicação; só instrumentação automática.
**Consequência:** o serviço responde "está no ar?" mas não "os pedidos pararam de entrar?" — CPU e
latência seguem normais enquanto o volume cai a zero.
**Correção:** `Meter` por serviço e instrumentos por evento de negócio. Ver [metrics.md](metrics.md).

### AP-11 🟡 — Naming e eventos inconsistentes
**Sintoma:** span names em `PascalCase` pontuado e event names em `snake_case` no mesmo serviço; tag
sem namespace (`feature`, `status`); `handler.start` e `handler.end`; `SetStatus(Ok)` no caminho
feliz.
**Consequência:** eventos redundantes com o próprio span inflam o payload; tag sem prefixo colide com
outros serviços; `Ok` explícito impede reclassificação posterior.
**Correção:** span `Aggregate.Operation`, tag `snake_case` prefixada, status `Unset` em sucesso, sem
eventos de início e fim.

### AP-12 🟡 — Múltiplas convenções de ActivitySource
**Sintoma:** um host usa `ActivitySource` do DI e outro declara o seu com nome diferente;
`StartActivity(ActivityKind.Client)` sem nome; `ActivityKind` errado.
**Consequência:** `[CallerMemberName]` batiza o span de `ExecuteAsync`; kind `Client` em trabalho
interno faz o backend contá-lo como dependência externa e distorce o mapa de serviço.
**Correção:** uma constante para toda a solution, span name explícito, `Internal` para trabalho de
negócio.

---

## Operação

### AP-13 🔴 — Job que falha sem exit code
**Sintoma:** `BackgroundService` de migration que lança sem definir `Environment.ExitCode`.
**Consequência:** o host encerra com código 0, o orquestrador entende sucesso e sobe a API contra um
schema desatualizado.
**Correção:** `Environment.ExitCode = 1` antes de propagar a exceção.

### AP-14 🔴 — Health check sem tag
**Sintoma:** `AddDbContextCheck<T>()` sem `tags`, com endpoints que filtram por tag.
**Consequência:** o check não roda em endpoint nenhum; `/health/ready` responde `Healthy` com o banco
fora do ar, o orquestrador manda tráfego e todo request falha.
**Correção:** `tags: ["ready"]`. E o simétrico: liveness que toca banco faz o orquestrador matar
réplicas saudáveis por instabilidade momentânea. Ver
[observability-defaults.md](observability-defaults.md).

---

## Erros

### AP-15 🔴 — Exception handlers aninhados
**Sintoma:** `app.UseExceptionHandler()` seguido de outro `UseExceptionHandler(errorApp => ...)`.
**Consequência:** o handler interno marca a exceção como tratada e o externo nunca roda; exceções
fora do caso previsto produzem 500 com corpo vazio, sem `ProblemDetails`.
**Correção:** um único `IExceptionHandler` registrado por `AddExceptionHandler<T>()`.

### AP-16 🟡 — try/catch por endpoint
**Sintoma:** `catch (Exception ex)` em cada handler, devolvendo `TypedResults.Problem`.
**Consequência:** duplica o handler global em cada arquivo; captura `OperationCanceledException` de
cliente que desistiu e a reporta como erro 500, poluindo log e métrica de falha.
**Correção:** remover o `try/catch`; tratar tudo no handler global. Ver
[validation-and-errors.md](validation-and-errors.md).

---

## Observabilidade de aplicação

### AP-17 🟡 — Logging ad hoc
**Sintoma:** `loggerFactory.CreateLogger(typeof(X).FullName!)` a cada request; mensagens
interpoladas; apenas logs de erro.
**Consequência:** a categoria depende do nome do tipo e uma renomeação quebra filtros e alertas em
silêncio; interpolação destrói a estrutura, gerando uma mensagem distinta por request; sem log de
negócio não há auditoria.
**Correção:** `[LoggerMessage]` em `<UseCase>Log.cs`, categoria em `const string`. Ver
[structured-logging.md](structured-logging.md).

### AP-18 🟡 — Correlação incompleta
**Sintoma:** `AddHeaderPropagation` registrado, mas nenhum `IHttpClientBuilder` chama
`.AddHeaderPropagation()`; o header nunca é gerado quando ausente e não vai para span nem log.
**Consequência:** configuração inerte — nada é propagado, e o id não permite cruzar log e trace.
**Correção:** middleware que gera o id se ausente, publica em resposta, tag de span e log scope; e
`.AddHeaderPropagation()` em cada cliente.

---

## Dados

### AP-19 🔴 — Unicidade validada por leitura
**Sintoma:** validator faz `AnyAsync` para checar duplicata, e o mapping não tem
`HasIndex(...).IsUnique()`. Frequentemente acompanhado de `HasIndex` redundante sobre a PK.
**Consequência:** TOCTOU — dois requests simultâneos leem "não existe" e ambos gravam. O índice sobre
a PK duplica estrutura mantida a cada escrita e nunca usada.
**Correção:** unique index no banco e `DbUpdateException` traduzida em 409. Ver
[data-access.md](data-access.md).

### AP-20 🟡 — Enum e coluna mal modelados
**Sintoma:** `[Flags]` em enum de valores mutuamente exclusivos, validado com `IsInEnum`; tipo
subjacente do enum diferente do tipo da coluna.
**Consequência:** com `[Flags]`, `IsInEnum` aceita qualquer combinação de bits e a validação deixa de
rejeitar valor inválido; a divergência de tipo desperdiça espaço e mente sobre a faixa.
**Correção:** remover `[Flags]` do que não é combinável; alinhar tipo CLR e tipo de coluna.

### AP-21 🟡 — DbContext registrado de formas diferentes
**Sintoma:** API usa `AddDbContext` manual e o worker usa o componente do orquestrador.
**Consequência:** resiliência e instrumentação diferentes entre hosts; a mesma falha transitória
derruba um e não o outro.
**Correção:** o mesmo registro em todos os hosts do serviço.

---

## Contrato e estrutura

### AP-22 🟡 — Contrato acoplado à persistência
**Sintoma:** `Produces<Aggregate>` e `TypedResults.Ok(aggregate)`; `Location` sem o prefixo de
versão; lista paginada devolvida como array cru; variável `page` usada como offset.
**Consequência:** adicionar coluna interna vaza para todos os clientes e renomear campo vira breaking
change silencioso; `Location` aponta para rota inexistente; sem envelope, o cliente não sabe se há
mais páginas.
**Correção:** `<UseCase>Response` dedicado, `Location` com `/api/v1/...`, envelope com total.

### AP-23 ⚪ — Layout de slice inconsistente
**Sintoma:** agregado na raiz do slice em vez de `Aggregates/`; slice sem `<Slice>Extensions.cs`;
responsabilidade do slice em pasta cross-cutting.
**Consequência:** a estrutura deixa de ser previsível, que é a única coisa que ela precisa entregar;
quem gera código copia o vizinho e propaga a exceção.
**Correção:** criar o slice inteiro de uma vez. Ver [vertical-slices.md](vertical-slices.md).

### AP-24 ⚪ — Source generator de JSON pela metade
**Sintoma:** `JsonSerializerContext` registrado enquanto o resolver por reflexão continua ativo;
tipos de resposta não declarados em `[JsonSerializable]`; conversor de enum configurado no contexto e
na lista global de converters.
**Consequência:** o contexto é decorativo — funciona por reflexão e quebra no dia em que o projeto
ligar AOT; a decisão duplicada diverge no primeiro ajuste.
**Correção:** declarar todo tipo serializado, incluindo coleções, e configurar o enum em um lugar só.

---

## Segurança

### AP-26 🔴 — Sem baseline de segurança
**Sintoma:** nenhuma autenticação, autorização, rate limiting, CORS ou limite de payload.
**Consequência:** qualquer um lê e escreve os dados; um cliente esgota o pool de conexões; um request
grande consome a memória do processo.
**Correção:** ver [security-baseline.md](security-baseline.md).
