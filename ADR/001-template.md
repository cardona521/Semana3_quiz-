# ADR-001: Adoptar Spring Data JPA, BCrypt y configuración externalizada

## Contexto

El proyecto "Semana3_quiz" actualmente implementa su capa de persistencia mediante JDBC manual usando `DriverManager` y `Statement`, construyendo queries por concatenación y con credenciales de base de datos hardcodeadas dentro del repositorio. Además, el módulo de autenticación aplica MD5 sin salt para hashear contraseñas y el controlador expone estructuras no tipadas en las respuestas; los logs incluyen información identificable (emails/usuarios). Estas prácticas derivadas de la auditoría (ver Tabla de Hallazgos) generan vulnerabilidades directas —SQL Injection, hashing débil y exposición de secretos— así como deuda técnica por manejo manual de conexiones y falta de validación.

La combinación de fallos de seguridad y de diseño afecta a múltiples actores: usuarios (riesgo de exposición de credenciales), el equipo de desarrollo (mayor costo de mantenimiento y pruebas) y el negocio (potencial pérdida de confianza y cumplimiento). Es urgente mitigar las vulnerabilidades críticas antes de más despliegues y establecer un patrón sostenible para futuras mejoras.

## Decisión

Adoptar las siguientes prácticas y componentes en el proyecto:

- Migrar la capa de persistencia para usar Spring Data JPA (o, si se requiere menor abstracción, `JdbcTemplate`) en lugar de `DriverManager` y `Statement` manuales.
- Externalizar la configuración de conexión (URL, usuario, contraseña) a `application.properties` o variables de entorno; eliminar credenciales hardcodeadas del código fuente.
- Reemplazar MD5 por un esquema de hashing seguro (bcrypt mediante `BCryptPasswordEncoder` de Spring Security o Argon2) con salt y coste configurable; nunca almacenar ni devolver hashes en respuestas HTTP.
- Usar DTOs tipados para solicitudes y respuestas (`@RequestBody` con validación `@Valid`) en los controladores; mapear errores con `@ControllerAdvice` y devolver códigos HTTP apropiados.
- Adoptar `org.slf4j.Logger` para logging y asegurar que no se registren datos sensibles; aplicar masking donde sea necesario.

## Consecuencias

### Consecuencias positivas

- Seguridad: reduce exposición a SQL Injection al usar consultas parametrizadas/ORM y mejora la resistencia ante compromisos de contraseñas al usar bcrypt/Argon2 con salt y coste configurable.
- Mantenibilidad: Spring Data JPA o `JdbcTemplate` reducen el código repetitivo de acceso a datos, facilitan pruebas unitarias y permiten centrarse en lógica de negocio.
- Calidad API: DTOs tipados y validación homogénea favorecen contratos claros y respuestas consistentes para consumidores.

### Consecuencias y riesgos

- Esfuerzo: el refactor requiere tiempo de desarrollo y pruebas; puede introducir regresiones si no se cubre con tests adecuados.
- Operaciones: se necesita provisionar `DataSource` y ajustar pipelines/deployment para gestionar secretos fuera del código (configuración y secretos management).
- Dependencias: aumentar el surface del proyecto con dependencias (JPA/JdbcTemplate, spring-security-crypto) implica mantenimiento y evaluación de versiones.
- Compatibilidad: aunque la API puede mantenerse estable, internamente cambiará el manejo de transacciones y la forma de persistir datos; es necesario planificar migraciones y pruebas de integración.

## Alternativas consideradas

1. Mantener JDBC manual pero aplicar correcciones mínimas:
	- Usar `PreparedStatement`, try-with-resources y mover credenciales a propiedades.
	- Pros: menor esfuerzo, cambios puntuales.
	- Contras: sigue habiendo más código repetitivo, mayor esfuerzo de mantenimiento, y falta de las ventajas de un ORM.

2. Usar `JdbcTemplate` sin JPA:
	- Pros: balance entre control SQL y manejo automático de recursos; fácil de integrar en proyectos Spring.
	- Contras: requiere escribir SQL manualmente, aunque parametrizado; menos conveniencia que JPA para entidades y relaciones.

3. Adoptar un servicio externo para autenticación (Auth-as-a-Service) o delegar a Identity Provider:
	- Pros: seguridad gestionada, menos responsabilidad interna sobre hashing y storage.
	- Contras: mayor complejidad de integración, coste y dependencia externa; posiblemente excesivo para el alcance del ejercicio.

## Plan de migración (resumen)

1. Añadir dependencias: `spring-boot-starter-data-jpa` (o `spring-jdbc`) y `spring-security-crypto`.
2. Mover propiedades de DB a `application.properties` y configurar `DataSource` gestionado por Spring.
3. Implementar entidades JPA (`User`), repositorios (`UserRepository extends JpaRepository<User, Long)`) o `JdbcTemplate`-based repository con `PreparedStatement`.
4. Reemplazar `md5` por `BCryptPasswordEncoder` y actualizar `register`/`login` para usar `matches` y no exponer hashes.
5. Refactorizar controladores para usar DTOs validados y `@ControllerAdvice` para manejo de errores.
6. Añadir pruebas unitarias e integración mínima para asegurar la migración.

Fecha: 2026-02-23
Estado: propuesta / pendiente de implementación
