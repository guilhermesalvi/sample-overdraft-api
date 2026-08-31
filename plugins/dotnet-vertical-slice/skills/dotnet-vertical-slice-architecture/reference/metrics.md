# Metrics

## Conteúdo
- O Meter do serviço
- Instrumentos de negócio
- Nomes e unidades
- Atributos
- Escolha do instrumento
- Instrumentação automática

## O Meter do serviço

Um `Meter` por serviço, com o mesmo nome constante do `ActivitySource`, declarado junto dele em
`CrossCutting/Diagnostics/Telemetry.cs`:

```csharp
public static class Telemetry
{
    public const string ServiceName = "Ordering";

    public static readonly ActivitySource ActivitySource = new(ServiceName);
    public static readonly Meter Meter = new(ServiceName);
}
```

Registrado com a mesma constante:

```csharp
.WithMetrics(metrics => metrics.AddMeter(Telemetry.ServiceName))
```

## Instrumentos de negócio

Declarados uma vez, em `CrossCutting/Diagnostics/`, e usados pelos handlers:

```csharp
namespace Ordering.CrossCutting.Diagnostics;

public static class OrderingMetrics
{
    public static readonly Counter<long> OrdersCreated =
        Telemetry.Meter.CreateCounter<long>(
            name: "ordering.orders.created",
            unit: "{order}",
            description: "Number of orders created.");

    public static readonly Histogram<double> OrderTotalAmount =
        Telemetry.Meter.CreateHistogram<double>(
            name: "ordering.orders.total_amount",
            unit: "BRL",
            description: "Monetary total of created orders.");
}
```

Uso no handler, depois da operação ter sucesso:

```csharp
OrderingMetrics.OrdersCreated.Add(1);
OrderingMetrics.OrderTotalAmount.Record((double)order.TotalAmount);
```

Um serviço sem métrica de negócio só consegue responder "está no ar?". Não consegue responder "os
pedidos pararam de entrar?", que é a pergunta que importa — e que nenhuma métrica de infraestrutura
responde, porque CPU e latência continuam normais enquanto o volume cai a zero.

## Nomes e unidades

- Nome em `snake_case` com pontos como separador hierárquico: `ordering.orders.created`.
- Prefixo do serviço sempre, para não colidir no backend.
- Contador nomeia o que é contado, no particípio: `created`, `rejected`, `cancelled`. Não use
  sufixo `_total` — o exporter adiciona conforme o formato de destino.
- `unit` na convenção UCUM: `{order}` para contagem adimensional, `s` para segundos, `By` para bytes,
  código ISO para moeda.
- `description` em inglês, uma frase.

## Atributos

Só dimensão de **baixa cardinalidade**:

Conforme — poucos valores possíveis:

```csharp
OrderingMetrics.OrdersCreated.Add(1, new KeyValuePair<string, object?>("ordering.channel", channel));
```

Não conforme — uma série temporal por cliente, que o backend não sustenta:

```csharp
OrderingMetrics.OrdersCreated.Add(1, new KeyValuePair<string, object?>("ordering.customer_id", customerId));
```

Cada combinação de atributos cria uma série temporal. Id de entidade, e-mail, caminho com parâmetro e
mensagem de erro são proibidos como dimensão — eles pertencem a log e trace, que são indexados para
busca, não para agregação.

## Escolha do instrumento

| Instrumento | Quando | Exemplo |
|---|---|---|
| `Counter<T>` | quantidade que só cresce | pedidos criados, rejeições |
| `UpDownCounter<T>` | quantidade que sobe e desce | itens em fila, conexões ativas |
| `Histogram<T>` | distribuição de valores | duração, valor monetário, tamanho de payload |
| `ObservableGauge<T>` | valor lido sob demanda | tamanho de cache, profundidade de fila externa |

Não crie histograma de duração para o que a instrumentação automática já mede: latência de request
HTTP e de query já vêm prontas.

## Instrumentação automática

```csharp
.WithMetrics(metrics => metrics
    .AddAspNetCoreInstrumentation()
    .AddHttpClientInstrumentation()
    .AddRuntimeInstrumentation()
    .AddMeter("System.Runtime")
    .AddMeter(Telemetry.ServiceName))
```

Isso cobre requests, dependências HTTP, GC, thread pool e exceções. Métrica de negócio é o que você
acrescenta — nunca o que você reimplementa.
