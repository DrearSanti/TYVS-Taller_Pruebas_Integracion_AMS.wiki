# Pruebas de sistema HTTP

## Qué es una prueba de sistema y en qué se diferencia

`RegistryControllerIT` levanta la aplicación **completa** y la ejercita por HTTP, igual que lo haría un cliente real. No hay mocks, no hay acceso directo a clases internas: entra un JSON por el endpoint y sale una respuesta con su código de estado.

Es el extremo opuesto de `RegistryWithMockTest`. Aquella prueba aísla el caso de uso de todo lo demás; esta ejercita la cadena entera — Tomcat, el `DispatcherServlet`, la deserialización del JSON, el controlador, el caso de uso, el repositorio y H2 — sin conocer ninguna de esas piezas por dentro. Por eso se llama prueba de **caja negra**: solo ve lo que un consumidor externo vería.

## Configuración de la clase

```java
@RunWith(SpringRunner.class)
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@TestPropertySource(properties = "registry.jdbc-url=jdbc:h2:mem:regdb_ctrl_it;DB_CLOSE_DELAY=-1")
public class RegistryControllerIT {

    @Autowired
    private TestRestTemplate rest;
```

Tres decisiones de diseño que conviene notar:

**1. No define beans propios.** El cableado real vive en `RegistryConfig`. Si la prueba lo duplicara, estaría verificando su propio cableado en vez del de producción — y además rompería el contexto por nombres de bean repetidos. La prueba consume la aplicación tal como se despliega.

**2. Usa su propia base de datos.** El nombre `regdb_ctrl_it` no es arbitrario: H2 con `DB_CLOSE_DELAY=-1` sobrevive mientras viva la JVM, y Surefire y Failsafe reutilizan la JVM entre clases de prueba. Sin un nombre distinto, un id insertado aquí reaparecería en `RegistryIT` y viceversa, y el resultado de cada prueba dependería del orden de ejecución. Cada clase que toca H2 en este proyecto tiene su propio nombre de base: `regdb_ctrl_it`, `regdb_dialect`, etc.

**3. `RANDOM_PORT` en vez de puerto fijo.** Un puerto fijo haría fallar la prueba si algo más está escuchando en 8080, que es justo lo que pasa si alguien dejó la aplicación corriendo mientras prueba con Postman.

## El método auxiliar

Las cinco pruebas comparten el mismo envío:

```java
private ResponseEntity<String> register(String json) {
    HttpHeaders headers = new HttpHeaders();
    headers.setContentType(MediaType.APPLICATION_JSON);
    return rest.postForEntity("/register", new HttpEntity<>(json, headers), String.class);
}
```

El `Content-Type: application/json` es explícito. Sin esa cabecera el servidor rechaza la petición antes de llegar al controlador — es la misma configuración que hay que poner a mano al reproducir estos casos en Postman.

## Aserciones reales, no la palabra clave `assert`

Todas las pruebas usan `assertEquals` de JUnit, nunca la palabra clave `assert` de Java. La diferencia importa:

```java
assertEquals(HttpStatus.OK, resp.getStatusCode());   // siempre se evalúa
assert resp.getStatusCode() == HttpStatus.OK;        // solo con -ea activado
```

La palabra clave `assert` está deshabilitada por defecto en la JVM. Sin el flag `-ea`, esa línea no se ejecuta y **la prueba pasaría siempre**, incluso con la respuesta equivocada. El Test Runner de VS Code no activa ese flag.

## Los dos extremos

### Caso exitoso — 200 con body `VALID`

```java
@Test
public void shouldRegisterValidPerson() {
    // Arrange
    String json = "{\"name\":\"Ana\",\"id\":100,\"age\":30,\"gender\":\"FEMALE\",\"alive\":true}";

    // Act
    ResponseEntity<String> resp = register(json);

    // Assert
    assertEquals(HttpStatus.OK, resp.getStatusCode());
    assertEquals("VALID", resp.getBody());
}
```

> <img width="921" height="518" alt="image" src="https://github.com/user-attachments/assets/26768fb3-c8b4-4f2e-b835-a8f980633293" /> — Postman mostrando el POST a `/register` con este JSON, la respuesta `200 OK` y el body `VALID`.

### Caso de entrada inválida — 400

```java
@Test
public void shouldReturnBadRequestWhenGenderIsNotValid() {
    ResponseEntity<String> resp = register(
            "{\"name\":\"Eva\",\"id\":104,\"age\":30,\"gender\":\"X\",\"alive\":true}");

    assertEquals(HttpStatus.BAD_REQUEST, resp.getStatusCode());
}
```

`"X"` no es un valor del enum `Gender`. Sin manejo de error, la `IllegalArgumentException` que lanza la deserialización se propagaría como un
**500 Internal Server Error**, que le diría al cliente que el fallo es del servidor. El `@RestControllerAdvice` de `RegistryExceptionHandler` la traduce a **400 Bad Request**, que es lo correcto: el error está en la petición.

Este caso está documentado como Defecto 05 en `defectos.md`.

> <img width="921" height="508" alt="image" src="https://github.com/user-attachments/assets/c85607cc-841c-42d0-9956-81f7a60e3c24" /> — Postman mostrando el POST con `"gender":"X"` y la respuesta `400 Bad Request`.

## Las otras tres pruebas

| Prueba | Escenario | Respuesta esperada |
|---|---|---|
| `shouldReturnDuplicatedWhenIdAlreadyRegistered` | Registrar el id 101 y volver a intentarlo | `200` con body `DUPLICATED` |
| `shouldReturnUnderageWhenPersonIsMinor` | Persona de 17 años | `200` con body `UNDERAGE` |
| `shouldReturnDeadWhenPersonIsNotAlive` | Persona con `alive: false` | `200` con body `DEAD` |

Vale la pena notar por qué estas tres devuelven **200 y no un código de error**: un resultado `DUPLICATED` o `UNDERAGE` no es un fallo de la petición, es la respuesta correcta del negocio a una petición bien formada. El 400 se reserva para lo que el cliente escribió mal, como un género que no existe. Confundir ambos casos es un error frecuente de diseño de APIs.

`shouldReturnDuplicatedWhenIdAlreadyRegistered` tiene además una particularidad: su fase de Arrange incluye una llamada previa a `/register` para dejar el id ocupado. El estado de partida de esa prueba no es "base vacía" sino "ya hay alguien registrado con ese documento".

> <img width="921" height="507" alt="image" src="https://github.com/user-attachments/assets/ca670374-ee19-46e9-afc5-4c6cad29e0db" /> — El caso `DUPLICATED`: dos POST seguidos con el mismo id, el segundo devolviendo `DUPLICATED`.

## Resultado de la ejecución

Se ejecutan con `mvn verify`. Failsafe solo recoge `*IT.java`, así que con `mvn test` estas cinco pruebas **no se ejecutan** — la convención de nombres es lo que las mantiene fuera del ciclo rápido.