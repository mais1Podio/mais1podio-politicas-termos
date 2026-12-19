# Documentação do site de políticas e termos (mais1podio-politicas-termos)

Site estático com a Política de Privacidade e os Termos de Uso do +1Podio, hospedado no GitHub Pages
(sem AWS). O app aponta para estas páginas pelas variáveis `RUNPASS_PRIVACY_URL` e `RUNPASS_TERMS_URL`,
e a loja exige que elas estejam publicadas.

## Por onde começar

| Quero... | Leia |
|---|---|
| Entender o site e a publicação | [Arquitetura](arquitetura.md) |
| Publicar (promover dev para main) | [Deploy](DEPLOY.md) |
| Saber por que as coisas são como são | [Decisões (ADRs)](adr/README.md) |

## Conteúdo

- `index.html`: página inicial do site.
- `privacidade.html`: Política de Privacidade.
- `termos.html`: Termos de Uso.

**Estado do conteúdo:** a revisão jurídica foi concluída; os textos não trazem mais o aviso de minuta
(ver [ADR-0003](adr/0003-minuta-ate-revisao-juridica.md)).

## Regras para quem contribui

- Mudanças vão por branch e PR para `dev`. Promover `dev` para `main` publica no GitHub Pages.
- Não coloque dados pessoais, e-mails ou segredos no site ou no Git.
- Antes de mergear, rode `python3 scripts/check_site.py`.
