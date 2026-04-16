# 🎬 Cinema Cluster: Docker Load Balanced Infrastructure

Una infraestructura moderna y escalable de contenedores Docker que implementa un sistema de cine dinámico con balanceo de carga real y aceleración por caché.

## 🏗️ Arquitectura del Proyecto

El proyecto utiliza una arquitectura de **Proxy Inverso** diseñada para alta disponibilidad y rendimiento:

*   **Nginx (Load Balancer & Cache)**: Actúa como punto de entrada único. Distribuye el tráfico y almacena en caché archivos estáticos para acelerar la carga.
*   **Backend Workers (2x Apache)**: Dos servidores Apache independientes que sirven el mismo contenido a través de un volumen compartido.
*   **Shared Volume**: Directorio `/html` montado en ambos servidores para asegurar la consistencia del contenido.

```mermaid
graph TD
    User((Usuario)) -->|Port 8030| Nginx[Nginx Proxy]
    subgraph Cluster
        Nginx -->|Balanceo| A1[Apache 1]
        Nginx -->|Balanceo| A2[Apache 2]
    end
    A1 --- Vol[(Volumen HTML)]
    A2 --- Vol
```

## 🚀 Requisitos Previos

Asegúrate de tener instalados:
*   [Docker Desktop](https://www.docker.com/products/docker-desktop/)
*   [Docker Compose](https://docs.docker.com/compose/install/)

## 🛠️ Instalación y Uso

1. **Clonar el repositorio**:
   ```bash
   git clone <url-del-repositorio>
   cd dockervie
   ```

2. **Levantar la infraestructura**:
   ```powershell
   docker compose up -d
   ```

3. **Acceder a la aplicación**:
   Abre tu navegador en [http://localhost:8030](http://localhost:8030).

## ✨ Características Principales

*   **Balanceo de Carga**: Configuración `round-robin` que reparte las peticiones entre los nodos Apache.
*   **Caché Avanzada**: Sistema de caché en Nginx con TTL configurable. Incluye un distintivo visual (Badge) en la web que muestra el estado de la caché (`HIT`, `MISS`, `EXPIRED`) en tiempo real.
*   **Diseño Moderno**: Interfaz premium estilo "Glassmorphism" con temática de cine, posters generados por IA y trailers integrados.
*   **Cache Bypass**: Soporte para forzar la actualización de contenido mediante `Ctrl + F5` gracias a la directiva `proxy_cache_bypass`.

## ⚙️ Configuración Técnica

*   **Puerto Externo**: `8030`
*   **Configuración de Nginx**: Ubicada en `./nginx/nginx.conf`. Incluye logs personalizados con la dirección del servidor backend (`upstream_addr`).
*   **Volumen de Datos**: Carpeta `./html` vinculada a `/usr/local/apache2/htdocs/`.

---

Generado con ❤️ para un entorno Docker eficiente.
