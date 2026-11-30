+----------------------------------+         +------------------------------------+
|              CLIENT              |         |               VENDA                |
+----------------------------------+         +------------------------------------+
| PK int     clientIds (101..)     | 1    0..* | PK int    vendaIds (1001..)      |
|    String  clientNoms            |--------<| FK int    vendaClientIds           |
|    String  clientEmails          | realitza| FK int    vendaProducteIds         |
|    String  clientTelefons        |         |    int    vendaQuantitats          |
|    boolean clientActius          |         |    double vendaTotals              |
+----------------------------------+         |    String vendaDates (AAAA-MM-DD)  |
+------------------------------------+
^ 0..*
| inclou
| 1
+------------------------------------+
|              PRODUCTE              |
+------------------------------------+
| PK int    producteIds (1..)        |
|    String producteNoms             |
|    String producteCategories       |
|    double productePreus            |
|    int    producteEstoc            |
+------------------------------------+