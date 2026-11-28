# Changelog

Todas as mudanças relevantes do MellowPet são registradas aqui.

O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/)
e o projeto adota [Versionamento Semântico](https://semver.org/lang/pt-BR/).
A partir da próxima versão, as notas de cada versão são geradas automaticamente na aba
[Releases](https://github.com/Endrigogustavo/MellowPet/releases) a partir dos
PRs mergeados na `production`.

## [Não lançado]

### Adicionado
- CI com GitHub Actions para API, app, relógio e edge functions do Supabase,
  com job agregador `CI ok` para proteção de branch.
- Build manual do APK Android e anexo automático em releases por tag.
- Validação de título de PR (Conventional Commits), labels automáticas por área
  e revisão de dependências em PRs.
- Release Drafter na `production`, Dependabot agrupado e labels como código.
- Templates de issue e PR, `CONTRIBUTING`, `CODE_OF_CONDUCT`, `SECURITY`,
  `CODEOWNERS`, `.editorconfig` e licença MIT.

### Alterado
- CodeQL passa a analisar workflows e o Kotlin do relógio, com a suíte
  `security-extended`; Swift e Ruby saíram da matriz por não terem build
  versionado.
- README reescrito com a arquitetura atual (visão local, Supabase, API mínima).

### Corrigido
- `wear/gradlew` sem permissão de execução.
- Imports não usados na API e no app.

### Área do cuidador e polimento de UX (staging)
- Telas de histórico, anotações, regras de alerta, notificações e aceite de
  convite com prévia de consentimento.
- Backend da área do cuidador e detecção de crise em 3ª pessoa.
- Acessibilidade: alvos de toque de 44 px, rótulos e erros anunciados ao
  leitor de tela, contraste mínimo de texto.

## [1.0.0] — 2026-11-06

Primeira versão publicada na `production` (tag `V1`).

### Adicionado
- Motor de expressões faciais V2 executado no dispositivo
  ([#1](https://github.com/Endrigogustavo/MellowPet/pull/1)).
- Módulo completo de cuidador
  ([#3](https://github.com/Endrigogustavo/MellowPet/pull/3)).
- Refatoração de UI/UX com tokens canônicos e micro-interações
  ([#6](https://github.com/Endrigogustavo/MellowPet/pull/6)).
- Pet virtual, diário de humor, rotinas, dashboard, chat com IA e app para
  Galaxy Watch 4 (`wear/`).

### Alterado
- Classificação de expressões mais precisa
  ([#2](https://github.com/Endrigogustavo/MellowPet/pull/2)).
- Endurecimento do pipeline de visão e telemetria
  ([#4](https://github.com/Endrigogustavo/MellowPet/pull/4)).

### Corrigido
- Acurácia na detecção de emoções e endurecimento de app, API e Supabase
  ([#5](https://github.com/Endrigogustavo/MellowPet/pull/5)).

[Não lançado]: https://github.com/Endrigogustavo/MellowPet/compare/V1...staging
[1.0.0]: https://github.com/Endrigogustavo/MellowPet/tree/V1
