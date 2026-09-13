# Pruebas con Mockito

## Qué es un doble de prueba y para qué sirve aquí

Un mock es un objeto que sustituye a un colaborador real y del que se puede
programar tanto lo que devuelve como lo que registra. En este proyecto el
colaborador sustituido es `RegistryRepositoryPort`, el puerto de salida hacia la
persistencia.

Sustituirlo permite dos cosas que con una base de datos real serían difíciles o
imposibles:

1. **Aislar el caso de uso.** Las pruebas de `RegistryWithMockTest` verifican las
   reglas de negocio de `Registry` sin levantar H2, sin esquema y sin datos
   previos. Corren en milisegundos.
2. **Provocar fallos de infraestructura a voluntad.** Simular una conexión
   perdida contra una base de datos real exige apagarla en mitad de la prueba.
   Con un mock es una línea.

## Esta clase NO es una prueba de integración

Pese a estar en un taller de pruebas de integración, `RegistryWithMockTest` es
una **prueba unitaria**. Si todos los colaboradores están simulados, no se está
integrando nada: se ejercita `Registry` en aislamiento total.

Esa distinción tiene una consecuencia concreta en el proyecto, y es la razón del
nombre del archivo:

| | Termina en | La ejecuta | Fase de Maven |
|---|---|---|---|
| `RegistryWithMockTest` | `*Test` | Surefire | `mvn test` |
| `RegistryIT`, `RegistryControllerIT` | `*IT` | Failsafe | `mvn verify` |

Por eso `RegistryWithMockTest` aparece en el bloque de 14 pruebas de Surefire y
no en el de 21 de Failsafe. La convención de nombres no es estética: es lo que
decide qué plugin corre cada clase.

## Los dos casos que exige la rúbrica

### Caso 1 — El repositorio no tiene el id y `save()` sí se invoca

```java
@Test
public void shouldSaveWhenPersonIsValid() throws Exception {
    // Arrange
    when(repo.existsById(8)).thenReturn(false);
    Person p = new Person("Luis", 8, 30, Gender.MALE, true);

    // Act
    RegisterResult result = registry.registerVoter(p);

    // Assert
    assertEquals(RegisterResult.VALID, result);
    verify(repo, times(1)).save(8, "Luis", 30, true);
}
```

Aquí hay dos aserciones de naturaleza distinta, y la segunda es la interesante.
`assertEquals` comprueba **estado**: qué devolvió el método. `verify` comprueba
**comportamiento**: que el caso de uso colaboró con su puerto, una sola vez y
con esos argumentos exactos.

Nótese lo que esta prueba NO verifica: que el dato quedó guardado. No hay base
de datos, así que no hay nada que consultar después. Confirmar la persistencia
real es trabajo de `RegistryIT` y de `RegistryRepositoryPostgresIT`. Un mock
solo puede decir que la llamada ocurrió, no que tuvo efecto.

### Caso 2 — El repositorio falla y el error se traduce

```java
@Test
public void shouldWrapPersistenceFailure() throws Exception {
    // Arrange: el puerto falla al consultar
    when(repo.existsById(9)).thenThrow(new java.sql.SQLException("conexion perdida"));
    Person p = new Person("Eva", 9, 30, Gender.FEMALE, true);

    // Act + Assert
    try {
        registry.registerVoter(p);
        fail("Se esperaba RegistryPersistenceException");
    } catch (RegistryPersistenceException expected) {
        assertEquals(java.sql.SQLException.class, expected.getCause().getClass());
    }
}
```

Este es el ejemplo canónico de para qué sirve un mock. Provocar una
`SQLException` con una base de datos real exigiría apagarla justo entre la
apertura de la conexión y la consulta; con el doble es una instrucción.

La aserción no se queda en "lanzó la excepción esperada": comprueba además que
la causa original se conserva (`getCause()`). Una traducción que descartara la
excepción original dejaría al equipo de operaciones sin la traza del fallo real,
y la prueba pasaría igual si solo verificáramos el tipo.

## Qué más cubre la clase

Además de esos dos, `RegistryWithMockTest` tiene **11 pruebas** en total. Vale
la pena señalar un patrón que se repite en varias:

```java
@Test
public void shouldRejectUnderageWithoutTouchingRepository() throws Exception {
    Person menor = new Person("Sara", 10, 17, Gender.FEMALE, true);

    RegisterResult result = registry.registerVoter(menor);

    assertEquals(RegisterResult.UNDERAGE, result);
    verifyNoInteractions(repo);
}
```

`verifyNoInteractions(repo)` afirma algo que ninguna prueba de estado podría:
que rechazar a un menor de edad **no costó una consulta a la base de datos**.
Es una aserción sobre lo que el código *no* hizo, y solo un doble de prueba
puede darla. Aparece también en los casos de persona nula, id no positivo,
persona fallecida y edad fuera del rango biológico: todas son reglas que se
resuelven en el dominio y no deberían tocar infraestructura.

La clase incluye además los valores límite de la frontera entre `UNDERAGE` e
`INVALID_AGE` (edad `0`) y de la edad máxima (`Registry.MAX_AGE`).

## Preparación común

```java
@Before
public void setUp() {
    repo = mock(RegistryRepositoryPort.class);
    registry = new Registry(repo);
}
```

Cada prueba recibe un mock nuevo. Como Mockito registra las invocaciones que
recibe, compartir la instancia haría que `verify` y `verifyNoInteractions`
vieran llamadas de pruebas anteriores y el resultado dependiera del orden de
ejecución.