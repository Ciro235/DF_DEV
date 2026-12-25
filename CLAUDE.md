# readytoprod

Web publicada en https://readytoprod.pages.dev/ (Cloudflare Pages, proyecto `readytoprod`).

## Regla de trabajo

Todo cambio termina con commit y push a GitHub. No dejar trabajo sin subir.

## Cómo trabajar

- Las páginas HTML se generan con `scripts/build.py`: los textos se cambian ahí, no en el HTML.
- Los proyectos mostrados salen de la lista `PROJECTS` de ese mismo archivo.
- Comprobaciones: `npm run build`, `npm run assets`, `npm run check`, `npm test`. Detalles en `README.md`.
- Subir a GitHub no publica la web. Publicar es un paso aparte (`scripts/deploy.sh`, va directo a producción): hacerlo solo cuando se pida.
- El repositorio es público: nada de credenciales ni datos de clientes.
