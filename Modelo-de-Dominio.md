### Operaciones principales del sistema
1. **Agregar** un producto a la despensa.
2. **Consumir** una cantidad determinada de un producto.
3. **Consultar** los próximos vencimientos de los alimentos.
4. **Buscar** un producto específico en la despensa.
5. **Actualizar** las preferencias de la despensa.

## Diagrama de dominio

```mermaid
classDiagram
    direction LR

    namespace Pantry_Aggregate {
        class Pantry {
            <<AggregateRoot>>
            +Guid OwnerId
            +String Name
        }
        class PantryItem {
            <<Entity>>
            +Guid ProductId
            +Decimal? Quantity
            +String? Unit
            +DateOnly? ExpirationDate
            +PantryItemStatus Status
        }
    }
    namespace Product_Aggregate {
        class Product {
            <<AggregateRoot>>
            +String? Barcode
            +String Name
            +String? Brand
            +String? Ingredients
            +String? Allergens
            +String? NutriScore
            +Int? NovaGroup
        }
    }
    namespace Preference_Aggregate {
        class DietaryPreference {
            <<AggregateRoot>>
            +Guid UserId
            +String WatchedAllergens
            +String WatchedIngredients
            +Bool ShowAlerts
        }
    }
    namespace PreferenceWarning_Aggregate {
        class PreferenceWarning {
            <<AggregateRoot>>
            +Guid PantryItemId
            +PreferenceEvaluationStatus Status
            +String MatchedAllergens
            +String MatchedIngredients
            +Bool IsActive
        }
    }
    namespace ExpirationWarning_Aggregate {
        class PantryItemWarning {
            <<AggregateRoot>>
            +Guid PantryItemId
            +PantryItemWarningType Type
            +DateOnly ExpirationDate
            +Bool IsActive
        }
    }
    namespace ProductNote_Aggregate {
        class ProductNote {
            <<AggregateRoot>>
            +Guid OwnerId
            +Guid ProductId
            +String Text
        }
    }
    namespace IntegrationMetrics_Aggregate {
        class ExternalApiCall {
            <<AggregateRoot>>
            +ExternalApiCallType Type
            +ExternalApiCallResult Result
            +Int? HttpStatusCode
            +Int DurationMs
        }
    }
    namespace ProfilePhoto_Aggregate {
        class ProfilePhoto {
            <<AggregateRoot>>
            +Guid UserId
            +String ContentType
            +Byte[] Content
        }
    }

    class ExpirationWarningManager {
        <<DomainService>>
    }
    class PreferenceWarningManager {
        <<DomainService>>
    }
    class PreferenceMatcher {
        <<DomainService>>
    }

    Pantry "1" *-- "*" PantryItem : contiene
    PantryItem "*" --> "1" Product : productId
    ProductNote "*" --> "1" Product : productId
    PreferenceWarning "0..1" --> "1" PantryItem : pantryItemId
    PantryItemWarning "0..1" --> "1" PantryItem : pantryItemId
    ExpirationWarningManager ..> PantryItemWarning : crea / actualiza
    PreferenceWarningManager ..> PreferenceWarning : crea / actualiza
    PreferenceWarningManager ..> PreferenceMatcher : usa
```

**Las relaciones entre Aggregates son por id, sin navegación: cada Aggregate se guarda y se carga por separado.** La única composición es `Pantry` → `PantryItem`, dentro del mismo Aggregate.

Los AppServices (`PantryItemAppService`, `ProductAppService`, `ExternalProductAppService`, `DietaryPreferenceAppService`, `ProductNoteAppService`, `IntegrationMetricsAppService`, `ProfilePhotoAppService`) acceden a cada Aggregate con el repositorio genérico de ABP, `IRepository<TEntity, Guid>`. No hay repositorios propios.

### Domain Services
| Servicio | Qué decide |
|---|---|
| `ExpirationWarningManager` | Qué advertencias de vencimiento crear, actualizar, reactivar o desactivar. Recibe "hoy" como parámetro (RF-15). |
| `PreferenceWarningManager` | Qué advertencias de preferencias crear, actualizar o desactivar (RF-12). |
| `PreferenceMatcher` | Si un producto coincide con las preferencias del usuario, no coincide o no se puede verificar. Es una clase estática y pura: no usa la base ni el usuario actual. |

## Invariantes

1. **Una cantidad no puede ser negativa.**
2. **Sólo el propietario lee o modifica su despensa, sus advertencias, sus notas y su foto** (regla 3). El propietario sale siempre de `ICurrentUser`; los datos de otro usuario responden 404.
3. **El código de barras es opcional, pero único cuando existe** (regla 4). Lo asegura un índice único filtrado en `AppProducts.Barcode`.
4. **Hay una sola advertencia por ítem y tipo: la tarea periódica actualiza, no duplica** (RF-15). Lo asegura un índice único en `PantryItemId + Type`.
5. **Hay una sola nota por usuario y producto, de hasta 1.000 caracteres, y se conserva al consumir o eliminar el ítem** (RF-14).
6. **Un ítem consumido no se borra solo: queda como historial hasta que el usuario lo elimina** (regla 6).

### Cambios respecto del TP03
| En el TP03 | Hoy en el código |
|---|---|
| Invariante 3: un ítem activo no se duplica | El mismo producto puede estar dos veces (por ejemplo, dos unidades con distinto vencimiento) |
| Invariante 4: el vencimiento no puede ser anterior al ingreso | Se acepta una fecha pasada y el ítem queda "vencido" (RF-13) |
| Invariante 5: todo producto tiene código de barras | El código es opcional y único cuando existe (regla 4) |
| `Quantity` como ValueObject | `Quantity` y `Unit` son campos opcionales de `PantryItem` |
| "No se identificó un Domain Service" | Hay tres: `ExpirationWarningManager`, `PreferenceWarningManager` y `PreferenceMatcher` |
| Sólo `Pantry` y `Product` | Además: `DietaryPreference`, `PreferenceWarning`, `PantryItemWarning`, `ProductNote`, `ExternalApiCall` y `ProfilePhoto` |
