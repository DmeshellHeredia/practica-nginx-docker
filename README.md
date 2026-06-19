# Práctica 6 - Servidor web Nginx con Docker Compose

Servidor web Nginx levantado con Docker Compose que sirve una página estática
desde un volumen montado en el contenedor.

## Estructura del proyecto

```text
practica-nginx-docker/
├── src/
│   └── index.html        # Página que sirve Nginx
├── docs/
│   ├── docker-ps.png     # Captura: contenedor en ejecución
│   └── navegador.png     # Captura: página en el navegador
├── docker-compose.yml    # Definición del servicio
└── README.md
```

## Cómo funciona

El `docker-compose.yml` define un servicio `nginx` a partir de la imagen
`nginx:latest`. La carpeta local `src/` se monta como volumen dentro del
contenedor en `/usr/share/nginx/html`, que es la ruta por defecto desde donde
Nginx sirve los archivos. El puerto 80 del contenedor se publica en el 8080 de
la máquina.

## Cómo ejecutarlo

Desde la raíz del proyecto:

```bash
docker compose up -d
```

Comprobar que el contenedor está corriendo:

```bash
docker ps
```

Debe aparecer el contenedor `practica-nginx` con el puerto `0.0.0.0:8080->80/tcp`.

Luego abrir en el navegador:

```text
http://localhost:8080
```

Se muestra el mensaje "Hola mundo desde Nginx con Docker Compose".

## Cómo detenerlo

```bash
docker compose down
```

## Evidencia

Contenedor en ejecución (`docker ps`):

![docker ps mostrando el contenedor practica-nginx](docs/docker-ps.png)

Página servida en el navegador (`http://localhost:8080`):

![Página Hola mundo en el navegador](docs/navegador.png)

## Notas

- Al ser un volumen, si edito `src/index.html` los cambios se ven al recargar
  el navegador, sin reconstruir el contenedor.
