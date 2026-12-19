# Decisões de arquitetura (ADRs) do site de políticas

| ADR | Decisão | Data | Estado |
|---|---|---|---|
| [0001](0001-site-estatico-sem-backend.md) | Site estático em S3 com CloudFront, sem backend | Data não registrada | Superada por 0005 |
| [0002](0002-publicacao-prod-em-dois-passos.md) | Na PROD, mostrar a mudança e publicar em workflow separado | 2026-12-08 | Superada por 0005 |
| [0003](0003-minuta-ate-revisao-juridica.md) | Textos continuam como minuta até a revisão jurídica | Data não registrada | Concluída (revisão jurídica feita; aviso removido) |
| [0004](0004-prefixo-e-nomes-por-ambiente.md) | Prefixo `runpass` na DEV e `mais1podio` na PROD | 2026-12-11 | Superada por 0005 |
| [0005](0005-hospedagem-so-github-pages.md) | Hospedagem definitiva só por GitHub Pages, sem AWS | 2026-12-18 | Aceita |
