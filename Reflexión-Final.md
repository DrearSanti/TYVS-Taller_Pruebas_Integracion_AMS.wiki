## ¿Qué capas fueron más difíciles de probar y por qué?

## Aporte de Santiago:
La capa de aplicación fue la más difícil, pero no por una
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

## Aporte de Mateo:
En infraestructura, lo más difícil no fue escribir las pruebas sino confiar en el entorno que las corre. Un fallo de configuración (la incompatibilidad entre el cliente de Testcontainers y la versión de Docker Engine) se manifestó como pruebas omitidas, no rotas, así que el primer reto fue notar que "en verde" y "sin correr" no son lo mismo. Una vez resuelto eso, la parte más reveladora fue la divergencia de dialecto entre H2 y PostgreSQL: la misma sentencia SQL, sobre el mismo esquema, resuelve en un motor y falla en el otro, porque el estándar deja el plegado de identificadores sin comillas a discreción de cada implementación. Es el tipo de defecto que una suite que solo usa H2 nunca podría encontrar, sin importar cuántas pruebas tenga.

En el contrato con Pact, lo más difícil fue entender que "todo en verde" no significa "el sistema funciona". RegistryControllerIT verifica al proveedor contra sí mismo: si alguien cambia el formato de la respuesta y actualiza la aserción junto con el código, la prueba sigue pasando sin haber demostrado nada sobre si el consumidor real sigue pudiendo leer esa respuesta. Se comprobó forzando la ruptura: al cambiar el return del controlador para que devolviera JSON en vez de texto plano, tanto la prueba de sistema como la verificación del pacto fallaron juntas; pero si solo se hubiera corregido la aserción de la prueba de sistema, el pacto habría seguido en rojo, porque el consumidor nunca se enteró del cambio. Esa es la diferencia entre probar el proveedor y probar el contrato.