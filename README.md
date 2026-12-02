# SendTrack_ApiGateway

Kong es la entrada HTTP y WebSocket de SendTrack. La configuración de rutas se comparte entre local y producción en `kong.yaml`. Kong funciona en modo DB-less y carga el archivo al arrancar. La API y la interfaz de administración están desactivadas.

```text
Local       Flutter / navegador ── HTTP :8080 ──► Kong :8000
Producción  Flutter / navegador ─ HTTPS :443 ──► Kong :8443
                                                   │
                          red Docker sendtrack-gateway
                                      ├── odoo:8069
                                      └── delivery-route-planner:8000
```

## Red y destinos

Crea una vez la red externa en cada máquina. Este Compose solo arranca Kong.

```bash
docker network create sendtrack-gateway
```

Conecta los contenedores de los backends a esa red con los alias indicados. Para una prueba con contenedores existentes:

```bash
docker network connect --alias odoo sendtrack-gateway NOMBRE_CONTENEDOR_ODOO
docker network connect --alias delivery-route-planner sendtrack-gateway NOMBRE_CONTENEDOR_FASTAPI
```

Para que la conexión sobreviva a la recreación de los contenedores, declara la red externa y los alias en sus despliegues. Odoo debe escuchar en el puerto interno `8069` y FastAPI en el `8000`, en una interfaz accesible desde la red del contenedor. La demo de FastAPI que arranca directamente en el anfitrión con `127.0.0.1` requiere desplegar FastAPI como contenedor para usar estos alias.

**Para que pasar por Kong sea obligatorio**, despliega los backends sin publicar sus puertos en el anfitrión y configura las apps para apuntar a Kong. El Compose actual de Odoo publica el puerto 8069. Hay que retirar ese mapeo en su despliegue. Mantén las bases de datos en las redes privadas de sus servicios.

## Local

Requiere Docker Compose v2.24.4 o posterior para usar ambos modos.

```bash
docker compose config --quiet
docker compose run --rm --no-deps kong kong config parse /config/kong.yaml
docker compose up -d --wait
```

Usa `http://127.0.0.1:8080`. Puedes cambiar el puerto con `KONG_HTTP_PORT`. La interfaz de loopback permite el acceso desde el mismo equipo. Para clientes de otros dispositivos hace falta publicar en una interfaz alcanzable.

## Producción

Apunta el DNS del dominio a la máquina y habilita TCP 443. Proporciona un directorio con los archivos PEM `fullchain.pem` y `privkey.pem`, legibles por el usuario de Kong dentro del contenedor. Emite y renueva esos certificados con el mecanismo de TLS de vuestro despliegue. Tras renovarlos, reinicia Kong para que los vuelva a leer.

```bash
export KONG_TLS_DIR=/ruta/absoluta/certificados
docker compose -f docker-compose.yaml -f docker-compose.prod.yaml config --quiet
docker compose -f docker-compose.yaml -f docker-compose.prod.yaml up -d --wait
```

Producción sustituye el puerto local por `443` y termina TLS en Kong. Los clientes usan `https://<dominio>` y `wss://<dominio>`. Los destinos HTTP se alcanzan por la red compartida.

## Rutas y comprobaciones

| Petición a Kong | Petición al servicio |
| --- | --- |
| `POST /api/auth/login` | Odoo, `POST /api/auth/login` |
| `GET /api/shipments/me` | Odoo, `GET /api/shipments/me` |
| `GET /api/docs` | Odoo, `GET /api/docs` |
| `GET /delivery-route-planner/health` | FastAPI, `GET /health` |
| `WS /delivery-route-planner/ws?token=…` | FastAPI, `WS /ws?token=…` |

```bash
curl -i http://127.0.0.1:8080/delivery-route-planner/health
curl -i http://127.0.0.1:8080/api/openapi.json
```

La salud del contenedor comprueba Kong. Estas peticiones comprueban además la conexión con cada backend. La autenticación y los permisos siguen en Odoo y FastAPI. Si el frontend web se sirve desde otro origen, configura CORS para los orígenes permitidos.

## Añadir un microservicio

1. Conecta su contenedor a la red compartida con un alias único.
2. Añade un bloque en `services` dentro de `kong.yaml` con su URL interna. Asigna un prefijo exclusivo, como `~/shipping-pricing(?:/|$)`. Usa `strip_path: true` si la API interna espera el resto de la URL sin el prefijo.
3. Valida con `kong config parse`, reinicia Kong con los archivos Compose del entorno y comprueba la ruta nueva y las existentes.

Si despliegas varias réplicas de Kong en modo DB-less, entrega el mismo archivo a cada réplica. Kafka se conecta por su red interna de eventos.

[Modo DB-less](https://developer.konghq.com/gateway/db-less-mode/) · [Rutas de Kong](https://developer.konghq.com/gateway/entities/route/)
