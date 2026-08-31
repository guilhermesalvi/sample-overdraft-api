# ADR 0001 — Vertical Slices em vez de camadas

**Status:** aceito

## Contexto

A organização tradicional em camadas (`Controllers/`, `Services/`, `Repositories/`, `Models/`) agrupa
arquivos por papel técnico. Implementar uma feature exige tocar quatro pastas distantes, e cada pasta
acumula arquivos de todas as áreas de negócio.

## Decisão

Organizar por área de negócio. Cada slice é uma pasta de topo com `Aggregates/`, `Endpoints/` e o
registro do slice. Slice não referencia slice.

## Consequências

A pergunta "onde mexo para alterar o cadastro de pedidos?" tem uma pasta como resposta. Remover uma
feature é apagar um diretório. O acoplamento entre áreas de negócio fica visível como um `using`
proibido, em vez de escondido atrás de uma interface compartilhada.

Em troca, código genuinamente comum precisa de um lugar deliberado (`CrossCutting/`), e a decisão de
promover algo para lá passa a exigir julgamento. É o custo aceito: duplicação pequena entre slices é
preferível a acoplamento entre áreas de negócio.
