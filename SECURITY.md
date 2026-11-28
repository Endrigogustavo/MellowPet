# Política de Segurança

O MellowPet lida com dados de saúde emocional, então tratamos qualquer falha
de segurança ou privacidade com prioridade.

## Versões com suporte

| Branch / versão | Recebe correções |
|---|---|
| `production` (última release) | ✅ |
| `staging` | ✅ |
| Releases anteriores | ❌ |

## Como reportar uma vulnerabilidade

**Não abra uma issue pública.** Use o reporte privado do GitHub:

1. Acesse a aba **Security** do repositório.
2. Clique em **Report a vulnerability**.
3. Descreva o problema, como reproduzir e o impacto que você enxerga.

Ou acesse direto:
<https://github.com/Endrigogustavo/MellowPet/security/advisories/new>

### O que esperar

| Etapa | Prazo |
|---|---|
| Confirmação de recebimento | até 3 dias úteis |
| Avaliação inicial e severidade | até 7 dias úteis |
| Correção ou mitigação | conforme a severidade, com você informado |

Quem reportar de boa-fé recebe crédito na advisory, se quiser.

## Escopo

Dentro do escopo:

- API (`api/`): autenticação, rate limit, validação, vazamento de dados
- App (`app/`) e módulos nativos: qualquer caminho em que pixels, landmarks ou
  dados pessoais saiam do aparelho sem consentimento
- Banco (`supabase/`): políticas RLS, funções e edge functions
- Relógio (`wear/`) e a comunicação com o celular
- Workflows do GitHub Actions

Fora do escopo:

- A chave `X-API-Key` ser extraível do APK: é uma limitação conhecida e
  documentada — ela barra terceiros, não substitui o login do usuário
- Rate limit por processo em implantações com várias réplicas (documentado)
- Ataques que exigem aparelho com root ou acesso físico desbloqueado

## Controles já implementados

Veja a seção [Segurança e privacidade](README.md#-segurança-e-privacidade) do
README para a lista de controles e onde cada um está no código.
