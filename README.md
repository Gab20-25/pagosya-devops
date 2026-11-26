# PagosYA API: reto de GitHub Actions

Este repositorio retoma el Laboratorio 15 (DevOps, "el despliegue del viernes") y
automatiza el despliegue de la API de PagosYA con GitHub Actions. Cada push a
`main` construye la imagen con el hash del commit, la levanta en el runner, hace un
smoke test en `localhost:8080` y publica la imagen en GitHub Container Registry
(GHCR) **solo si el smoke pasó**.

| Archivo | Qué es |
|---------|--------|
| `app/app.py` | API: `/` responde `PagosYA api <versión>`, `/health` responde `ok` |
| `app/Dockerfile` | Hornea la versión en `/app/VERSION` con `ARG APP_VERSION` |
| `compose.yml` | Publica `8080 → 8000` (DNAT); la imagen se elige con `IMAGE` y `TAG` |
| `deploy.sh` | Pipeline local del paso 11 (registry `localhost:5000` + rollback) |
| `.github/workflows/deploy.yml` | Pipeline del reto en GitHub Actions |

## Ejecuciones

- ✅ En verde: `<pega aquí el enlace a la ejecución verde>`
- ❌ En rojo: `<pega aquí el enlace a la ejecución roja>`

## Explicación de cada TODO

1. **Evento y rama:** `on: push` con `branches: [main]` (más `workflow_dispatch` para relanzar a mano), y `concurrency` con `cancel-in-progress: false` para que dos despliegues nunca corran a la vez: el segundo espera en cola en vez de cortar uno a medias.
2. **Login en el registry:** `docker/login-action@v3` contra `ghcr.io` con `${{ github.actor }}` y `${{ secrets.GITHUB_TOKEN }}`, un secreto que GitHub crea en cada ejecución y oculta en los logs, así que nada sensible queda escrito en el `.yml` (`permissions: packages: write` le da permiso de subir imágenes).
3. **Construir con el tag del commit:** `${GITHUB_SHA::7}` recorta el hash a 7 caracteres (como `git rev-parse --short HEAD`), se guarda en `$GITHUB_ENV` y se usa en `docker build --build-arg APP_VERSION="$TAG"`, que hornea la versión en `/app/VERSION`.
4. **Arrancar y smoke test:** `docker compose up -d` publica `8080 → 8000` (DNAT) en el runner, y un bucle de hasta 30 `curl -fsS localhost:8080/` exige la respuesta exacta `PagosYA api <TAG>`; si no llega, imprime `ps`, `port` y logs y termina con `exit 1`.
5. **Publicar solo si el smoke pasó:** los pasos corren en orden y un `exit 1` detiene el job, así que `docker push` (y la etiqueta `last-good`) solo se ejecuta tras un smoke verde; si falla, la imagen no se publica y el commit queda marcado en rojo.

## Cómo provoqué la ejecución en rojo

Igual que el paso 8 del laboratorio: cambié el puerto interno de la app.

```bash
sed -i 's/8000/9000/' app/app.py
git commit -am "rompo el puerto interno"
git push
```

El contenedor arranca (`Up`), pero el DNAT sigue apuntando a `8000` y la app
escucha en `9000`: el kernel responde con `RST`, `curl` falla, el smoke termina en
`exit 1`, la imagen **no se publica** y el job queda en rojo. Es un problema de
**puerto**, no de ruta ni de DNS. Después lo arreglé con `git revert HEAD` y
`git push`, y el pipeline volvió a verde.
