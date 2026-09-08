# Architecture — fca-corporativo

> Atualizado em 2026-09-08 após inventário do repositório (run `20260908-1254-analise-build-testes`).

## Natureza da solução

O repositório **não contém software executável**. É a **fonte normativa** do Framework Corporativo de Arquitetura de Software (FCA / CEF): um sistema operacional de engenharia para times internos e fornecedores.

Status do documento: **Em definição** (README v1.0). Licença MIT.

## Estilo

Documentação viva em Markdown (README canônico), com branding (`banner.jpg`) e contrato operacional de agentes (`.ai-harness/`). Sem módulos de aplicação, APIs, pipelines ou infraestrutura versionada.

## Estrutura (topo do repositório)

```text
fca-corporativo/
├── banner.jpg          # branding do README
├── LICENSE             # MIT (copyright 2026 Erick Dutra)
├── README.md           # documento canônico do FCA (17 domínios)
├── .ai-harness/        # contrato operacional de agentes (local / não versionado no remoto)
└── .cursor/            # regras do IDE
```

Branches `master` e `develop` (`origin`) são **idênticas** e contém apenas `LICENSE`, `README.md` e `banner.jpg`.

## Stack detectada

| Camada | Tecnologia |
|--------|------------|
| Documento | Markdown + Mermaid |
| Harness | `.ai-harness/` |
| Aplicação / build | **inexistente** |
| Testes | **inexistentes** |
| CI (`.github/`) | **inexistente** |

Tecnologias citadas no README (Spring Boot, ASP.NET Core, NestJS, FastAPI, React, Flutter, Kafka, GCP, Terraform, etc.) são o **catálogo normativo** do framework — não há implementação destas stacks neste repositório.

## Domínios do FCA (README)

O framework organiza-se em 17 domínios interdependentes, materializados hoje só como texto:

1. Princípios de Engenharia (Security First, Cloud Native, API First, Observability by Default, AI Assisted Engineering, Reuse Before Create, Performance by Design, FinOps Awareness, Zero Trust)
2. Arquitetura Corporativa (padrões por cenário + stacks oficiais)
3. Catálogo Tecnológico (Approved / Recommended / Deprecated / Forbidden / Experimental)
4. SDLC Corporativo (gates: Arquitetura, Segurança, Performance, Custos, Qualidade, Observabilidade)
5. IA no Ciclo de Desenvolvimento (guardrails: sem PII em LLM pública, prompt versionado, human approval)
6. Segurança e Compliance (OWASP ASVS, LGPD, ISO 27001, Zero Trust)
7. Observabilidade e Operação (logs, correlation ID, tracing, SLO/SLA)
8. Governança de APIs e Dados
9. Plataforma DevSecOps
10. Framework de Qualidade (cobertura > 80%, testes unitário/integração/contrato/performance/segurança)
11. FinOps
12. Escalabilidade
13. Gestão de Legado
14. Documentação (ADR, Mermaid, OpenAPI, AsyncAPI, runbooks)
15. Evolução Tecnológica (Technology Evolution Board)
16. Scorecards e Auditoria (Gold/Silver/Bronze)
17. Portal Corporativo de Engenharia (golden paths — **ainda não implementado**)

## Relação harness ↔ código

| Spec feature | Código |
|--------------|--------|
| `Specification/features/core/` | README.md (documento canônico) |

## Cross-cutting

| Peça | Papel neste repo |
|------|------------------|
| DI / Auth / Persistência | Não aplicável — sem runtime |
| Observability | Norma no README; sem implementação |
| Portal / golden paths | Visão futura (domínio 17) |

## Fora de escopo arquitetural (atual)

- Qualquer serviço, biblioteca, pipeline ou infra como código
- Portal de engenharia, templates e scaffolds (roadmap do domínio 17)
