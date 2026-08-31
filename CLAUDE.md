# sample-overdraft-api

API de exemplo (.NET, Minimal APIs, Aspire, EF Core, OpenTelemetry) que serve de **implementação de
referência** para o padrão de Vertical Slice Architecture mantido em `plugins/`.

## O código deste repositório não é o padrão

O padrão normativo vive em
[`plugins/dotnet-vertical-slice/skills/dotnet-vertical-slice-architecture/`](plugins/dotnet-vertical-slice/skills/dotnet-vertical-slice-architecture/SKILL.md).
Leia-o antes de escrever ou revisar código aqui.

Este código **precede** o padrão e diverge dele em 22 pontos verificados — entre eles um health check
de banco que nunca executa, dois exception handlers aninhados que produzem 500 sem corpo, e unicidade
garantida por leitura sem constraint no banco. O inventário completo, com arquivo e linha, está em
[`docs/conformance-report.md`](docs/conformance-report.md).

**Não copie o padrão do código vizinho.** Ao criar um endpoint, slice ou instrumentação, siga o
`SKILL.md`; ao encontrar um trecho que o contradiz, consulte o relatório de conformidade antes de
assumir que o código está certo.

## Estrutura

| Caminho | Conteúdo |
|---|---|
| `src/CustomerEnrollment/` | a API, organizada em vertical slices |
| `src/DataMigration/` | job que aplica as migrations do EF |
| `aspire/AppHost/` | composição dos recursos |
| `aspire/ServiceDefaults/` | telemetria e defaults compartilhados |
| `tests/UnitTests/` | projeto de teste, hoje vazio |
| `plugins/dotnet-vertical-slice/` | o plugin com o padrão arquitetural |
| `docs/conformance-report.md` | desvios deste repositório frente ao padrão |

## Comandos

```bash
dotnet build
dotnet test
dotnet run --project aspire/AppHost
```

`src/CustomerEnrollment/api.http` tem requests de exemplo. A API sobe em
`http://localhost:5197`.

## Ao alterar este repositório

- Correção de um desvio catalogado: cite o ID (`AP-14`, `AP-15`) no commit e atualize o relatório de
  conformidade removendo a entrada.
- Código novo: siga o padrão do plugin, não o código existente ao redor.
- Alteração no padrão: é mudança no plugin, e vale para todos os projetos que o consomem — trate como
  tal.
