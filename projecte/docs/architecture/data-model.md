## Model Entitat-Relació (ER)

```mermaid
erDiagram
    CLIENT ||--o{ VENDA : realitza
    PRODUCTE ||--o{ VENDA : inclou

    CLIENT {
        int clientIds PK
        String clientNoms
        String clientEmails
        String clientTelefons
        boolean clientActius
    }

    VENDA {
        int vendaIds PK
        int vendaClientIds FK
        int vendaProducteIds FK
        int vendaQuantitats
        double vendaTotals
        String vendaDates
    }

    PRODUCTE {
        int producteIds PK
        String producteNoms
        String producteCategories
        double productePreus
        int producteEstoc
    }
```