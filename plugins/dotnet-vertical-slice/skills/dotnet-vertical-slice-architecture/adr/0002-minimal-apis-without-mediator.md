# ADR 0002 — Minimal APIs sem mediator

**Status:** aceito

## Contexto

É comum combinar Vertical Slices com um mediator (MediatR e similares), em que o endpoint despacha um
`Command` para um `Handler`.

## Decisão

O handler é o próprio delegate do endpoint. Sem mediator, sem `ICommand`, sem `IRequestHandler`.

## Consequências

Um request tem uma pilha de chamadas direta: rota, filtro de validação, handler. Não há indireção por
reflexão, o que torna o fluxo legível para quem lê e para o depurador, e elimina uma dependência do
caminho quente.

O preço é que comportamento transversal não vem de graça em pipeline behaviors. Aqui isso é resolvido
por `IEndpointFilter` para o que é do request (validação) e por middleware para o que é do processo
(erro, correlação) — mecanismos do próprio framework, aplicados explicitamente onde valem.

Como o handler é um método estático de classe estática, `ILogger<T>` não pode ser usado: a categoria
de log vira `const string`. Consequência direta desta decisão, documentada em
`../reference/structured-logging.md`.
