# PG Games — publicação estática

Frontend estático do PG Games, publicado via GitHub Pages. O HTML original foi mantido e seu endereço padrão de API aponta para `https://pg-games-backend.onrender.com`.

A pasta `site/` contém o artefato publicado. O workflow em `.github/workflows/pages.yml` publica após cada push na branch `main`.

Após o domínio do GitHub Pages ficar ativo, confira se o backend Render aceita a origem HTTPS desse site na variável `CORS_ORIGINS`. Nenhuma configuração do backend nem do Neon é alterada por este repositório.
