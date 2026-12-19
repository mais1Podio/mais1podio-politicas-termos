# ADR-0005: Hospedagem definitiva só por GitHub Pages, sem AWS

**Estado:** aceita (18/12/2026). **Fonte:** decisão do usuário na sessão de revisão das páginas.

## Decisão
As páginas de Política de Privacidade e Termos de Uso ficam hospedadas só no GitHub Pages
(`https://mais1podio.github.io/mais1podio-politicas-termos/`). A proposta de bucket S3 + CloudFront na
AWS (ADR-0001) é abandonada e removida do repositório: `infra/site.template.yaml`,
`infra/deploy-role.template.yaml`, os workflows `deploy.yml`/`deploy-prod-publicar.yml` e
`scripts/ci-deploy.sh`.

## Por quê
O app já linka diretamente para as páginas do GitHub Pages, que funcionam sem custo e sem infraestrutura
própria. A stack AWS chegou a ser criada em DEV e removida minutos depois (11/12/2026); a role de deploy
nunca chegou a existir. Manter os dois caminhos gerava falha recorrente no workflow "Deploy AWS" a cada
push na `dev`, sem necessidade.

## Consequências
- Superadas por esta decisão: [ADR-0001](0001-site-estatico-sem-backend.md) (S3+CloudFront),
  [ADR-0002](0002-publicacao-prod-em-dois-passos.md) (dois passos de deploy PROD na AWS) e
  [ADR-0004](0004-prefixo-e-nomes-por-ambiente.md) (prefixo de nomes AWS por ambiente).
- Publicar passa a ser só promover `dev` para `main`; o GitHub Pages publica sozinho.
- Nenhum recurso AWS (conta DEV ou PROD) deve ser criado para este site.
