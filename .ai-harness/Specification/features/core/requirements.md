# Requirements — core

| Campo | Valor |
|-------|-------|
| Feature | core |
| Status | stable (documento); produto de software ainda não iniciado |
| Código | `README.md` (único artefato de produto versionado, além de LICENSE/banner) |
| Owners | engineering |
| Atualizado | 2026-09-08 |

## Intenção

Manter a fonte normativa do Framework Corporativo de Arquitetura de Software (FCA/CEF): princípios, catálogo tecnológico, SDLC, governança e visão do portal.

## Requisitos funcionais

1. O README descreve os 17 domínios do FCA e permanece a referência canônica.
2. Não há serviço, API ou biblioteca a executar neste repositório (estado atual).

## Requisitos não-funcionais

- Baseline: `Governance/quality.md`, `Governance/security.md`
- Respeitar `Knowledge/Architecture.md` e `Knowledge/Standards.md`
- Alterações no documento exigem evidência em `acceptance.md`

## Regras globais do produto (aplicáveis)

- Ver README.md (status: Em definição, v1.0)

## Fora de escopo

- Implementação do portal, golden paths, pipelines e templates (domínio 17 / evolução futura)
- Build e testes unitários enquanto não houver código de produto

## Dependências

- Knowledge: Architecture, Domain, Standards
- Código: `README.md`
