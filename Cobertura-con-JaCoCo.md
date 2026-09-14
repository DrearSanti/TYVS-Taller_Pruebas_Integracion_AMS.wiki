## Los tres reportes

El `pom.xml` genera tres reportes distintos, y elegir el correcto importa:

| Ruta | Qué mide |
|---|---|
| target/site/jacoco/index.html | solo las pruebas unitarias, vía Surefire |
| target/site/jacoco-it/index.html | solo las de integración y sistema, vía Failsafe |
| target/site/jacoco-merged/index.html | ambas fusionadas |

El tercero es el que refleja la cobertura real del proyecto y el que se usa para
verificar el umbral de la rúbrica. Los dos primeros ignoran, cada uno, la mitad
del esfuerzo de pruebas: por separado ninguno alcanza el 80%, no porque falte
cobertura sino porque cada uno solo ve su propia mitad.

Para que el fusionado exista, el `pom.xml` declara dos ejecuciones adicionales
del plugin más allá de las cuatro habituales: `merge-results`, que combina
`jacoco.exec` y `jacoco-it.exec` en `jacoco-merged.exec`, y `merged-report`, que
genera el HTML a partir de ese archivo.

## Resultado alcanzado

Reporte fusionado, 14 clases analizadas:

| Paquete | Instrucciones | Ramas |
|---|---|---|
| application.usecase | 100% | 100% |
| config | 100% | n/a |
| certificados | 100% | 100% |
| domain.model | 97% | n/a |
| delivery.rest | 80% | n/a |
| domain.model.rq | 67% | n/a |
| infrastructure.persistence | 61% | 0% |
| registry (arranque) | 37% | n/a |
| **Total** | **81%** | **80%** |

Contra los umbrales exigidos:

| Criterio | Exigido | Alcanzado |
|---|---|---|
| Cobertura global | 80% | 81% |
| Paquete application | 70% | 100% |
| Paquete delivery | 70% | 80% |

Los tres se cumplen.

## Qué quedó sin cubrir y por qué

### Ramas de infrastructure.persistence al 0%

Es el punto más débil del reporte. `RegistryRepository` tiene 15 puntos de
complejidad ciclomática y ninguna rama ejercitada en ambos sentidos. Las pruebas
de integración recorren el camino feliz de cada método, pero no los caminos
alternativos: bloques `catch`, comprobaciones de resultado vacío y cierres de
recursos quedan sin ejercitar en su rama negativa.

La causa es que provocar esos caminos requiere que la base de datos falle, y una
base de datos en memoria que funciona correctamente no falla a voluntad. Es
justamente el escenario que los dobles de prueba resuelven, y por eso la prueba
de `SQLException` con Mockito, pendiente en la matriz, es la que más subiría
este número.

### Paquete de arranque al 37%

`RegistryApplication` contiene el método `main` y la anotación de Spring Boot.
Su código se ejecuta al levantar el contexto en las pruebas de sistema, pero el
`main` en sí nunca se invoca desde una prueba. Cubrirlo no aportaría información
sobre la corrección del sistema, así que se deja como está.

### PersonDTO al 67%

Los accesores del DTO se cubren en proporción a las combinaciones de JSON que
recorren las pruebas de sistema. Ampliar los escenarios HTTP subiría este número
de forma automática, sin escribir pruebas específicas para el DTO.

## Margen

El 81% deja un punto sobre el umbral. Cualquier código nuevo que se agregue sin
pruebas puede hacer caer el total por debajo del 80% sin que nadie lo note, así
que conviene volver a generar el reporte fusionado antes de la entrega final.

## Ejecución

```
cd registraduria
mvn clean verify
```

Los tres reportes se generan en la fase `verify`. El fusionado queda en
`target/site/jacoco-merged/index.html`.
