### Operaciones principales del sistema
1. Agregar un producto a la despensa.
2. Consumir una cantidad determinada de un producto.
3. Consultar próximos vencimientos de los alimentos.
4. Buscar un producto específico en la despensa.
5. Actualizar preferencias de la despensa.

## Diagrama UML de Clases Conceptual

```mermaid
classDiagram
    namespace Pantry_Aggregate {
        class Pantry {
            <<AggregateRoot>>
            +String id
            +String name
            +String ownerId
        }
        class PantryItem {
            <<Entity>>
            +String id
            +String productId
            +Date expirationDate
        }
        class Quantity {
            <<ValueObject>>
            +Decimal value
            +String unit
        }
    }

    namespace Product_Aggregate {
        class Product {
            <<AggregateRoot>>
            +String barcode
            +String name
            +String brand
        }
    }

    class PantryAppService {
        <<ApplicationService>>
    }
    class PantryRepository {
        <<Repository>>
    }
    class ProductRepository {
        <<Repository>>
    }

    Pantry "1" *-- "*" PantryItem : contiene
    PantryItem "1" *-- "1" Quantity : tiene
```

*No se identificó un Domain Service necesario en este modelo inicial.*

---

## Invariantes:

* Una cantidad no puede ser negativa.
* Sólo el propietario puede modificar su despensa.
* Un ítem activo no se duplica dentro de la misma despensa.
* La fecha de vencimiento de un ítem no puede ser anterior a la fecha actual de ingreso.
* Todo producto registrado en el sistema debe tener obligatoriamente un código de barras.