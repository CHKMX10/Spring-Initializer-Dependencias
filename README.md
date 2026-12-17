# Spring-Initializer-Dependencias
Dependencias para sping initializer
#Dependencias para AUTH

| Nombre en Initializr | Artifact ID de tu POM | Para qué sirve |
|---|---|---|
| **Spring Data JPA** | `spring-boot-starter-data-jpa` | Persistir y consultar usuarios u otras entidades con JPA/Hibernate. Elegirla no crea por sí solo las entidades ni los repositorios. |
| **OAuth2 Authorization Server** | `spring-boot-starter-security-oauth2-authorization-server` | Hace que Auth pueda actuar como servidor de autorización y emitir tokens. En Spring Boot 4 el POM contiene este artifact ID; la documentación de Spring muestra el starter de Authorization Server para proyectos Spring Boot. [Guía oficial](https://docs.spring.io/spring-authorization-server/reference/getting-started.html), [coordenadas de Boot 4.1](https://docs.spring.io/spring-boot/4.1/appendix/dependency-versions/coordinates.html) |
| **Validation** | `spring-boot-starter-validation` | Validar datos recibidos, por ejemplo campos obligatorios y formatos. |
| **Spring Web MVC** | `spring-boot-starter-webmvc` | Crear endpoints HTTP, como inicio de sesión o endpoints de administración. |
| **Oracle Driver** | `com.oracle.database.jdbc:ojdbc17` | Permite que la aplicación Java 17 se conecte a Oracle. Initializr lista Oracle Driver con `ojdbc17`. [Configuración de Initializr](https://github.com/spring-io/start.spring.io/blob/main/start-site/src/main/resources/application.yml) |
| **Lombok** | `lombok` | Reducir código repetitivo, como getters o constructores. En tu POM es opcional. |

#Dependencias para Eureka
- Dependencias necesarias:
    - **Spring Boot DevTools** (opcional).
    - **Spring Web**.
    - **Eureka Server** (`spring-cloud-starter-netflix-eureka-server`).
 
#Dependencias para Gateway
    - Gateway (spring-cloud-starter-gateway-server-webflux)  corresponde al servidor de enrutamiento reactivo basado en WebFlux. (Nota: en Spring Initializr suele aparecer como Gateway; si ves variantes como Gateway Server WebFlux o Gateway Server MVC, elige la reactiva/WebFlux para que coincida exactamente con spring-cloud-starter-gateway-server-webflux).   
    - Eureka Discovery Client (spring-cloud-starter-netflix-eureka-client) — permite registrar el Gateway en Eureka y resolver rutas mediante Service Discovery.   
    - OAuth2 Resource Server (spring-boot-starter-security-oauth2-resource-server) — valida tokens JWT/Bearer entrantes en el Gateway. 

#Dependencias a usar 
    - Dependencias principales en el microservicio
    - spring-boot-starter-data-jpa: habilita Spring Data JPA e Hibernate para mapear entidades relacionales y trabajar con repositorios
    - ojdbc17 (runtime): driver JDBC de Oracle para Java 17; conecta el microservicio con una base de datos Oracle en tiempo de ejecución.
    - spring-cloud-starter-netflix-eureka-client: registra el microservicio huespedes en Eureka Server y permite descubrir otros servicios.
    - spring-boot-starter-security-oauth2-resource-server: configura el servicio como Resource Server para validar tokens JWT/Bearer entrantes.
    - spring-security-web y spring-security-config: librerías base de Spring Security para filtros web y configuración de seguridad (ya suelen venir incluidas transitivamente con los starters de seguridad/web).
    - swagger-models-jakarta (2.2.55): clases de modelo de OpenAPI / Swagger 3 con soporte Jakarta (jakarta.*), útiles para anotar o documentar esquemas/DTOs.
    - lombok (optional): reduce código repetitivo (@Getter, @Setter, @Builder, constructores, etc.) en compilación.

#Dependencias de prueba (<scope>test</scope>)
    - spring-boot-starter-data-jpa-test: utilidades de prueba para la capa de datos/JPA.
    - spring-boot-starter-security-oauth2-resource-server-test: utilidades para probar seguridad y tokens en tests.
