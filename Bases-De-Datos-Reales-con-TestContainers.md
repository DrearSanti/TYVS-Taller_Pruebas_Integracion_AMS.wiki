Responsable: Mateo

Clase: `RegistryRepositoryPostgresIT.java`
Ruta: `src/test/java/edu/unisabana/tyvs/registry/infrastructure/persistence/RegistryRepositoryPostgresIT.java`

## Por qué H2 no basta

H2 en memoria es rápido y cómodo, pero no es PostgreSQL. Difiere en dialecto
SQL, en tipos, en el plegado de mayúsculas/minúsculas de los identificadores y
en el comportamiento transaccional. Una prueba verde contra H2 puede ocultar
un fallo que solo aparece en producción, contra la base de datos real.

## La divergencia concreta: plegado de identificadores

El estándar SQL dice que los identificadores sin comillas se pliegan a una
caja, pero no dice a cuál. Cada motor eligió distinto:

| Motor | Identificador sin comillas | Resultado |
|---|---|---|
| H2 | se pliega a MAYÚSCULAS | la columna se llama `NAME` |
| PostgreSQL | se pliega a minúsculas | la columna se llama `name` |

Un identificador **entrecomillado**, en cambio, se toma literal. Por eso la
misma consulta `SELECT "name" FROM registry`, ejecutada contra el mismo
`CREATE TABLE`, se comporta distinto en cada motor:

- **En PostgreSQL resuelve normalmente.** Verificado en
  `RegistryRepositoryPostgresIT.shouldResolveQuotedLowercaseIdentifier()`.
- **En H2 falla.** Lo comprobamos con una clase nueva,
  `RegistryRepositoryH2DialectIT`, que corre la misma consulta contra H2 (sin
  necesitar Docker) y captura el error real:

  ```
  H2 rechazo la consulta: Column "name" not found; SQL statement:
  ```

Las dos pruebas juntas demuestran la divergencia con código en ambos motores,
no solo con un comentario: el mismo SQL no es portable.

## Por qué el contenedor se declara `static`

`POSTGRES` se levanta una vez por clase, no una por prueba. Arrancar
PostgreSQL cuesta segundos; hacerlo en cada método volvería la suite inusable.

## Por qué las pruebas se omiten sin Docker, en vez de fallar

La clase usa `@EnabledIf("hayDocker")`, que JUnit evalúa como condición de
ejecución **antes** de invocar cualquier extensión. Un `assumeTrue` dentro de
un `@BeforeAll` no serviría: la extensión `@Testcontainers` arranca los
contenedores estáticos en su propio callback `beforeAll`, que se ejecuta
antes, y el fallo ocurriría al intentar levantar el contenedor.

Es una decisión deliberada: un compañero sin Docker ve las pruebas como
omitidas, no como rotas. Una prueba que falla por falta de infraestructura
enseña al equipo a ignorar el rojo.

## Defecto encontrado y resuelto: incompatibilidad de versión de API

Al ejecutar `mvn clean verify` con Docker Desktop 4.90 (Engine 29.7.2)
corriendo, las 5 pruebas de esta clase salían **omitidas**, no ejecutadas, con
este error:

```
UnixSocketClientProviderStrategy: failed with exception InvalidConfigurationException
DockerDesktopClientProviderStrategy: failed with exception BadRequestException (Status 400: ...)
```

**Causa:** Testcontainers 1.19.8 usa un cliente Docker antiguo (API ~1.32), y
Docker Engine 29 exige como mínimo la API 1.40.

**Solución:** se fijó la versión de API del cliente en
`src/test/resources/docker-java.properties`:

```
api.version=1.44
```

Sin tocar el `pom.xml`. Tras el cambio, las 5 pruebas pasaron de omitidas a
ejecutadas.

## Comparación de tiempos: H2 vs PostgreSQL

Con Docker ya funcionando, se corrió `mvn verify` (sin descarga de imágenes,
para medir tiempo real):

| Clase | Pruebas | Tiempo total | Tiempo por prueba |
|---|---|---|---|
| `RegistryIT` (H2) | 6 | 0.008 s | ~1.3 ms |
| `RegistryRepositoryPostgresIT` (Testcontainers) | 5 | 1.096 s | ~219 ms |

La fidelidad de PostgreSQL real cuesta aproximadamente 137 veces más por
prueba que H2 en memoria. En términos absolutos son solo ~1.1 segundos extra
para las 5 pruebas, un costo bajo frente a la confianza que da probar contra
el motor real. Por eso conviven las dos: H2 para el ciclo rápido de
desarrollo, PostgreSQL para verificar antes de integrar y en CI.

## Fijar la versión del motor: `postgres:13-alpine`

Se cambió temporalmente la imagen de `postgres:16-alpine` a
`postgres:13-alpine` y se corrieron las 5 pruebas de nuevo:

```
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 7.146 s
BUILD SUCCESS
```

Las 5 pasaron igual. Esto muestra el valor de poder fijar la versión exacta
del motor en el código: se puede probar contra la misma versión que corre en
producción, sin depender de "lo que tenga instalado" cada máquina. Se revirtió
el cambio a `postgres:16-alpine` después de la prueba.

## Evidencia de ejecución con Docker activo

```
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 6.574 s -- in edu.unisabana.tyvs.registry.infrastructure.persistence.RegistryRepositoryPostgresIT
[INFO] BUILD SUCCESS
```

Y con la clase de divergencia en H2 agregada:

```
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in edu.unisabana.tyvs.registry.infrastructure.persistence.RegistryRepositoryH2DialectIT
[INFO] BUILD SUCCESS
```