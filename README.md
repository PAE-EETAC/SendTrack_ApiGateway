# SendTrack_ApiGateway

Kong Gateway es el punto de entrada HTTP y WebSocket de SendTrack. La configuración de servicios y rutas se versiona en `kong.yaml`. Kong funciona en modo DB-less y carga ese archivo al arrancar. Docker Compose levanta solo Kong.

## Arranque local

Requisitos: Docker Engine o Docker Desktop y Docker Compose v2 o posterior.

```bash
docker compose config --quiet
docker compose run --rm --no-deps kong kong config parse /config/kong.yaml
docker compose up -d --wait
```

El proxy escucha en `http://127.0.0.1:8080`. La interfaz y la API de administración están desactivadas.

| Petición a Kong | Petición al servicio |
| --- | --- |
| `GET /api/shipments/me` | Odoo, `GET /api/shipments/me` |
| `POST /api/auth/login` | Odoo, `POST /api/auth/login` |
| `GET /api/docs` | Odoo, `GET /api/docs` |
| `GET /delivery-route-planner/health` | FastAPI, `GET /health` |
| `WS /delivery-route-planner/ws?token=…` | FastAPI, `WS /ws?token=…` |

Los destinos de desarrollo son `host.docker.internal:8069` para Odoo y `host.docker.internal:8000` para FastAPI. Arranca esos servicios por separado cuando quieras probar sus rutas. En Linux con Docker Engine, deben escuchar en una dirección accesible desde el puente de Docker. El script de demo del planificador escucha en `127.0.0.1`. Para probarlo a través de Kong, arranca FastAPI desde su directorio `backend`, en su entorno habitual, con `uvicorn app.main:aplicacion --host 0.0.0.0 --port 8000`. Este comando escucha en todas las interfaces del host.

```bash
curl -i http://127.0.0.1:8080/delivery-route-planner/health
curl -i http://127.0.0.1:8080/api/openapi.json
```

Si un destino está caído o inaccesible, sus peticiones fallarán de forma independiente. Las comprobaciones de salud de Compose verifican el proceso de Kong. Los comandos anteriores comprueban además la conexión con cada servicio.

## Añadir un microservicio

1. Añade un bloque en `services` dentro de `kong.yaml`. Usa un nombre único y una URL interna alcanzable desde Kong.
2. Asigna un prefijo exclusivo y acótalo a un segmento completo, como `~^/shipping-pricing(?:/|$)`. Usa `strip_path: true` si la API interna espera el resto de la URL sin el prefijo. Odoo conserva sus rutas `/api/…` por compatibilidad con el portal.
3. Ejecuta `kong config parse` con el comando de arriba. Aplica la configuración local con `docker compose restart kong` y comprueba la ruta nueva y las existentes.

Para desplegar servicios en proyectos Compose independientes, conecta Kong y los servicios HTTP publicados por el gateway a una red Docker externa compartida y usa alias DNS únicos como destinos. En Kubernetes, usa los nombres DNS de los Services. Si hay varias réplicas de Kong en modo DB-less, entrega la misma configuración a cada réplica. El reinicio local de una instancia interrumpe brevemente el tráfico.

La autenticación y los permisos siguen en Odoo y en FastAPI. Kong reenvía las peticiones a esos servicios con sus contratos actuales. Si los frontends web pasan a usar el gateway desde otro origen, configura CORS según los orígenes permitidos en ese despliegue. Kafka queda en la red interna para eventos entre servicios. El backend de clientes con MariaDB, tarifas y pagos pueden obtener rutas propias conforme se integren.

[Modo DB-less](https://developer.konghq.com/gateway/db-less-mode/) · [Servicios y rutas de Kong](https://developer.konghq.com/gateway/entities/route/)
