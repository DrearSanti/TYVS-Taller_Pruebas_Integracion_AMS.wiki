Responsable: los tres

## ¿Qué capas fueron más difíciles de probar y por qué?

Aporte de Santiago: la dificultad en la capa de aplicación no estuvo en
escribir las pruebas sino en elegir los datos. Como las validaciones se evalúan
en un orden fijo, un dato inválido de más hace que la prueba pase por la razón
equivocada. Una persona fallecida de 17 años devuelve DEAD, no UNDERAGE, y una
prueba escrita con esos datos pasaría sin demostrar nada sobre la regla de edad.
Aislar una regla por caso obligó a leer la implementación antes de escribir el
test.

PENDIENTE: aportes de Antonio y Mateo.

## ¿Qué beneficios observas en usar mocks frente a H2 o base real?

PENDIENTE.

## ¿Cómo mejorarías el diseño de RegistryController o RegistryRepository para facilitar las pruebas automáticas?

PENDIENTE.

## ¿Qué aprendiste sobre integración continua al ejecutar tus pruebas con Maven y JaCoCo?

PENDIENTE.
