# Referència de l'API i Índex de Mètodes (`projecte/docs/api/README.md`)

Aquest document recull l'índex general de mètodes de `projecte/Main.java`, les convencions de disseny del codi i l'especificació del nucli d'execució principal.

---

## 1. Convencions del codi

* **Tipus de retorn (`void` vs cerca):** Tots els mètodes de l'aplicació tenen tipus de retorn `void` i operen directament sobre els vectors globals en memòria, a excepció de les dues funcions de cerca per identificador (`cercarIndexClientPerId(int id)` i `cercarIndexProductePerId(int id)`), que retornen un `int` amb la posició dins del vector o `-1` si l'element no existeix.
* **Ús exclusiu de colors ANSI a la capa visual:** Els mètodes d'interfície són els únics autoritzats a utilitzar constants de color i format ANSI (`\u001B[...]`), juntament amb excepcions puntuals de maquetació com `imprimirTiquet()` o les barres de `llistarProductes()`. La resta de mètodes gestionen dades netes sense seqüències d'escapament.
* **Desacoblament d'entrada i sortida:** Els mètodes `pregunta(String text)` i `opcio(String text)` únicament imprimeixen el missatge formatat per consola sense capturar cap dada. La lectura de la resposta de l'usuari es realitza sempre de manera local al mètode cridant mitjançant `scanner.nextLine().trim()`.

---

## 2. Taula resum de mètodes per mòdul

| Mòdul | Documentació detallada | Mètodes inclosos |
| :--- | :--- | :--- |
| **Nucli i Panell Principal** | Aquest document (`README.md`) | `main()`, `mostrarCapcaleraPrincipal()`, `mostrarResumGeneral()`, `mostrarMenuPrincipal()` |
| **Interfície d'Usuari (UI)** | [`ui.md`](./ui.md) | `titol()`, `nota()`, `ok()`, `error()`, `avis()`, `pregunta()`, `opcio()`, `dada()`, `capcalera()`, `mostrarTargetes()`, `mostrarTaula()` |
| **Gestió de Clients** | [`customers.md`](./customers.md) | `menuClients()`, `llistarClients()`, `gestionarClient()`, `modificarClient()`, `eliminarClient()`, `donarAltaClient()` |
| **Productes i Estoc** | [`products.md`](./products.md) | `menuProductes()`, `llistarProductes()`, `gestionarProducte()`, `modificarProducte()`, `reposarEstoc()`, `eliminarProducte()`, `donarAltaProducte()` |
| **Vendes i Facturació** | [`sales.md`](./sales.md) | `menuVendes()`, `mostrarEstadistiquesVendes()`, `llistarVendes()`, `cercarVendes()`, `registrarVenda()`, `imprimirTiquet()` |
| **Dades i Persistència** | [`data.md`](./data.md) | `cercarIndexClientPerId()`, `cercarIndexProductePerId()`, `afegirClient()`, `afegirProducte()`, `afegirVenda()`, `guardarDadesFitxer()`, `carregarDadesFitxer()`, `inicialitzarDadesBase()` |

---

## 3. Especificació dels mètodes del bucle principal

### `void main() throws Exception`
* **Descripció:** Punt d'entrada principal de l'aplicació (mètode d'instància sense classe explícita). Inicialitza l'estat del sistema, dibuixa la capçalera de benvinguda i manté actiu el bucle infinit de navegació pel menú principal fins que l'usuari tria sortir.
* **Paràmetres:** Cap.
* **Retorn:** `void`.
* **Flux d'execució:**
    1. Crida a `inicialitzarDadesBase()` per carregar els registres de demostració en memòria.
    2. Crida a `carregarDadesFitxer()` per sobreescriure o recuperar l'estat des de `projecte/dades_botiga.txt` si existeix.
    3. Mostra el banner inicial mitjançant `mostrarCapcaleraPrincipal()`.
    4. Dins d'un bucle `while (true)`, mostra les mètriques amb `mostrarResumGeneral()`, desplega les opcions amb `mostrarMenuPrincipal()` i avalua l'entrada de l'usuari (`1` a `5`) redirigint als respectius mòduls o finalitzant el programa.

---

### `void mostrarCapcaleraPrincipal()`
* **Descripció:** Imprimeix per consola el logotip ASCII en gran format (*TECH SHOP*) emmarcat dins d'un contenidor Unicode amb degradat de colors cian, blanc, blau i groc, acompanyat del subtítol descriptiu de la plataforma.
* **Paràmetres:** Cap.
* **Retorn:** `void`.

---

### `void mostrarResumGeneral()`
* **Descripció:** Calcula en temps real els indicadors globals del negoci recorrent els vectors en memòria i els renderitza en 4 targetes horitzontals mitjançant `mostrarTargetes()`.
* **Paràmetres:** Cap.
* **Retorn:** `void`.
* **Mètriques calculades:**
    * **Clients:** recompte actual (`clientCount`) respecte a la capacitat màxima (`maxClients`).
    * **Articles:** nombre de referències (`producteCount`) i suma total d'unitats físiques en estoc (`totalEstoc`).
    * **Vendes:** total de comandes registrades (`vendaCount`).
    * **Facturat:** suma acumulada de l'import de totes les vendes (`totalFacturat`) formatada amb dos decimals i el símbol `€`.

---

### `void mostrarMenuPrincipal()`
* **Descripció:** Defineix la matriu bidimensional amb les 5 opcions principals del sistema (codi, nom amb icona i descripció de l'acció) i les renderitza en una taula estructurada amb `mostrarTaula()`.
* **Paràmetres:** Cap.
* **Retorn:** `void`.
````[cite: 1]