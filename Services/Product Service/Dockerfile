# Use a lightweight JDK 17 base image
FROM eclipse-temurin:17

# Set a volume to point to /tmp
VOLUME /tmp

# The application's JAR file
ARG JAR_FILE=target/product-service-0.0.1-SNAPSHOT.jar

# Add the application's JAR file to the container
COPY ${JAR_FILE} app.jar

# Expose port 8080
EXPOSE 8080

# Execute the application
ENTRYPOINT ["java","-jar","/app.jar"]
