# sample-overdraft-api

Serviço de exemplo em .NET com Minimal APIs, Aspire, EF Core e OpenTelemetry, organizado em Vertical
Slices. Serve a dois propósitos: demonstrar o padrão de arquitetura e hospedar o plugin que o
documenta.

## O padrão como plugin

O padrão arquitetural é distribuído como plugin do Claude Code, para ser usado em **qualquer**
projeto .NET — não apenas neste:

```
/plugin marketplace add guilhermesalvi/sample-overdraft-api
/plugin install dotnet-vertical-slice@dotnet-standards
```

O plugin traz duas skills:

| Skill | Para quê |
|---|---|
| `dotnet-vertical-slice-architecture` | construir serviços, slices e endpoints seguindo o padrão |
| `auditing-dotnet-service-conformance` | auditar um repositório existente contra o catálogo de anti-padrões |

A documentação também pode ser lida diretamente, sem instalar nada, a partir de
[`plugins/dotnet-vertical-slice/skills/dotnet-vertical-slice-architecture/SKILL.md`](plugins/dotnet-vertical-slice/skills/dotnet-vertical-slice-architecture/SKILL.md).

O padrão cobre: topologia da solution, estrutura de vertical slices, anatomia de endpoint, validação
e erros com ProblemDetails, structured logging com `LoggerMessage`, tracing com `Activity`, metrics,
acesso a dados, health checks, testes, convenções de código e baseline de segurança — mais sete ADRs
com a razão de cada decisão.

## Este repositório como referência

O código aqui é anterior ao padrão e diverge dele em 22 pontos verificados. Antes de usá-lo como
molde, leia [`docs/conformance-report.md`](docs/conformance-report.md), que lista cada desvio com
arquivo, linha e correção proposta.

## Executando

Requer o SDK do .NET e um runtime de container para o SQL Server.

```bash
dotnet run --project aspire/AppHost
```

O dashboard do Aspire abre no navegador; a API responde em `http://localhost:5197`. Requests de
exemplo em `src/CustomerEnrollment/api.http`.

## Estrutura

```
src/CustomerEnrollment/     API em vertical slices
src/DataMigration/          job de migrations
aspire/AppHost/             composição dos recursos
aspire/ServiceDefaults/     telemetria compartilhada
tests/UnitTests/            projeto de teste
plugins/                    o plugin com o padrão arquitetural
docs/                       relatório de conformidade
```
