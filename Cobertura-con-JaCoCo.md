Responsable: los tres, al cierre

PENDIENTE. Contenido a cubrir:

- Capturas de los dos reportes:
  - `target/site/jacoco/index.html` para las unitarias (Surefire)
  - `target/site/jacoco-it/index.html` para las de integración (Failsafe)
- Por qué hacen falta las cuatro ejecuciones declaradas en el pom
  (`prepare-agent`, `report`, `prepare-agent-integration`,
  `report-integration`): sin las dos últimas, lo que cubren las clases `*IT` no
  contaría y el 80% global sería inalcanzable.
- Cobertura global alcanzada y cobertura de los paquetes `application` y
  `delivery`.
- Qué clases no se pudieron cubrir y por qué.

Objetivo de la rúbrica: 80% o más global, 70% o más en application y delivery.
