# 1. Imagen Base: Usamos una imagen ligera de Java (OpenJDK)
FROM eclipse-temurin:17-jdk-alpine

# 2. Directorio de trabajo dentro del contenedor
WORKDIR /app

# 3. Copiar el jar ejecutable (asumiendo que ya hiciste el build)
COPY build/libs/java-app-1.0-SNAPSHOT.jar app.jar

# 4. Exponer el puerto (informativo)
EXPOSE 8080

# 5. Comando de inicio
ENTRYPOINT ["java", "-jar", "app.jar"]