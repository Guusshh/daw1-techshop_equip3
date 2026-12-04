# Guia d'instal·lació i execució (`projecte/docs/installation.md`)

## 1. Requisits del sistema

Per a executar l'aplicació correctament cal complir els requisits següents:

* **JDK 25 o superior:** imprescindible perquè les classes implícites i `java.lang.IO` formen part de l'estàndard sense necessitat d'utilitzar l'opció `--enable-preview`.
* **Terminal compatible:** codificació **UTF-8** i suport per a seqüències **ANSI**, amb una amplada d'almenys **95 columnes** perquè les taules i targetes es mostrin sense desquadraments.

---

## 2. Comprovació i instal·lació de Java 25

### Comprovar la versió actual

Obre una terminal i executa:

```bash
java --version
```

Assegura't que la versió indicada correspon a **Java 25** o superior.

### Instal·lació de Java 25 (Eclipse Temurin)

* **Linux / macOS amb SDKMAN!:**
  ```bash
  sdk install java 25-tem
  sdk use java 25-tem
  ```
* **Windows amb `winget`:**
  ```powershell
  winget install EclipseAdoptium.Temurin.25.JDK
  ```
* **macOS amb Homebrew:**
  ```bash
  brew install --cask temurin@25
  ```

---

## 3. Descàrrega i execució

Executa sempre les ordres següents des del directori arrel `intermodular/`:

```bash
git clone <URL_DEL_REPOSITORI>
cd intermodular
java projecte/Main.java
```

> [!IMPORTANT]
> Cal executar sempre l'aplicació des de l'arrel `intermodular/` i no des de dins de `projecte/`, perquè la ruta relativa `"projecte/dades_botiga.txt"` funcioni correctament.
````[cite: 1, 3]