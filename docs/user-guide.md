# Manual d'Usuari — TechShop E-Commerce

Guia d'ús de l'aplicació de gestió de la botiga en línia **TechShop** (`projecte/Main.java`), corresponent a la gestió de **Clients** i **Catàleg de Productes i Estoc**.

---

## 1. Taula Resum de Casos d'Ús

| Codi | Cas d'Ús | Mòdul / Accés | Descripció Funcional |
| :--- | :--- | :--- | :--- |
| **CU-01** | Consultar directori de clients | `[1]` Menú Principal | Mostra el llistat complet de clients registrats amb el seu ID, nom, correu, telèfon i estat (`ACTIU` o `BAIXA`). |
| **CU-02** | Cercar client i consultar fitxa | Mòdul Clients (cerca exacta) | Permet localitzar un client introduint el seu ID (`101`, `#101`), nom complet, correu electrònic o telèfon, mostrant la seua fitxa i l'historial de compres. |
| **CU-03** | Donar d'alta un nou client | Mòdul Clients (cerca sense coincidència) | Quan el text cercat no coincideix exactament amb cap registre, l'aplicació permet confirmar l'alta amb `S` i registrar un nou client. |
| **CU-04** | Modificar dades d'un client | Fitxa del client (`M`) | Permet editar el nom, correu o telèfon d'un client existent. Prémer `INTRO` sense escriure conserva el valor actual. |
| **CU-05** | Donar de baixa un client | Fitxa del client (`E`) | Realitza una baixa lògica canviant l'estat del client a `BAIXA` (prèvia confirmació amb `S`), mantenint intacte el seu historial de compres. |
| **CU-06** | Consultar catàleg i nivell d'estoc | `[2]` Menú Principal | Mostra tots els articles del catàleg amb preu, unitats disponibles, barra visual d'estoc i etiqueta d'estat (`EN ESTOC`, `BAIX`, `ESGOTAT`). |
| **CU-07** | Cercar article i consultar fitxa | Mòdul Productes (cerca exacta) | Permet cercar un article pel seu ID (`1`, `01`, `#1`), nom o categoria per a consultar la seua fitxa detallada i les vendes associades. |
| **CU-08** | Donar d'alta un nou article | Mòdul Productes (cerca sense coincidència) | Si la cerca no troba cap coincidència exacta, ofereix registrar un nou article al catàleg confirmant amb `S`. |
| **CU-09** | Modificar dades d'un article | Fitxa de l'article (`M`) | Permet actualitzar el nom, la categoria o el preu d'un article existent (prémer `INTRO` manté el valor anterior). |
| **CU-10** | Reposar estoc o eliminar article | Fitxa de l'article (`R` / `E`) | `R` permet afegir unitats d'estoc a l'article; `E` permet eliminar l'article del catàleg prèvia confirmació. |

> **Nota:** Els casos d'ús **CU-11 a CU-15**, corresponents als mòduls de **Vendes i Facturació** i **Persistència en Fitxers**, s'incorporaran en les **Etapes 3 i 4** del projecte.

---

## 2. Explicació Pas a Pas

### Pas 1: Execució de l'aplicació i Menú Principal

Des del terminal, a l'arrel del projecte, executa la comanda següent:

```bash
java projecte/Main.java