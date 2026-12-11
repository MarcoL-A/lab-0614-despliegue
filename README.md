# Explicación Técnica de la Arquitectura Desplegada (DAW 0614)

## 1. Arquitectura en Dos Capas
El proyecto implementa una infraestructura desacoplada mediante **Docker Compose** dividida en dos contenedores independientes para evitar que la lógica de negocio quede expuesta directamente a internet:

* **Capa de Entrada (`daw0614_proxy` - Nginx 1.27 Alpine):** Actúa como proxy inverso y es el **único** servicio con puertos publicados en la máquina anfitriona (`80` y `443`). Recibe todas las peticiones externas, fuerza el cifrado HTTPS, inyecta cabeceras de seguridad y redirige el tráfico válido hacia el backend.
* **Capa de Aplicación (`daw0614_app` - Node.js 20 Alpine + Express):** Ejecuta la API de diagnóstico (`/api/health` y `/api/info`). Está conectada exclusivamente a la red interna aislada (`backend_net` con `internal: true`) y no expone ningún puerto hacia el exterior, por lo que únicamente puede comunicarse con el contenedor de Nginx.

---

## 2. Medidas de Seguridad y Endurecimiento (*Hardening*)

### Cifrado TLS y Redirección Forzada
* **Certificado X.509 autofirmado:** Generado con OpenSSL (RSA 2048 bits, validez de 365 días) incorporando la extensión **SAN** (*Subject Alternative Name*) para `app.daw.local`, `localhost` y `127.0.0.1`.
* **Redirección 301:** Todo el tráfico recibido en texto claro por el puerto `80` es redirigido automáticamente mediante código `301 Moved Permanently` hacia `https://app.daw.local`.
* **Protocolos seguros:** Nginx restringe la negociación exclusivamente a `TLSv1.2` y `TLSv1.3` con cifrados robustos (`HIGH:!aNULL:!MD5`).

### Endurecimiento del Proxy Inverso (Nginx)
* `server_tokens off`: Oculta la versión exacta del servidor Nginx en las cabeceras de respuesta para evitar revelar información sobre posibles vulnerabilidades.
* **Cabeceras de seguridad HTTP (`always`):**
  * `Strict-Transport-Security`: Fuerza a los navegadores a utilizar siempre conexiones HTTPS durante un año (`max-age=31536000`).
  * `X-Content-Type-Options: nosniff`: Impide que el navegador interprete archivos con un tipo MIME distinto al declarado.
  * `X-Frame-Options: DENY`: Bloquea la incrustación de la aplicación dentro de elementos `<iframe>`, mitigando ataques de *clickjacking*.

### Endurecimiento del Servidor de Aplicaciones (Node.js)
* **Imagen minimalista:** Construida sobre `node:20-alpine` instalando únicamente dependencias de producción (`npm install --omit=dev`).
* **Principio de mínimo privilegio (`USER node`):** El proceso de Node.js se ejecuta bajo un usuario sin privilegios en lugar de `root`, reduciendo el impacto ante una posible intrusión.
* **Control de salud (`HEALTHCHECK`):** Docker verifica cada 10 segundos el estado del endpoint `/api/health`. Mediante `depends_on` con `condition: service_healthy`, Nginx espera a que el backend esté operativo antes de aceptar tráfico.

### Propagación de Identidad (`trust proxy`)
* Dado que el backend recibe las peticiones desde el proxy inverso y no directamente desde el cliente, Nginx reenvía los metadatos originales mediante las cabeceras `Host`, `X-Real-IP`, `X-Forwarded-For` y `X-Forwarded-Proto`.
* En Express, la directiva `app.set('trust proxy', 1)` permite leer estas cabeceras para registrar la IP real del cliente y reconocer que la conexión original se realizó bajo protocolo `https`.

---

## 3. Observabilidad e Higiene en Control de Versiones
* **Logs estructurados en JSON:** Nginx registra cada petición en `logs/nginx/app_access.json.log` mediante un formato JSON estricto (`escape=json`) que incluye métricas clave (`request_time`, `upstream_addr`, `upstream_status`), facilitando su ingesta directa en sistemas como Grafana Loki o ELK.
* **Seguridad en Git:** El repositorio en GitHub se estructuró mediante commits incrementales por fases y protegido con `.gitignore` para excluir la clave privada (`*.key`), los archivos de registro (`*.log`) y las dependencias (`node_modules/`).