# Documento técnico — SmartPantry (Grupo 08)

## 1. Stack
| Capa | Tecnología |
|---|---|
| Backend | ABP Framework 10.6, plantilla *layered* (DDD), sobre .NET 10 |
| Persistencia | Entity Framework Core con SQL Server |
| Identidad | Módulos Account e Identity de ABP, con OpenIddict como servidor de tokens |
| Frontend | Angular 22 con `@abp/ng.*` y el tema LeptonX Lite |
| Pruebas | xUnit, Shouldly y NSubstitute (backend); Jasmine y Karma (Angular) |
| CI | GitHub Actions |

## 2. Arquitectura
Detalle y diagramas en [Arquitectura y Despliegue](Arquitectura-y-Despliegue). Una frase por capa:
- **Domain.Shared:** constantes, enums, códigos de error y textos localizados (es/en), compartidos por todas las capas.
- **Domain:** Aggregates, invariantes y Domain Services (`ExpirationWarningManager`, `PreferenceWarningManager`, `PreferenceMatcher`). Ver [Modelo de Dominio](Modelo-de-Dominio).
- **Application.Contracts:** interfaces de los AppServices, DTOs y permisos.
- **Application:** AppServices (casos de uso), la tarea periódica y la interfaz `IExternalProductCatalogClient`.
- **EntityFrameworkCore:** `SmartPantryDbContext`, configuración de tablas e índices, y migraciones.
- **HttpApi.Host:** API REST, servidor de identidad, Swagger y el cliente real de Open Food Facts.
- **DbMigrator:** aplica las migraciones y carga los datos iniciales.
- **angular:** SPA que consume la API a través de proxies.

## 3. Integración con Open Food Facts
- **Por código (RF-05, RF-07):** Product Opener API v3 (`/api/v3/product/{código}`), pidiendo sólo los campos que se usan.
- **Por texto (RF-06):** Search-a-licious (`search.openfoodfacts.org/search`), que busca a la vez por nombre, marca y categoría.
- **Interfaz:** `IExternalProductCatalogClient` está en Application; `OpenFoodFactsProductCatalogClient` en el Host es la única clase que conoce URLs, códigos HTTP y JSON.
- **Configuración del cliente:** `IHttpClientFactory` con tiempo máximo de **15 s** y `User-Agent` identificable. No hay claves: la API es pública.
- **Mapeo de respuestas:** 404 o producto inexistente → `NotFound`. **429 → `RateLimited`**. Otro error HTTP, tiempo agotado, sin conexión o JSON no interpretable → `ServiceUnavailable`. La pantalla muestra un mensaje distinto para cada caso.
- **Texto de búsqueda sanitizado:** se reduce a letras, números y espacios antes de enviarlo.
- **Datos faltantes (RF-09):** todos los datos del producto son opcionales; no se inventan valores.
- **Log y métricas (HU-05, regla 5):** cada llamada se registra con tipo, resultado, código HTTP y duración, en el log (`Open Food Facts - {Call}: {Result} ({ElapsedMilliseconds} ms)`) y en la tabla `AppExternalApiCalls`. En la tabla no se guardan el usuario, el código, el texto buscado ni la respuesta. El log incluye el código de barras (dato público del producto), pero nunca el texto buscado. El registro usa su propia unidad de trabajo, así queda guardado aunque la búsqueda falle.

## 4. Seguridad
- **Login:** el de ABP (Account + Identity) con OpenIddict. Angular usa el flujo *authorization code*; Swagger ofrece `oidc` y `Bearer`.
- **`[Authorize]` en cada AppService:** sin sesión ni token, todo responde 401.
- **Propiedad de los datos:** el propietario sale siempre de `ICurrentUser`; ningún endpoint recibe un id de usuario. Los datos de otro usuario responden **404**, igual que los inexistentes, para no revelar que existen (regla 3).
- **Permisos:** `SmartPantry.IntegrationMetrics` (métricas, sólo admin) y `SmartPantry.Products.Edit` / `.Delete` (catálogo compartido). Sin el permiso responden 403. En Angular, `permissionGuard` y `requiredPolicy` ocultan rutas y menús, pero la protección real está en el servidor.
- **Validación de entrada:** DTOs con atributos de validación y reglas repetidas en el dominio (largos, rangos, alérgenos conocidos, foto de hasta 512 KB verificada por sus primeros bytes).
- **Secretos:** `CertificatePassPhrase` y `DefaultPassPhrase` del `appsettings.json` son sólo de desarrollo. En `stg` y `prod` se cargan con variables de entorno o `dotnet user-secrets`. Nunca se suben contraseñas, tokens ni passphrases al repositorio, al README, a la Wiki ni a los PRs.

## 5. Tarea periódica (RF-15)
- `ExpirationWarningWorker` (`AsyncPeriodicBackgroundWorkerBase`) corre **una vez por hora** y al iniciar el Host.
- **Umbral de 3 días**, con el día límite incluido. Los vencidos mantienen la advertencia hasta que se consuman o se corrija la fecha.
- **"Hoy" es el día calendario de Argentina** (`ArgentinaCalendar`, zona `America/Argentina/Buenos_Aires`), calculado a partir de la hora UTC del servidor.
- **Idempotencia:** una advertencia por ítem y tipo (índice único). La misma fila se actualiza, se desactiva y se reactiva; si dos ejecuciones se superponen, la base rechaza el duplicado.
- El worker no usa `ICurrentUser`: el propietario sale de los datos guardados.

## 6. Decisiones por funcionalidad
| RF / HU | Decisión | Motivo | PR |
|---|---|---|---|
| RF-01, RF-04 | Login y administración de usuarios de ABP, sin login propio | Evita reimplementar seguridad; Identity ya trae usuarios, roles y bloqueo | #25 |
| RF-02 | Foto en la base (`ProfilePhoto`), hasta 512 KB, tipo según los primeros bytes | Un solo archivo chico por usuario no justifica BLOB Storing; la extensión la controla el cliente | #46 |
| RF-03, RF-12 | Advertencias informativas: "coincide", "no coincide" o "no verificable", nunca "apto" | Los datos de terceros pueden estar incompletos; regla 1 y RNF de Ética | #34 |
| RF-05, RF-06 | Interfaz `IExternalProductCatalogClient` con la implementación en el Host | Aísla al proveedor y permite probar sin Internet | #18, #31 |
| RF-07, RF-09 | Todos los datos del producto opcionales, incluida la marca | Muchos productos de Open Food Facts no la informan | #31 |
| RF-08 | `SaveFromExternalAsync` recibe el código (y un nombre sólo si el proveedor no lo informa) y vuelve a consultar al proveedor; índice único filtrado | No confiar en datos armados por el navegador; evitar duplicados (regla 4) | #31 |
| RF-10, RF-11 | Ítems de otro usuario responden 404; los consumidos se conservan como historial | No revelar datos ajenos (regla 3); regla 6 | #28, #31 |
| RF-13 | El servidor calcula el estado de vencimiento; la UI no repite el umbral | Una sola fuente de verdad para la regla y la fecha de hoy | #36 |
| RF-14 | Una nota por usuario y producto, que sobrevive al ítem | Las decisiones de compra son sobre el producto, no sobre una unidad | #38 |
| RF-15 | Worker horario idempotente con índice único | Evita advertencias duplicadas aunque dos ejecuciones se superpongan | #22 |
| HU-05 | Métricas con agrupaciones en la base y unidad de trabajo propia para el registro | No traer todas las filas a memoria; registrar también las llamadas que fallan | #42 |
| Catálogo | Editar y eliminar productos requieren permiso | El catálogo es compartido entre usuarios | #41 |
| Limpieza | Se quitaron Books y Authors del tutorial de ABP | No forman parte del dominio | #44 |

> **Para la defensa:** cada integrante explica al menos una decisión técnica y una funcionalidad de esta tabla. Conviene repartir las filas antes.

## 7. Pruebas y CI
| Proyecto | Pruebas | Qué cubre |
|---|---|---|
| `SmartPantry.Domain.Tests` | 90 | Reglas puras: vencimientos, calendario, preferencias, notas, foto de perfil y métricas |
| `SmartPantry.Application.Tests` | 23 | AppServices sin base de datos; Open Food Facts reemplazado por un **mock** (NSubstitute) |
| `SmartPantry.EntityFrameworkCore.Tests` | 74 | AppServices contra SQLite en memoria: propiedad, aislamiento entre usuarios, índices únicos y métricas |
| Angular | 78 | Una spec por pantalla, con los proxies mockeados |
| **Total** | **265** | |

**Ninguna prueba depende de Internet ni de SQL Server.** La CI (`.github/workflows/ci.yml`) corre en cada push a `main` y `feature/*` y en cada PR a `main` y `stg`, con dos trabajos: backend (.NET 10: compilar y probar) y frontend (Node 24: instalar, compilar y probar).

## 8. Limitaciones conocidas
- **Datos de terceros incompletos:** Open Food Facts es colaborativo; muchos productos no traen ingredientes, alérgenos o marca. En esos casos la advertencia es "no verificable".
- **Búsqueda por texto limitada a 1.000 resultados** navegables, por cómo pagina el proveedor.
- **Sin borrado de métricas viejas:** la tabla `AppExternalApiCalls` crece sin límite; queda como mejora.
- **Configuración de Open Food Facts fija en el código** (URL, timeout, `User-Agent`); se podría pasar a `appsettings.json`.
- **Sin notificaciones push ni correo:** las advertencias se ven al entrar a la aplicación.
- **Secretos de desarrollo versionados** en `appsettings.json`, como los deja la plantilla de ABP; en `stg` y `prod` deben reemplazarse.
