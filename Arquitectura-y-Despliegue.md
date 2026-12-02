# Arquitectura y Despliegue

## Arquitectura Adoptada
Para el desarrollo de SmartPantry hemos adoptado una arquitectura de **monolito en capas basado en ABP Application (Layered)**.

A nivel de infraestructura y operaciones, esta arquitectura se caracteriza por centralizar todo el sistema en **un único backend desplegable, administrado bajo un solo repositorio de código y un único pipeline** de integración y despliegue continuo. En este modelo **no se utilizan microservicios ni módulos que deban desplegarse de manera independiente**.

### Separación lógica de responsabilidades
Para evitar que el código se mezcle, el monolito mantiene una estricta separación lógica dividida en Presentación, Aplicación, Dominio e Infraestructura. Cada parte asume un rol específico:

* **Angular:** Implementa la interfaz de usuario con la que interactúa el cliente.
* **HttpApi/Host:** Se encarga de exponer la API del backend.
* **Application:** Funciona como el orquestador que coordina los diferentes casos de uso del sistema.
* **Domain:** Es el núcleo del proyecto, donde se define el modelo y se alojan todas las reglas de negocio.
* **EntityFrameworkCore:** Es el encargado de resolver la persistencia de los objetos en la base de datos.

### Evaluación de la arquitectura
* **Ventaja principal:** Al mantener todo centralizado, se logra una **menor complejidad** general al momento de desarrollar, realizar pruebas y ejecutar despliegues durante el transcurso de la cursada.
* **Riesgo principal:** El mayor peligro es generar **acoplamiento interno**. Si como equipo no respetamos estrictamente las responsabilidades y fronteras de cada capa, el código terminará enredado y será difícil de mantener.

## Diagrama UML de Componentes

```mermaid
flowchart TD
    %% Definición de componentes principales
    UI["«Component»<br/>Angular"]
    API["«Component»<br/>HttpApi / Host"]
    App["«Component»<br/>Application"]
    Dom["«Component»<br/>Domain"]
    EF["«Component»<br/>EntityFrameworkCore"]
    
    %% Base de datos y Sistemas externos
    DB[("«Database»<br/>Base de Datos")]
    OFF["«External System»<br/>Open Food Facts"]

    %% Conexiones simples de colaboración
    UI -->|Consume API| API
    API -->|Delega casos de uso| App
    App -->|Coordina reglas de negocio| Dom
    EF -->|Depende del modelo| Dom
    App -->|Utiliza repositorios| EF
    EF -->|Lee / Escribe| DB
    API -->|Consulta catálogo| OFF
```

### Nota: integración con Open Food Facts (RNF de Arquitectura)
- **Application** define la interfaz `IExternalProductCatalogClient`. `ExternalProductAppService` y `ProductAppService` dependen sólo de ella: no conocen `HttpClient`, las URLs ni el JSON del proveedor.
- **HttpApi.Host** tiene la implementación, `OpenFoodFactsProductCatalogClient`. Es la única clase que conoce las URLs (Product Opener v3 y Search-a-licious), los códigos HTTP y el formato de la respuesta.
- La implementación se registra con `IHttpClientFactory` en `SmartPantryHttpApiHostModule`, con una URL base, un tiempo máximo de 15 s y un `User-Agent` que identifica a la aplicación.
- Gracias a esa interfaz, las pruebas reemplazan el cliente por un mock y no dependen de Internet. Cambiar de proveedor sólo implicaría una nueva implementación en el Host.

## Diagrama UML de Despliegue Conceptual

```mermaid
flowchart TD
    %% Definición de Nodos (Dispositivos / Servidores)
    subgraph ClientNode [Dispositivo del Usuario]
        Browser["Navegador Web<br/>(Ejecuta Angular)"]
    end

    subgraph AppServerNode [Servidor de Aplicación]
        Backend["ASP.NET Core / ABP<br/>(HttpApi, Application, Domain, EF)"]
    end

    subgraph DBServerNode [Servidor de Base de Datos]
        Database[("Motor de Base de Datos")]
    end

    subgraph ExternalNode [Sistema Externo]
        OFFAPI["API de Open Food Facts"]
    end

    %% Conexiones rotuladas entre nodos
    ClientNode -->|HTTPS| AppServerNode
    AppServerNode -->|Conexión a BD| DBServerNode
    AppServerNode -->|HTTPS| ExternalNode
```
