# Publicação do site de políticas e termos

Hospedagem: **GitHub Pages**, direto do repositório — sem AWS, sem bucket, sem CloudFront.

| | |
|---|---|
| Fonte | branch `main`, raiz do repositório (`index.html`, `privacidade.html`, `termos.html`, `excluir-conta.html`, `suporte.html`) |
| Publicação | automática pelo GitHub Pages a cada push na `main` (`pages-build-deployment`, nativo do GitHub) |
| URL | `https://politicas.mais1podio.com.br/` (domínio próprio, via `CNAME`; a URL `mais1podio.github.io/mais1podio-politicas-termos/` antiga agora só redireciona pra cá) |
| `RUNPASS_PRIVACY_URL` | `https://politicas.mais1podio.com.br/privacidade.html` |
| `RUNPASS_TERMS_URL` | `https://politicas.mais1podio.com.br/termos.html` |
| URL de suporte (fichas das lojas) | `https://politicas.mais1podio.com.br/suporte.html` |
| Verificação de domínio | Google Search Console verificado (arquivo `google4c4addf0af70bb7b.html`), necessário pra publicar a tela de consentimento OAuth do Google (login social) em produção — 22/12/2026 |

## Como funciona

- Mudanças vão por branch e PR para `dev`. Depois, `dev` é promovida para `main` (merge) e o GitHub Pages
  publica a nova versão automaticamente — não existe passo manual de "deploy" separado.
- `scripts/check_site.py` (só biblioteca padrão) confere se o HTML está bem formado, se há título,
  `lang="pt-BR"` e `charset` UTF-8, se os links internos existem e se nenhum link usa `http://`. Roda no
  CI (`.github/workflows/check.yml`) em todo PR e push.

## Verificar localmente

```sh
python3 scripts/check_site.py
```

## Histórico

Esta hospedagem substitui uma proposta anterior de bucket S3 + CloudFront na AWS, que chegou a ser
testada em DEV (stack criada e removida em 11/12/2026) mas nunca foi usada de fato — ver
[ADR-0005](adr/0005-hospedagem-so-github-pages.md).
