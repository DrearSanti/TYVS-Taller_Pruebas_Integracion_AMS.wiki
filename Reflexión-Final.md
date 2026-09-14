# Reflexión Final

## ¿Qué capas fueron más difíciles de probar y por qué?

### Santiago
_(el texto que ya tienes)_

### Mateo
_(el texto que ya tienes)_

### Antonio
La capa de entrega fue la más difícil de probar, pero no por complejidad técnica sino por pérdida de resolución diagnóstica. `RegistryControllerIT` solo ve lo que ve un cliente externo: un código de estado y un cuerpo. Cuando una de esas pruebas falla, no dice si el problema está en la deserialización del JSON, en la conversión del DTO a `Person`, en la regla de negocio o en el INSERT. La prueba que más cadena ejercita es la que menos ayuda a localizar el fallo. Por eso una prueba de sistema no sustituye a las de abajo: las necesita para saber dónde mirar cuando se pone roja.

El segundo problema fue el estado compartido. H2 con `DB_CLOSE_DELAY=-1` sobrevive mientras viva la JVM, y Failsafe reutiliza la JVM entre clases de
prueba, así que al principio un `id` insertado en `RegistryControllerIT` reaparecía en otra clase y el resultado dependía del orden de ejecución. La
solución fue dar a cada clase su propia base (`regdb_ctrl_it`, `regdb_dialect`, `regdb_pact`). Aprendimos que el aislamiento entre pruebas no es automático: hay que diseñarlo, y una prueba que pasa sola pero falla en la suite completa casi siempre es un problema de estado compartido, no de lógica.

## ¿Qué beneficios observas en usar mocks frente a H2 o base real?

Mocks y base de datos real no compiten: responden preguntas distintas.

Las dos técnicas hacen la misma aserción negativa desde ángulos opuestos. Con H2 escribimos `assertFalse(repo.existsById(...))`, que demuestra que el dato no quedó en la tabla — una aserción de **estado**. Con mock escribimos `verify(repo, never()).save(...)`, que demuestra que la interacción nunca
ocurrió — una aserción de **comportamiento**. Un INSERT mal escrito solo lo detecta la primera; un `save` invocado cuando no debía, solo la segunda.
Ninguna sustituye a la otra.

El caso más claro a favor del mock es `shouldWrapPersistenceFailure`: provocar una `SQLException` con una base de datos que funciona bien es prácticamente imposible. El mock la produce en una línea y nos deja verificar que `Registry` la traduce a `RegistryPersistenceException` en vez de dejarla escapar hacia la capa de entrega. Ese es el ejemplo canónico de para qué sirve un doble de prueba: simular lo que no se puede provocar.

El precio es real, y conviene nombrarlo. Un mock verifica que el caso de uso **colaboró** como esperábamos, no que el resultado sea correcto. Toda la suite de `RegistryWithMockTest` seguiría verde con un `RegistryRepository` cuyo SQL esté mal escrito, porque en esas pruebas ese SQL nunca se ejecuta. Por eso los mocks son rápidos y sirven para el ciclo corto, pero tiene que haber pruebas contra una base real detrás. Las once pruebas con mock corren en menos de un segundo; esa velocidad es lo que permite ejecutarlas en cada guardado.

## ¿Cómo mejorarías el diseño de RegistryController o RegistryRepository para facilitar las pruebas automáticas?

### RegistryController — Antonio
El controlador tiene tres problemas de diseño, y el primero sigue siendo un defecto abierto.

**1. La conversión de datos vive en el controlador.** La línea `Gender.valueOf(dto.getGender())` convierte texto a enum dentro del método `register`. Eso significa que un error del cliente se manifiesta como una excepción lanzada desde la capa de entrega, que hay que atrapar globalmente en `RegistryExceptionHandler`. Y la cobertura es incompleta: si el JSON **omite** el campo `gender`, `dto.getGender()` devuelve `null`, `Gender.valueOf(null)` lanza `NullPointerException` — no `IllegalArgumentException` — y el handler no la atrapa. El resultado es un **500** para un error que es del cliente, que es exactamente el Defecto 05 que creíamos cerrado, solo que por otra puerta.

La mejora: validar en el DTO en vez de convertir en el controlador. El proyecto ya trae `spring-boot-starter-validation` como dependencia y `PersonDTO` no usa ni una anotación. Con `@NotNull` sobre `gender`, `@Positive` sobre `id` y `@Valid` en el `@RequestBody`, la petición se rechaza con 400 antes de llegar a la lógica, y el caso nulo deja de depender de qué excepción lance `valueOf`.

**2. El contrato de respuesta es el nombre de una constante.** El método devuelve `r.name()` como `text/plain`, así que el nombre del enum
`RegisterResult` **es** la API pública. Renombrar `UNDERAGE` es un cambio interno que rompe a todos los clientes en silencio, sin que compile distinto
ni falle ninguna prueba unitaria. Devolver un objeto JSON con un código estable y un mensaje desacoplaría el contrato de la implementación.

**3. `Gender` se convierte pero nunca se usa.** `Registry.registerVoter` no consulta el género en ninguna regla. Es el único campo cuyo valor inválido
produce un 400, y es el único que no influye en el resultado. O el dominio debería usarlo, o no debería estar en el DTO.

### RegistryRepository — Mateo
_(PENDIENTE)_

## ¿Qué aprendiste sobre integración continua (CI) al ejecutar tus pruebas con Maven y JaCoCo?

Lo que aprendimos de Maven es que el ciclo de vida separa dos velocidades a propósito. Surefire ejecuta `*Test.java` en `mvn test`: rápido, sin infraestructura, pensado para correr en cada cambio. Failsafe ejecuta `*IT.java` en `mvn verify`, después de `package`, y es donde viven las pruebas que levantan H2, Docker o el contexto completo de Spring. La convención de nombres no es cosmética: es lo que mantiene el ciclo corto rápido. Una prueba que toca la base de datos y se llama `*Test` contamina el ciclo rápido y entrena al equipo a ignorar una suite lenta.

Con JaCoCo el aprendizaje fue más concreto. Las dos ejecuciones por defecto (`prepare-agent` y `report`) solo miden lo que cubre Surefire. Sin
`prepare-agent-integration` y `report-integration`, todo lo que cubren las pruebas de integración **no cuenta**, y el reporte muestra como no cubierto
código que sí se está ejecutando. Nos pasó: la capa de infraestructura aparecía muy baja porque su cobertura venía enteramente de los `*IT`. Al agregar el merge de los archivos de ejecución (`jacoco.exec` de las unitarias y `jacoco-it.exec` de las de integración) el número global pasó a reflejar la
suite completa.

De ahí sale la lección más útil: un porcentaje de cobertura es una medición con configuración detrás, no un hecho. Antes de concluir que una capa está mal probada hay que verificar que el reporte esté leyendo los archivos correctos. Un 0% puede significar "nadie prueba esto" o "el reporte no está  irando ahí", y son diagnósticos opuestos.