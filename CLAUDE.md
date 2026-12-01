# CLAUDE.md — videos-edit-curso

Curso completo "Forja Reel" (4 trilhas, navegável). Ver [[videos-edit-cria]]
pra skill em si (download + guia de uso) — repo irmêo, separado deste em
2026-07-17 (antes eram um único repo `videos-edit`).

## Git / autor

Este repo vive na conta GitHub **`linnoff88-dev`**.

- `git config` (local) = `linnoff88-dev <linnoff88-dev@gmail.com>`.
- Remote: `git@github.com:linnoff88-dev/videos-edit-curso.git`.
- Repo novo (clone com histórico do antigo `videos-edit`, que virou
  `videos-edit-cria`) — nêo confundir com aquele.

## Estrutura

- `curso/trilha1..4/` — o curso em si (formato-curso-v2, manifesto no `<head>`).
- `index.html` — landing do curso, na raiz (padrêo antigo de curso, nêo o
  padrêo `guia/` de projeto).
- `assets/learn.css` + `assets/learn.js` — camada de aprendizagem compartilhada.
- Download da skill (`.skill`) nêo fica mais aqui — os 3 botões de download
  apontam pro guia em `videos-edit-cria` (`https://linnoff88-dev.github.io/arckhe-videos-edit-curso/guia/`).

## Deploy = sempre via git

Publicar = `commit + push` no `origin`. GitHub Pages via Actions
(`build_type=workflow`, nêo legacy). Deploy automático — nêo cutucar
dashboard/status.
