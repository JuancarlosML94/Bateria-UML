# 6.2. Batería de ejercicios UML

## Ejercicio 1: Usuario de Streaming

```mermaid

classDiagram
    class Usuario {
        -String nombreUsuario
        -String contrasenia
        +String correo
        +cambiarPassword(String nueva)
        -validarEmail()
    }
```

## Ejercicio 2: Sistema Escolar

```mermaid

classDiagram
    class Persona {
        -String nombre
        -String DNI
    }
    class Estudiante {
        -String numeroExpediente
        -double notaMedia
    }
    Persona <|-- Estudiante
```

 ## Ejercicio 3: La Computadora

 ```mermaid

classDiagram
    class Computadora
    class PlacaBase
    class Raton

    Computadora *-- PlacaBase : tiene
    Computadora o-- Raton : tiene
```

## Ejercicio 4: Centro Comercial

```mermaid

classDiagram
    class CentroComercial
    class Tienda

    CentroComercial "1" -- "1..*" Tienda : alberga >
```

## Ejercicio 5: Sistema de Pagos

```mermaid

classDiagram
    class MetodoPago {
        <<interface>>
        +procesar(double importe)
    }
    class Tarjeta
    class Paypal
    class Carrito {
        +pagar(MetodoPago miMetodo)
    }

    MetodoPago <|.. Tarjeta
    MetodoPago <|.. Paypal
    Carrito ..> MetodoPago : usa
```

## Ejercicio 6: Biblioteca Universitaria

```mermaid

classDiagram
    class Recurso {
        -int id
        -String titulo
        +prestar()
        +devolver()
    }
    class Libro {
        -String isbn
    }
    class Revista {
        -int numeroEdicion
    }
    class Usuario {
        -String nombre
        -int numCarnet
    }

    Recurso <|-- Libro
    Recurso <|-- Revista
    Usuario "1" -- "0..*" Recurso : tiene prestados >
```