# 1. Manual de instalación

Este capítulo describe cómo iniciar la aplicación desarrollada “Super Asgard-V”. La aplicación está disponible en <https://jmarquezt.github.io/super-asgard-v/>. Si se desea hacer una instalación local, se proporcionan dos posibilidades: instalación nativa en el servidor o equipo elegidos e instalación utilizando un contenedor Docker. Ambos caminos producen el mismo resultado, la aplicación servida a través de un servidor web y accesible por el navegador.

## 1.1 Requisitos previos

- **Git**, para clonar el repositorio.
- **Node.js 22** y **npm** (incluido en Node.js); necesarios para la instalación nativa.
- **Docker Engine** y el plugin **Docker Compose** (`docker compose`); necesarios para la instalación con contenedores. No hace falta tener Node.js instalado en el sistema anfitrión en este caso: la imagen de Docker proporcionada ya lo incluye.
- Un navegador web moderno (Chrome, Firefox, Edge) con JavaScript habilitado.

## 1.2 Instalación nativa en Linux

Se exponen los pasos necesarios para realizar la instalación en un sistema Linux o en Windows usando el subsistema de Windows para Linux (WSL).

### 1.2.1 Obtener el código fuente

El Listado 1.1 presenta los comandos necesarios para descargar el código fuente de la aplicación en la carpeta deseada.

```bash
cd /carpeta-deseada
git clone https://github.com/jmarquezt/super-asgard-v.git super-asgard-v
cd super-asgard-v
```
*Listado 1.1: Comandos para obtener el código fuente.*

### 1.2.2 Instalar dependencias

Se recomienda utilizar `npm ci` en lugar de `npm install`: instala exactamente las versiones fijadas en `package-lock.json`, garantizando una instalación reproducible (es el mismo comando que usan el despliegue automático con GitHub Actions y el desarrollo). El Listado 1.2 presenta el comando necesario para descargar e instalar las dependencias del proyecto.

```bash
npm ci
```
*Listado 1.2: Comando para instalar las dependencias.*

### 1.2.3 Ejecutar en modo desarrollo

El comando `npm start` levanta un servidor de desarrollo con recarga automática al modificar el código fuente. El Listado 1.3 presenta el comando necesario para ejecutar la aplicación en modo desarrollo.

```bash
npm start
```
*Listado 1.3: Comando para levantar el servidor de desarrollo.*

La aplicación es accesible desde el navegador en <http://localhost:4200>.

### 1.2.4 Generar la build de producción

```bash
npm run build
```
*Listado 1.4: Comando para compilar la aplicación en modo producción.*

El comando del Listado 1.4 genera los ficheros estáticos compilados y optimizados en `dist/super-asgard-v/browser/`. Al tratarse de una aplicación estática (sin backend), cualquier servidor web puede publicarlos; por ejemplo, `http-server` (paquete de npm, se instala una sola vez con `npm install -g http-server`) o servidores como Nginx o Apache:

```bash
http-server dist/super-asgard-v/browser -p 8080
```
*Listado 1.5: Comando para iniciar un servidor web.*

Usando `http-server` como se muestra en el Listado 1.5, la aplicación es accesible desde el navegador en <http://localhost:8080>.

### 1.2.5 Ejecutar la suite de pruebas (opcional)

El Listado 1.6 presenta los comandos que hay que ejecutar para lanzar la suite de pruebas deseada.

```bash
npm test               # suite completa
npm run coverage       # suite completa + informe de cobertura
npm run test:unit      # solo pruebas unitarias
npm run test:integration  # solo pruebas de integración de componentes
npm run test:functional   # solo pruebas funcionales (programas ASG completos)
```
*Listado 1.6: Comandos para ejecutar la suite de pruebas.*

## 1.3 Instalación con Docker

El repositorio incluye un `Dockerfile` multi-etapa y un `docker-compose.yml` en su raíz, pensados para desplegar la aplicación sin necesidad de tener instaladas las dependencias en la máquina anfitriona.

### 1.3.1 Cómo está construida la imagen

El `Dockerfile` define dos etapas:

1. **Compilación**: la imagen (`node:22-alpine`) copia el código fuente, ejecuta `npm ci` y compila la aplicación en modo producción con `ng build --configuration production`, generando `dist/super-asgard-v/browser`.
2. **Servidor**: la imagen (`nginx:alpine`) copia únicamente los ficheros estáticos generados en la etapa anterior a `/usr/share/nginx/html` y expone el puerto 80. La imagen final no contiene Node.js ni el código fuente, solo un servidor Nginx sirviendo los ficheros compilados.

El fichero `docker-compose.yml` define un único servicio (`super-asgard-v`) que arranca esta última imagen y mapea el puerto 80 del contenedor al puerto **4815** de la máquina anfitriona, con reinicio automático (`restart: always`).

### 1.3.2 Construir y levantar el contenedor

Como `docker-compose.yml` referencia la imagen por nombre (`super-asgard-v:latest`) sin una sección `build:`, hay que construirla explícitamente con `docker build` antes de levantar el servicio la primera vez (y cada vez que el código fuente cambie) tal y como se muestra en el Listado 1.7.

```bash
# 1. Construir la imagen a partir del Dockerfile del repositorio
docker build -t super-asgard-v:latest .

# 2. Levantar el contenedor en segundo plano
docker compose up -d
```
*Listado 1.7: Comandos para construir la imagen de la aplicación.*

La aplicación queda disponible en <http://localhost:4815>.

### 1.3.3 Otras operaciones habituales

El Listado 1.8 presenta una serie de comandos habituales para trabajar con Docker.

```bash
docker compose logs -f      # ver los logs de Nginx en tiempo real
docker compose down         # parar y eliminar el contenedor
docker compose up -d --force-recreate   # reiniciar tras reconstruir la imagen
```
*Listado 1.8: Comandos para realizar operaciones habituales con Docker.*

### 1.3.4 Cambiar el puerto publicado

Si el puerto 4815 ya está en uso en la máquina anfitriona, basta con editar el mapeo de puertos en `docker-compose.yml` (el número de la izquierda es el del anfitrión; el de la derecha, 80, es interno del contenedor y no debe cambiarse) como se muestra en el Listado 1.9.

```yaml
ports:
- "8080:80"   # la aplicación pasaría a estar en http://localhost:8080
```
*Listado 1.9: Código modificado con otro puerto.*

### 1.3.5 Solución de problemas

- **`npm ci` falla con un error de versión de Node**: comprobar con `node -v` que la versión instalada es 22.x. Herramientas como `nvm` permiten tener varias versiones de Node conviviendo en el mismo sistema.
- **El puerto 4200, 4815 u 8080 ya está en uso**: liberar el puerto (`lsof -i :4200` en Linux para ver qué proceso lo ocupa) o publicar la aplicación en otro puerto siguiendo las instrucciones de la sección anterior.
- **Docker no encuentra la imagen `super-asgard-v:latest`**: falta ejecutar `docker build` antes de `docker compose up`: `docker-compose.yml` no construye la imagen automáticamente, solo la referencia por nombre.
- **Cambios en el código no se reflejan tras reconstruir la imagen**: Docker puede reutilizar capas en caché; para forzar una reconstrucción completa se puede utilizar `docker build --no-cache -t super-asgard-v:latest .`

---

← [Índice](Home) · [Manual de usuario](Manual-de-usuario) →
