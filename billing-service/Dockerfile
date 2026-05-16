# ====================== Build Stage ======================
FROM maven:3.9.9-eclipse-temurin-21 AS as_billing_service_builder


# Set working directory
WORKDIR /app

# Copy pom.xml and download dependencies (cache layer)
COPY pom.xml .
RUN mvn dependency:go-offline -B

# Copy source code
COPY src ./src

# Build the application
RUN mvn clean package -DskipTests

# ====================== Runtime Stage ======================
FROM openjdk:21-ea-slim as runner

# Create non-root user for security
# RUN addgroup -S spring && adduser -S spring -G spring
# USER spring

# Set working directory
WORKDIR /app

# Copy the built JAR from build stage
COPY --from=as_billing_service_builder /app/target/*.jar app.jar

# Expose application port (change if your app uses different port)
EXPOSE 4001
EXPOSE 9001

# Environment variables
# ENV SPRING_PROFILES_ACTIVE=prod
# ENV JAVA_OPTS="-Xms512m -Xmx1024m"

# Run the application
# ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
ENTRYPOINT ["sh", "-c", "java -jar app.jar"]
