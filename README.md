# ShopFlow - User Service

## Descripción
Microservicio encargado de la gestión de usuarios dentro de la plataforma ShopFlow. 
Forma parte de una arquitectura de microservicios construida con Spring Boot y Java 21.

## Tecnologías
- Java 21
- Spring Boot 3.5
- Spring Security (BCrypt)
- Spring Data JPA
- PostgreSQL
- Maven
- Docker
- Lombok

## Arquitectura
Este servicio es parte del ecosistema ShopFlow:

Angular Frontend

│

API Gateway (puerto 8080)

│

┌────┴──────────────────┐

User Service        Product Service      Order Service

(puerto 8081)       (puerto 8082)        (puerto 8083)

## Requisitos previos
- Java 21
- Maven 3.9+
- Docker

## Configuración

### 1. Base de datos
```bash
docker run --name shopflow-user-db \
  -e POSTGRES_DB=userdb \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -p 5432:5432 \
  -d postgres:15
```

### 2. Variables de entorno
Creá un archivo `application.properties` basándote en `application.properties.example`:

```properties
USER_DB_URL=jdbc:postgresql://localhost:5432/userdb
DB_USERNAME=postgres
DB_PASSWORD=postgres
```

### 3. Correr el servicio
```bash
mvn spring-boot:run
```

## Endpoints

| Método | URL | Descripción |
|--------|-----|-------------|
| GET | /users | Obtener todos los usuarios |
| GET | /users/{id} | Obtener usuario por ID |
| POST | /users | Crear usuario |
| DELETE | /users/{id} | Eliminar usuario |

### Ejemplo POST /users
```json
{
    "name": "Juan Pérez",
    "email": "juan@email.com",
    "password": "contraseña123",
    "role": "USER"
}
```

## Seguridad
- Contraseñas encriptadas con BCrypt
- Spring Security configurado
- CORS habilitado para el API Gateway

## Repositorios relacionados
- [shopflow-product-service](https://github.com/Nelson-Salinas/shopflow-product-service)
- [shopflow-order-service](https://github.com/Nelson-Salinas/shopflow-order-service)
- [shopflow-api-gateway](https://github.com/Nelson-Salinas/shopflow-api-gateway)
- [shopflow-frontend](https://github.com/Nelson-Salinas/shopflow-frontend)