# ADR 0007 — Somente versões LTS do .NET

**Status:** aceito

## Contexto

A Microsoft alterna releases LTS (36 meses de suporte) e STS (18 meses). Adotar STS dá acesso mais
cedo a recursos novos.

## Decisão

Serviços têm como alvo apenas a LTS vigente. Uma release STS não é adotada, nem temporariamente.

## Consequências

O upgrade de TFM acontece a cada dois anos, em janela planejada, e não sob pressão de fim de suporte.
Entre upgrades, o serviço recebe correção de segurança durante todo o período.

O custo é ficar até um ano sem recursos que já existem em uma STS. É aceito porque o modo de falha do
outro lado é pior: uma STS expirada deixa de receber patch de segurança, e o upgrade adiado acumula
breaking changes de duas versões de uma vez — transformando uma tarefa de manutenção em incidente.

Regra operacional: a solution inteira sobe de TFM de uma vez. TFM misto quebra `ProjectReference` e
produz erro de compilação difícil de ler.
