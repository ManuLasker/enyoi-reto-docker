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

### 1.1 Estructura de la Carpeta

```
java-app/
├── build/
│   ├── classes/  
│   ├── generated/
│   └── libs/    
│       └── java-app-1.0-SNAPSHOT.jar 
├── src/
└── Dockerfile 
```

### 1.2 Pasos para la Dockerización

Sigue estos pasos desde la carpeta `java-app` .

#### A. Compilar la Aplicación

Para compilar la aplicación abre el proyecto en intellijei y ejecuta el comando de build bootJar o si estás desde la terminal:

```
./gradlew build bootJar
```

Esto genera la carpeta build con el .jar para ser ejecutado


#### B. Compilar la imagen de docker

Para compilar la image de docker tenemos que ejecutar el siguiente comando en la carpeta  java-app.

```
docker build -t java-app .
```

Esto construirá nuestra imagen de docker para ser ejecutado en un container. Para verificar que si se haya construido la imagen:

```
docker images
```

Esto listará las imagenes de docker que tienes construida.


#### C. Ejecutar la imagen de docker como contenedor

Para ejecutar la image de docker como contenedor tenemos que ejecutar el siguiente comando luego de haber construido la imagen en el paso anterior. Lancemos el siguiente comando.

```
docker run -d -p 8080:8080 --name java-app -t java-app 
```

#### C. Verificación

Accede al sitio web en tu navegador:
```
http://localhost:8080/hello
```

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

## Siguientes pasos

Para siguientes pasos quedaría como desplegar estas aplicaciones en la nube. :)
