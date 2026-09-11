| Caso | Entrada | Resultado esperado | Tipo | Test que lo valida |
|---|---|---|---|---|
| Persona válida | id=100, edad=30, viva | VALID | H2 | RegistryIT.shouldRegisterValidPerson() |
| Persona duplicada | id=100 registrado dos veces | DUPLICATED | H2 | RegistryIT.shouldPersistValidVoterAndRejectDuplicates() |
| Menor de edad | id=101, edad=17, viva | UNDERAGE | H2 | RegistryIT.shouldReturnUnderageWhenPersonIsMinor() |
| Edad imposible | id=102, edad=-1, viva | INVALID_AGE | H2 | RegistryIT.shouldReturnInvalidAgeWhenAgeIsNegative() |
| Persona fallecida | id=103, edad=45, fallecida | DEAD | H2 | RegistryIT.shouldReturnDeadWhenPersonIsNotAlive() |
| Límite de edad mínima | id=104, edad=18 | VALID | H2 | RegistryIT.shouldRegisterPersonAtMinimumVotingAge() |
| PENDIENTE (Antonio) | | | Mock | |
| PENDIENTE (Antonio) | | | Mock | |
| PENDIENTE (Antonio) | | | HTTP | |
| PENDIENTE (Antonio) | | | HTTP | |
| PENDIENTE (Mateo) | | | Testcontainers | |
| PENDIENTE (Mateo) | | | Pact | |

## Análisis de cobertura por técnica

Los seis resultados posibles de `RegisterResult` están cubiertos en el nivel de
integración con H2. Los casos de rechazo se verifican además con la aserción
negativa `assertFalse(repo.existsById(...))`, que confirma que ningún camino de
error deja registros en la tabla.

PENDIENTE al cierre: revisar si algún resultado queda cubierto por una sola
técnica y decidir si eso representa un riesgo. El valor de esta matriz no está
en enumerar las pruebas, que ya están en el código, sino en hacer visible qué
nivel de prueba cubre cada comportamiento y dónde quedan huecos.
