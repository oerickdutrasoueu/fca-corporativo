# Use Cases — core

> Derivados do README canônico em 2026-09-08.

## UC-01 — Consultar o framework

- **Actor:** arquiteto, engenharia, fornecedor ou liderança
- **Given** o repositório `fca-corporativo` está disponível
- **When** o README é lido
- **Then** os 17 domínios do FCA, princípios, gates e catálogo normativo estão descritos

## UC-02 — Lacuna de runtime

- **Actor:** engenharia
- **Given** não há código executável nem testes unitários
- **When** se pede build ou `dotnet test` / suite unitária
- **Then** a verificação registra “não aplicável” (não há toolchain para falhar ou consertar)
