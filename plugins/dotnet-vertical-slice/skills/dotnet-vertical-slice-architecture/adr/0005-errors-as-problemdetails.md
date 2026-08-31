# ADR 0005 — Erros como ProblemDetails, sem tipo Result

**Status:** aceito

## Contexto

Há duas formas de conduzir falha em um handler: devolvê-la como valor (um `Result<T>` funcional) ou
lançar exceção e tratá-la em um ponto único.

## Decisão

Exceção, tratada por um único `IExceptionHandler` que produz `ProblemDetails`. Sem tipo `Result<T>`
no padrão. Handlers não têm `try/catch`.

## Consequências

O handler descreve só o caminho de sucesso, e o tipo de retorno (`Created<T>`, `Ok<T>`) é o contrato
de sucesso. Toda resposta de erro do serviço tem o mesmo formato, porque só existe um lugar que a
produz. Falha nova — um tipo de exceção ainda não mapeado — vira 500 com `ProblemDetails` em vez de
resposta inconsistente.

O que se perde é a explicitação da falha na assinatura: lendo o handler não se sabe que ele pode
resultar em 409. Isso é compensado pelos metadados OpenAPI (`ProducesProblem`), que declaram o
contrato completo no mapeamento da rota.

Um `Result<T>` só se pagaria se as falhas fossem parte do fluxo de negócio a ponto de exigir
composição. Como aqui elas são traduzidas para HTTP imediatamente, ele adicionaria um vocabulário
sem eliminar o handler global — que continuaria necessário para o inesperado.
