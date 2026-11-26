# PagosYA API: reto de GitHub Actions

Este repositorio retoma el Laboratorio 15 (DevOps, "el despliegue del viernes") y
automatiza el despliegue de la API de PagosYA con GitHub Actions. Cada push a
`main` construye la imagen con el hash del commit, la levanta en el runner, hace un
smoke test en `localhost:8080` y publica la imagen en GitHub Container Registry
(GHCR) **solo si el smoke pasó**.

| Archivo | Qué es |
|---------|--------|
| `app/app.py` | API: `/` responde `PagosYA api <versión>`, `/health` responde `ok` |
| `app/Dockerfile` | Graba la versión dentro de la imagen, en `/app/VERSION`, con `ARG APP_VERSION` |
| `compose.yml` | Publica `8080 → 8000` (DNAT); la imagen se elige con `IMAGE` y `TAG` |
| `deploy.sh` | Pipeline local del paso 11 (registry `localhost:5000` + rollback) |
| `.github/workflows/deploy.yml` | Pipeline del reto en GitHub Actions |

## Ejecuciones

| # | Commit | Cambio | Resultado | Enlace |
|---|--------|--------|-----------|--------|
| 1 | `74b0845` | Primer despliegue | ✅ Smoke OK, imagen publicada | [ejecución #1](https://github.com/Gab20-25/pagosya-devops/actions/runs/45903504918) |
| 2 | `46ab388` | Puerto interno cambiado a 9000 | ❌ Smoke falló, imagen **no** publicada | [ejecución #2](https://github.com/Gab20-25/pagosya-devops/actions/runs/45904513665) |
| 3 | `6708e9a` | Puerto interno restaurado a 8000 | ✅ Smoke OK, imagen publicada como `last-good` | [ejecución #3](https://github.com/Gab20-25/pagosya-devops/actions/runs/45904854494) |

En el [paquete `pagosya-api`](https://github.com/Gab20-25/pagosya-devops/pkgs/container/pagosya-api) solo aparecen `74b0845` y `6708e9a` (más `last-good`): la imagen rota `46ab388` nunca llegó al registry.

## Explicación de cada TODO

1. **Evento y rama:** `on: push` con `branches: [main]` (más `workflow_dispatch` para relanzar a mano), y `concurrency` con `cancel-in-progress: false` para que dos despliegues nunca corran a la vez: el segundo espera en cola en vez de cortar uno a medias.
2. **Login en el registry:** `docker/login-action@v3` contra `ghcr.io` con `${{ github.actor }}` y `${{ secrets.GITHUB_TOKEN }}`, un secreto que GitHub crea en cada ejecución y oculta en los logs, así que nada sensible queda escrito en el `.yml` (`permissions: packages: write` le da permiso de subir imágenes).
3. **Construir con el tag del commit:** `${GITHUB_SHA::7}` recorta el hash a 7 caracteres (como `git rev-parse --short HEAD`), se guarda en `$GITHUB_ENV` y se usa en `docker build --build-arg APP_VERSION="$TAG"`, que deja la versión grabada dentro de la imagen, en `/app/VERSION`.
4. **Arrancar y smoke test:** `docker compose up -d` publica `8080 → 8000` (DNAT) en el runner, y un bucle de hasta 30 `curl -fsS localhost:8080/` exige la respuesta exacta `PagosYA api <TAG>`; si no llega, imprime `ps`, `port` y logs y termina con `exit 1`.
5. **Publicar solo si el smoke pasó:** los pasos corren en orden y un `exit 1` detiene el job, así que `docker push` (y la etiqueta `last-good`) solo se ejecuta tras un smoke verde; si falla, la imagen no se publica y el commit queda marcado en rojo.

## Cómo provoqué la ejecución en rojo

Igual que el paso 8 del laboratorio: edité `app/app.py` desde GitHub y cambié el puerto
interno de `8000` a `9000` (commit `46ab388`).

El contenedor arranca (`Up`), pero el DNAT sigue apuntando a `8000` y la app
escucha en `9000`. La salida del smoke lo muestra: `docker port` responde
`8000/tcp -> 0.0.0.0:8080`, mientras nadie escucha en `8000` dentro del contenedor.
El kernel responde con `RST`, `curl` falla los 30 intentos, el smoke termina en
`exit 1`, la imagen **no se publica** y el job queda en rojo. Es un problema de
**puerto**, no de ruta ni de DNS.

Después volví a poner `8000` (commit `6708e9a`) y el pipeline volvió a verde.
