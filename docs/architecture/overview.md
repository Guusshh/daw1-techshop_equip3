# Arquitectura del Sistema (`projecte/docs/architecture/overview.md`)

## 1. Visió general de l'arquitectura

Tota l'aplicació es troba centralitzada en un únic fitxer font (`projecte/Main.java`). Per a simplificar l'estructura inicial del projecte sense necessitat de crear jerarquies de paquets ni classes explícites, el codi fa ús de la funcionalitat **Implicitly Declared Classes and Instance Main Methods** (JEP 512 de Java 25).

Aquesta arquitectura monolítica i procedimental permet declarar variables globals i mètodes directament al nivell superior del fitxer, fent que l'estat de l'aplicació (vectors de dades i objectes d'entrada/sortida) sigui accessible des de qualsevol mòdul funcional. La interfície d'usuari s'executa íntegrament en consola mitjançant una capa visual construïda amb caràcters Unicode de dibuix de caixes i seqüències d'escapament ANSI.

---

## 2. Estructura interna de `Main.java`

El fitxer està organitzat seqüencialment en 9 blocs lògics ben diferenciats per a facilitar-ne la lectura i el manteniment:

| Bloc | Secció | Elements principals inclosos |
| :--- | :--- | :--- |
| **1** | **Capçalera i importacions** | Directiva d'execució `jbang` (`//JAVA 25+`) i importacions estàndard: `java.nio.file.Files`, `java.nio.file.Path`, `java.util.Scanner`, `java.util.Random` i la importació estàtica `java.lang.IO.*`. |
| **2** | **Paleta de colors ANSI i badges** | Constants d'estil i color (`RST`, `BLD`, `DIM`, `BCK`, `RED`, `GRN`, `YLW`, `BLU`, `PUR`, `CYN`, `WHT`, `BRED`, `BGRN`, `BYLW`) i etiquetes visuals preformatades (`BADGE_ACTIU`, `BADGE_BAIXA`, `BADGE_EN_ESTOC`, `BADGE_BAIX`, `BADGE_ESGOTAT`). |
| **3** | **Estructures de dades en memòria** | Vectors paral·lels de capacitat fixa (`50` elements) per a **Clients** (`clientIds`, `clientNoms`, `clientEmails`, `clientTelefons`, `clientActius`, `clientCount`), **Productes** (`producteIds`, `producteNoms`, `producteCategories`, `productePreus`, `producteEstoc`, `producteCount`) i **Vendes** (`vendaIds`, `vendaClientIds`, `vendaProducteIds`, `vendaQuantitats`, `vendaTotals`, `vendaDates`, `vendaCount`), juntament amb `scanner`, `random` i `rutaFitxerDades`. |
| **4** | **Mètode principal i panell de control** | Punt d'entrada `void main()` amb el bucle infinit del menú principal i les vistes de resum: `mostrarCapcaleraPrincipal()`, `mostrarResumGeneral()` i `mostrarMenuPrincipal()`. |
| **5** | **Mètodes d'interfície** | Biblioteca de components visuals de consola: `titol()`, `nota()`, `ok()`, `error()`, `avis()`, `pregunta()`, `opcio()`, `dada()`, `capcalera()`, `mostrarTargetes()` i `mostrarTaula()`. |
| **6** | **Mòdul de clients** | Operacions CRUD i cerca sobre el directori de clients: `menuClients()`, `llistarClients()`, `gestionarClient()`, `modificarClient()`, `eliminarClient()` i `donarAltaClient()`. |
| **7** | **Mòdul de productes i estoc** | Gestió del catàleg d'articles i control d'inventari: `menuProductes()`, `llistarProductes()`, `gestionarProducte()`, `modificarProducte()`, `reposarEstoc()`, `eliminarProducte()` i `donarAltaProducte()`. |
| **8** | **Mòdul de vendes** | Facturació, estadístiques i consulta de comandes: `menuVendes()`, `mostrarEstadistiquesVendes()`, `llistarVendes()`, `cercarVendes()`, `registrarVenda()` i `imprimirTiquet()`. |
| **9** | **Cerca per ID, alta, persistència i demo** | Utilitats auxiliars d'accés a dades (`cercarIndexClientPerId()`, `cercarIndexProductePerId()`), inserció als vectors (`afegirClient()`, `afegirProducte()`, `afegirVenda()`), emmagatzematge en disc (`guardarDadesFitxer()`, `carregarDadesFitxer()`) i càrrega inicial (`inicialitzarDadesBase()`). |

---

## 3. Decisions de disseny clau

* **Aïllament dels colors ANSI:** Les constants de color (`\u001B[...]`) es restringeixen exclusivament als mètodes de la capa d'interfície (i puntualment a `imprimirTiquet()` o `llistarProductes()` per a barres visuals). La lògica de negoci treballa únicament amb cadenes de text netes, evitant així errors d'alineació o contaminació de codis d'escapament en les dades emmagatzemades.
* **Càlcul d'amplada visible en `mostrarTaula()`:** Quan una cel·la conté una etiqueta d'estat (*badge*), la seva longitud real en caràcters (`String.length()`) inclou els codis ANSI invisibles. Per a calcular correctament els espais de farciment (*padding*) i evitar que les columnes es desquadrin, el mètode elimina temporalment aquestes seqüències mitjançant l'expressió regular:
  ```java
  int visible = files[f][c].replaceAll("\u001B\\[[;\\d]*m", "").length();

## 4. Tecnologies utilitzades i restriccions didàctiques

### Tecnologies i eines del projecte

| Tecnologia / Eina | Funció dins del projecte |
| :--- | :--- |
| **Java 25 LTS** | Llenguatge base i entorn d'execució amb suport per a classes implícites (JEP 512). |
| **`java.lang.IO`** | Entrada i sortida simplificada per consola (`println()`, `print()`) importada estàticament. |
| **`java.util.Scanner`** | Lectura de les entrades de text de l'usuari des del flux estàndard (`System.in`). |
| **`java.nio.file.Files` i `Path`** | Lectura i escriptura de fitxers de text pla per a la persistència de les dades de la botiga. |
| **`java.lang.Math` i `java.util.Random`** | Càlculs numèrics (control de marges mínims amb `Math.max`) i generació de valors aleatoris. |
| **Codis ANSI + Unicode** | Maquetació de taules, targetes informatives, icones i codis de color a la terminal. |
| **Git + GitHub** | Control de versions distribuït i treball col·laboratiu per branques i etapes. |
| **Markdown + Mermaid** | Documentació tècnica del projecte i elaboració de diagrames d'arquitectura i flux. |

### Restriccions didàctiques del llenguatge

Per a consolidar els fonaments de la programació estructurada i l'ús de memòria estàtica abans d'introduir la programació orientada a objectes, el codi s'ajusta als límits següents:

| Elements permesos | Elements prohibits |
| :--- | :--- |
| Tipus primitius (`int`, `double`, `boolean`) i `String` | Declaració de noves classes (`class`, `record`, `enum`) |
| Vectors unidimensionals (`[]`) i bidimensionals (`[][]`) | Col·leccions dinàmiques (`ArrayList`, `HashMap`, `Set`) |
| Estructures de control bàsiques (`if`, `switch`, `for`, `while`) | Programació funcional (`Stream`, expressions lambda `->` fora del `switch`) |
| Mètodes estàtics/d'instància de nivell superior i pas per paràmetres | Patrons de disseny avançats o llibreries externes de tercers |
```[cite: 1, 2]