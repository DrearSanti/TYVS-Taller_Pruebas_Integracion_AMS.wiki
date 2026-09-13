# Gestión de defectos

## Qué se registra y por qué

Un defecto no es lo mismo que una prueba que falla. La prueba es el mecanismo de detección; el defecto es la discrepancia entre lo que el sistema hace y lo que debería hacer. Documentarlo por separado permite tres cosas que el código de prueba no da por sí solo: rastrear cuándo se detectó y cuándo se cerró, explicar la causa para que no se repita, y dejar constancia de los que se decidió **no** corregir y por qué.

El registro completo está en [`defectos.md`](../blob/master/defectos.md) en la raíz del repositorio. Se usan dos formatos complementarios: una lista narrativa con el detalle de cada caso, y una tabla de seguimiento para ver el estado de todos de un vistazo.

## Formato de cada entrada

Cada defecto documenta:

| Campo | Qué responde |
|---|---|
| Capa afectada | Dónde está el problema: dominio, aplicación, infraestructura, delivery o configuración |
| Caso de prueba | Qué prueba lo detectó |
| Entrada | Los datos exactos que lo reproducen |
| Resultado esperado / obtenido | La discrepancia concreta |
| Causa probable | Por qué ocurrió, no solo qué ocurrió |
| Tipo de prueba | Unitaria, integración o sistema |
| Estado | Abierto, En progreso o Resuelto |
| Prioridad | Alta, Media o Baja |

El campo de **causa probable** es el que distingue un registro útil de una lista de síntomas. "Devolvió `UNDERAGE` en vez de `INVALID_AGE`" describe el síntoma; "la guarda de mayoría de edad se evaluaba antes que la de rango biológico" explica por qué, y es lo que evita que el mismo error vuelva a aparecer en otra regla.

## Estado del registro

| ID | Defecto | Tipo | Estado |
|----|---------|------|--------|
| 01 | Falta de validación de edad negativa | Unitaria | Resuelto |
| 02 | Registro de persona fallecida | Unitaria | Resuelto |
| 03 | No se detectan duplicados | Integración | Resuelto |
| 04 | Fallo en simulación con mock | Unitaria (mock) | Resuelto |
| 05 | Error HTTP 500 no manejado | Sistema (REST) | Resuelto |
| 06 | `JSONObject` duplicado en el classpath | Sistema | **Abierto** |
| 07 | Divergencia de dialecto SQL entre H2 y PostgreSQL | Integración | Resuelto |

## Los dos defectos detectados en este bloque

### Defecto 06 — `JSONObject` duplicado en el classpath

Detectado al ejecutar `mvn clean verify`. Spring Boot advierte, cada vez que construye el contexto, que dos JAR distintos aportan la misma clase
`org.json.JSONObject`: `android-json` (que arrastra `spring-boot-starter-test`) y `org.json:json` (que traen las dependencias de Pact).

No es una advertencia cosmética. Las dos implementaciones no son idénticas —`android-json` es una versión reducida pensada para Android— y cuál de las dos gana depende del orden de carga del classpath, que no está garantizado entre entornos. El mismo JSON podría procesarse distinto en la máquina de un
integrante, en la de otro y en un servidor de CI, sin que nada falle de forma visible. Es la clase de defecto que produce un "en mi máquina funciona".

**Está en estado Abierto a propósito.** Se documenta antes de corregirlo, para que quede constancia de la detección. La corrección sería excluir una de las dos dependencias en el `pom.xml`.

### Defecto 07 — Divergencia de dialecto entre H2 y PostgreSQL

Este es el defecto más instructivo del taller, porque cuestiona la estrategia de pruebas misma.

La consulta `SELECT "name" FROM registry WHERE id = 400` funciona contra PostgreSQL y falla contra H2. La razón es que los dos motores pliegan los
identificadores sin comillas de forma opuesta: PostgreSQL a minúsculas, H2 a mayúsculas. El entrecomillado vuelve el identificador sensible a la caja y
expone la diferencia.

Lo importante no es el caso concreto, sino lo que implica: **una prueba de integración que pase contra H2 no garantiza que el código funcione contra el
motor de producción.** Sustituir la base de datos en pruebas es cómodo —arranca en milisegundos y no necesita Docker— pero es una aproximación, no una
equivalencia.

El proyecto lo demuestra con código en vez de afirmarlo en un comentario: `RegistryRepositoryH2DialectIT` y `RegistryRepositoryPostgresIT` ejecutan la
misma sentencia sobre el mismo esquema y obtienen resultados opuestos. Es también la razón concreta por la que vale la pena tener Docker disponible: las 5 pruebas de Testcontainers se omiten sin él, y son las únicas que ejercitan el motor real.

Se marca como **Resuelto** porque el código de producción no usa identificadores entrecomillados, de modo que no hay defecto activo. Las dos pruebas quedan como constancia del riesgo para que nadie los introduzca más adelante.

## Cómo detectaron los defectos las distintas capas de prueba

Vale la pena notar que ninguna capa de prueba detectó todo, y que cada una encontró lo que las otras no podían ver:

| Capa | Qué encontró | Qué no podía encontrar |
|---|---|---|
| Unitaria con mocks | Reglas de negocio mal ordenadas (01), traducción de errores (04) | Nada sobre persistencia real ni sobre HTTP |
| Integración con H2 | Duplicados no detectados (03), divergencia de dialecto (07) | Códigos de estado HTTP |
| Sistema por HTTP | Error 500 sin manejar (05), advertencia del classpath (06) | Fallos de infraestructura difíciles de provocar |

Es el argumento práctico de la pirámide de pruebas: no se trata de elegir una estrategia, sino de que cada nivel cubre una clase de defecto que los otros no alcanzan.