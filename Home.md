## ER

```mermaid
erDiagram
    History |{optionally to|| User : has

    Session |{optionally to|| User : has

    History {
        int id PK
        varchar search
        timestamp createdAt
        int userId FK
        varchar companyName
        int totalJobs
    }


    User {
        uuid id PK
        varchar username  UK
        varchar email  UK
        varchar firstName 
        varchar lastName
        hex password 
    }

    Session {
        varchar token PK
        int userId FK
        int expiresIn
        timestamp createdAt
    }

```