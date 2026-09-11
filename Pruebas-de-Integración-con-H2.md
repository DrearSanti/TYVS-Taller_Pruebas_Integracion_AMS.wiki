Clase: `RegistryIT.java`
Ruta: `src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryIT.java`

Estas pruebas ejercitan el caso de uso `Registry` junto con el adaptador real
`RegistryRepository` sobre una base de datos H2 en memoria. No hay dobles: el
SQL se ejecuta de verdad contra un motor real.

## Preparación común

El método anotado con `@Before` se ejecuta antes de cada prueba y hace tres
cosas: instancia el repositorio contra
`jdbc:h2:mem:regdb;DB_CLOSE_DELAY=-1`, crea el esquema con `initSchema()` y
limpia la tabla con `deleteAll()`. El parámetro `DB_CLOSE_DELAY=-1` mantiene la
base viva mientras viva la JVM; sin él, la base desaparecería al cerrar la
primera conexión.

La limpieza antes de cada prueba es lo que garantiza que el orden de ejecución
no afecte los resultados. Una suite en la que una prueba depende de lo que dejó
otra es una suite que falla de forma intermitente y muy difícil de diagnosticar.

## Casos implementados

| Test | Entrada | Resultado esperado |
|---|---|---|
| shouldRegisterValidPerson | id=100, edad=30, viva | VALID |
| shouldPersistValidVoterAndRejectDuplicates | id=100 dos veces | DUPLICATED |
| shouldReturnUnderageWhenPersonIsMinor | id=101, edad=17, viva | UNDERAGE |
| shouldReturnInvalidAgeWhenAgeIsNegative | id=102, edad=-1, viva | INVALID_AGE |
| shouldReturnDeadWhenPersonIsNotAlive | id=103, edad=45, fallecida | DEAD |
| shouldRegisterPersonAtMinimumVotingAge | id=104, edad=MIN_AGE | VALID |

Todas siguen el formato AAA: una sección Arrange que prepara los datos, un Act
con la única llamada al método bajo prueba, y un Assert que verifica resultado y
persistencia.

## El orden de las validaciones determina los datos de prueba

`Registry.registerVoter` evalúa las reglas en esta secuencia:

```
persona nula      -> INVALID
id <= 0           -> INVALID
no está viva      -> DEAD
edad < 0 o > 120  -> INVALID_AGE
edad < 18         -> UNDERAGE
ya existe el id   -> DUPLICATED
en otro caso      -> VALID
```

Esto tiene consecuencias directas sobre cómo se eligen los datos de cada caso:

- Una persona menor de edad y duplicada devuelve UNDERAGE, no DUPLICATED,
  porque la consulta a la base de datos ocurre de último.
- Una edad de -1 devuelve INVALID_AGE y no UNDERAGE. Si el orden estuviera
  invertido, el sistema le diría a esa persona que espere a cumplir años cuando
  lo que hay es un dato mal capturado.
- En el caso DEAD se usan a propósito una edad y un identificador
  perfectamente válidos. Si también fueran inválidos, la prueba pasaría sin
  demostrar cuál regla produjo el rechazo.

Cada caso aísla una sola regla: todos los demás campos se dejan válidos.

## La aserción negativa

En los tres casos de rechazo, el repositorio nunca llega a invocarse: el bloque
try con `existsById` y `save` está después de todas las validaciones. Esto
parece quitarle sentido a probarlos contra H2, pero no es así. La aserción
valiosa aquí es la negativa:

```java
assertFalse("Un menor de edad no debe quedar en la tabla", repo.existsById(101));
```

Verificar contra la base de datos real que el camino de rechazo no dejó basura
en la tabla es precisamente lo que un mock no puede afirmar con la misma
confianza, porque el mock responde lo que se le configuró y no lo que el motor
realmente almacenó.

## El caso límite

`shouldRegisterPersonAtMinimumVotingAge` prueba exactamente la frontera
`MIN_AGE`. Un operador `<=` escrito donde va `<` rechazaría a todas las
personas de 18 años, y ninguna de las otras cinco pruebas lo detectaría: la de
30 años seguiría pasando y la de 17 también.

La prueba referencia la constante `Registry.MIN_AGE` en lugar del literal 18.
Así, si mañana la edad mínima cambia, la prueba sigue verificando la frontera en
vez de quedarse verificando "los de 18 años".

## Identificadores distintos por prueba

Cada caso usa un id propio (100 a 104) aunque el `@Before` ya limpia la tabla.
Es redundancia barata: si alguien retira ese `deleteAll` en el futuro, las
pruebas siguen sin pisarse entre sí.

## Ejecución

```
mvn verify
```

Resultado: 6 pruebas en RegistryIT, 0 fallos.
