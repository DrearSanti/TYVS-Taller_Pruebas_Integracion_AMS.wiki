Responsable: Antonio

Clase: `RegistryWithMockTest.java`
Ruta: `src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryWithMockTest.java`

PENDIENTE. Contenido a cubrir:

- Aclaración de por qué esta clase, pese al nombre del taller, es una prueba
  unitaria y no de integración: si todos los colaboradores están simulados, no
  se está integrando nada.
- Ejemplos de uso de `when(...)`, `verify(...)` y `never(...)` con el código
  real del repositorio.
- Al menos dos pruebas, una de ellas verificando que `save` se invoca cuando
  `existsById` devuelve false.
- Caso de excepción controlada: simular una SQLException y verificar que
  `Registry` la traduce a `RegistryPersistenceException`. Este escenario es
  prácticamente imposible de provocar con una base de datos real, y es el
  ejemplo canónico de para qué sirve un mock.
- Enlaces al código de cada test.

Ver también [[Tipos de pruebas]] para la comparación entre mock e integración.
