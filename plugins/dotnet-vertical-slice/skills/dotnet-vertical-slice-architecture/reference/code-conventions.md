# Convenções de código

## Conteúdo
- Estilo e nullability
- Nomenclatura
- Modelagem de tipos
- Enums
- Serialização JSON
- Versionamento de API
- Idioma
- Higiene

## Estilo e nullability

`.editorconfig` na raiz, com UTF-8, LF, indentação de 4 espaços em `.cs` e 2 em arquivos de projeto.

`<Nullable>enable</Nullable>` e `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>` em
`Directory.Build.props`. O operador `!` é permitido apenas quando a não-nulidade é garantida por uma
verificação imediatamente anterior no mesmo método. Usá-lo em leitura de configuração ou de variável
de ambiente é declarar como impossível justamente o caso que vai acontecer em produção.

## Nomenclatura

| Elemento | Convenção | Exemplo |
|---|---|---|
| Namespace | `<Service>.<Slice>.<Camada>` | `Ordering.Orders.Endpoints.CreateOrder` |
| Diretório de slice | plural, igual ao recurso | `Orders/` |
| Caso de uso | verbo + substantivo, `PascalCase` | `CreateOrder` |
| Rota | kebab-case, plural | `/api/v1/orders` |
| `WithName` | kebab-case do caso de uso | `create-order` |
| Span name | `Aggregate.Operation` | `Orders.Create` |
| Tag de span | `snake_case` com prefixo | `ordering.customer_id` |
| Métrica | `snake_case` pontuado com prefixo | `ordering.orders.created` |
| Categoria de log | `<Service>.<Slice>.<UseCase>` | `Ordering.Orders.CreateOrder` |

## Modelagem de tipos

- `record` para `Aggregate`, `Request` e `Response`: igualdade estrutural e imutabilidade são o que
  se quer em contrato e em modelo.
- `required` para o que o chamador precisa fornecer; `private init` para o que o próprio tipo define.
- `sealed` em classe que não é herdada — o que inclui praticamente todas.
- `static` em classe de endpoint e de log; lembre que isso impede `ILogger<T>`.
- Não introduza tipo `Result<T>` funcional neste padrão: o desfecho de um handler é o `TypedResults`,
  e falha é exceção tratada globalmente. Ver [ADR 0005](../adr/0005-errors-as-problemdetails.md).

## Enums

Valores mutuamente exclusivos **não** levam `[Flags]`:

Não conforme — `Status` não é combinável, e `IsInEnum` passa a aceitar combinações como 3 ou 5:

```csharp
[Flags]
public enum OrderStatus : short { None = 0, Pending = 1, Paid = 2, Shipped = 4 }
```

Conforme:

```csharp
public enum OrderStatus { Pending = 1, Paid = 2, Shipped = 3, Cancelled = 4 }
```

`[Flags]` muda a semântica de `Enum.IsDefined` e de `IsInEnum` do FluentValidation, que passam a
aceitar qualquer combinação de bits — a validação deixa de rejeitar valor inválido.

O tipo subjacente do enum precisa casar com o tipo da coluna (ver
[data-access.md](data-access.md)).

## Serialização JSON

Configure em um lugar só. O default global vive em `AddApiDefaults`:

```csharp
builder.Services.ConfigureHttpJsonOptions(options =>
{
    options.SerializerOptions.PropertyNamingPolicy = JsonNamingPolicy.CamelCase;
    options.SerializerOptions.DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull;
});
```

Cada slice acrescenta seu `JsonSerializerContext` (ver [vertical-slices.md](vertical-slices.md)), com
`UseStringEnumConverter = true` no atributo. **Não** adicione também um `JsonStringEnumConverter` na
lista de converters global: a mesma decisão em dois lugares diverge no primeiro ajuste.

Todo tipo que aparece em request ou response entra no `[JsonSerializable]`, inclusive os tipos de
coleção da resposta. Um tipo não registrado só funciona porque o resolver por reflexão ainda está
ativo — e para de funcionar no dia em que o projeto ligar AOT.

## Versionamento de API

Versão no segmento da URL, configurada uma vez em `ServiceDefaults`:

```csharp
services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new ApiVersion(1, 0);
    options.ApiVersionReader = new UrlSegmentApiVersionReader();
    options.AssumeDefaultVersionWhenUnspecified = true;
    options.ReportApiVersions = true;
}).EnableApiVersionBinding();
```

Cada slice constrói seu `ApiVersionSet` e monta o `MapGroup` versionado. `Location` de um 201 sempre
inclui o prefixo de versão: `/api/v1/orders/{id}`, nunca `/orders/{id}`.

## Idioma

Todo identificador, namespace, comentário, mensagem de log, span name, tag e mensagem de erro da API
em **inglês**. Documentação e comunicação do time podem ser em português; o código, não.

## Higiene

- Pacote referenciado é pacote usado. Dependência declarada e nunca importada é ruído que sugere um
  padrão inexistente para quem lê.
- Nada de arquivo `.bak`, `.old` ou cópia manual versionada. Histórico é do git.
- `AddEndpointsApiExplorer()` não é necessário junto de `AddOpenApi()` no .NET 10.
