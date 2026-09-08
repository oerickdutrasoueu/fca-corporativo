# Acceptance Criteria — core

> Inventário 2026-09-08: repositório sem código de aplicação e sem testes unitários.

## Lacuna de cobertura (código de produto)

Não aplicável até existir módulo executável. Criar testes agora seria inventar produto fora do escopo.

- [ ] AC-G01 — Criar testes em `test/` ou `tests/` **quando** houver código de produto
- [ ] AC-G02 — Use cases cobertos por testes automatizados **quando** houver runtime
- [ ] AC-G03 — Comando de teste do README verde **quando** o README definir um

## Evidências desta verificação

| AC | Como validar | Resultado |
|----|--------------|-----------|
| INV-01 | `git ls-tree` em `master` e `develop` | só `LICENSE`, `README.md`, `banner.jpg` |
| INV-02 | busca de artefactos de build (`*.sln`, `package.json`, `pom.xml`, `Makefile`, `.github/`) | nenhum encontrado |
| INV-03 | busca de testes (`*test*`) | nenhum encontrado |
| AC-G01–G03 | N/A neste estado | pending até existir código |

## Regras a cobrir (README)

- Documento canônico do FCA com 17 domínios — presente em `README.md`
