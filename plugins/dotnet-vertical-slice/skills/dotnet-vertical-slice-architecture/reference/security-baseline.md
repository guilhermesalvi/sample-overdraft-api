# Baseline de segurança

## Conteúdo
- O que é obrigatório
- Autenticação e autorização
- Rate limiting
- Limites de payload
- CORS
- Cabeçalhos e transporte
- Segredos
- O que nunca vaza

## O que é obrigatório

Um serviço exposto a rede não vai para produção sem os cinco itens abaixo. Um projeto de exemplo pode
omiti-los; um serviço real, não.

| Item | Sem ele |
|---|---|
| Autenticação e autorização | qualquer um lê e escreve os dados |
| Rate limiting | um cliente esgota o pool de conexões do banco |
| Limite de payload | um request grande consome memória do processo |
| CORS explícito | comportamento indefinido no navegador |
| HTTPS e HSTS | credencial trafega em claro |

## Autenticação e autorização

Registre o esquema e exija autorização **por default**, abrindo exceção explicitamente:

```csharp
builder.Services.AddAuthentication().AddJwtBearer();
builder.Services.AddAuthorizationBuilder()
    .SetFallbackPolicy(new AuthorizationPolicyBuilder()
        .RequireAuthenticatedUser()
        .Build());
```

Com `SetFallbackPolicy`, um endpoint novo nasce protegido: esquecer o atributo passa a ser um 401, e
não um vazamento. Os endpoints públicos declaram `.AllowAnonymous()` — o que inclui as rotas de
health check.

```csharp
app.MapHealthChecks("/health/live", ...).AllowAnonymous();
```

Autorização por recurso (o usuário pode ver **este** pedido?) é regra de negócio e mora no handler ou
no `Aggregate`, não em atributo de rota.

## Rate limiting

```csharp
builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
    options.AddFixedWindowLimiter("default", limiter =>
    {
        limiter.Window = TimeSpan.FromSeconds(10);
        limiter.PermitLimit = 100;
        limiter.QueueLimit = 0;
    });
});

app.UseRateLimiter();
```

Aplique no `MapGroup` do slice. Health check fica de fora: limitar o probe faz o orquestrador
concluir que o serviço morreu.

## Limites de payload

```csharp
builder.Services.Configure<KestrelServerOptions>(options =>
    options.Limits.MaxRequestBodySize = 1024 * 1024);
```

Endpoints que recebem mais do que isso declaram o próprio limite; o default global fica baixo.

## CORS

Política nomeada com origens explícitas. `AllowAnyOrigin` combinado com credenciais é rejeitado pelo
navegador, e sem credenciais expõe a API a qualquer página.

```csharp
builder.Services.AddCors(options => options.AddPolicy("default", policy => policy
    .WithOrigins(allowedOrigins)
    .WithMethods("GET", "POST")
    .WithHeaders("Content-Type", "Authorization")));
```

## Cabeçalhos e transporte

`UseHttpsRedirection` e HSTS em produção. `Cache-Control: no-store` em toda resposta de erro e de
health check — o `IExceptionHandler` já faz isso.

## Segredos

Nunca no repositório: nem em `appsettings.json`, nem em `launchSettings.json`, nem no
`IDesignTimeDbContextFactory`. Em desenvolvimento use user secrets; em produção, o cofre da
plataforma injetado como configuração.

Connection string com senha nunca aparece em log. Cuidado com exceção de conexão, que pode carregar a
string na mensagem: por isso o exception handler nunca devolve `exception.Message` ao cliente.

## O que nunca vaza

Para o cliente, em resposta de erro: stack trace, nome de tabela ou coluna, trecho de query, caminho
de arquivo, versão de framework, mensagem de exceção interna.

Para a telemetria: senha, token, cabeçalho de autorização, corpo bruto de request, documento,
e-mail, telefone. Ver as regras de PII em [structured-logging.md](structured-logging.md) e
[tracing-activities.md](tracing-activities.md).

`EnableSensitiveDataLogging()` do EF Core coloca valores de parâmetro no log: condicione a
`IsDevelopment()` e nunca a uma flag que possa estar ligada em produção.
