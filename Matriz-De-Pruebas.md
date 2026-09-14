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
| Duplicado sin base de datos | el mock indica que el id ya existe | DUPLICATED; save nunca se invoca | Mock | RegistryWithMockTest.shouldReturnDuplicatedWhenRepoSaysExists() |
| Persona válida se persiste | existsById() devuelve false | VALID; save se invoca una vez | Mock | RegistryWithMockTest.shouldSaveWhenPersonIsValid() |
| Fallo de persistencia se traduce | el puerto lanza SQLException | RegistryPersistenceException con la causa original | Mock | RegistryWithMockTest.shouldWrapPersistenceFailure() |
| Rechazo sin tocar el repositorio | persona menor de edad | UNDERAGE; ninguna interacción con el puerto | Mock | RegistryWithMockTest.shouldRejectUnderageWithoutTouchingRepository() |
| Persona nula sin base de datos | registerVoter(null) | INVALID | Mock | RegistryWithMockTest.shouldReturnInvalidWhenPersonIsNull() |
| Identificador no positivo sin base de datos | id no positivo | INVALID | Mock | RegistryWithMockTest.shouldReturnInvalidWhenIdIsNotPositive() |
| Fallecido sin base de datos | alive=false | DEAD | Mock | RegistryWithMockTest.shouldReturnDeadWhenPersonIsNotAlive() |
| Edad negativa | edad=-1 | INVALID_AGE | Mock | RegistryWithMockTest.shouldReturnInvalidAgeWhenAgeIsNegative() |
| Edad por encima del máximo | edad mayor que MAX_AGE | INVALID_AGE | Mock | RegistryWithMockTest.shouldReturnInvalidAgeWhenAgeExceedsMaximum() |
| Valor límite inferior del rango válido | edad=0 | UNDERAGE, no INVALID_AGE | Mock | RegistryWithMockTest.shouldReturnUnderageWhenAgeIsZero() |
| Valor límite superior del rango válido | edad=MAX_AGE | VALID | Mock | RegistryWithMockTest.shouldAcceptTheMaximumAge() |
| Registro válido por HTTP | POST /register con {"name":"Ana","id":100,"age":30,"gender":"FEMALE","alive":true} | 200 OK, body VALID | HTTP | RegistryControllerIT.shouldRegisterValidPerson() |
| Duplicado por HTTP | POST /register dos veces con el mismo id | 200 OK, body DUPLICATED | HTTP | RegistryControllerIT.shouldReturnDuplicatedWhenIdAlreadyRegistered() |
| Menor de edad por HTTP | POST /register con edad menor a MIN_AGE | 200 OK, body UNDERAGE | HTTP | RegistryControllerIT.shouldReturnUnderageWhenPersonIsMinor() |
| Fallecido por HTTP | POST /register con alive=false | 200 OK, body DEAD | HTTP | RegistryControllerIT.shouldReturnDeadWhenPersonIsNotAlive() |
| Género fuera del enum | POST /register con "gender":"X" | 400 Bad Request | HTTP | RegistryControllerIT.shouldReturnBadRequestWhenGenderIsNotValid() |
| Persona válida contra PostgreSQL real | id=100, edad=30, viva | VALID, persistido y verificado con findById | Testcontainers | RegistryRepositoryPostgresIT.shouldPersistAndRejectDuplicate() |
| Divergencia de dialecto en PostgreSQL | SELECT "name" FROM registry | Resuelve correctamente | Testcontainers | RegistryRepositoryPostgresIT.shouldResolveQuotedLowercaseIdentifier() |
| Divergencia de dialecto en H2 | SELECT "name" FROM registry | Falla: Column "name" not found | H2 | RegistryRepositoryH2DialectIT.shouldFailOnQuotedLowercaseIdentifierInH2() |
| Contrato: votante válido | pacto de certificados, id=900 | VALID, certificado emitido | Pact | CertificadoServicePactTest.votanteValido() verificado por RegistraduriaProviderPactIT.verificarPacto() |
| Contrato: votante duplicado | pacto de certificados, id=901 | DUPLICATED, sin certificado | Pact | CertificadoServicePactTest.noEmiteCertificadoCuandoElVotanteEstaDuplicado() verificado por RegistraduriaProviderPactIT.verificarPacto() |
| Contrato: votante menor de edad | pacto de certificados, id=902, edad=10 | UNDERAGE, sin certificado | Pact | CertificadoServicePactTest.votanteMenorDeEdad() verificado por RegistraduriaProviderPactIT.verificarPacto() |

## Análisis de cobertura por resultado

| Resultado | H2 | Mock | HTTP | Testcontainers | Pact |
|---|---|---|---|---|---|
| VALID | sí | sí | sí | sí | sí |
| DUPLICATED | sí | sí | sí | sí | sí |
| UNDERAGE | sí | sí | sí | no | sí |
| INVALID_AGE | sí | sí | no | no | no |
| DEAD | sí | sí | sí | no | no |
| INVALID | sí | sí | no | no | no |

Los seis resultados posibles de `RegisterResult` están cubiertos por dos
técnicas independientes: integración con H2 y dobles de prueba con Mockito. Esa
redundancia no es desperdicio, porque las dos responden preguntas distintas. El
mock verifica que el caso de uso colabora correctamente con el puerto; H2
verifica que los datos quedaron o no quedaron realmente en la tabla. Un INSERT
mal escrito solo lo detecta la segunda; un `save` invocado cuando no debía, solo
la primera.

Las técnicas de infraestructura cubren subconjuntos deliberadamente. Pact se
limita a los tres resultados que le importan al consumidor de certificados, y
Testcontainers al camino de persistencia, que es donde puede divergir el motor.

## Valores límite cubiertos

Las fronteras del rango de edad se verifican en los dos extremos y en ambos
lados de cada una:

| Edad | Resultado | Frontera que protege |
|---|---|---|
| -1 | INVALID_AGE | por debajo del rango posible |
| 0 | UNDERAGE | primer valor del rango posible, todavía menor de edad |
| MIN_AGE | VALID | primer valor que puede votar |
| MAX_AGE | VALID | último valor del rango posible |
| mayor que MAX_AGE | INVALID_AGE | por encima del rango posible |

El caso de edad cero es el más informativo: verifica que el orden de las
validaciones es el correcto. Cero no es menor que cero, así que no cae en
INVALID_AGE, pero sí es menor que MIN_AGE. Si alguien invirtiera esas dos
condiciones, este caso lo detectaría.

## Decisiones de clasificación

### La columna Tipo distingue técnica, no motor

La fila de divergencia de dialecto en H2 se clasifica como H2 y no como
Testcontainers, aunque la prueba acompañe conceptualmente a la de PostgreSQL. No
levanta ningún contenedor: corre en memoria. Clasificarla de otro modo haría que
la tabla de cobertura contara mal las técnicas realmente empleadas.

### Por qué INVALID no se prueba por HTTP

INVALID se produce en las dos guardas de entrada del caso de uso: persona nula e
identificador no positivo. En el caso nulo, la deserialización del JSON fallaría
antes de llegar al caso de uso, así que la prueba HTTP verificaría el manejo de
peticiones malformadas, no la guarda. El nivel adecuado para esa regla es la
capa de aplicación, y ahí está cubierta dos veces.

### Los casos de rechazo asertan en negativo

En los casos de H2 que no terminan en VALID, la aserción se acompaña de
`assertFalse(repo.existsById(...))`. En los equivalentes con mock, la aserción
negativa es `verify(repo, never()).save(...)`. Son dos formas de verificar lo
mismo desde ángulos distintos: una consulta al motor real, la otra comprueba que
la interacción nunca ocurrió.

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
esperando texto plano. Detalle completo en [[Contract testing con Pact]].

## Para qué sirve esta matriz

El valor no está en enumerar las pruebas, que ya están en el código, sino en
hacer visible qué nivel cubre cada comportamiento. La tabla de cobertura por
resultado fue la que reveló, en una versión anterior de este documento, que
INVALID no estaba probado en el nivel de integración pese a ser un caso exigido
explícitamente por el enunciado. Leyendo las clases de prueba una por una, ese
hueco no saltaba a la vista.
