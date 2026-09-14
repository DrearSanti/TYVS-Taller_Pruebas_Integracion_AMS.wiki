## Cobertura completa

| Caso | Entrada | Resultado esperado | Tipo | Test que lo valida |
|---|---|---|---|---|
| Persona válida | id=100, edad=30, viva | VALID | H2 | RegistryIT.shouldRegisterValidPerson() |
| Persona duplicada | id=100 registrado dos veces | DUPLICATED | H2 | RegistryIT.shouldPersistValidVoterAndRejectDuplicates() |
| Menor de edad | id=101, edad=17, viva | UNDERAGE | H2 | RegistryIT.shouldReturnUnderageWhenPersonIsMinor() |
| Edad imposible | id=102, edad=-1, viva | INVALID_AGE | H2 | RegistryIT.shouldReturnInvalidAgeWhenAgeIsNegative() |
| Persona fallecida | id=103, edad=45, fallecida | DEAD | H2 | RegistryIT.shouldReturnDeadWhenPersonIsNotAlive() |
| Límite de edad mínima | id=104, edad=18 | VALID | H2 | RegistryIT.shouldRegisterPersonAtMinimumVotingAge() |
| Identificador no positivo | id=0, resto de datos válidos | INVALID | H2 | RegistryIT.shouldReturnInvalidWhenIdIsNotPositive() |
| Persona nula | registerVoter(null) | INVALID, sin NullPointerException | H2 | RegistryIT.shouldReturnInvalidWhenPersonIsNull() |
| Persona válida se persiste | existsById(8)=false; Person("Luis", 8, 30, MALE, true) | VALID; save(8, ...) se invoca una vez | Mock | RegistryWithMockTest, CONFIRMAR nombre |
| Fallo de conexión se traduce | existsById(9) lanza SQLException | RegistryPersistenceException con la SQLException como causa | Mock | RegistryWithMockTest, CONFIRMAR nombre |
| Duplicado sin base de datos | el mock indica que el id 7 ya existe | DUPLICATED; save nunca se invoca | Mock | RegistryWithMockTest.shouldReturnDuplicatedWhenRepoSaysExists() |
| Registro válido por HTTP | POST /register con {"name":"Ana","id":100,"age":30,"gender":"FEMALE","alive":true} | 200 OK, body VALID | HTTP | RegistryControllerIT, CONFIRMAR nombre |
| Género fuera del enum | POST /register con "gender":"X" | 400 Bad Request | HTTP | RegistryControllerIT, CONFIRMAR nombre |
| Persona válida contra PostgreSQL real | id=100, edad=30, viva | VALID, persistido y verificado con findById | Testcontainers | RegistryRepositoryPostgresIT.shouldPersistAndRejectDuplicate() |
| Divergencia de dialecto en PostgreSQL | SELECT "name" FROM registry | Resuelve correctamente | Testcontainers | RegistryRepositoryPostgresIT.shouldResolveQuotedLowercaseIdentifier() |
| Divergencia de dialecto en H2 | SELECT "name" FROM registry | Falla: Column "name" not found | H2 | RegistryRepositoryH2DialectIT.shouldFailOnQuotedLowercaseIdentifierInH2() |
| Contrato: votante válido | pacto de certificados, id=900 | VALID, certificado emitido | Pact | RegistraduriaProviderPactIT.verificarPacto() con CertificadoServicePactTest.votanteValido() |
| Contrato: votante duplicado | pacto de certificados, id=901 | DUPLICATED, sin certificado | Pact | RegistraduriaProviderPactIT.verificarPacto(), CONFIRMAR nombre en el consumidor |
| Contrato: votante menor de edad | pacto de certificados, id=902, edad=10 | UNDERAGE, sin certificado | Pact | RegistraduriaProviderPactIT.verificarPacto() con CertificadoServicePactTest.votanteMenorDeEdad() |

## Análisis de cobertura por resultado

| Resultado | H2 | Mock | HTTP | Testcontainers | Pact |
|---|---|---|---|---|---|
| VALID | sí | sí | sí | sí | sí |
| DUPLICATED | sí | sí | no | sí | sí |
| UNDERAGE | sí | no | no | no | sí |
| INVALID_AGE | sí | no | no | no | no |
| DEAD | sí | no | no | no | no |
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
HTTP no aportaría información distinta, porque la deserialización del JSON
fallaría antes de llegar al caso de uso en el caso nulo.

La prueba de persona nula es la única de la suite sin sección Arrange ni
aserción de persistencia: no hay objeto que preparar ni identificador contra el
cual consultar. Lo que verifica es que la guarda responde con un valor de
negocio en vez de propagar una NullPointerException, que es la diferencia entre
un error manejado y uno que se escapa hasta la capa de entrega.

### Los casos de rechazo asertan en negativo

En todos los casos que no terminan en VALID, la aserción se acompaña de
`assertFalse(repo.existsById(...))`. Verificar contra la base de datos real que
el camino de rechazo no dejó registros es precisamente lo que un mock no puede
afirmar con la misma confianza, porque el mock responde lo que se le configuró y
no lo que el motor almacenó.

## Pendientes de confirmación

- Nombres exactos de los métodos de prueba de RegistryWithMockTest y
  RegistryControllerIT. Las filas quedan con el marcador CONFIRMAR.
- Redacción completa de la columna Resultado esperado en las dos primeras filas
  de Mockito, reconstruida a partir de una captura parcial.
- Nombre del método del consumidor para la interacción de votante duplicado.

## Para qué sirve esta matriz

El valor no está en enumerar las pruebas, que ya están en el código, sino en
hacer visible qué nivel cubre cada comportamiento. La tabla de cobertura por
resultado fue la que reveló, en una versión anterior de este documento, que
INVALID no estaba probado por ninguna técnica pese a ser un caso exigido
explícitamente por el enunciado. Leyendo las clases de prueba una por una, ese
hueco no saltaba a la vista.
