# Arquitetura do site de políticas

## Visão geral

```
Navegador ──HTTPS──> GitHub Pages (CDN e TLS gerenciados pelo GitHub)
                        │
                        ▼
                 HTML estático na raiz da branch main
```

- **Sem backend, sem banco, sem cookies e sem infraestrutura própria.** O site é só HTML estático,
  servido pelo GitHub Pages direto do repositório.
- **Sem AWS.** Não há bucket, CloudFront nem role de deploy — ver [ADR-0005](adr/0005-hospedagem-so-github-pages.md).
- A URL do GitHub Pages alimenta o app: `RUNPASS_PRIVACY_URL=.../privacidade.html` e
  `RUNPASS_TERMS_URL=.../termos.html` (`docs/DEPLOY.md`).

## Publicação

- `dev` recebe as mudanças por PR; promover `dev` para `main` publica automaticamente via GitHub Pages.
- `scripts/check_site.py` (só biblioteca padrão) confere se o HTML está bem formado, se tem título,
  `lang="pt-BR"` e `charset` UTF-8, se os links internos existem e se nenhum link usa `http://`.
