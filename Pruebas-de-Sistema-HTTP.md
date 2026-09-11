Responsable: Antonio

Clase: `RegistryControllerIT.java`
Ruta: `src/test/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryControllerIT.java`

PENDIENTE. Contenido a cubrir:

- Explicación de la prueba como caja negra: el test no conoce las clases
  internas, solo el endpoint POST /register.
- Por qué la clase usa una base de datos con nombre propio
  (`regdb_ctrl_it`) y no `regdb`: Surefire y Failsafe reutilizan la JVM entre
  clases, así que sin un nombre distinto un id insertado aquí reaparecería en
  otra prueba.
- Escenarios cubiertos y su código de estado: al menos un caso 200 y un caso
  400.
- Evidencias de ejecución: capturas de Postman o de la terminal con las
  respuestas obtenidas.

Estado actual: la clase ya tiene 5 pruebas que pasan. Falta verificar contra la
rúbrica si cubren tanto el caso 200 como el 400.
