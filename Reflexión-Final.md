## ¿Qué capas fueron más difíciles de probar y por qué?

Aporte de Santiago: la capa de aplicación fue la más difícil, pero no por una
razón técnica. Escribir las pruebas de `Registry` contra H2 no tiene misterio:
se instancia el repositorio, se inyecta y se llama al método. La dificultad
estuvo en elegir los datos de cada caso.

`registerVoter` evalúa siete condiciones en un orden fijo, y la primera que se
cumple decide el resultado. Eso significa que un dato inválido de más hace que
la prueba pase por la razón equivocada. Una persona fallecida de 17 años
devuelve DEAD, no UNDERAGE, porque la comprobación de `alive` va antes que la de
edad. Una prueba escrita con esos datos pasaría en verde sin demostrar nada
sobre la regla que dice estar probando, y nadie lo notaría hasta que alguien
borrara esa regla y la suite siguiera sin fallar.

La consecuencia práctica fue que hubo que leer la implementación antes de
escribir cada test, y dejar todos los campos válidos salvo el que se quería
ejercitar. En el caso de DEAD se usaron a propósito una edad y un identificador
correctos; en el de UNDERAGE, una persona viva con identificador positivo y edad
dentro del rango biológico posible.

El segundo punto difícil fue distinto: en los casos de rechazo, el repositorio
nunca llega a invocarse, porque las validaciones ocurren antes del bloque que
toca la base de datos. Eso hace que a primera vista no tenga sentido probarlos
contra H2. Sí lo tiene, pero la aserción valiosa es la negativa: verificar con
`assertFalse(repo.existsById(...))` que el camino de rechazo no dejó registros
en la tabla. Un mock no puede afirmar eso con la misma confianza, porque
responde lo que se le configuró y no lo que el motor almacenó.

Lo que más me sorprendió fue descubrir, ya con la matriz armada, que INVALID no
estaba probado por ninguna técnica pese a ser un caso exigido explícitamente por
el enunciado. Leyendo las clases de prueba una por una no saltaba a la vista;
solo apareció al cruzar los seis resultados posibles contra las cinco técnicas
en una cuadrícula. La matriz no es un trámite de documentación: fue lo que
encontró el hueco.
