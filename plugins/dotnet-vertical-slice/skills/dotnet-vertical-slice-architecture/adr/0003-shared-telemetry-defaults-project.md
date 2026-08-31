# ADR 0003 — Projeto compartilhado de telemetria

**Status:** aceito

## Contexto

Todo host da solution — API e workers — precisa da mesma configuração de traces, metrics, logs e
health checks. Duplicar essa configuração faz os hosts divergirem em silêncio.

## Decisão

Uma biblioteca `ServiceDefaults` concentra a configuração, exposta em **dois** métodos:
`AddObservability()` para qualquer host e `AddApiDefaults()` para hosts web. A biblioteca não
referencia o serviço nem conhece domínio.

## Consequências

Mudar sampling, exporter ou contrato de health check é uma alteração em um arquivo, válida para
todos os hosts.

A separação em dois métodos existe porque um worker precisa de telemetria mas não de configuração de
serialização HTTP; misturá-los faz um job de migration configurar resposta HTTP que nunca vai
produzir.

O nome do `ActivitySource`, por outro lado, **não** vive aqui: ele é uma constante do serviço, porque
`ServiceDefaults` não pode conhecer domínio e o nome precisa ser estável e greppável no código do
serviço.
