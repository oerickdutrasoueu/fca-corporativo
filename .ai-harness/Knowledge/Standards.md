# Standards — fca-corporativo

> Alinhado ao estado real do repositório em 2026-09-08. Não há toolchain de aplicação.

## Código

- Produto versionado: documentação Markdown (`README.md`) + `LICENSE` + `banner.jpg`
- Formatação: Markdown idiomático; diagramas em Mermaid (já usados no README)

## Testes

- **Não há** projetos de teste, nem comando (`dotnet test` **não se aplica**).
- Inventário 2026-09-08: zero arquivos de teste em `master`/`develop`.
- Evidências de verificação documental em `Specification/features/core/acceptance.md`.

## Git / PR

- Branching: `develop` → `master` (hoje idênticas)
- Commit/push: **ask** (ver `Governance/permissions.md`)

## Build local

Não há build. Não existem `*.sln`, `*.csproj`, `package.json`, `pom.xml`, `Makefile`, `Dockerfile` nem `.github/workflows`.

## Documentação canônica

- README.md (FCA v1.0)
- `.ai-harness/Knowledge/`
