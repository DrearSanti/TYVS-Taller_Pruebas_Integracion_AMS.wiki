Responsable: Antonio

Este contenido se entrega también en el archivo `defectos.md` del repositorio.

PENDIENTE. Formato por cada defecto:

- Caso probado
- Resultado esperado y resultado obtenido
- Causa probable
- Estado: Abierto, En progreso o Resuelto
- Evidencia: fragmento de log o captura

## Candidato ya detectado

Al correr `mvn verify`, Spring Boot emite una advertencia por encontrar dos
copias de la clase `org.json.JSONObject` en el classpath, una proveniente de
android-json y otra de la librería json. Cuál de las dos gana depende del orden
del classpath, lo que hace el comportamiento en tiempo de ejecución
impredecible. Es un caso real, reproducible y documentable.
