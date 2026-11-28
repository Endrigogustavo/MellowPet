# Como contribuir com o MellowPet

Obrigado por querer ajudar! Este guia explica o fluxo de trabalho do time.
Antes de começar, leia o [Código de Conduta](CODE_OF_CONDUCT.md).

## Sumário

- [Fluxo de branches](#fluxo-de-branches)
- [Preparando o ambiente](#preparando-o-ambiente)
- [Antes de abrir um PR](#antes-de-abrir-um-pr)
- [Commits e títulos de PR](#commits-e-títulos-de-pr)
- [Pull requests](#pull-requests)
- [Issues e Kanban](#issues-e-kanban)
- [Padrões de código](#padrões-de-código)
- [Dados sensíveis](#dados-sensíveis)

## Fluxo de branches

```
feat/minha-feature ──PR──▶ staging ──PR──▶ production ──▶ release (tag vX.Y.Z)
```

| Branch | Papel | Como recebe código |
|---|---|---|
| `production` | O que está publicado. Cada merge atualiza o rascunho da release. | PR vindo da `staging` |
| `staging` | Integração. É a branch padrão. | PR de branches de trabalho |
| `feat/*`, `fix/*`, `docs/*`, `chore/*` | Trabalho do dia a dia | Push livre |

As duas branches principais são protegidas: não aceitam push direto,
force-push nem exclusão.

Nomeie a branch com o tipo e um resumo curto: `feat/diario-por-voz`,
`fix/rate-limit-proxy`, `docs/guia-supabase`.

## Preparando o ambiente

| Parte | Requisitos | Guia |
|---|---|---|
| API | Python 3.12 | [`api/README.md`](api/README.md) |
| App | Node 22, JDK 17, Android SDK 36 | [`app/README.md`](app/README.md) · [`docs/build-android.md`](docs/build-android.md) |
| Relógio | JDK 17, Android SDK | [`docs/build-wear.md`](docs/build-wear.md) |
| Banco | Projeto Supabase | [`supabase/README.md`](supabase/README.md) |

## Antes de abrir um PR

Rode localmente o mesmo que o CI roda na parte que você mexeu:

```bash
# API
cd api
pip install -r requirements.txt -r requirements-dev.txt
pylint --disable=all --enable=E,unused-import --disable=import-error *.py routers services utils
pytest

# App
cd app
npm ci
npm run typecheck
npm run lint
npm run test:vision

# Relógio
cd wear
./gradlew :app:assembleDebug
```

## Commits e títulos de PR

Usamos [Conventional Commits](https://www.conventionalcommits.org/pt-br/).
O título do PR é validado pelo CI e vira a linha das notas de release.

```
<tipo>(<escopo opcional>): <resumo no imperativo>

feat(vision): adicionar calibração por iluminação
fix(api): não ecoar o corpo da requisição no erro 422
docs: explicar o fluxo de branches
```

| Tipo | Quando usar |
|---|---|
| `feat` | Funcionalidade nova |
| `fix` | Correção de bug |
| `docs` | Só documentação |
| `refactor` | Mudança de código sem mudar comportamento |
| `perf` | Melhoria de desempenho |
| `test` | Testes |
| `build` | Dependências e build |
| `ci` | GitHub Actions |
| `chore` | Manutenção geral |
| `style` | Formatação |
| `revert` | Reverter um commit |

Escopos comuns: `api`, `app`, `vision`, `wear`, `supabase`, `care`, `ai`,
`pet`, `brand`, `design-system`.

Mudança que quebra compatibilidade (contrato da API, schema do banco, payload
entre app e relógio) leva `!` no tipo — `feat(api)!: ...` — e a label
`breaking`.

## Pull requests

1. Abra o PR contra a `staging` e preencha o template.
2. Vincule a issue com `Closes #123` para ela andar sozinha no Kanban.
3. Mantenha o PR pequeno e com um único assunto.
4. O CI precisa passar. As labels de área são aplicadas automaticamente.
5. Peça revisão de pelo menos uma pessoa do time.
6. Faça merge com **squash**, mantendo o título no padrão.

## Issues e Kanban

O trabalho é acompanhado no **GitHub Projects** (aba *Projects* do
repositório), com as colunas:

| Coluna | Significado |
|---|---|
| **Backlog** | Ideia registrada, ainda sem prioridade |
| **A fazer** | Priorizada para o ciclo atual |
| **Em andamento** | Alguém está trabalhando (atribua a issue a você) |
| **Em revisão** | PR aberto aguardando revisão |
| **Concluído** | PR mergeado / issue fechada |

Use os templates de issue (bug, funcionalidade ou tarefa) e as labels
`area: *` e `priority: *`.

## Padrões de código

- **Python:** type hints, sem imports não usados, testes em `api/tests/`.
- **TypeScript:** `strict`, ESLint da Expo, testes em `app/tests/` com o test
  runner nativo do Node.
- **Kotlin:** siga o estilo oficial do Kotlin.
- Comentários explicam o **porquê**, não o quê. O código já diz o quê.
- Formatação: respeite o [`.editorconfig`](.editorconfig).

## Dados sensíveis

O MellowPet lida com dados de saúde emocional. Por isso:

- Nunca versione `.env`, chaves, tokens ou keystores de release.
- Variáveis `EXPO_PUBLIC_*` vão para dentro do APK: nada secreto nelas.
- Pixels e landmarks do rosto **não saem do aparelho**. Qualquer mudança que
  envie dados novos para a rede precisa estar descrita no PR.
- Toda tabela nova no Supabase precisa de RLS.
- Vulnerabilidades: siga o [SECURITY.md](SECURITY.md), não abra issue pública.
