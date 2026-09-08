# ADR-0001: Baseline architecture — fca-corporativo

| Campo | Valor |
|-------|-------|
| Status | accepted |
| Data | 2026-08-24 |
| Decisores | engineering (inferido do repositório) |

## Context

O repositório `fca-corporativo` precisa de uma linha-base arquitetural explícita para agentes e humanos.
Decisões foram inferidas do código, README e dependências em 2026-08-24.

## Decision

- **Estilo:** repositório normativo (documentação Markdown), sem runtime. Ver Knowledge/Architecture.md.
- **Integrações no código:** nenhuma. Stacks citadas no README (MongoDB, Redis, Flutter, ASP.NET Core, GCP / Terraform, etc.) são **catálogo normativo**, não dependências deste repo.
- **Harness:** pasta `.ai-harness/` como contrato operacional (Specs + Agents + Governance)
- **Aceite:** não há testes unitários; aceite documental da feature `core` (README). AC-G* permanece como lacuna consciente até existir código de produto.

## Alternatives considered

1. Stack proprietária cloud-first
2. Sem padronização de pastas

## Consequences

### Positivas
- Agentes têm âncora clara (Knowledge + ADR)
- Mudanças estruturais exigem novo ADR
- Testes viram contrato de aceite

### Negativas / riscos
- ADR inferido pode precisar revisão humana
- Integrações listadas no README refletem o **catálogo alvo**, não código neste repositório

## Links

- `Knowledge/Architecture.md`
- `Knowledge/Domain.md`
- README.md
