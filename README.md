# Malla Interactiva — Ingeniería de Software ESAN

Sitio estático (un solo HTML) servido con nginx en un contenedor Docker.
Destino: **malla.isoftesan.dev**

## Construir y correr localmente

```bash
docker compose up -d --build
```

Luego abre http://localhost:8080

## Solo con Docker (sin compose)

```bash
docker build -t malla-isoftesan:latest .
docker run -d --name malla-isoftesan -p 8080:80 --restart unless-stopped malla-isoftesan:latest
```

## Actualizar el contenido

Edita `Malla_Interactiva_IngSoftware.html` y reconstruye:

```bash
docker compose up -d --build
```

## Despliegue en malla.isoftesan.dev

1. Apunta el registro DNS `malla.isoftesan.dev` (A/CNAME) al servidor.
2. Pon un reverse proxy con TLS (Traefik, nginx-proxy + acme, o Caddy) delante
   del contenedor. En `docker-compose.yml` hay labels de Traefik listas para
   descomentar.
3. Levanta el servicio: `docker compose up -d --build`.

El contenedor expone el puerto 80 internamente; el proxy termina el HTTPS.
