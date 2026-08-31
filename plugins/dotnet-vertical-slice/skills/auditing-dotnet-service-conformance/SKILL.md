---
name: auditing-dotnet-service-conformance
description: Audita um serviço .NET existente contra o catálogo de anti-padrões de Vertical Slice Architecture, observabilidade e acesso a dados, produzindo um relatório de conformidade com arquivo e linha, severidade e correção proposta. Use quando pedirem para revisar, auditar ou avaliar a arquitetura de um repositório .NET, verificar aderência ao padrão, diagnosticar problemas de instrumentação, tracing, logging, health checks ou exception handling, ou levantar dívida técnica arquitetural antes de uma migração ou refatoração.
---

# Auditoria de conformidade arquitetural

Produz um relatório de desvios de um repositório .NET frente ao padrão. **Auditoria não altera
código**: o resultado é um documento. Só edite arquivos se o usuário pedir explicitamente a correção.

## Antes de começar

Leia o catálogo completo:
`../dotnet-vertical-slice-architecture/reference/antipatterns.md`

Ele define AP-00 a AP-26, cada um com sintoma, motivo e correção. O relatório usa esses IDs — não
invente numeração nova. Se encontrar um desvio real que não está no catálogo, reporte como `AP-NEW`
com descrição própria e sinalize que o catálogo pode ser estendido.

## Procedimento

```
- [ ] 1. Mapear a solution
- [ ] 2. Varrer por evidência
- [ ] 3. Confirmar cada suspeita no código
- [ ] 4. Classificar severidade
- [ ] 5. Escrever o relatório
```

**1. Mapear a solution.** Liste projetos, TFM, versões de pacote e pontos de entrada
(`Program.cs`, `AppHost`, workers). Isso já resolve AP-00 e AP-25.

**2. Varrer por evidência.** Buscas que produzem alto sinal:

```bash
grep -rn 'GetEnvironmentVariable' --include=*.cs          # AP-01, AP-14
grep -rn 'new ActivitySource\|AddSource(\|new Meter' --include=*.cs   # AP-02, AP-12
grep -rn 'ClearProviders\|AddOtlpExporter' --include=*.cs  # AP-04, AP-05
grep -rn 'AddHealthChecks\|AddCheck\|AddDbContextCheck\|MapHealthChecks' --include=*.cs  # AP-14
grep -rn 'UseExceptionHandler\|AddExceptionHandler\|IExceptionHandler' --include=*.cs    # AP-15
grep -rn 'catch (Exception' --include=*.cs                 # AP-16
grep -rn 'CreateLogger(\|LoggerMessage\|ILogger<' --include=*.cs       # AP-17
grep -rn 'AnyAsync\|HasIndex\|IsUnique' --include=*.cs     # AP-19
grep -rn 'AddDbContext\|AddSqlServerDbContext' --include=*.cs          # AP-21
grep -rn 'Produces<\|TypedResults\.' --include=*.cs        # AP-22
```

Uma ocorrência é indício, não achado. Nenhum resultado também é informação: ausência total de
`Meter` é AP-10; ausência de authn é AP-26.

**3. Confirmar no código.** Abra cada arquivo e valide o mecanismo antes de reportar. Um achado só
entra no relatório se você conseguir descrever a consequência concreta — "esta health check não roda
em nenhum endpoint porque não tem tag", não "falta tag". Descarte o que não se confirmar.

**4. Classificar severidade.**

| Severidade | Critério |
|---|---|
| Alta | Quebra em produção, mascara falha ou expõe dado: startup frágil, readiness que não testa dependência, exception handler que engole erro, invariante sem constraint, TFM fora de suporte |
| Média | Degrada operação ou diagnóstico: telemetria inconsistente, ausência de métricas, log sem `LoggerMessage`, contrato de API acoplado à persistência |
| Baixa | Higiene e consistência: índice redundante, pacote não usado, arquivo fora da convenção |

**5. Escrever o relatório.** Um arquivo Markdown, prosa em português, identificadores em inglês:

```markdown
# Relatório de conformidade — <repositório>

Auditado em <data> contra o padrão `dotnet-vertical-slice`.
Resumo: N achados (X alta, Y média, Z baixa).

## Alta

### AP-14 — Health check sem tag
`src/<Service>/CrossCutting/Database/DatabaseExtensions.cs:22`

<uma ou duas frases: o que o código faz e qual a consequência>

**Correção:** <a mudança concreta>
```

Regras do relatório:
- Toda entrada cita `caminho:linha` verificado, nunca aproximado.
- Agrupe por severidade, não por arquivo.
- Uma entrada por desvio distinto; se o mesmo AP aparece em cinco arquivos, cite todos na mesma
  entrada.
- Não proponha reescrita de arquitetura: a correção é a menor mudança que elimina o desvio.
- Se um AP não se aplica ao repositório (por exemplo, não há worker), omita — não escreva
  "não aplicável" para os 27.
