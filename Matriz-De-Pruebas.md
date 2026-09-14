## Cobertura completa

| Caso | Entrada | Resultado esperado | Tipo | Test que lo valida |
|---|---|---|---|---|
| Persona válida | id=100, edad=30, viva | VALID | H2 | RegistryIT.shouldRegisterValidPerson() |
| Persona duplicada | id=100 registrado dos veces | DUPLICATED | H2 | RegistryIT.shouldPersistValidVoterAndRejectDuplicates() |
| Menor de edad | id=101, edad=17, viva | UNDERAGE | H2 | RegistryIT.shouldReturnUnderageWhenPersonIsMinor() |
| Edad imposible | id=102, edad=-1, viva | INVALID_AGE | H2 | RegistryIT.shouldReturnInvalidAgeWhenAgeIsNegative() |
| Persona fallecida | id=103, edad=45, fallecida | DEAD | H2 | RegistryIT.shouldReturnDeadWhenPersonIsNotAlive() |
| Límite de edad mínima | id=104, edad=MIN_AGE | VALID | H2 | RegistryIT.shouldRegisterPersonAtMinimumVotingAge() |
| Identificador no positivo | id=0, resto de datos válidos | INVALID | H2 | RegistryIT.shouldReturnInvalidWhenIdIsNotPositive() |
| Persona nula | registerVoter(null) | INVALID, sin NullPointerException | H2 | RegistryIT.shouldReturnInvalidWhenPersonIsNull() |
| Duplicado sin base de datos | el mock indica que el id 7 ya existe | DUPLICATED; save nunca se invoca | Mock | RegistryWithMockTest.shouldReturnDuplicatedWhenRepoSaysExists() |
| Persona válida se persiste | existsById(8)=false; Person("Luis", 8, 30, MALE, true) | VALID; save(8, ...) se invoca una vez | Mock | PENDIENTE, prueba aún no implementada |
| Fallo de conexión se traduce | existsById(9) lanza SQLException | RegistryPersistenceException con la SQLException como causa | Mock | PENDIENTE, prueba aún no implementada |
| Registro válido por HTTP | POST /register con {"name":"Ana","id":100,"age":30,"gender":"FEMALE","alive":true} | 200 OK, body VALID | HTTP | RegistryControllerIT.shouldRegisterValidPerson() |
| Duplicado por HTTP | POST /register dos veces con el mismo id | 200 OK, body DUPLICATED | HTTP | RegistryControllerIT.shouldReturnDuplicatedWhenIdAlreadyRegistered() |
| Menor de edad por HTTP | POST /register con edad menor a MIN_AGE | 200 OK, body UNDERAGE | HTTP | RegistryControllerIT.shouldReturnUnderageWhenPersonIsMinor() |
| Fallecido por HTTP | POST /register con alive=false | 200 OK, body DEAD | HTTP | RegistryControllerIT.shouldReturnDeadWhenPersonIsNotAlive() |
| Género fuera del enum | POST /register con "gender":"X" | 400 Bad Request | HTTP | RegistryControllerIT, CONFIRMAR nombre |
| Persona válida contra PostgreSQL real | id=100, edad=30, viva | VALID, persistido y verificado con findById | Testcontainers | RegistryRepositoryPostgresIT.shouldPersistAndRejectDuplicate() |
| Divergencia de dialecto en PostgreSQL | SELECT "name" FROM registry | Resuelve correctamente | Testcontainers | RegistryRepositoryPostgresIT.shouldResolveQuotedLowercaseIdentifier() |
| Divergencia de dialecto en H2 | SELECT "name" FROM registry | Falla: Column "name" not found | H2 | RegistryRepositoryH2DialectIT.shouldFailOnQuotedLowercaseIdentifierInH2() |
| Contrato: votante válido | pacto de certificados, id=900 | VALID, certificado emitido | Pact | CertificadoServicePactTest.votanteValido() verificado por RegistraduriaProviderPactIT.verificarPacto() |
| Contrato: votante duplicado | pacto de certificados, id=901 | DUPLICATED, sin certificado | Pact | CertificadoServicePactTest.noEmiteCertificadoCuandoElVotanteEstaDuplicado() verificado por RegistraduriaProviderPactIT.verificarPacto() |
| Contrato: votante menor de edad | pacto de certificados, id=902, edad=10 | UNDERAGE, sin certificado | Pact | CertificadoServicePactTest.votanteMenorDeEdad() verificado por RegistraduriaProviderPactIT.verificarPacto() |

## Análisis de cobertura por resultado

| Resultado | H2 | Mock | HTTP | Testcontainers | Pact |
|---|---|---|---|---|---|
| VALID | sí | pendiente | sí | sí | sí |
| DUPLICATED | sí | sí | sí | sí | sí |
| UNDERAGE | sí | no | sí | no | sí |
| INVALID_AGE | sí | no | no | no | no |
| DEAD | sí | no | sí | no | no |
| INVALID | sí | no | no | no | no |

Los seis resultados posibles de `RegisterResult` quedan cubiertos en el nivel de
integración con H2, que es la capa donde vive la lógica de decisión. Las demás
técnicas cubren subconjuntos, y esa asimetría es deliberada: cada una existe
para responder una pregunta distinta, no para replicar la misma verificación.

## Decisiones de clasificación

### La columna Tipo distingue técnica, no motor

La fila de divergencia de dialecto en H2 se clasifica como H2 y no como
Testcontainers, aunque la prueba acompañe conceptualmente a la de PostgreSQL. No
levanta ningún contenedor: corre en memoria. Clasificarla de otro modo haría que
la tabla de cobertura contara mal las técnicas realmente empleadas.

### Por qué INVALID solo aparece en H2

INVALID se produce en las dos guardas de entrada del caso de uso: persona nula e
identificador no positivo. Son las dos primeras condiciones que evalúa
`registerVoter`, antes de cualquier consulta a la base de datos. Probarlas por
HTTP no aportaría información distinta, porque en el caso nulo la
deserialización del JSON fallaría antes de llegar al caso de uso.

La prueba de persona nula es la única de la suite sin sección Arrange ni
aserción de persistencia: no hay objeto que preparar ni identificador contra el
cual consultar. Lo que verifica es que la guarda responde con un valor de
negocio en vez de propagar una NullPointerException hasta la capa de entrega.

### Los casos de rechazo asertan en negativo

En todos los casos de H2 que no terminan en VALID, la aserción se acompaña de
`assertFalse(repo.existsById(...))`. Verificar contra la base de datos real que
el camino de rechazo no dejó registros es precisamente lo que un mock no puede
afirmar con la misma confianza, porque el mock responde lo que se le configuró y
no lo que el motor almacenó.

### Las filas de Pact nombran al consumidor y al proveedor

Cada interacción del pacto la declara un método del consumidor y la verifica un
único `@TestTemplate` del proveedor, `verificarPacto()`, que reproduce todas las
interacciones del archivo. Por eso las tres filas comparten el mismo método del
lado proveedor: no es una omisión, es cómo funciona la verificación de pactos.

## Evidencia de que el pacto detecta rupturas

Cambiando en `RegistryController` el `return r.name()` por una respuesta en
formato JSON, y ejecutando `mvn verify` sin actualizar ninguna prueba, fallan
las tres interacciones del pacto:

```
RegistraduriaProviderPactIT.verificarPacto -> un registro de votante valido
RegistraduriaProviderPactIT.verificarPacto -> un registro de votante menor de edad
RegistraduriaProviderPactIT.verificarPacto -> un registro de votante repetido
BUILD FAILURE
```

El detalle que da sentido a la técnica: en esa misma corrida también fallaron
cuatro pruebas de `RegistryControllerIT`, pero esas habrían seguido en verde si
se hubiera actualizado su aserción junto con el cambio de código, porque
verifican al proveedor contra sí mismo. El pacto no, porque el consumidor sigue
esperando texto plano. Detalle completo en la página de contract testing.

## Pendientes

- Las dos pruebas de Mockito marcadas como PENDIENTE aún no están
  implementadas. Las filas quedan en la matriz como plan acordado, no como
  cobertura existente.
- Falta el nombre exacto del método de `RegistryControllerIT` que cubre el caso
  400. Los otros cuatro nombres de esa clase están confirmados contra la salida
  de ejecución.

## Para qué sirve esta matriz

El valor no está en enumerar las pruebas, que ya están en el código, sino en
hacer visible qué nivel cubre cada comportamiento. La tabla de cobertura por
resultado fue la que reveló, en una versión anterior de este documento, que
INVALID no estaba probado por ninguna técnica pese a ser un caso exigido
explícitamente por el enunciado. Leyendo las clases de prueba una por una, ese
hueco no saltaba a la vista.
