# Reto de Clase: Docker para Java DevOps ☕

El objetivo es demostrar cómo se utiliza Docker para crear entornos inmutables y consistentes para aplicaciones Java, facilitando los procesos de Integración y Entrega Continua (CI/CD).

Se incluyen dos ejemplos para demostrar la versatilidad de Docker:
1. **`java-app`**: Un servicio *backend* Spring Boot que requiere compilación y un JRE.
2. **`html-static`**: Un ejemplo sencillo de un servidor web estático para fines pedagógicos (demostración relámpago).

---

## Requisitos del Sistema

Asegúrate de tener instalados y configurados los siguientes componentes:

* **Git (Opcional)**: Para construir y correr las imágenes.
* **Docker Engine/Desktop**: Para construir y correr las imágenes.
* **Java Development Kit (JDK) 17+**: Necesario para compilar el proyecto Spring Boot.
* **Apache Maven (opcional)**: Si deseas recompilar el proyecto Java desde cero.

## Documentación extra

* https://hub.docker.com/ repositorio públic de imágenes de docker.
* https://docs.docker.com/engine/install/ para instalar docker.
    * https://docs.docker.com/reference/cli/docker/ documentación de la herramienta docker.
* https://podman.io/ alternativa a docker.
    * https://docs.podman.io/en/stable/Commands.html documentación de la herramienta podman.
* https://docs.docker.com/reference/dockerfile/ dockerfile documentación.

---

## 1. Proyecto Java: `java-app`

Esta carpeta contiene una API simple desarrollada con Spring Boot. El objetivo es mostrar cómo se utiliza un `Dockerfile` multilínea para encapsular una aplicación que requiere un entorno de ejecución (`JRE/JDK`) y un comando de inicio específico (`java -jar`).


## 2. Proyecto HTML Estático: `html-static`

Esta carpeta demuestra la simplicidad de Docker para servir contenido estático utilizando una imagen base popular (`httpd:2.4`). Se utiliza como un ejemplo inicial para mostrar la portabilidad de entornos.

### 2.1 Estructura de la Carpeta

```
html-static/
└── index.html
```

### 2.2 Pasos para la Dockerización (Run con Volumen)

Para este ejemplo, **no necesitamos un `Dockerfile`**; usamos la imagen oficial de Apache HTTPD, montando nuestro archivo `index.html` directamente en el contenedor mediante un **volumen**.

#### A. Ejecutar el Servidor WebEjecuta

el siguiente comando desde la carpeta html-static:

```bash
docker run -d -p 80:80 --name html-server -v .:/usr/local/apache2/htdocs httpd:2.4
```

* `-v .:/usr/local/apache2/htdocs`: Monta la carpeta local (`html-static`) en el directorio de servicio de Apache dentro del contenedor.

#### B. Verificación

Accede al sitio web en tu navegador:
```
http://localhost/
```

---

## Limpieza

Para detener y eliminar los contenedores utilizados en esta demostración:

```bash
docker stop java-api
docker rm java-api

docker stop html-server
docker rm html-server
```