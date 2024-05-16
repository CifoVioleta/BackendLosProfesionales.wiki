# classDiagram
```mermaid
   classDiagram
    class User {
        -String name
        -String email
        -String password
        +register()
        +login()
    }
    
    class Professional {
        -String dniNif
        -String companyName?
        -Competence[] competences
        +CRUDprofessional()
        +switchCompetenceState()
        +acceptProjectRequest()
        +finishedProjectRequest()

    }
    
    class Employer {
        -String dniNif
        -String companyName
        -String cif
        +CRUDemployer()
        +projectRequest()
        +acceptFinishedProjectRequest()
    }
    
    class Competence {
        -String typeOfCompetence
        -Professional professional
        -String competenceState
        +CRUDcompetence()

    }
    
    class Project {
        -Competence[] competences
        -Employer employer
        -Professional professional
        -String projectState
        -ObjectLiteral[] projectDates 
        +CRUDproject() 


    }
    
    User <|-- Professional
    User <|-- Employer
    Professional <-- Competence
    Employer <-- Project
    Professional <-- Project
    Professional --> Project: acceptProjectRequest()
    Professional --> Project: finishedProjectRequest()
    Professional --> Competence: switchCompetenceState()
    Employer --> Project: projectRequest()
    Employer --> Project: acceptFinishedProjectRequest()

```

Un proyecto puede constar de varias competencias de un mismo profesional...


---
# Entity Relationship Diagram
```mermaid
erDiagram
    PROFESSIONAL ||--|{ COMPETENCE : has
    PROFESSIONAL{
        string dniNif PK
        String companyName
        Competence[] competences
    }
    COMPETENCE {
        String competence_id PK
        String typeOfCompetence
        String description
        String competenceState
        String professional_dniNif FK
    }
    PROFESSIONAL ||--o{ PROJECT : execute
    PROJECT {
        String project_id PK
        String employer_dniNif FK
        String professional_dniNif FK
        String projectState
        ObjectLiteral[] projectDates
    }
    EMPLOYER ||--o{ PROJECT : requests 
    EMPLOYER{
        string dniNif PK
        String companyName
        String cif
    }
```

# Iteraciones de código

| Versión del proyecto | Commit | Estado | Detalle |
|-----------------|--------|-------------|----------|
| project v0.1    | Entidades: Professional, Competence y Employer con sus respectivos Controladores, Servicios y Repositorios. Un StartFillingDB que sobreescribe el método run de ApplicationRunner y rellena la base de datos h2 de Profesionales y Empleadores | [GitHub v.0.1](https://github.com/enchufin/losProfesionales_sandBox/tree/47e267f24232b26f9c32677269c9664cf4b51831) | [47e267f](https://github.com/enchufin/losProfesionales_sandBox/commit/47e267f24232b26f9c32677269c9664cf4b51831)  |
