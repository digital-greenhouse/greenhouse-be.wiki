Welcome to the greenhouse-be wiki!
# Arquitectura del Proyecto (Clean Architecture)

El proyecto `greenhouse-be` está estructurado siguiendo los principios de **Clean Architecture** (Arquitectura Limpia), aislando la lógica de negocio central de los detalles de implementación externos como la base de datos o el framework web. Además, utilizamos el estándar de Go de encapsular el código en la carpeta `internal/` para evitar importaciones no deseadas.

## Regla de Dependencia

La regla fundamental de esta arquitectura es que **las dependencias siempre apuntan hacia adentro**. 
- El `Domain` (Dominio) no depende de nada.
- El `Service` (Casos de Uso) solo depende del `Domain`.
- Los adaptadores externos (`Handler` de HTTP y `Repository` de Base de Datos) dependen del `Service` y del `Domain`.

## Diagrama (Mermaid)

```mermaid
graph TD
    %% Estilos de las capas
    classDef domain fill:#fce4ec,stroke:#f06292,stroke-width:2px,color:#880e4f
    classDef service fill:#e3f2fd,stroke:#64b5f6,stroke-width:2px,color:#0d47a1
    classDef adapter fill:#e8f5e9,stroke:#81c784,stroke-width:2px,color:#1b5e20
    classDef external fill:#f5f5f5,stroke:#9e9e9e,stroke-width:2px,color:#212121

    %% Capas Externas
    subgraph ext [Sistemas Externos]
        Client[Cliente Web / Móvil]:::external
        DB[(Base de Datos MySQL)]:::external
    end

    %% Capa de Adaptadores (Infraestructura y Delivery)
    subgraph adp [Capa de Adaptadores <br> internal/]
        HTTP[HTTP Handler / DTOs<br/>internal/http]:::adapter
        Repo[Repository<br/>internal/repository]:::adapter
    end

    %% Capa de Casos de Uso (Aplicación)
    subgraph app [Capa de Casos de Uso <br> internal/]
        Svc[Service<br/>internal/service]:::service
    end

    %% Capa de Dominio (Núcleo)
    subgraph dom [Capa de Dominio Puro <br> internal/]
        Dom[Domain: Entities & Interfaces<br/>internal/domain]:::domain
    end

    %% Flujo de Dependencias e Inversión de Control
    Client -->|Peticiones REST| HTTP
    HTTP -->|Llama a métodos de| Svc
    Svc -->|Define la lógica usando| Dom
    
    %% Inversión de Dependencias
    Repo -.->|Implementa interfaces de| Dom
    Repo -->|Consultas GORM/SQL| DB
    
    %% Inyección de Dependencias (en main.go)
    Svc -.->|Se le inyecta en runtime| Repo
```

## Estructura de Directorios

- **`cmd/api/`**: Punto de entrada de la aplicación (`main.go`). Se encarga de la configuración inicial, cargar variables de entorno, conectar a la base de datos y hacer la inyección de dependencias (ensamblar las capas).
- **`internal/domain/`**: El corazón del software. Contiene las Entidades puras de negocio (`User`) y las Interfaces que definen los contratos (`UserRepository`, `UserService`). No sabe nada de GORM, JSON ni HTTP.
- **`internal/service/`**: Contiene la lógica de negocio y las reglas de la aplicación (Casos de Uso). Orquesta el flujo de datos entre el Handler y el Repository, utilizando siempre las interfaces definidas en el Dominio.
- **`internal/repository/`**: Implementación concreta de la base de datos utilizando GORM. Contiene modelos específicos de BD (`UserDBModel`) y se encarga de traducir los datos de la base de datos a las entidades puras del Dominio y viceversa.
- **`internal/http/`**: Capa de presentación o "Delivery". 
  - **`handler/`**: Controladores que reciben las peticiones HTTP, validan los datos y llaman a los servicios.
  - **`dto/`**: Data Transfer Objects (estructuras con etiquetas `json`) para definir exactamente qué entra y qué sale de la API.
  - **`route/`**: Configuración de los endpoints y middlewares utilizando `chi`.