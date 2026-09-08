# Domain — fca-corporativo

> Glossário alinhado ao README canônico e ao harness. Atualizado em 2026-09-08.

## Glossário

| Termo | Significado | Origem |
|-------|-------------|--------|
| FCA / CEF | Framework Corporativo de Arquitetura / Corporate Engineering Framework | README |
| Golden path | Fluxo padronizado de criação de projeto (ex.: microserviço Java) | README §17 |
| Technology Evolution Board | Comitê que avalia e adota tecnologias no catálogo | README §15 |
| Engineering Score | Scorecard ponderado (segurança 25%, performance 20%, qualidade 20%, observability 15%, FinOps 10%, docs 10%) | README §16 |
| Gate | Ponto de controle obrigatório no SDLC (arquitetura, segurança, qualidade, etc.) | README §4 |
| Catálogo tecnológico | Inventário oficial com status Approved/Recommended/Deprecated/Forbidden/Experimental | README §3 |
| Harness | Estrutura `.ai-harness/` deste repositório | harness |
| Feature | Unidade em `Specification/features/<id>/` | harness |
| Run | Execução do agente em `Runtime/state/runs/` | harness |
| Acceptance | Critérios derivados de testes unitários (AC-T*) | harness |
| core | Núcleo documental do repositório (README) | `.` |

## Como manter

1. Novo conceito de domínio → linha neste glossário **na mesma PR**.
2. Mesmo identificador em SPEC, código e testes.
3. ADR se o termo implica trade-off arquitetural.
