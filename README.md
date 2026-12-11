# 0614 — Despliegue de Aplicaciones Web

## Despliegue seguro en capas con Docker Compose, proxy inverso HTTPS y servidor de aplicaciones

## 1. Descripción del proyecto

Este proyecto consiste en desplegar una aplicación web mediante una arquitectura basada en contenedores Docker, utilizando Docker Compose para gestionar los servicios.

La infraestructura separa el servidor de aplicaciones del proxy inverso, de forma que las peticiones externas se reciben a través de Nginx mediante HTTPS y se redirigen internamente al servidor Node.js con Express.

El objetivo es conseguir un despliegue organizado, seguro y reproducible, aplicando aislamiento de servicios, comunicaciones internas y configuración TLS.

### Tecnologías utilizadas

- Docker y Docker Compose.
- Node.js 20 Alpine.
- Express.
- Nginx 1.27 Alpine.
- OpenSSL.
- Git y GitHub.

## 2. Arquitectura del despliegue

El proyecto utiliza dos servicios principales:

### Servicio app

Servidor de aplicaciones desarrollado con Node.js y Express.

Características:

- Utiliza Node.js 20 Alpine.
- Escucha internamente en el puerto 3000.
- No publica directamente el puerto 3000 en el host.
- Dispone de una comprobación de salud mediante HEALTHCHECK.
- Ejecuta el proceso con el usuario no privilegiado `node`.
- Utiliza un sistema de archivos de solo lectura.
- Dispone de un directorio temporal `/tmp`.

### Servicio proxy

Servidor Nginx encargado de recibir las peticiones externas y actuar como proxy inverso.

Características:

- Utiliza Nginx 1.27 Alpine.
- Expone los puertos 80 y 443.
- Redirige las peticiones HTTP a HTTPS.
- Gestiona los certificados TLS.
- Reenvía las peticiones al servidor Node.js.
- Registra las peticiones y errores.
- Incorpora cabeceras de seguridad HTTP.

### Redes Docker

Se han configurado dos redes:

| Red | Función |
|---|---|
| `frontend_net` | Comunicación del proxy con el exterior. |
| `backend_net` | Comunicación interna entre Nginx y Node.js. |

La red `backend_net` utiliza `internal: true`, evitando que los servicios conectados a ella tengan acceso directo al exterior mediante esa red.

## 3. Estructura del proyecto

```text
lab-0614-despliegue/
│
├── app/
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
│
├── nginx/
│   ├── conf.d/
│   │   └── app.conf
│   │
│   └── certs/
│       ├── app.daw.local.crt
│       └── app.daw.local.key
│
├── logs/
│   └── nginx/
│
├── docker-compose.yml
├── generar-certificado.sh
├── .gitignore
└── README.md
```

**Importante:** los certificados generados son locales y de laboratorio. La clave privada `app.daw.local.key` no debe subirse al repositorio.

## 4. Configuración y despliegue

### 4.1. Requisitos previos

Para ejecutar el proyecto se necesita:

- Docker Desktop instalado y en ejecución.
- Docker Compose.
- Git Bash o una terminal compatible.
- OpenSSL para generar los certificados.

### 4.2. Generación del certificado HTTPS

Se utiliza un certificado autofirmado para realizar las pruebas en el entorno local.

Desde Git Bash, ejecutar:

```bash
MSYS_NO_PATHCONV=1 openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout nginx/certs/app.daw.local.key -out nginx/certs/app.daw.local.crt -subj "/CN=app.daw.local/O=DAW/OU=DAW0614" -addext "subjectAltName=DNS:app.daw.local,DNS:localhost,IP:127.0.0.1"
```

El prefijo `MSYS_NO_PATHCONV=1` evita que Git Bash transforme los parámetros que comienzan por `/` en rutas de Windows.

Comprobar que se han generado los dos archivos:

```bash
ls -l nginx/certs/
```

Deben aparecer:

- `app.daw.local.crt`
- `app.daw.local.key`

### 4.3. Construcción y arranque

Desde la carpeta raíz del proyecto:

```bash
docker compose up -d --build
```

Este comando construye la imagen de la aplicación y arranca los servicios en segundo plano.

Para consultar el estado:

```bash
docker compose ps
```

Para consultar los registros:

```bash
docker compose logs
```

Para consultar únicamente los registros de Nginx:

```bash
docker compose logs proxy
```

### 4.4. Acceso local

Las pruebas se realizan utilizando el dominio:

```text
app.daw.local
```

En el equipo del laboratorio no ha sido necesario modificar el archivo `hosts`. Para resolver el dominio local durante las pruebas se utiliza la opción `--resolve` de curl:

```bash
--resolve app.daw.local:443:127.0.0.1
```

Así se indica a curl que debe conectar con la dirección local `127.0.0.1` sin necesitar una entrada DNS o una modificación del archivo `hosts`.

## 5. Endpoints disponibles

La aplicación Express dispone de los siguientes endpoints:

| Método | Ruta | Función |
|---|---|---|
| GET | `/api/health` | Comprueba el estado del servidor. |
| GET | `/api/info` | Devuelve información del entorno y de la petición. |

### Endpoint de salud

```text
https://app.daw.local/api/health
```

Permite comprobar que el servidor está operativo.

### Endpoint de información

```text
https://app.daw.local/api/info
```

Devuelve información sobre el módulo, el entorno, el hostname y las cabeceras recibidas desde Nginx.

## 6. Pruebas de funcionamiento

Se han realizado seis pruebas para comprobar el funcionamiento de la infraestructura.

Las pruebas se han ejecutado desde Git Bash en Windows, utilizando Docker Desktop.

### Prueba 1. Comprobación del estado de la aplicación

**Objetivo:** comprobar que el servidor Node.js responde correctamente a través de HTTPS.

**Comando ejecutado:**

```bash
curl -k --resolve app.daw.local:443:127.0.0.1 https://app.daw.local/api/health
```

**Resultado obtenido:**

```json
{
  "status": "UP",
  "timestamp": "2026-12-11T07:23:58.876Z",
  "uptime": 39.680499933
}
```

**Resultado:** CORRECTO.

La aplicación responde correctamente y devuelve el estado `UP`, confirmando que el servidor está operativo.

### Prueba 2. Redirección de HTTP a HTTPS

**Objetivo:** comprobar que las peticiones HTTP se redirigen automáticamente a HTTPS.

**Comando ejecutado:**

```bash
curl -I --resolve app.daw.local:80:127.0.0.1 http://app.daw.local/
```

**Resultado obtenido:**

```text
HTTP/1.1 301 Moved Permanently
Server: nginx/1.27.5
Date: Fri, 11 Dec 2026 07:24:11 GMT
Content-Type: text/html
Content-Length: 169
Connection: keep-alive
Location: https://app.daw.local/
```

**Resultado:** CORRECTO.

Nginx responde con un código HTTP 301 y redirige la petición hacia la versión HTTPS del sitio.

### Prueba 3. Información de la aplicación y cabeceras del proxy

**Objetivo:** comprobar que Nginx transmite correctamente la información de la petición al servidor Node.js.

**Comando ejecutado:**

```bash
curl -k --resolve app.daw.local:443:127.0.0.1 https://app.daw.local/api/info
```

**Resultado obtenido:**

```json
{
  "modulo": "0614 - Despliegue de Aplicaciones Web",
  "entorno": "Laboratorio Integrador",
  "hostname": "bf774cda96f0",
  "protocolo_recibido": "https",
  "ip_cliente_propagada": "172.22.0.1",
  "headers": {
    "host": "app.daw.local",
    "x-forwarded-for": "172.22.0.1",
    "x-forwarded-proto": "https"
  }
}
```

**Resultado:** CORRECTO.

La aplicación recibe correctamente el protocolo HTTPS y las cabeceras reenviadas por Nginx, incluyendo `X-Forwarded-For` y `X-Forwarded-Proto`.

### Prueba 4. Comprobación de las cabeceras de seguridad

**Objetivo:** comprobar que Nginx incorpora cabeceras HTTP de seguridad en las respuestas HTTPS.

**Comando ejecutado:**

```bash
curl -k -I --resolve app.daw.local:443:127.0.0.1 https://app.daw.local/
```

**Resultado obtenido:**

```text
HTTP/1.1 404 Not Found
Server: nginx
Date: Fri, 11 Dec 2026 07:25:17 GMT
Content-Type: text/html; charset=utf-8
Content-Length: 140
Connection: keep-alive
Content-Security-Policy: default-src 'none'
X-Content-Type-Options: nosniff
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
```

**Resultado:** CORRECTO EN LA COMPROBACIÓN DE CABECERAS.

Se reciben las cabeceras de seguridad:

- `Strict-Transport-Security`: fuerza el uso de HTTPS durante el periodo indicado.
- `X-Content-Type-Options: nosniff`: evita la interpretación automática de tipos MIME.
- `X-Frame-Options: DENY`: impide que la página se cargue dentro de un iframe.

La respuesta HTTP 404 se debe a que la aplicación no dispone de una ruta raíz `/`. No impide comprobar las cabeceras de seguridad.

Se observa que `X-Content-Type-Options` aparece duplicada en la respuesta, aspecto pendiente de revisar en la configuración.

### Prueba 5. Comprobación del aislamiento del servidor de aplicaciones

**Objetivo:** comprobar que el servidor Node.js no es accesible directamente desde el host a través del puerto 3000.

**Comando ejecutado:**

```bash
curl --connect-timeout 3 http://localhost:3000/api/health
```

**Resultado obtenido:**

```text
curl: (7) Failed to connect to localhost:3000 after 2253 ms: Could not connect to server
```

**Resultado:** CORRECTO.

La conexión directa al puerto 3000 falla porque el servidor de aplicaciones no publica ese puerto en el host. Las peticiones externas deben pasar por Nginx, que actúa como proxy inverso.

### Prueba 6. Comprobación del estado de los contenedores

**Objetivo:** comprobar que los servicios están arrancados y que la aplicación supera su comprobación de salud.

**Comando ejecutado:**

```bash
docker compose ps
```

**Resultado obtenido:**

```text
NAME            IMAGE                     COMMAND                  SERVICE   CREATED         STATUS                   PORTS
daw0614_app     lab-0614-despliegue-app   "docker-entrypoint.s…"   app       3 minutes ago   Up 3 minutes (healthy)   3000/tcp
daw0614_proxy   nginx:1.27-alpine         "/docker-entrypoint.…"   proxy     3 minutes ago   Up 2 minutes             0.0.0.0:80->80/tcp, [::]:80->80/tcp, 0.0.0.0:443->443/tcp, [::]:443->443/tcp
```

**Resultado:** CORRECTO.

Los dos contenedores se encuentran activos:

- `daw0614_app`: estado `Up (healthy)`.
- `daw0614_proxy`: estado `Up`.

La aplicación mantiene su puerto 3000 interno y Nginx publica los puertos 80 y 443.

## 7. Seguridad aplicada

Durante el despliegue se han aplicado las siguientes medidas:

- Separación entre proxy inverso y servidor de aplicaciones.
- Aislamiento del backend mediante una red interna.
- Ausencia de publicación directa del puerto 3000.
- Uso de HTTPS mediante TLS.
- Redirección automática de HTTP a HTTPS.
- Certificados montados en modo de solo lectura.
- Ejecución de Node.js con un usuario no privilegiado.
- Sistema de archivos de solo lectura para la aplicación.
- Comprobación de salud del servicio.
- Cabeceras HTTP de seguridad.
- Protección de la clave privada mediante `.gitignore`.

### Consideraciones sobre los certificados

El certificado utilizado es autofirmado y está destinado exclusivamente al entorno de laboratorio.

En un entorno de producción se debería utilizar un certificado emitido por una autoridad de certificación reconocida y gestionar adecuadamente su renovación y almacenamiento.

## 8. Gestión del proyecto

### Arrancar los servicios

```bash
docker compose up -d
```

### Reconstruir y arrancar

```bash
docker compose up -d --build
```

### Consultar los contenedores

```bash
docker compose ps
```

### Consultar registros

```bash
docker compose logs -f
```

### Detener los servicios

```bash
docker compose down
```

### Validar la configuración de Nginx

```bash
docker compose exec proxy nginx -t
```

## 9. Conclusiones

La práctica ha permitido desplegar una aplicación web mediante una arquitectura de servicios separados utilizando Docker Compose.

Se ha configurado Nginx como proxy inverso, habilitando HTTPS y la redirección automática desde HTTP. También se ha configurado un servidor Node.js con Express, aislado en una red interna y sin exposición directa de su puerto al host.

Las seis pruebas realizadas han permitido comprobar el funcionamiento de los endpoints, la redirección HTTPS, las cabeceras de seguridad, el aislamiento de la aplicación y el estado de los contenedores.

El resultado final es un entorno de despliegue funcional que aplica principios de separación de responsabilidades, aislamiento de servicios y seguridad en las comunicaciones.

## 10. Estado final

| Elemento | Estado |
|---|---|
| Contenedor Node.js | Correcto |
| Contenedor Nginx | Correcto |
| Red interna backend | Configurada |
| Certificado HTTPS | Generado |
| Redirección HTTP a HTTPS | Correcta |
| Endpoint `/api/health` | Correcto |
| Endpoint `/api/info` | Correcto |
| Cabeceras de seguridad | Recibidas |
| Puerto 3000 no publicado | Correcto |
| Comprobación HEALTHCHECK | Correcta |

**Estado general del despliegue: FUNCIONAL.**