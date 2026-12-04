# Documentació de la Interfície d'Usuari (`projecte/docs/api/ui.md`)

Aquest document descriu els elements visuals i els mètodes d'interfície definits a `projecte/Main.java`. Aquests mètodes són els únics que utilitzen codis de color ANSI per a formatar la sortida per consola[cite: 1].

---

## 1. Paleta de colors ANSI

Les constants següents emmagatzemen seqüències d'escapament ANSI per aplicar estils, colors de text i colors de fons a la terminal[cite: 1]:

| Constant | Valor ANSI | Funció visual |
| :--- | :--- | :--- |
| `RST` | `\u001B[0m` | Reinicia tots els estils i colors (RESET). |
| `BLD` | `\u001B[1m` | Aplica negreta o brillantor extra (BOLD). |
| `DIM` | `\u001B[2m` | Atenua el text (DIM). |
| `BCK` | `\u001B[30m` | Color de text negre (BLACK). |
| `RED` | `\u001B[91m` | Color de text vermell brillant (RED). |
| `GRN` | `\u001B[92m` | Color de text verd brillant (GREEN). |
| `YLW` | `\u001B[93m` | Color de text groc brillant (YELLOW). |
| `BLU` | `\u001B[94m` | Color de text blau brillant (BLUE). |
| `PUR` | `\u001B[95m` | Color de text lila o porpra brillant (PURPLE). |
| `CYN` | `\u001B[96m` | Color de text cian brillant (CYAN). |
| `WHT` | `\u001B[97m` | Color de text blanc brillant (WHITE). |
| `EMP` | `""` | Cadena buida utilitzada com a reforç d'alineació (EMPTY). |
| `BRED` | `\u001B[41m` | Color de fons vermell (BACKGROUND RED). |
| `BGRN` | `\u001B[42m` | Color de fons verd (BACKGROUND GREEN). |
| `BYLW` | `\u001B[43m` | Color de fons groc (BACKGROUND YELLOW). |[cite: 1]

---

## 2. Etiquetes d'estat (*badges*)

Les etiquetes d'estat combinen colors de fons, colors de text i negreta per destacar l'estat de clients i productes dins de les taules i fitxes[cite: 1]:

| Constant | Composició visual | Ús habitual |
| :--- | :--- | :--- |
| `BADGE_ACTIU` | `BGRN + BCK + BLD + " ACTIU " + RST` | Indica que un client està actiu al sistema. |
| `BADGE_BAIXA` | `BRED + WHT + BLD + " BAIXA " + RST` | Indica que un client s'ha donat de baixa. |
| `BADGE_EN_ESTOC` | `BGRN + BCK + BLD + " EN ESTOC " + RST` | Indica disponibilitat normal d'un producte. |
| `BADGE_BAIX` | `BYLW + BCK + BLD + " BAIX " + RST` | Indica que l'estoc d'un producte és baix. |
| `BADGE_ESGOTAT` | `BRED + WHT + BLD + " ESGOTAT " + RST` | Indica que no queden unitats d'un producte. |[cite: 1]

---

## 3. Mètodes de text i missatges

Aquests mètodes mostren missatges per consola amb formats estandarditzats per a títols, avisos, dades, preguntes i capçaleres[cite: 1].

### Llista de mètodes

* `titol(String text)`: imprimeix un títol en groc i negreta envoltat del símbol `✦`[cite: 1].
* `nota(String text)`: mostra una nota informativa secundària amb estil atenuat (`DIM`) i sagnat[cite: 1].
* `ok(String text)`: imprimeix l'etiqueta `✔ ÈXIT` sobre fons verd seguida del missatge en verd[cite: 1].
* `error(String text)`: imprimeix l'etiqueta `✘ ERROR` sobre fons vermell seguida del missatge en vermell[cite: 1].
* `avis(String text)`: imprimeix l'etiqueta `⚠ ATENCIÓ` sobre fons groc seguida del missatge en groc[cite: 1].
* `pregunta(String text)`: mostra una pregunta o sol·licitud de camp (`▪ text: `) en cian sense salt de línia final[cite: 1].
* `opcio(String text)`: mostra la sol·licitud d'una opció de menú (`➤ text: `) en cian i negreta sense salt de línia final[cite: 1].
* `dada(String etiqueta, String valor)`: imprimeix un parell etiqueta-valor alineat (`%-10s`), amb l'etiqueta en cian i el valor destacat en blanc i negreta[cite: 1].
* `capcalera(String color, String text)`: dibuixa un requadre de 77 caràcters amb vores Unicode (`╭`, `─`, `╮`, `│`, `╰`, `╯`) aplicant el color indicat al marc i blanc al text[cite: 1].

### Exemple de visualització en pantalla

```text
✦ TÍTOL DE SECCIÓ ✦
  Això és una nota aclaridora per a l'usuari.

 ✔ ÈXIT  L'operació s'ha completat correctament.
 ✘ ERROR  No s'ha pogut validar la dada introduïda.
 ⚠ ATENCIÓ  Revisa els valors abans de continuar.

  ▪ Nom del client: Anna Garcia

➤ Tria una opció [1-5]: 1
  ID        #101
  Nom       Anna Garcia

╭─────────────────────────────────────────────────────────────────────────────╮
│CAPÇALERA DE MÒDUL                                                           │
╰─────────────────────────────────────────────────────────────────────────────╯
```[cite: 1]

---

## 4. Mètodes d'estructures visuals

### `mostrarTargetes(String[] titols, String[] valors)`

Dibuixa un conjunt de targetes horitzontals amb vores Unicode (`╭`, `─`, `╮`, `│`, `╰`, `╯`) i rotació de colors (`CYN`, `BLU`, `PUR`, `GRN`)[cite: 1]. Cada targeta mostra el títol a la segona línia i el valor corresponent alineat a la dreta (`%18s`) a la tercera línia[cite: 1].

### `mostrarTaula(String[] capcaleres, int[] amplades, String[][] files, int numFiles)`

Renderitza una taula amb vores i separadors Unicode (`╭`, `┬`, `╮`, `├`, `┼`, `┤`, `│`, `╰`, `┴`, `╯`) a partir de les `numFiles` primeres files de la matriu `files`[cite: 1]. Si `numFiles` és `0`, mostra el missatge `(No hi ha cap registre per mostrar)` en estil atenuat[cite: 1].

#### Càlcul de l'amplada visible

Quan una cel·la inclou un *badge* amb seqüències ANSI, `String.length()` compta tant els caràcters visibles com els codis de color[cite: 1]. Per evitar que les columnes es desquadrin en afegir els espais d'emplenament, `mostrarTaula` elimina prèviament les seqüències ANSI amb `.replaceAll("\u001B\\[[;\\d]*m", "")` i en calcula la longitud real[cite: 1]:

```java
int visible = files[f][c].replaceAll("\u001B\\[[;\\d]*m", "").length();
```

Aquest valor `visible` s'utilitza a `Math.max(0, amplades[c] - visible - 1)` per determinar quants espais cal afegir fins a la vora dreta de cada columna[cite: 1].