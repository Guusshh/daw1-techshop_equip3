# Documentació dels Mètodes Auxiliars de Dades (`projecte/docs/api/data.md`)

Aquest document especifica les funcions auxiliars d'accés a memòria, inserció als vectors paral·lels i inicialització de dades base definides a `projecte/Main.java`.

---

## 1. Cerca per identificador

Aquests mètodes són les úniques funcions de l'aplicació que retornen un valor (`int`). Realitzen una cerca lineal sobre els vectors d'identificadors per a localitzar la posició exacta d'un registre.

### `int cercarIndexClientPerId(int id)`
* **Descripció:** Recorre el vector `clientIds` des de l'índex `0` fins a `clientCount - 1` cercant la coincidència amb l'identificador proporcionat.
* **Paràmetres:**
    * `id` (`int`): Identificador únic del client a cercar.
* **Retorn:** `int` — La posició (índex) del client dins dels vectors paral·lels (`0` a `clientCount - 1`), o `-1` si no s'ha trobat cap client amb aquest ID.

---

### `int cercarIndexProductePerId(int id)`
* **Descripció:** Recorre el vector `producteIds` des de l'índex `0` fins a `producteCount - 1` cercant la coincidència amb l'identificador proporcionat.
* **Paràmetres:**
    * `id` (`int`): Identificador únic del producte a cercar.
* **Retorn:** `int` — La posició (índex) del producte dins dels vectors paral·lels (`0` a `producteCount - 1`), o `-1` si no existeix.

---

## 2. Alta als vectors

Aquests mètodes encapsulen la inserció de nous registres al final de cada conjunt de vectors paral·lels, assignant els valors a la posició actual del comptador i incrementant-lo en una unitat.

### `void afegirClient(int id, String nom, String email, String telefon, boolean actiu)`
* **Descripció:** Escriu les dades d'un client a la posició `clientCount` dels vectors `clientIds`, `clientNoms`, `clientEmails`, `clientTelefons` i `clientActius`, i tot seguit incrementa `clientCount++`.
* **Paràmetres:**
    * `id` (`int`): Identificador assignat al client.
    * `nom` (`String`): Nom complet del client.
    * `email` (`String`): Correu electrònic de contacte.
    * `telefon` (`String`): Número de telèfon.
    * `actiu` (`boolean`): Estat inicial (`true` per actiu, `false` per baixa).
* **Retorn:** `void`.

---

### `void afegirProducte(int id, String nom, String categoria, double preu, int estoc)`
* **Descripció:** Escriu les dades d'un article a la posició `producteCount` dels vectors `producteIds`, `producteNoms`, `producteCategories`, `productePreus` i `producteEstoc`, i incrementa `producteCount++`.
* **Paràmetres:**
    * `id` (`int`): Identificador únic del producte.
    * `nom` (`String`): Nom o descripció curta de l'article.
    * `categoria` (`String`): Família o categoria comercial del producte.
    * `preu` (`double`): Preu unitari en euros.
    * `estoc` (`int`): Quantitat d'unitats disponibles en inventari.
* **Retorn:** `void`.

---

### `void afegirVenda(int id, int clientId, int producteId, int quantitat, double total, String data)`
* **Descripció:** Escriu els detalls d'una transacció a la posició `vendaCount` dels vectors `vendaIds`, `vendaClientIds`, `vendaProducteIds`, `vendaQuantitats`, `vendaTotals` i `vendaDates`, i incrementa `vendaCount++`.
* **Paràmetres:**
    * `id` (`int`): Identificador de la venda.
    * `clientId` (`int`): ID del client comprador (referència a `clientIds`).
    * `producteId` (`int`): ID del producte venut (referència a `producteIds`).
    * `quantitat` (`int`): Nombre d'unitats adquirides.
    * `total` (`double`): Import total de la línia de venda.
    * `data` (`String`): Data de l'operació en format `AAAA-MM-DD`.
* **Retorn:** `void`.

---

## 3. Dades de demostració i persistència

### `void inicialitzarDadesBase()`
* **Descripció:** Carrega un joc de dades inicial predefinit en memòria en arrencar l'aplicació mitjançant crides als mètodes `afegirClient()`, `afegirProducte()` i `afegirVenda()`. Això permet provar el sistema des del primer moment encara que no existeixi cap fitxer de dades previ.
* **Paràmetres:** Cap.
* **Retorn:** `void`.
* **Registres carregats:**
    * **4 clients** (IDs `101` a `104`: *Anna Garcia*, *Bernat Lopez*, *Carla Vidal* i *David Mas*, tots actius).
    * **5 productes** (IDs `1` a `5`: *Portatil 15 polzades*, *Ratoli sense fils*, *Teclat mecanic*, *Monitor 24 4K* i *Auriculars Bluetooth*).
    * **2 vendes** (IDs `1001` i `1002` associades als clients `101` i `103`).

> [!NOTE]
> Els mètodes de persistència en disc (`guardarDadesFitxer()` i `carregarDadesFitxer()`, que utilitzen `rutaFitxerDades = "projecte/dades_botiga.txt"`) es troben definits com a estructures base i la seva especificació s'ampliarà a l'**Etapa 4** (Tasques 13 a 16) un cop implementada la lectura i escriptura amb `java.nio.file.Files`[cite: 1].