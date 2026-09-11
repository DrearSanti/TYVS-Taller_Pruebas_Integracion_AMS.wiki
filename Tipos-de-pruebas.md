Las tres categorías que aparecen en este taller responden preguntas distintas.
Confundirlas es el error más común, y lleva a suites que parecen completas pero
dejan huecos importantes.

| | Unitaria | Integración | Sistema |
|---|---|---|---|
| Qué ejecuta | Una clase aislada | Dos o más componentes reales juntos | La aplicación completa |
| Colaboradores | Reemplazados por dobles | Reales | Reales |
| Qué verifica | Que la lógica es correcta | Que los componentes se comunican bien | Que el comportamiento externo es correcto |
| Qué detecta | Errores de lógica de negocio | Errores de SQL, esquema, tipos, transacciones | Errores de serialización, rutas, códigos HTTP |
| Qué no puede detectar | Que el INSERT está mal escrito | Que el contrato con otro servicio cambió | Qué componente interno falló |
| Velocidad | Milisegundos | Décimas de segundo | Segundos |
| Ejemplo en el repo | RegistryWithMockTest | RegistryIT | RegistryControllerIT |

## Por qué se necesitan las tres

Un mock siempre responde lo que se le dijo que respondiera, incluso si la base
de datos real haría otra cosa. Por eso una prueba con mock nunca detecta un
INSERT mal escrito. Al revés, una prueba contra H2 no puede provocar fácilmente
un fallo de conexión, y ahí el mock es la única herramienta razonable.

El caso extremo es el contrato entre servicios: ninguna de las tres categorías
anteriores detecta que el proveedor cambió el formato de su respuesta, porque
cada una verifica al sistema contra sí mismo. Ese hueco lo cubre el contract
testing, documentado en [[Contract testing con Pact]].

## Convención de nombres

El sufijo del archivo decide qué plugin de Maven lo ejecuta, y eso no es
cosmético:

- `*Test.java` lo ejecuta Surefire en la fase `mvn test`
- `*IT.java` lo ejecuta Failsafe en la fase `mvn verify`

Una prueba que abre una base de datos nunca debe llamarse `*Test`: la volvería
parte del ciclo rápido y lo haría lento y frágil. La consecuencia práctica es
que `mvn test` en este proyecto reporta BUILD SUCCESS sin haber ejecutado una
sola prueba de integración. Para verificar el trabajo hay que usar `mvn verify`.
