# ADR 0004 — Mappings do EF em CrossCutting

**Status:** aceito

## Contexto

O `Aggregate` pertence ao slice. O `IEntityTypeConfiguration` que o mapeia poderia ficar junto dele —
o que seria mais fiel ao Vertical Slice — ou junto do `DbContext`, em `CrossCutting/Database/`.

## Decisão

Agregado no slice; mapping em `CrossCutting/Database/Mappings/`.

## Consequências

O schema é de um banco único e compartilhado. Manter os mappings juntos permite ver relacionamentos,
índices e chaves estrangeiras entre agregados sem abrir uma pasta por slice — que é exatamente a
revisão que se faz ao avaliar impacto de uma migration.

O custo é uma exceção à regra de que tudo do slice mora no slice, e é uma exceção real: adicionar um
campo exige tocar duas pastas. Aceita porque o alternativo — mappings espalhados — torna invisível o
acoplamento que existe de fato no banco.

A fronteira que continua valendo: `CrossCutting` mapeia agregados, mas nunca chama um caso de uso.
