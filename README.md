<div align="center">

<img src="brand/mellowpet-logo.svg" alt="MellowPet" width="520" />

# MellowPet

**Companheiro virtual empático para saúde emocional e autorregulação.**
Leitura facial local em tempo real, diário de humor, rotinas, rede de cuidado e
apoio de IA — com privacidade por padrão.

[![CI](https://github.com/Endrigogustavo/MellowPet/actions/workflows/ci.yml/badge.svg?branch=staging)](https://github.com/Endrigogustavo/MellowPet/actions/workflows/ci.yml)
[![CodeQL](https://github.com/Endrigogustavo/MellowPet/actions/workflows/codeql.yml/badge.svg?branch=staging)](https://github.com/Endrigogustavo/MellowPet/actions/workflows/codeql.yml)
[![Licença: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-4A3550.svg)](LICENSE)
[![Conventional Commits](https://img.shields.io/badge/commits-conventional-C6A9F0.svg)](https://www.conventionalcommits.org/pt-br/)

![Expo SDK 54](https://img.shields.io/badge/Expo-SDK%2054-000020?logo=expo&logoColor=white)
![React Native 0.81](https://img.shields.io/badge/React%20Native-0.81-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.111-009688?logo=fastapi&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-RLS-3ECF8E?logo=supabase&logoColor=white)
![Wear OS](https://img.shields.io/badge/Wear%20OS-Kotlin%20%2B%20Compose-4285F4?logo=wearos&logoColor=white)

[Funcionalidades](#-funcionalidades) ·
[Arquitetura](#-arquitetura) ·
[Como rodar](#-como-rodar) ·
[Qualidade](#-qualidade-e-ci) ·
[Segurança](#-segurança-e-privacidade) ·
[Roadmap](#-roadmap) ·
[Contribuir](#-como-contribuir)

</div>

> [!IMPORTANT]
> O MellowPet é uma ferramenta de apoio ao bem-estar e **não substitui
> atendimento psicológico ou médico**. Em sofrimento intenso ou risco, ligue
> para o **CVV — 188** (24 h, gratuito) ou para o **SAMU — 192**.

---

## 💡 Sobre o projeto

O Mellow é uma foquinha que percebe como você está — às vezes antes de você
mesmo. O app lê expressões faciais **no próprio aparelho**, transforma isso em
sinais agregados de humor e devolve cuidado: o pet reage, sugere uma pausa,
uma respiração, uma música, e pode avisar alguém de confiança quando um
padrão negativo se prolonga.

Três princípios guiam as decisões técnicas:

1. **Privacidade por padrão.** Pixels e landmarks do rosto nunca saem do
   celular. Só eventos agregados vão para o banco, isolados por conta via RLS.
2. **Funciona sem IA.** Chat e insights usam provedores de IA quando há chave;
   sem chave, a API responde com conteúdo de apoio pré-escrito.
3. **Honestidade sobre limites.** O que ainda não está pronto para dados reais
   está documentado — veja [Segurança e privacidade](#-segurança-e-privacidade).

Desenvolvido como projeto acadêmico na FATEC Zona Leste.

## ✨ Funcionalidades

<table>
<tr>
<td width="50%" valign="top">

**Para quem usa**
- Leitura facial em tempo real com MediaPipe Face Landmarker, local
- Classificador temporal com qualidade, calibração e abstinência
  (prefere "não sei" a chutar)
- Pet virtual com 12 mascotes, animações por emoção e guarda-roupa
- Check-in de humor, diário (com ditado), rotinas e agenda
- Dashboard e mapa de calor do histórico emocional
- Chat empático e insights gerados por IA
- Ferramentas: respiração, aterramento, relaxamento, meditação e mais
- Música por emoção, com controle do Spotify
- Plano de crise e botão SOS (CVV, SAMU e rede de apoio)

</td>
<td width="50%" valign="top">

**Para quem cuida**
- Vínculo por convite, com prévia do que será compartilhado
- Painel com dados **agregados** de cada pessoa acompanhada
- Alertas por regras, agenda, plano de cuidado e anotações
- Notificações push neutras (sem emoção nem nome na tela bloqueada)
- Copiloto de conversa e resumo semanal por IA
- Trilha de auditoria de acessos

**No pulso e na tela inicial**
- App para Galaxy Watch 4 (Wear OS): humor, check-in, respiração com
  vibração, foco, batimento e "Ajuda agora"
- 33 widgets Android

</td>
</tr>
</table>

## 🏗 Arquitetura

```mermaid
flowchart LR
  subgraph Phone["📱 Celular"]
    Cam[Câmera] --> Vision["mellow-vision<br/>MediaPipe + classificador temporal"]
    Vision -- "sinais derivados<br/>(sem pixels)" --> App["App React Native"]
    App --> Queue[("Fila offline<br/>SQLite + SQLCipher")]
  end

  Watch["⌚ Galaxy Watch<br/>Kotlin + Compose"] <-- "Data Layer" --> App

  App -- "eventos agregados<br/>auth + RLS" --> Supa[("Supabase<br/>Postgres · Auth · Realtime")]
  App -- "chat e insights<br/>X-API-Key" --> API["FastAPI"]
  API --> AI["Gemini · Claude · OpenAI<br/>(com fallback offline)"]

  Supa -- "webhook" --> Push["Edge Function<br/>care-push"]
  Push --> Carer["📱 Cuidador"]
```

| Componente | Responsabilidade |
|---|---|
| **App** (`app/`) | Interface, leitura facial local, estado, fila offline, widgets e ponte com o relógio. Fala direto com o Supabase. |
| **Módulos nativos** (`app/modules/`) | `mellow-vision` (visão), `mellow-wear` (relógio), `mellow-widget` (widgets), `mellow-llm` (LLM no aparelho, opcional), `mellow-health`, `mellow-voice`, `mellow-nearby` (encontro de pets por NFC), `mellow-spotify`. |
| **Supabase** (`supabase/`) | Banco, autenticação, realtime, políticas RLS e edge function de push do cuidador. |
| **API** (`api/`) | Superfície mínima para o que exige chave secreta de IA: chat, insights, sonho do pet, copiloto do cuidador e conteúdo de apoio. |
| **Relógio** (`wear/`) | App Wear OS independente, com fila local que sincroniza ao reconectar. |

Decisões registradas em [`docs/adr/`](docs/adr/).

## 🧰 Stack

| Camada | Tecnologias |
|---|---|
| App | Expo SDK 54, React Native 0.81, React 19, TypeScript (strict), React Context |
| Visão | MediaPipe Face Landmarker (Android/Kotlin e iOS/Swift via Expo Modules) |
| Dados | Supabase (Postgres, Auth, Realtime, RLS, Edge Functions em Deno) |
| API | Python 3.12, FastAPI, Pydantic v2, Docker |
| IA | Gemini (padrão), Anthropic e OpenAI como fallback; LLM local opcional |
| Relógio | Kotlin, Jetpack Compose for Wear OS, Health Services |
| CI/CD | GitHub Actions, CodeQL, Dependabot, Release Drafter |

## 📁 Estrutura do repositório

```
MellowPet/
├── api/                 # Backend FastAPI
│   ├── routers/         # chat, dashboard, pet, care, tools
│   ├── services/        # provedores de IA, detecção de crise, ações do chat
│   ├── utils/           # auth, logging, segurança (API key, rate limit)
│   └── tests/           # pytest
├── app/                 # App React Native (Expo)
│   ├── src/             # telas, estado, integrações, visão, cuidado, widgets
│   ├── modules/         # módulos nativos Expo (Kotlin/Swift)
│   ├── plugins/         # config plugins do prebuild
│   └── tests/           # node --test
├── wear/                # App Galaxy Watch (Gradle independente)
├── supabase/            # migrations SQL e edge functions
├── brand/               # identidade visual (fonte única dos assets)
├── docs/                # guias, ADRs, specs e relatórios de UX
└── .github/             # workflows, templates e automações
```

## 🚀 Como rodar

### Pré-requisitos

| Ferramenta | Versão |
|---|---|
| Python | 3.12 |
| Node.js | 22 LTS |
| JDK | 17 |
| Android SDK | 36 + Platform Tools |
| Conta Supabase | para login e dados |

### 1. API

```bash
cd api
python -m venv venv
source venv/bin/activate            # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env

# Gere a API key e cole em API_KEY no .env (a mesma vai no app)
python -c "import secrets; print(secrets.token_urlsafe(32))"

uvicorn main:app --host 0.0.0.0 --port 8000 --reload   # ou ./run_api.sh
```

| URL | O quê |
|---|---|
| http://localhost:8000/docs | Swagger |
| http://localhost:8000/health | Health check |

Com Docker: `docker compose up --build` dentro de `api/`.

Em desenvolvimento a API sobe sem `API_KEY`, só com um aviso. Com
`APP_ENV=production` ela **se recusa a subir** se a configuração estiver
insegura (CORS aberto, sem API key, Swagger ou debug ligados). Detalhes em
[`api/README.md`](api/README.md).

### 2. App

```bash
cd app
npm ci
cp .env.example .env.local
```

Preencha o `.env.local`:

| Variável | Valor |
|---|---|
| `EXPO_PUBLIC_API_BASE_URL` | `http://SEU_IP:8000` (emulador: `http://10.0.2.2:8000`) |
| `EXPO_PUBLIC_API_KEY` | a mesma `API_KEY` da API |
| `EXPO_PUBLIC_SUPABASE_URL` / `EXPO_PUBLIC_SUPABASE_ANON_KEY` | do painel do Supabase |
| `EXPO_PUBLIC_SPOTIFY_CLIENT_ID` | opcional |

```bash
npm run android                       # instala o Development Build
npm run start:dev-client              # depois, para o dia a dia
adb reverse tcp:8081 tcp:8081 && adb reverse tcp:8000 tcp:8000
```

> O Expo Go não carrega os módulos nativos (`mellow-vision` e outros). Use o
> Development Build. Se a tela ficar sem dados e o console mostrar `401`, a
> chave do app e a da API estão diferentes.

APK de release e instalação no celular: [`docs/build-android.md`](docs/build-android.md).

### 3. Relógio (opcional)

```bash
cd wear
./gradlew :app:installDebug
```

Guia completo em [`docs/build-wear.md`](docs/build-wear.md).

### 4. Banco

Aplique as migrations de [`supabase/migrations/`](supabase/migrations/) em
ordem e configure a edge function `care-push`. Veja
[`supabase/README.md`](supabase/README.md).

## ✅ Qualidade e CI

| Parte | Comando local | No CI |
|---|---|---|
| API | `pytest` · `pylint` | testes com cobertura (~87%) + build e smoke test da imagem Docker |
| App | `npm run typecheck` · `npm run lint` · `npm run test:vision` | os três |
| Relógio | `./gradlew :app:assembleDebug` | build + APK de debug como artefato |
| Supabase | `deno lint` · `deno check` | os dois, nas edge functions |

Automação no GitHub:

| Workflow | Quando | O que faz |
|---|---|---|
| [`CI`](.github/workflows/ci.yml) | push e PR em `staging`/`production` | roda só os jobs das partes alteradas; `CI ok` agrega o resultado |
| [`CodeQL`](.github/workflows/codeql.yml) | push, PR e semanal | análise de segurança de Python, TS/JS, Kotlin e dos workflows |
| [`Pull Request`](.github/workflows/pr.yml) | PR aberto/editado | valida o título (Conventional Commits), aplica labels de área, revisa dependências |
| [`Release`](.github/workflows/release.yml) | merge em `production` | mantém o rascunho da próxima release com as notas agrupadas |
| [`Android APK`](.github/workflows/android.yml) | manual ou tag `v*` | gera o APK de release e anexa à release |
| [`Labels`](.github/workflows/labels.yml) | mudança em `.github/labels.yml` | sincroniza as labels do repositório |
| [Dependabot](.github/dependabot.yml) | semanal | PRs agrupados de pip, npm, Gradle, Docker e Actions |

## 🔒 Segurança e privacidade

Controles implementados e verificáveis no código:

| Controle | Onde |
|---|---|
| Nenhuma imagem sai do aparelho: a leitura facial roda localmente | `app/modules/mellow-vision` |
| Histórico isolado por conta (RLS por `auth.uid()`) | `supabase/migrations/` |
| Fila offline criptografada (SQLCipher, chave no SecureStore) | `app/src/vision` |
| API key (`X-API-Key`) nas rotas `/api/v1/*` | `api/utils/security.py` |
| Rate limit por IP (120/min, ajustável) e limite de corpo | `api/utils/security.py` |
| CORS por allowlist, sem credenciais | `api/main.py` |
| Erro 500 sem stacktrace e 422 sem ecoar o corpo | `api/main.py` |
| Boot bloqueado se a configuração de produção for insegura | `api/config.py` |
| Push do cuidador com texto neutro | `supabase/functions/care-push` |
| Container non-root com healthcheck | `api/Dockerfile` |
| Análise estática contínua (CodeQL `security-extended`) | `.github/workflows/codeql.yml` |

Limites conhecidos — importantes antes de usar com dados reais:

- A `X-API-Key` vai embutida no app e é extraível de um APK. Ela barra
  terceiros, não usuários do próprio app. Os dados pessoais não dependem dela:
  ficam no Supabase, atrás de login e RLS.
- O rate limit é por processo. Com várias réplicas, use um gateway ou Redis.
- A acurácia do classificador ainda não passou por avaliação humana
  independente — veja os scorecards em [`docs/specs/`](docs/specs/).

Encontrou uma vulnerabilidade? Siga o [SECURITY.md](SECURITY.md).

## 🗺 Roadmap

Acompanhe no [quadro Kanban do projeto](https://github.com/Endrigogustavo/MellowPet/projects).

- [x] Leitura facial local com classificador temporal
- [x] Pet virtual, dashboard, chat e insights com IA
- [x] Módulo do cuidador com RLS e auditoria
- [x] App para Galaxy Watch 4 e widgets Android
- [x] Endurecimento da API para produção
- [ ] Avaliação humana de acurácia do classificador
- [ ] Build e validação no iOS
- [ ] Rate limit distribuído (Redis ou gateway)
- [ ] Suporte a múltiplos idiomas
- [ ] Análise preditiva de bem-estar

## 📚 Documentação

| Documento | Conteúdo |
|---|---|
| [`api/README.md`](api/README.md) | API: endpoints, configuração e checklist de produção |
| [`app/README.md`](app/README.md) | App: desenvolvimento, fila offline e flags |
| [`docs/build-android.md`](docs/build-android.md) | Gerar e instalar o APK |
| [`docs/build-wear.md`](docs/build-wear.md) | App do relógio |
| [`docs/caregiver-module.md`](docs/caregiver-module.md) | Módulo do cuidador |
| [`supabase/README.md`](supabase/README.md) | Schema, migrations e edge functions |
| [`docs/adr/`](docs/adr/) | Registros de decisão de arquitetura |
| [`docs/specs/`](docs/specs/) | Especificações e scorecards do motor de visão |
| [`docs/ux/`](docs/ux/) | Diagnósticos e relatórios de UX |
| [`CHANGELOG.md`](CHANGELOG.md) | Histórico de versões |

## 🎨 Identidade visual

O Mellow é uma foca desenhada em geometria vetorial. Todos os assets derivam
de um único arquivo ([`brand/mellow_mark.py`](brand/mellow_mark.py)), então a
marca nunca diverge entre design e app:

```bash
pip install -r brand/requirements.txt
python brand/generate_assets.py
```

| Cor | Hex |
|---|---|
| Pêssego | `#FFC9A8` |
| Rosa | `#F3AEB6` |
| Lavanda | `#C6A9F0` |
| Ameixa | `#4A3550` |

## 🤝 Como contribuir

Leia o [CONTRIBUTING.md](CONTRIBUTING.md). Em resumo: branch a partir da
`staging`, commits no padrão Conventional Commits, PR com o template
preenchido e CI verde. Toda participação segue o
[Código de Conduta](CODE_OF_CONDUCT.md).

## 👥 Equipe

| | |
|---|---|
| **Endrigo Gustavo Brandão de Oliveira** | [@Endrigogustavo](https://github.com/Endrigogustavo) |
| **Pedro Fernandes Araújo** | [@PedroFAraujo](https://github.com/PedroFAraujo) |
| **Gabriel Messias da Silva** | |

## 📄 Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
