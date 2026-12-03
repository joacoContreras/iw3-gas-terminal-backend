# IW3 — Liquid Gas Terminal API

## Descripción del proyecto

Proyecto académico de Ingeniería Web III que implementa el backend de una terminal de carga de gas líquido. Su objetivo es centralizar la gestión y la trazabilidad de las órdenes de carga, desde su recepción hasta el pesaje final y la conciliación del producto entregado.

La aplicación expone una API REST para recibir órdenes desde SAP, registrar los pesajes informados por el sistema TMS y procesar las lecturas del sistema de carga. Durante la operación almacena mediciones de masa acumulada, caudal, densidad y temperatura, valida las transiciones de estado y genera alarmas cuando se supera el umbral de temperatura configurado.

### Funcionalidades principales

- **Recepción de órdenes:** registro de órdenes y de sus datos asociados, como cliente, producto, conductor y camión, mediante endpoints de integración con SAP.
- **Pesaje y activación:** registro de la tara desde TMS y generación de una contraseña de cinco dígitos para activar la carga y consultar la cantidad de producto prevista (*preset*, en kilogramos).
- **Seguimiento de la carga:** recepción, validación y almacenamiento de las lecturas del caudalímetro, con consulta paginada del historial.
- **Cierre y conciliación:** cierre de la carga, registro del pesaje final y cálculo de la diferencia entre el peso neto de balanza y la masa acumulada del caudalímetro, junto con los promedios de temperatura, densidad y caudal.
- **Alarmas de temperatura:** configuración del umbral y de los destinatarios, registro y reconocimiento de alarmas, y envío asíncrono de notificaciones por correo electrónico.
- **Seguridad y trazabilidad:** autenticación mediante JWT, autorización por roles para usuarios y sistemas externos, y registro del historial de cambios de estado de cada orden.
- **Consulta y documentación:** listado de órdenes con filtros, paginación y ordenamiento, y documentación interactiva de la API con Swagger UI.

## Tecnologías utilizadas

Las versiones indicadas corresponden a las declaradas en `pom.xml` y `docker-compose.yml`.

| Tecnología | Uso en el proyecto |
| --- | --- |
| **Java 21** | Lenguaje de programación del backend. |
| **Spring Boot 4.1.0 y Spring Web MVC** | Configuración de la aplicación y desarrollo de endpoints REST con intercambio de datos en JSON. |
| **Spring Data JPA e Hibernate** | Mapeo de entidades, acceso a datos y gestión de la persistencia relacional. |
| **MySQL 8.0 y MySQL Connector/J** | Base de datos de la aplicación y controlador JDBC para la conexión desde Java. |
| **Spring Security y BCrypt** | Autenticación, autorización por roles y almacenamiento de contraseñas mediante hashes. |
| **JWT con Auth0 Java JWT 4.4.0** | Generación y validación de tokens de acceso firmados con HMAC512. |
| **Spring Boot Mail y SMTP** | Envío de correos de alarma, con eventos transaccionales y ejecución asíncrona de Spring. |
| **Springdoc OpenAPI 3.1.1 y Swagger UI** | Generación de la especificación OpenAPI y exploración interactiva de los endpoints. |
| **Lombok y Apache Commons Lang** | Reducción de código repetitivo y utilidades para la implementación. |
| **Maven y Maven Wrapper** | Gestión de dependencias, compilación, ejecución de pruebas y empaquetado en JAR o WAR. |
| **Docker y Docker Compose** | Ejecución de MySQL en un contenedor con un volumen persistente. |
| **JUnit Jupiter, Mockito, MockMvc y H2** | Pruebas de lógica de negocio, controladores, seguridad y persistencia en un entorno de pruebas. |
| **Postman** | Ejecución de solicitudes y validación manual de los flujos de la API mediante la colección incluida. |

## Organización del backend

El código sigue una arquitectura por capas: los controladores reciben las solicitudes HTTP, la capa de negocio aplica las reglas y validaciones, y los repositorios gestionan el acceso a la base de datos.

- `controllers`: consultas de órdenes y gestión de alarmas.
- `integration`: endpoints y modelos de intercambio para SAP, TMS y el sistema de carga.
- `business`: reglas de negocio, validaciones y conciliación.
- `model` y `model/persistence`: entidades del dominio y repositorios JPA.
- `auth` y `security`: usuarios, roles, autenticación JWT y configuración de acceso.
- `events`, `util` y `config`: procesamiento de alarmas, correo y configuración de la aplicación.

---

## 🗄️ Base de Datos (Docker)

El proyecto incluye un archivo `docker-compose.yml` para levantar la base de datos MySQL 8.0 en un contenedor de forma rápida.

### Credenciales y Configuración de Conexión
* **Host:** `localhost`
* **Puerto:** `3306`
* **Base de Datos:** `iw3_db`
* **Usuario:** `root`
* **Contraseña:** `root`

---

## 🚀 Comandos de Docker Compose

### 1. Iniciar la Base de Datos
Levanta el contenedor en segundo plano:
```bash
docker compose up -d
```
*(o `docker-compose up -d` en versiones anteriores de Docker)*

### 2. Ver Estado del Contenedor
Verifica si el contenedor `iw3-gas-mysql` está corriendo y saludable:
```bash
docker compose ps
```

### 3. Ver Logs de la Base de Datos
Útil para comprobar si MySQL terminó de inicializar:
```bash
docker compose logs -f mysqldb
```

### 4. Detener el Contenedor
Detiene y remueve el contenedor sin perder los datos guardados:
```bash
docker compose down
```

### 5. Reiniciar o Borrar Datos (Reset completo)
Si necesitas reiniciar la base de datos desde cero (borrando el volumen `mysql_data`):
```bash
docker compose down -v
```

### 6. Acceder a la Consola MySQL dentro del Contenedor
```bash
docker exec -it iw3-gas-mysql mysql -u root -proot iw3_db
```

---

## ☕ Ejecución de la Aplicación Spring Boot

Una vez que la base de datos esté levantada:

```bash
./mvnw spring-boot:run
```

La aplicación se iniciará en `http://localhost:8080`.

---

## 📚 Documentación y pruebas

* **Swagger UI:** `http://localhost:8080/swagger-ui.html` (JSON en `/v3/api-docs`).
* **Colección Postman:** `docs/postman/IW3-Gas-Terminal.postman_collection.json`. Ejecutar primero la
  carpeta `00 - Autenticación`; guarda el token.
* **Usuario de prueba local:** `docs/sql/seed-dev-users.sql` (solo desarrollo).
* **Plan y guías de estudio por fase:** carpeta `docs/`. Versiones en PDF en `docs/pdf/`.

Para activar un perfil de Spring con el plugin de Maven (el `-P` de Maven no lo activa):

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=mysqldev
```
