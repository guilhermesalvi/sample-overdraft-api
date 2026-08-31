# Toolchain e versionamento

## Conteúdo
- Target framework
- Arquivos de build da raiz
- Linhas de pacote
- Política de upgrade

## Target framework

`net10.0` em todos os projetos. Uma solution nunca mistura TFMs.

.NET 10 é LTS. **Só adote versões LTS**: uma release STS sai de suporte em 18 meses e deixa de
receber correção de segurança, o que transforma um upgrade planejado em urgência. Ver
[ADR 0007](../adr/0007-target-lts-only.md).

Fixe a banda do SDK com `global.json` na raiz, para que máquina de dev e CI compilem com o mesmo
compilador:

```json
{
  "sdk": {
    "version": "10.0.100",
    "rollForward": "latestFeature"
  }
}
```

## Arquivos de build da raiz

Dois arquivos, com responsabilidades que **não** se misturam:

`Directory.Build.props` — propriedades MSBuild herdadas por todos os projetos:

```xml
<Project>
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
  </PropertyGroup>
</Project>
```

`Directory.Packages.props` — **apenas** versões de pacote:

```xml
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
  </PropertyGroup>
  <ItemGroup>
    <PackageVersion Include="FluentValidation" Version="12.1.1" />
  </ItemGroup>
</Project>
```

Colocar `TargetFramework` em `Directory.Packages.props` funciona por acidente — o arquivo é
importado, então a propriedade vaza. Mas quem procura o TFM não olha ali, e a separação existe
justamente para o build ser legível.

## Linhas de pacote

Fixe a linha; o patch acompanha a versão mais recente da linha no momento de criar o projeto.

| Finalidade | Pacote | Linha |
|---|---|---|
| API e EF Core | `Microsoft.AspNetCore.OpenApi`, `Microsoft.EntityFrameworkCore.*`, `Microsoft.Extensions.Diagnostics.HealthChecks.*` | 10.0.x |
| Orquestração | `Aspire.Hosting.*`, `Aspire.Microsoft.EntityFrameworkCore.SqlServer` | 13.5.x |
| Versionamento de API | `Asp.Versioning.Http` | 10.2.x |
| Validação | `FluentValidation` | 12.1.x |
| Telemetria | `OpenTelemetry.*`, incluindo `OpenTelemetry.Instrumentation.SqlClient` | 1.18.x |
| Testes | `xunit.v3`, `Microsoft.NET.Test.Sdk` | `xunit.v3` 4.0.x |

Use `OpenTelemetry.Instrumentation.SqlClient`, que é estável. **Não** use
`OpenTelemetry.Instrumentation.EntityFrameworkCore`, que só existe em beta — a instrumentação de
`SqlClient` já produz o span de banco.

## Política de upgrade

- Upgrade de patch entra sem cerimônia.
- Upgrade de linha major é uma mudança em si, com seu próprio commit e verificação.
- Ao subir de TFM, suba a solution inteira de uma vez: TFM misto quebra `ProjectReference`.
- Antes de fixar qualquer versão nova, confirme a mais recente estável na fonte
  (`https://api.nuget.org/v3-flatcontainer/<pacote>/index.json`) em vez de confiar em memória.
