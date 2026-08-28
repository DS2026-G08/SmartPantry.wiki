### Operaciones principales del sistema
1. Agregar un producto a la despensa.
2. Consumir una cantidad determinada de un producto.
3. Consultar próximos vencimientos de los alimentos.
4. Buscar un producto específico en la despensa.
5. Actualizar preferencias de la despensa.

### Diagrama Conceptual de Clases
```mermaid
classDiagram
    %% Límite del Aggregate
    namespace Pantry_Aggregate {
        class Pantry {
            <<AggregateRoot>>
            +Guid Id
            +String Name
            +Guid OwnerId
        }
        class PantryItem {
            <<Entity>>
            +Guid Id
            +String ProductName
            +Date ExpirationDate
        }
        class Quantity {
            <<ValueObject>>
            +Decimal Value
            +String Unit
        }
    }

    class PantryAppService {
        <<ApplicationService>>
    }

    class PantryRepository {
        <<Repository>>
    }

    Pantry "1" *-- "*" PantryItem : contiene
    PantryItem "1" *-- "1" Quantity : tiene