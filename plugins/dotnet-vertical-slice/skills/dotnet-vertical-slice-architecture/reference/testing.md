# Testes

## Conteúdo
- Projetos
- Layout
- Nomenclatura
- O que é teste unitário
- O que é teste de integração
- O que não testar

## Projetos

Dois projetos, com `xunit.v3`:

```
tests/
  Ordering.UnitTests/
  Ordering.IntegrationTests/
```

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <IsPackable>false</IsPackable>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="xunit.v3" />
    <PackageReference Include="Microsoft.NET.Test.Sdk" />
    <PackageReference Include="coverlet.collector" />
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="..\..\src\Ordering\Ordering.csproj" />
  </ItemGroup>
</Project>
```

Um projeto de teste sem `ProjectReference` compila, roda e reporta sucesso sem testar nada. Se ele
existe, ele referencia o que testa.

## Layout

Os testes espelham a estrutura do slice:

```
tests/Ordering.UnitTests/
  Orders/
    Aggregates/
      OrderTests.cs
    Endpoints/
      CreateOrder/
        CreateOrderRequestValidatorTests.cs
        CreateOrderRequestTests.cs
```

Achar o teste de um arquivo é trocar `src/Ordering/` por `tests/Ordering.UnitTests/` no caminho.

## Nomenclatura

Classe: `<TipoTestado>Tests`. Método: `Metodo_Should<Resultado>_When<Condicao>`, em inglês:

```csharp
public class CreateOrderRequestValidatorTests
{
    [Fact]
    public void Validate_ShouldFail_WhenCustomerIdIsEmpty()
    {
        var validator = new CreateOrderRequestValidator();

        var result = validator.Validate(new CreateOrderRequest(Guid.Empty, 100m));

        Assert.False(result.IsValid);
        Assert.Contains(result.Errors, e => e.PropertyName == nameof(CreateOrderRequest.CustomerId));
    }
}
```

Um `Assert` por comportamento. Teste que verifica cinco coisas não diz qual quebrou.

## O que é teste unitário

Sem I/O, sem host, sem banco:

| Alvo | O que verificar |
|---|---|
| `<UseCase>RequestValidator` | cada regra falha quando deve e passa quando deve |
| `<UseCase>Request.To<Aggregate>()` | todo campo mapeado, e os defaults corretos |
| `<UseCase>Response.From()` | projeção completa, sem vazar campo interno |
| `Aggregate` | invariantes e transições de estado |

Use `[Theory]` com `[InlineData]` para faixas de valor, em vez de repetir o corpo do teste.

## O que é teste de integração

Sobe o host real com `WebApplicationFactory` e um banco real em container. Cubra:

- O caminho feliz de cada endpoint, com o status e o corpo esperados.
- Cada resposta de erro do contrato: 400 de validação, 400 de JSON malformado, 404, 409 de
  unicidade.
- Que `/health/live` e `/health/ready` respondem, e que `ready` fica `Unhealthy` com o banco
  indisponível.
- Concorrência em invariantes: dois requests simultâneos com a mesma chave única resultam em um 201
  e um 409 — este é o teste que prova que a constraint existe, e não só a validação.

Não use banco em memória para testar EF Core: ele não aplica constraint de unicidade nem tipo de
coluna, então valida exatamente o que o teste deveria verificar.

## O que não testar

- Framework: que `MapPost` roteia, que `[LoggerMessage]` gera método, que EF traduz `Where`.
- Mock de `DbContext`: teste com banco real ou não teste a camada de dados.
- Texto exato de mensagem de log ou nome de span — isso engessa refatoração sem pegar defeito.
- Getter e setter de `record`.
