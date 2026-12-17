# Spring Initializr — Dependencias por servicio

Referencia rápida de dependencias para configurar módulos en **Spring Initializr** (`start.spring.io`) y revisar su correspondencia con el `pom.xml`.

---

## Tabla de contenidos

- [Auth](#auth)
- [Eureka](#eureka)
- [Gateway](#gateway)
- [Microservicios](#microservicios)
  - [Dependencias principales](#dependencias-principales)
  - [Dependencias de prueba (`test`)](#dependencias-de-prueba-test)

---

## Auth

| Nombre en Initializr | Artifact ID en POM | Para qué sirve |
| :--- | :--- | :--- |
| **Spring Data JPA** | `spring-boot-starter-data-jpa` | Persistir y consultar usuarios u otras entidades con JPA/Hibernate. Elegirla no crea por sí solo las entidades ni los repositorios. |
| **OAuth2 Authorization Server** | `spring-boot-starter-security-oauth2-authorization-server` | Permite que Auth actúe como servidor de autorización y emita tokens. En Spring Boot 4 el POM contiene este artifact ID. ([Guía oficial](https://docs.spring.io/spring-authorization-server/reference/getting-started.html) · [Coordenadas Boot 4.1](https://docs.spring.io/spring-boot/4.1/appendix/dependency-versions/coordinates.html)) |
| **Validation** | `spring-boot-starter-validation` | Validar datos recibidos (por ejemplo, campos obligatorios y formatos). |
| **Spring Web MVC** | `spring-boot-starter-webmvc` | Crear endpoints HTTP, como inicio de sesión o endpoints de administración. |
| **Oracle Driver** | `com.oracle.database.jdbc:ojdbc17` | Conecta la aplicación Java 17 a Oracle. En Initializr aparece como **Oracle Driver**. ([Configuración de Initializr](https://github.com/spring-io/start.spring.io/blob/main/start-site/src/main/resources/application.yml)) |
| **Lombok** | `lombok` | Reduce código repetitivo (`@Getter`, `@Setter`, constructores, etc.). En tu POM es opcional. |

---

## Eureka

- **Eureka Server** (`spring-cloud-starter-netflix-eureka-server`): habilita el servidor de descubrimiento de servicios (`@EnableEurekaServer`).
- **Spring Web** *(opcional / según configuración)*: base web si agregas endpoints o complementos HTTP.
- **Spring Boot DevTools** *(opcional)*: reinicio rápido y utilidades en desarrollo local.

---

## Gateway

- **Gateway** (`spring-cloud-starter-gateway-server-webflux`): servidor de enrutamiento reactivo basado en WebFlux. *(En Spring Initializr suele aparecer como **Gateway**; si ves variantes como **Gateway Server WebFlux** o **Gateway Server MVC**, elige la reactiva/WebFlux).*
- **Eureka Discovery Client** (`spring-cloud-starter-netflix-eureka-client`): registra el Gateway en Eureka y resuelve rutas mediante Service Discovery.
- **OAuth2 Resource Server** (`spring-boot-starter-security-oauth2-resource-server`): valida tokens JWT/Bearer entrantes en el Gateway.

---

## Microservicios

### Dependencias principales

- **`spring-boot-starter-data-jpa`**: habilita Spring Data JPA e Hibernate para mapear entidades relacionales y trabajar con repositorios.
- **`ojdbc17`** (`runtime`): driver JDBC de Oracle para Java 17; conecta el microservicio con una base de datos Oracle en tiempo de ejecución.
- **`spring-cloud-starter-netflix-eureka-client`**: registra el microservicio en Eureka Server y permite descubrir otros servicios.
- **`spring-boot-starter-security-oauth2-resource-server`**: configura el servicio como Resource Server para validar tokens JWT/Bearer entrantes.
- **`spring-security-web` y `spring-security-config`**: librerías base de Spring Security para filtros web y configuración de seguridad (suelen venir incluidas transitivamente con los starters de seguridad/web).
- **`swagger-models-jakarta`** (`2.2.55`): clases de modelo de OpenAPI / Swagger 3 con soporte Jakarta (`jakarta.*`), útiles para anotar o documentar esquemas/DTOs.
- **`lombok`** (`optional`): reduce código repetitivo (`@Getter`, `@Setter`, `@Builder`, constructores, etc.) en compilación.

### Dependencias de prueba (`test`)

- **`spring-boot-starter-data-jpa-test`**: utilidades de prueba para la capa de datos y JPA.
- **`spring-boot-starter-security-oauth2-resource-server-test`**: utilidades para probar seguridad y tokens en pruebas.
