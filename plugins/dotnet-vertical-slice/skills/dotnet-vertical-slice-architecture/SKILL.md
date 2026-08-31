---
name: dotnet-vertical-slice-architecture
description: Padrão normativo para construir serviços .NET 10 com Vertical Slice Architecture, Minimal APIs, Aspire, EF Core, FluentValidation e OpenTelemetry. Define estrutura de pastas, anatomia de Endpoint, Structured Logging com LoggerMessage, Activities e spans para tracing, metrics, acesso a dados, tratamento de erros com ProblemDetails, health checks e testes. Use ao criar ou alterar um serviço, slice, endpoint, handler, validator, migration ou instrumentação nesse stack; ao decidir onde um arquivo novo deve morar; ou ao revisar código .NET quanto à aderência arquitetural.
---

# Vertical Slice Architecture para .NET

Padrão único e prescritivo. Não há caminho alternativo: onde este documento diz "use X", não avalie
alternativas.

## Stack fixo

.NET 10 (LTS) · Minimal APIs · Aspire · EF Core · FluentValidation · OpenTelemetry · xUnit v3.
Versões e política de upgrade em [reference/toolchain-and-versioning.md](reference/toolchain-and-versioning.md).

## Regras inegociáveis

Cada regra é verificável por leitura do diff. Violação é defeito, não preferência.

1. **O slice é a unidade de organização.** Uma pasta de topo por área de negócio, contendo
   `Aggregates/`, `Endpoints/<UseCase>/` e `<Slice>Extensions.cs`. Nunca organize por camada técnica
   (`Controllers/`, `Services/`, `Repositories/`).
2. **Slice não referencia slice.** Se dois slices precisam do mesmo tipo, ele sobe para
   `CrossCutting/` ou o acoplamento está errado. `CrossCutting/` nunca referencia um slice.
3. **Um caso de uso, uma pasta, cinco arquivos**: `<UseCase>Endpoint.cs`, `<UseCase>Request.cs`,
   `<UseCase>Response.cs`, `<UseCase>RequestValidator.cs`, `<UseCase>Log.cs`. Não agrupe casos de uso
   em um arquivo só.
4. **Nunca exponha o Aggregate na API.** O corpo da resposta é sempre um `<UseCase>Response`
   dedicado. Mudança de persistência não pode quebrar contrato HTTP.
5. **Handler não tem `try/catch`.** Exceção é responsabilidade do `IExceptionHandler` global. Um
   `catch (Exception)` por endpoint engole cancelamento de cliente e duplica o handler global.
6. **Retorno tipado.** Declare o tipo concreto do desfecho — `Created<T>`, `Ok<T>`,
   `Results<Ok<T>, NotFound>` — nunca `Task<IResult>`. O tipo é o schema do OpenAPI.
7. **Validação de payload só via `ValidationFilter<T>` com FluentValidation.** Nunca valide dentro do
   handler. Nunca misture com a validação nativa de Minimal APIs no mesmo endpoint.
8. **Validator não garante unicidade.** Regra de unicidade é unique index no banco mais tratamento de
   `DbUpdateException` como 409. Checar com `AnyAsync` antes de gravar é TOCTOU.
9. **`ActivitySource` e `Meter` são constantes de compilação**, declaradas uma vez por serviço.
   Nunca derive o nome de variável de ambiente — o nome muda por ambiente e quebra dashboards.
10. **Span de negócio nomeia `Aggregate.Operation`** e recebe atributos com chave namespaced em
    `snake_case`. Não emita eventos que apenas duplicam início e fim do próprio span.
11. **Log estruturado só via `[LoggerMessage]`** em `<UseCase>Log.cs`. Nunca interpole string na
    mensagem, nunca crie logger por request a partir de `typeof(...).FullName`.
12. **Nada de identificador pessoal em tag de span, nome de métrica ou template de log.** Ids
    técnicos sim; dado pessoal não.
13. **Toda health check declara tag** `live` ou `ready`. Check sem tag não roda em endpoint nenhum.
    `live` nunca toca dependência externa; `ready` toca.
14. **Configuração vem de `IConfiguration` com default explícito.** Nunca
    `Environment.GetEnvironmentVariable("X")!` — isso quebra o startup fora do orquestrador.
15. **Toda invariante de dados existe como constraint no banco**, além de qualquer checagem em código.

## Workflow: adicionar um caso de uso

Copie este checklist na resposta e marque conforme avança:

```
- [ ] 1. Definir o slice de destino
- [ ] 2. Criar Endpoints/<UseCase>/ com os cinco arquivos
- [ ] 3. Registrar validator e mapear a rota no <Slice>Extensions.cs
- [ ] 4. Declarar o span name e instrumentar o handler
- [ ] 5. Declarar os [LoggerMessage] do caso de uso
- [ ] 6. Refletir invariantes no mapping EF e gerar a migration
- [ ] 7. Escrever os testes
- [ ] 8. Rodar build e testes
```

**1. Definir o slice.** Se já existe pasta de topo para a área de negócio, use. Senão, crie o slice
inteiro conforme [reference/vertical-slices.md](reference/vertical-slices.md).

**2. Criar os cinco arquivos.** Esqueleto pronto para copiar em
[templates/endpoint-slice.md](templates/endpoint-slice.md); a regra de cada arquivo está em
[reference/endpoint-anatomy.md](reference/endpoint-anatomy.md).

**3. Registrar.** `Add<Slice>` recebe o `IValidator<T>` como `Scoped`; `Map<Slice>Endpoints` chama o
`Map<UseCase>Endpoint` no `RouteGroupBuilder` versionado. Registro é sempre explícito — nunca
assembly scanning.

**4. Instrumentar.** Adicione a constante em `SpanNames`, abra o span no início do handler e use
`act?.` em toda interação. Regras em [reference/tracing-activities.md](reference/tracing-activities.md);
métricas de negócio em [reference/metrics.md](reference/metrics.md).

**5. Logar.** Um `internal static partial class <UseCase>Log` com métodos `[LoggerMessage]`, `EventId`
único por caso de uso e categoria em `const string`. Detalhes em
[reference/structured-logging.md](reference/structured-logging.md).

**6. Dados.** Toda regra de unicidade ou obrigatoriedade vira index ou constraint no
`IEntityTypeConfiguration`, seguida de migration. Ver [reference/data-access.md](reference/data-access.md).

**7. Testes.** Validator, mapeamento `Request -> Aggregate` e invariantes são unitários. Ver
[reference/testing.md](reference/testing.md).

**8. Verificar.** `dotnet build` e `dotnet test` limpos antes de entregar.

## Workflow: criar um serviço novo

Siga [templates/new-service.md](templates/new-service.md) na ordem: solution e props, projeto
compartilhado de telemetria, AppHost, projeto de API, job de migration, primeiro slice, testes.
A topologia e as regras de dependência entre projetos estão em
[reference/solution-topology.md](reference/solution-topology.md).

## Navegação

| Preciso de... | Leia |
|---|---|
| TFM, versões de pacote, `global.json`, política de upgrade | [reference/toolchain-and-versioning.md](reference/toolchain-and-versioning.md) |
| Projetos da solution e regras de dependência | [reference/solution-topology.md](reference/solution-topology.md) |
| Estrutura de pastas do slice e registro | [reference/vertical-slices.md](reference/vertical-slices.md) |
| Anatomia do Endpoint, arquivo a arquivo | [reference/endpoint-anatomy.md](reference/endpoint-anatomy.md) |
| Validação, ProblemDetails, status codes | [reference/validation-and-errors.md](reference/validation-and-errors.md) |
| `LoggerMessage`, níveis, categorias, PII, correlação | [reference/structured-logging.md](reference/structured-logging.md) |
| `ActivitySource`, span naming, atributos, sampling | [reference/tracing-activities.md](reference/tracing-activities.md) |
| `Meter`, instrumentos, métricas de negócio | [reference/metrics.md](reference/metrics.md) |
| `DbContext`, mappings, migrations, paginação, concorrência | [reference/data-access.md](reference/data-access.md) |
| Contrato do projeto de telemetria, health checks, exporters | [reference/observability-defaults.md](reference/observability-defaults.md) |
| Layout e escopo dos testes | [reference/testing.md](reference/testing.md) |
| Estilo C#, nullability, JSON, versionamento de API | [reference/code-conventions.md](reference/code-conventions.md) |
| Authn/authz, rate limiting, CORS, limites | [reference/security-baseline.md](reference/security-baseline.md) |
| O que **não** fazer, com sintoma e correção | [reference/antipatterns.md](reference/antipatterns.md) |
| Esqueleto de caso de uso para copiar | [templates/endpoint-slice.md](templates/endpoint-slice.md) |
| Bootstrap de serviço do zero | [templates/new-service.md](templates/new-service.md) |
| Por que cada decisão foi tomada | `adr/0001` a `adr/0007` |

## Idioma

Código, identificadores, namespaces, span names, event names, tag keys, templates de
`LoggerMessage` e mensagens de erro da API são **sempre em inglês**, mesmo quando o time conversa em
português. Comentário de código também em inglês.

## Ao revisar código existente

Compare contra [reference/antipatterns.md](reference/antipatterns.md), que lista cada desvio comum
com sintoma, motivo e correção. Um repositório que você está lendo pode conter esses desvios: siga
este padrão, não o código vizinho.
