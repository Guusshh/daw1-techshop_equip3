# Documentació del Mòdul de Clients (`projecte/docs/api/customers.md`)

Aquest document especifica les estructures de dades i els mètodes que componen el **Mòdul de Gestió de Clients** a `projecte/Main.java`.

---

## 1. Estructures de dades en memòria

Les dades dels clients s'emmagatzemen mitjançant vectors paral·lels de longitud fixa (`maxClients`), on la posició `i` de cada vector correspon als atributs d'un mateix client:

| Variable / Vector | Tipus | Valor inicial | Descripció |
| :--- | :--- | :--- | :--- |
| `maxClients` | `int` | `50` | Capacitat màxima d'emmagatzematge del directori de clients. |
| `clientIds` | `int[]` | `new int[50]` | Identificador numèric únic de cada client (assignat a partir de `101`). |
| `clientNoms` | `String[]` | `new String[50]` | Nom complet del client. |
| `clientEmails` | `String[]` | `new String[50]` | Adreça de correu electrònic del client. |
| `clientTelefons` | `String[]` | `new String[50]` | Telèfon de contacte del client. |
| `clientActius` | `boolean[]` | `new boolean[50]` | Estat del client (`true` = actiu, `false` = baixa lògica). |
| `clientCount` | `int` | `0` | Comptador actual del nombre de clients registrats als vectors. |[cite: 1]

---

## 2. Especificació dels mètodes del mòdul

### `void menuClients()`
* **Descripció:** Bucle interactiu principal del mòdul de clients. Mostra la capçalera, el llistat complet de clients i el recompte total (`clientCount / maxClients`), i demana un criteri de cerca a l'usuari (o `INTRO` per tornar al menú principal).
* **Paràmetres:** Cap.
* **Retorn:** `void`.
* **Comportament de cerca:**
    * **Coincidència exacta:** Comprova seqüencialment si l'entrada coincideix exactament amb `clientNoms[i]` (ignorant majúscules/minúscules), `clientEmails[i]` (ignorant majúscules/minúscules), `clientTelefons[i]`, `"" + clientIds[i]` o `"#" + clientIds[i]`. Si el troba, crida a `gestionarClient(idx)`.
    * **Coincidència parcial / alta:** Si no hi ha coincidència exacta (`idx == -1`), mostra una taula amb les coincidències parcials mitjançant `llistarClients(entrada)`, emet un avís i pregunta si es vol donar d'alta un nou client amb aquest text (`donarAltaClient(entrada)`).

---

### `void llistarClients(String filtre)`
* **Descripció:** Filtra i mostra per consola una taula formatada amb els clients que contenen la cadena `filtre` (sense distinció entre majúscules i minúscules) en qualsevol dels seus camps (`#ID`, nom, correu o telèfon). Si `filtre` és una cadena buida (`""`), mostra tots els clients registrats.
* **Paràmetres:**
    * `filtre` (`String`): Subcadena de cerca per filtrar els registres.
* **Retorn:** `void`.
* **Columnes mostrades:** `ID` (amplada `6`), `NOM DEL CLIENT` (`24`), `CORREU ELECTRÒNIC` (`26`), `TELÈFON` (`12`) i `ESTAT` (`10`, utilitzant `BADGE_ACTIU` o `BADGE_BAIXA`).

---

### `void gestionarClient(int idx)`
* **Descripció:** Mostra la fitxa detallada d'un client concret (ID, nom, correu, telèfon i estat amb *badge*) i el seu historial de compres cridant a `llistarVendes(clientIds[idx], -1, "")`. Tot seguit, permet triar entre modificar-ne les dades (`M` -> `modificarClient(idx)`), donar-lo de baixa (`E` -> `eliminarClient(idx)`) o tornar enrere (`INTRO`).
* **Paràmetres:**
    * `idx` (`int`): Índex del client dins dels vectors paral·lels.
* **Retorn:** `void`.

---

### `void modificarClient(int idx)`
* **Descripció:** Permet actualitzar el nom, el correu electrònic i el telèfon d'un client existent. Si l'usuari prem `INTRO` en un camp (cadena buida), es conserva el valor actual.
* **Paràmetres:**
    * `idx` (`int`): Índex del client a modificar.
* **Retorn:** `void`.
* **Validacions aplicades:**
    * **Nom:** Ha de tindre una longitud mínima de `3` caràcters (`nom.length() >= 3`). Si no és buit però és més curt, mostra un error i manté el nom anterior.
    * **Correu electrònic:** Es converteix a minúscules i ha de contindre els caràcters `@` i `.` (`email.contains("@") && email.contains(".")`). En cas contrari, mostra un error i manté l'anterior.
    * **Telèfon:** S'actualitza sempre que la cadena introduïda no estigui buida.

---

### `void eliminarClient(int idx)`
* **Descripció:** Realitza la **baixa lògica** d'un client sense esborrar-ne el registre físic dels vectors (per preservar la integritat referencial amb les vendes associades). Demana confirmació explícita (`[s/N]`) abans d'aplicar el canvi.
* **Paràmetres:**
    * `idx` (`int`): Índex del client a donar de baixa.
* **Retorn:** `void`.
* **Efecte:** Si l'usuari confirma amb `"S"` (o `"s"`), assigna `clientActius[idx] = false` i mostra un missatge d'èxit; en cas contrari, cancel·la l'operació amb un avís.

---

### `void donarAltaClient(String nom)`
* **Descripció:** Registra un nou client al sistema si no s'ha assolit la capacitat màxima (`clientCount < maxClients`). Proposa com a valor per defecte el `nom` rebut per paràmetre (permetent modificar-lo), sol·licita el correu electrònic i el telèfon, valida les dades i afegeix el registre mitjançant `afegirClient()`.
* **Paràmetres:**
    * `nom` (`String`): Nom inicial suggerit per al nou client (habitualment provinent de la cerca sense resultats a `menuClients()`).
* **Retorn:** `void`.
* **Regles de negoci i validacions:**
    * **Capacitat:** Si `clientCount >= maxClients`, avorta l'alta i mostra un missatge d'error.
    * **Identificador automàtic:** S'assigna un ID correlatiu calculat amb la fórmula `101 + clientCount`.
    * **Estat inicial:** Es crea sempre actiu (`true`).
    * **Validacions:** El nom final ha de tindre almenys `3` caràcters i el correu electrònic ha de contindre `@` i `.`. Si falla qualsevol validació, l'alta s'interromp sense guardar cap dada.[cite: 1]