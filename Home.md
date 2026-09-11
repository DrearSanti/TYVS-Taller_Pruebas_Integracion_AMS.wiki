# Taller de Pruebas de Integración y Sistema

Repositorio: TYVS-Taller_Pruebas_Integracion_AMS
Curso: Testing y Validación de Software
Universidad de La Sabana

## Dominio del sistema

El sistema modela el registro de votantes de la Registraduría. El caso de uso
central, `registerVoter`, recibe los datos de una persona y decide si puede ser
inscrita como votante. El resultado es uno de seis valores posibles:

| Resultado | Significado |
|---|---|
| VALID | La persona cumple todos los requisitos y queda registrada |
| DUPLICATED | Ya existe un registro con ese identificador |
| UNDERAGE | La persona no alcanza la edad mínima para votar |
| INVALID_AGE | La edad está fuera del rango biológicamente posible |
| DEAD | La persona no está viva |
| INVALID | El identificador no es válido, o la persona es nula |

## Propósito del taller

Verificar el sistema más allá de las clases individuales: comprobar que las
capas se comunican correctamente, que los datos se persisten de verdad y que el
sistema responde como se espera desde su interfaz pública HTTP.

## Integrantes

| Nombre | Correo institucional | Bloque |
|---|---|---|
| Santiago Escobar | PENDIENTE | Integración con H2, matriz de pruebas |
| Antonio Benítez | PENDIENTE | Mockito, pruebas de sistema HTTP, defectos |
| Mateo Ramírez | PENDIENTE | Testcontainers, contract testing con Pact |

## Índice del Wiki

- [[Tipos de pruebas]]
- [[Arquitectura limpia]]
- [[Pruebas de integracion con H2]]
- [[Pruebas con Mockito]]
- [[Pruebas de sistema HTTP]]
- [[Bases de datos reales con Testcontainers]]
- [[Contract testing con Pact]]
- [[Matriz de pruebas]]
- [[Cobertura con JaCoCo]]
- [[Gestion de defectos]]
- [[Reflexion final]]
