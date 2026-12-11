# Despliegue seguro por capas con Docker Compose

Laboratorio del módulo 0614, Despliegue de Aplicaciones Web. El entorno publica una API Express únicamente a través de un proxy Nginx con TLS, cabeceras de seguridad y logs JSON.

## Arquitectura

```text
Cliente ── HTTP :80 ──> Nginx ── 301 ──> HTTPS :443
                                      │
                                      └── backend_net (internal: true) ──> Node/Express :3000
```

`proxy` está conectado a `frontend_net` y `backend_net`; `app` solo pertenece a `backend_net`. El servicio `app` no publica puertos en el anfitrión. Nginx termina TLS y propaga Host, IP y protocolo al backend.

## Requisitos

- Docker Desktop o Docker Engine con Docker Compose v2.
- OpenSSL para generar el certificado local.
- `curl` para las verificaciones. En Windows se puede usar PowerShell con `curl.exe`.
- Para resolver el dominio en el anfitrión, añadir `127.0.0.1 app.daw.local` a `C:\Windows\System32\drivers\etc\hosts` (Windows) o `/etc/hosts` (Linux/macOS), como administrador.

## Certificado de laboratorio

Desde la raíz del proyecto, ejecuta OpenSSL en Bash, Git Bash o WSL:

```sh
mkdir -p nginx/certs
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout nginx/certs/app.daw.local.key \
  -out nginx/certs/app.daw.local.crt \
  -subj "/CN=app.daw.local/O=DAW/OU=DAW0614" \
  -addext "subjectAltName=DNS:app.daw.local,DNS:localhost,IP:127.0.0.1"
```

En PowerShell, crea antes el directorio con `New-Item -ItemType Directory -Force nginx/certs` y ejecuta el mismo comando `openssl req` en una sola línea. La clave `nginx/certs/app.daw.local.key` está excluida por `.gitignore`; no la añadas al repositorio. El certificado es autofirmado y solo sirve para el laboratorio, por lo que `curl` requiere `-k` en las pruebas HTTPS.

Si OpenSSL no está instalado en Windows, puedes generar el certificado y su clave con Docker Desktop:

```powershell
New-Item -ItemType Directory -Force nginx/certs | Out-Null
docker run --rm -v "${PWD}/nginx/certs:/certs" alpine/openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /certs/app.daw.local.key -out /certs/app.daw.local.crt -subj "/CN=app.daw.local/O=DAW/OU=DAW0614" -addext "subjectAltName=DNS:app.daw.local,DNS:localhost,IP:127.0.0.1"
```
## Despliegue

```sh
docker compose up -d --build
docker compose ps
```

La imagen Node ejecuta Express como el usuario sin privilegios `node`. Su healthcheck consulta `/api/health`; Compose espera a que esté saludable antes de iniciar el proxy. Nginx redirige HTTP a HTTPS y escribe el access log JSON en `logs/nginx/app_access.json.log`.

## Verificaciones y evidencias

Ejecuta estos comandos desde la raíz después de generar el certificado y levantar Compose. Las salidas reales dependen del equipo, la versión de Docker y la hora; guarda aquí las salidas obtenidas al ejecutar el laboratorio antes de entregarlo.

| ID | Prueba | Comando | Qué comprobar |
|---|---|---|---|
| 1 | Estado y salud | `docker compose up -d --build` y `docker compose ps` | `daw0614_app` en `Up (healthy)` y `daw0614_proxy` en `Up`, con puertos anfitrión 80 y 443. |
| 2 | Redirección HTTP | `curl -I --resolve app.daw.local:80:127.0.0.1 http://app.daw.local/api/health` | Estado 301 y `Location: https://app.daw.local/api/health`. |
| 3 | TLS y cabeceras | `curl -kIv --resolve app.daw.local:443:127.0.0.1 https://app.daw.local/api/health` | Handshake TLS 1.2/1.3, respuesta 200 y cabeceras HSTS, `nosniff` y `DENY`. `-k` acepta el certificado autofirmado. |
| 4 | Cabeceras del proxy | `curl -ks --resolve app.daw.local:443:127.0.0.1 https://app.daw.local/api/info` | JSON con `protocolo_recibido: "https"`, `x-real-ip`, `x-forwarded-for` y `x-forwarded-proto: "https"`. |
| 5 | Aislamiento y usuario | `curl -I --max-time 3 http://127.0.0.1:3000/api/health` y `docker exec daw0614_app whoami` | La conexión al puerto 3000 del anfitrión falla y `whoami` devuelve `node`. En PowerShell la conexión fallida puede mostrar un error de `curl.exe`; es el resultado esperado. |
| 6 | Logs JSON | `docker compose exec proxy sh -c 'tail -n 5 /var/log/nginx/app_access.json.log'` | Cada línea es JSON válido con estado, latencia y metadatos del upstream. Genera primero tráfico con las pruebas 2–4. |

### Resultados reales de ejecución (11-12-2026)

Las pruebas se realizaron en Windows con Docker Compose y `curl.exe`. El certificado es autofirmado, por eso las solicitudes HTTPS usan `-k`.

| ID | Resultado observado |
|---|---|
| 1. Estado y salud | `daw0614_app`: `Up 4 minutes (healthy)`, puerto interno `3000/tcp` sin publicar. `daw0614_proxy`: `Up 25 seconds`, publica `80:80` y `443:443`. |
| 2. Redirección HTTP | `curl.exe -I --resolve app.daw.local:80:127.0.0.1 http://app.daw.local/api/health` devolvió `HTTP/1.1 301 Moved Permanently` y `Location: https://app.daw.local/api/health`. |
| 3. HTTPS y cabeceras | `curl.exe -k -i --resolve app.daw.local:443:127.0.0.1 https://app.daw.local/api/health` devolvió `HTTP/1.1 200 OK`, JSON con `"status":"UP"`, y `Strict-Transport-Security`, `X-Content-Type-Options: nosniff` y `X-Frame-Options: DENY`. `curl.exe -kIv` devolvió `HTTP/1.1 200 OK`. La prueba con `openssl s_client` confirmó `Protocol version: TLSv1.3`, `TLS_AES_256_GCM_SHA384` y el certificado para `app.daw.local`; `verify error:num=18:self-signed certificate` es esperado para este certificado de laboratorio. La comprobación con curl de Alpine y `--http2` devolvió `HTTP version: 2`, confirmando HTTP/2. |
| 4. Cabeceras del proxy | La solicitud posterior a la reconstrucción devolvió `"protocolo_recibido":"https"`, `"host":"app.daw.local"`, `"x-real-ip":"172.22.0.1"`, `"x-forwarded-for":"172.22.0.1"` y `"x-forwarded-proto":"https"`. |
| 5. Aislamiento y usuario | `docker exec daw0614_app whoami` devolvió `node`. `curl.exe -I --max-time 3 http://127.0.0.1:3000/api/health` falló con error 7 (conexión rechazada), como se espera al no publicar el puerto. |
| 6. Logs JSON | `docker compose exec proxy ... tail -n 5 ...` mostró solicitudes `/api/health` y `/api/info` con estado `200`, `request_time`, `upstream_addr`, `upstream_response_time` y `upstream_status`. El parseo local con Python validó las 5 líneas disponibles de `logs/nginx/app_access.json.log`: `JSON válido: 5 líneas parseadas`. |

### Verificaciones adicionales y cierre de evidencias

El certificado `nginx/certs/app.daw.local.crt` se inspeccionó localmente con Windows: clave pública RSA de 2048 bits; SAN `DNS:app.daw.local`, `DNS:localhost`, `IP:127.0.0.1`; vigencia del 11-12-2026 al 11-12-2027 (365 días). La clave privada no se muestra ni se incluye en el repositorio.

La negociación TLS 1.3 y HTTP/2 están verificadas. La comprobación con curl de Alpine devolvió `HTTP version: 2`:

```powershell
docker run --rm --add-host=host.docker.internal:host-gateway alpine:3.20 sh -c "apk add --no-cache curl >/dev/null && curl -k --http2 --connect-to app.daw.local:443:host.docker.internal:443 -sS -o /dev/null -w 'HTTP version: %{http_version}\n' https://app.daw.local/api/health"
```


La respuesta real posterior a la reconstrucción confirma que `/api/info` propaga `Host`, `X-Real-IP`, `X-Forwarded-For` y `X-Forwarded-Proto`.

Los logs JSON incluyen marcas temporales, estado, latencia y metadatos del upstream, útiles para filtrar y correlacionar solicitudes en Loki o ELK; `error.log` queda separado para diagnosticar fallos de Nginx. Comprueba el parseo después de generar tráfico:

```powershell
python -c "import json,pathlib; p=pathlib.Path('logs/nginx/app_access.json.log'); lines=p.read_text(encoding='utf-8').splitlines(); [json.loads(x) for x in lines]; print(f'JSON válido: {len(lines)} líneas parseadas')"
```
## Endurecimiento aplicado

- Solo Nginx publica `80:80` y `443:443`; Node no tiene `ports`.
- `backend_net` usa `internal: true`; los montajes de configuración y certificados son de solo lectura.
- Nginx limita TLS a 1.2 y 1.3, oculta la versión del servidor, redirige HTTP con 301 y añade HSTS, `X-Content-Type-Options` y `X-Frame-Options`.
- El backend usa `trust proxy` para interpretar las cabeceras que inyecta el proxy y tiene healthcheck propio.
- Los logs de acceso usan `escape=json` y registran latencia y datos del upstream; el error log se mantiene separado.
- `.gitignore` excluye la clave privada, los logs y las dependencias generadas.

## Paso a producción

1. Sustituye el certificado autofirmado por un certificado válido emitido y renovado automáticamente, por ejemplo con Let's Encrypt y Certbot.
2. Gestiona claves y otros secretos con Docker Secrets o un gestor como Vault; limita permisos y establece rotación.
3. Envía los logs JSON a Loki o ELK mediante un agente de recolección, con retención, alertas y control de acceso.
4. Revisa las políticas TLS, HSTS y cabeceras según el dominio y los servicios que se publiquen; añade límites de recursos, monitorización y copias de seguridad.

## Estructura

```text
.
|-- .gitignore
|-- docker-compose.yml
|-- README.md
|-- app/
|   |-- Dockerfile
|   |-- package.json
|   `-- server.js
|-- docs/
|   `-- DespliegueSeguroCapasDocker.md
|-- nginx/
|   |-- certs/
|   |   |-- app.daw.local.crt
|   |   `-- app.daw.local.key  (solo local; excluida de Git)
|   `-- conf.d/app.conf
`-- logs/nginx/  (logs locales; excluidos de Git)
```
