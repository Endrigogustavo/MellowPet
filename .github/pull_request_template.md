## O que muda

<!-- Resumo em uma ou duas frases. O título do PR segue Conventional Commits: feat(app): ... -->

Closes #

## Tipo

- [ ] `feat` — funcionalidade nova
- [ ] `fix` — correção
- [ ] `refactor` / `perf`
- [ ] `docs`
- [ ] `ci` / `build` / `chore`
- [ ] Quebra compatibilidade (API, schema, contrato app ↔ relógio)

## Como testar

<!-- Passos para a pessoa revisora validar. -->

1.
2.

## Capturas

<!-- Para mudança visual: antes / depois. Sem rostos ou dados de pessoas reais. -->

## Checklist

- [ ] Rodei localmente os checks da parte que mexi (`pytest`, `npm run typecheck && npm run lint && npm run test:vision`, `./gradlew :app:assembleDebug`)
- [ ] Adicionei ou atualizei testes
- [ ] Atualizei a documentação (README, `docs/`, `.env.example`)
- [ ] Migration nova tem RLS e foi testada
- [ ] Nenhum segredo, `.env` ou dado pessoal no diff
- [ ] Se envia dados novos para fora do aparelho, isso está descrito acima
