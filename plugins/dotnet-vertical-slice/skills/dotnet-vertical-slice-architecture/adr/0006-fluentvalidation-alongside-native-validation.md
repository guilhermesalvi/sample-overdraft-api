# ADR 0006 — FluentValidation, não a validação nativa

**Status:** aceito

## Contexto

O .NET 10 traz validação nativa para Minimal APIs (`Microsoft.Extensions.Validation`,
`AddValidation()`), com source generator sobre DataAnnotations. O padrão já usa FluentValidation por
meio de um `IEndpointFilter`.

## Decisão

Usar FluentValidation via `ValidationFilter<T>` em todos os endpoints. Não habilitar `AddValidation()`
no mesmo projeto.

## Consequências

Uma única forma de escrever regra, um único formato de resposta 400 e um único lugar onde a validação
acontece. Regras que dependem de contexto — comparação entre campos, regra condicional, validação
assíncrona — cabem no mesmo mecanismo das regras simples, sem migrar de abordagem no meio do caminho.

Com as duas ativas, um request inválido pode ser barrado por qualquer uma, e o formato do erro passa a
depender de qual disparou primeiro: o cliente vê contratos diferentes para o mesmo tipo de falha, e a
regra fica dividida entre atributo no record e método no validator.

O custo é uma dependência externa onde existe recurso de framework, e não usar o source generator de
validação. Aceito: consistência de contrato vale mais que economia de dependência.

Se um dia a validação nativa cobrir o caso assíncrono com o mesmo formato de saída, esta decisão
merece revisão — em uma migração completa, nunca em coexistência.
