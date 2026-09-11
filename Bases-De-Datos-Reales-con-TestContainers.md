Responsable: Mateo

Clase: `RegistryRepositoryPostgresIT.java`
Ruta: `src/test/java/edu/unisabana/tyvs/registry/infrastructure/persistence/RegistryRepositoryPostgresIT.java`

PENDIENTE. Contenido a cubrir:

- Por qué H2 no basta: difiere de PostgreSQL en dialecto, tipos, plegado de
  identificadores y comportamiento transaccional.
- La divergencia concreta del plegado de identificadores: H2 pliega los
  identificadores sin comillas a mayúsculas y PostgreSQL a minúsculas, de modo
  que `SELECT "name"` resuelve en uno y falla en el otro pese a que el esquema
  se creó con la misma sentencia.
- Por qué el contenedor se declara static: se levanta una vez por clase, no una
  por prueba. Arrancar PostgreSQL cuesta segundos, y hacerlo en cada método
  volvería la suite inusable.
- Por qué se usa `assumeTrue` en lugar de dejar fallar: sin Docker las pruebas
  se omiten en vez de romperse. Una prueba que falla por falta de
  infraestructura enseña al equipo a ignorar el rojo.
- Comparación de tiempos entre RegistryIT (H2) y esta clase.
- Evidencia de ejecución con Docker activo.

Estado actual: en la primera corrida del equipo estas 5 pruebas aparecieron
como omitidas porque Docker Desktop no estaba levantado. Hay que ejecutarlas con
Docker activo y capturar el resultado.
