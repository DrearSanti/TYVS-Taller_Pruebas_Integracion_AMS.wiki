Responsable: Mateo

Clases: `CertificadoServicePactTest.java` (consumidor) y
`RegistraduriaProviderPactIT.java` (proveedor).

PENDIENTE. Contenido a cubrir:

- El hueco que ninguna otra técnica cubre: si la Registraduría dejara de
  responder texto plano y pasara a responder JSON, ni el mock, ni H2, ni la
  prueba de sistema lo detectarían, porque cada una verifica al sistema contra
  sí mismo.
- Cómo funciona el flujo dirigido por el consumidor: el consumidor declara qué
  espera y genera el archivo de pacto; el proveedor lo verifica en su propio
  pipeline, sin que los dos servicios se levanten al mismo tiempo.
- Qué es un `@State` y por qué el consumidor nombra el estado pero el proveedor
  decide cómo montarlo.
- Demostración de la ruptura: cambiar el formato de respuesta en
  RegistryController, mostrar que la verificación del pacto falla, y revertir.
- Qué es un Pact Broker y por qué leer los pactos de una carpeta local no sirve
  cuando los equipos están separados.

Estado actual: el pacto tiene 2 interacciones verificadas y ambas pasan. La
rúbrica pide al menos 3, así que falta agregar una tercera con su estado
correspondiente.
