Responsable: Mateo

Clases: `CertificadoServicePactTest.java` (consumidor) y
`RegistraduriaProviderPactIT.java` (proveedor).

## El hueco que ninguna otra técnica cubre

Imagine que la Registraduría deja de responder texto plano y empieza a
responder `{"resultado":"VALID"}`. ¿Qué prueba se entera?

| Prueba | ¿Detecta el cambio? | Por qué |
|---|---|---|
| `RegistryWithMockTest` (mock) | No | El mock responde lo que se le configuró, no lo que responde el servicio real |
| `RegistryIT` (H2) | No | No pasa por HTTP |
| `RegistryControllerIT` (sistema) | No | Verifica al proveedor contra sí mismo; si se actualiza la prueba junto con el código, sigue verde |
| Pruebas del consumidor | Sí, pero tarde | En su propio pipeline, o peor: en producción |

Cada equipo prueba su parte, todas pasan, y el sistema completo está roto.
Ese es el problema real de los sistemas distribuidos.

## Cómo funciona el flujo dirigido por el consumidor

1. El **consumidor** (`certificados`) declara qué espera del proveedor y
   ejecuta sus pruebas contra un servidor simulado que se comporta según esa
   declaración. Como subproducto genera un archivo de **pacto** en
   `target/pacts/`.
2. El **proveedor** (`registraduria`) toma ese pacto y verifica, en su propio
   pipeline, que sigue cumpliéndolo.

Los dos servicios nunca se levantan al mismo tiempo. Cada equipo corre su
parte cuando quiere, y el acuerdo queda verificado de punta a punta.

## Qué es un `@State`

El consumidor **nombra** el estado que necesita (por ejemplo, "ya existe un
votante registrado con id 901"), pero es el **proveedor** quien sabe **cómo**
montarlo. El consumidor no sabe que hay una tabla, y no debe saberlo.

## Las tres interacciones del pacto

El pacto pasó de 2 a 3 interacciones, cada una con su `@State` en el
proveedor:

| # | Given (estado) | Uponreceiving | Respuesta esperada |
|---|---|---|---|
| 1 | no hay ningún votante registrado con id 900 | un registro de votante válido | 200, `VALID` |
| 2 | ya existe un votante registrado con id 901 | un registro de votante repetido | 200, `DUPLICATED` |
| 3 | un votante menor de edad con id 902 | un registro de votante menor de edad | 200, `UNDERAGE` |

La tercera interacción (votante menor de edad) es distinta a las otras dos:
no depende de un dato previamente guardado en la base de datos, sino de la
edad que viene en el propio cuerpo de la petición. Aun así, el proveedor
declara su `@State` correspondiente, porque Pact exige que cada `given` del
pacto tenga un método que lo monte.

Evidencia de las tres interacciones verificadas en verde:

```
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.332 s -- in edu.unisabana.tyvs.certificados.CertificadoServicePactTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.665 s -- in edu.unisabana.tyvs.registry.delivery.rest.RegistraduriaProviderPactIT
[INFO] BUILD SUCCESS
```

## Demostración de la ruptura

Para comprobar que el pacto realmente detecta una ruptura del contrato, se
siguió este procedimiento:

1. `mvn clean verify` con todo en verde.
2. En `RegistryController`, se cambió:

   ```java
   return r.name();
   ```

   por:

   ```java
   return "{\"resultado\":\"" + r.name() + "\"}";
   ```

3. Se corrió `mvn verify` de nuevo, **sin actualizar ninguna prueba**.

Resultado: tanto `RegistryControllerIT` como `RegistraduriaProviderPactIT`
fallaron:

```
[ERROR] RegistryControllerIT.shouldRegisterValidPerson:62 expected:<[VALID]> but was:<[{"resultado":"VALID"}]>
[ERROR] RegistryControllerIT.shouldReturnDeadWhenPersonIsNotAlive:95 expected:<[DEAD]> but was:<[{"resultado":"DEAD"}]>
[ERROR] RegistryControllerIT.shouldReturnDuplicatedWhenIdAlreadyRegistered:69 expected:<[VALID]> but was:<[{"resultado":"VALID"}]>
[ERROR] RegistryControllerIT.shouldReturnUnderageWhenPersonIsMinor:86 expected:<[UNDERAGE]> but was:<[{"resultado":"UNDERAGE"}]>

[ERROR] RegistraduriaProviderPactIT.verificarPacto:67 certificados - Upon un registro de votante valido
[ERROR] RegistraduriaProviderPactIT.verificarPacto:67 certificados - Upon un registro de votante menor de edad
[ERROR] RegistraduriaProviderPactIT.verificarPacto:67 certificados - Upon un registro de votante repetido
[INFO] BUILD FAILURE
```

El punto conceptual importante: si en ese momento alguien actualizara la
aserción de `RegistryControllerIT` para que espere el nuevo JSON (cambiar
`"VALID"` por `{"resultado":"VALID"}`), esa prueba de sistema volvería a
estar en verde, porque se actualizó junto con el código — es exactamente lo
que el README advierte que puede pasar. Pero **el pacto seguiría en rojo**,
porque el consumidor real (`certificados`) nunca se enteró del cambio de
formato. Esa es la diferencia que hace valioso el contract testing: es la
única técnica que detecta la ruptura desde el punto de vista de quien
realmente consume el servicio.

4. Se revirtió el cambio en `RegistryController` y se confirmó que todo
   volvió a verde:

```
[INFO] BUILD SUCCESS
```

## Qué es un Pact Broker

En este taller, `certificados` (consumidor) y `registraduria` (proveedor)
viven en el mismo repositorio, así que el proveedor puede leer el pacto
directamente de una carpeta local: `@PactFolder("target/pacts")`.

En un proyecto real eso no funciona. El consumidor viviría en **otro
repositorio**, con **otro pipeline de CI**, mantenido por **otro equipo**. El
pacto se genera cuando el consumidor corre sus pruebas en su propio pipeline,
y el equipo del proveedor no tiene forma de acceder a esa carpeta local ni de
enterarse cuándo cambió.

El **Pact Broker** es un servidor centralizado que resuelve esto: el
consumidor publica automáticamente cada pacto nuevo al Broker desde su
propio pipeline, y el proveedor, en el suyo, le pregunta al Broker por el
pacto más reciente en vez de leer una carpeta local. Ningún equipo necesita
compartir código ni coordinarse manualmente.

Además, el Broker lleva registro de qué versión del consumidor verificó
correctamente contra qué versión del proveedor. Eso permite un chequeo
llamado "can-i-deploy": antes de desplegar, se le pregunta al Broker si la
nueva versión es compatible con lo que ya está en producción. Si la
respuesta es no — como en la demostración de ruptura de esta página —, el
equipo se entera **antes** de desplegar, no después de que algo se rompa en
producción.