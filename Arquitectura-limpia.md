

El proyecto separa responsabilidades en cuatro capas. La regla que las gobierna
es que las dependencias apuntan hacia adentro: el dominio no conoce a nadie, y
la infraestructura depende de las abstracciones que define la aplicación.

## Diagrama de capas

```
        delivery/rest
   RegistryController, RegistryExceptionHandler
                   |
                   v
          application/usecase
      Registry, RegistryPersistenceException
                   |
                   v          application/port/out
          domain/model    <-- RegistryRepositoryPort (interfaz)
     Person, Gender,                   ^
     RegisterResult                    | implementa
                                       |
                        infrastructure/persistence
                        RegistryRepository (JDBC)
```

## Responsabilidad de cada capa

| Capa | Contenido | Responsabilidad |
|---|---|---|
| domain | Person, Gender, RegisterResult | Modelo del negocio, sin dependencias técnicas |
| application | Registry, RegistryRepositoryPort | Coordina el caso de uso y define qué necesita del exterior |
| infrastructure | RegistryRepository, RegistryRecord | Implementa la persistencia con JDBC |
| delivery | RegistryController, RegistryExceptionHandler | Expone el sistema por HTTP y traduce excepciones a códigos |

## Por qué esto facilita las pruebas

La pieza clave es que `Registry` depende de la interfaz
`RegistryRepositoryPort`, no de la clase concreta `RegistryRepository`. Esa
inversión de dependencia es lo que permite probar el mismo caso de uso de dos
formas sin tocar su código:

- inyectando un mock del puerto, se obtiene una prueba unitaria rápida
- inyectando `RegistryRepository` sobre H2, se obtiene una prueba de integración

El cableado real, es decir qué implementación se inyecta en producción, vive en
`config/RegistryConfig.java`. Las pruebas de sistema no lo duplican a propósito:
si definieran sus propios beans, estarían probando su propio cableado en vez del
de producción.
