Documentació de l'API del mòdul de productes
1. Taula de vectors del mòdul

El mòdul de productes i control d'estoc utilitza vectors paral·lels per emmagatzemar les dades dels articles del catàleg.

Cada posició dels vectors correspon a un mateix producte.

Vector	Tipus de dada	Descripció
producteIds	int[]	Emmagatzema els identificadors dels productes.
producteNoms	String[]	Emmagatzema els noms dels productes.
producteCategories	String[]	Emmagatzema les categories dels productes.
productePreus	double[]	Emmagatzema els preus unitaris dels productes.
producteEstoc	int[]	Emmagatzema les unitats disponibles de cada producte.
producteCount	int	Indica el nombre actual de productes registrats.
Funcionament dels vectors
Els vectors són paral·lels: les dades d'un mateix producte ocupen la mateixa posició en tots els vectors.
producteCount indica el nombre actual de productes registrats.
maxProductes estableix la capacitat màxima del catàleg, que és de 50 productes.
2. Especificació dels mètodes
   2.1. void menuProductes()

Descripció:

Gestiona el menú interactiu del catàleg de productes i permet cercar articles per identificador, nom o categoria.

Paràmetres:

No té paràmetres.

Retorn:

No retorna cap valor (void).

Funcionament:

Mostra la capçalera del mòdul de productes.
Mostra el catàleg complet mitjançant llistarProductes("").
Mostra el nombre total d'articles registrats i la capacitat màxima.
Demana a l'usuari un identificador, nom o categoria.
Si l'usuari prem INTRO, torna al menú principal.
Comprova si existeix una coincidència exacta pel nom o identificador.
La cerca per identificador accepta aquests formats:
1
01
#1
Si troba el producte, obre la seva fitxa mitjançant gestionarProducte(idx).
Si no troba cap coincidència exacta, mostra les coincidències parcials i ofereix donar d'alta un article nou.
2.2. void llistarProductes(String filtre)

Descripció:

Mostra una taula amb els productes del catàleg que coincideixen amb el text del filtre indicat.

Paràmetres:

filtre (String): text utilitzat per filtrar els productes segons el seu identificador, nom o categoria. Una cadena buida ("") mostra tots els productes.

Retorn:

No retorna cap valor (void).

Funcionament:

Recorre tots els productes registrats.
Construeix el text de cerca amb l'identificador, el nom i la categoria.
Comprova si el text conté el filtre indicat, ignorant les majúscules i minúscules.
Calcula la barra visual d'estoc amb 10 caselles mitjançant:

Math.min(10, estoc / 3)

Selecciona el color de la barra segons la quantitat d'estoc.
Assigna una etiqueta de disponibilitat.
Mostra una taula amb l'identificador, nom, categoria, preu, nivell d'estoc i disponibilitat.

Taula de trams d'estoc

Quantitat d'estoc	Color de la barra	Etiqueta
Més de 10 (> 10)	Verd	EN ESTOC
Entre 1 i 10 (1..10)	Groc	BAIX
0 (0)	Roig	ESGOTAT

Càlcul de la barra visual

La barra està formada per 10 caselles:

█ representa una casella plena.
░ representa una casella buida.

El nombre de caselles plenes es calcula dividint l'estoc entre 3, amb un màxim de 10 caselles.

Estoc	Caselles plenes	Estat
25 unitats	8	EN ESTOC
15 unitats	5	EN ESTOC
8 unitats	2	BAIX
0 unitats	0	ESGOTAT
2.3. void gestionarProducte(int idx)

Descripció:

Mostra la fitxa detallada d'un producte i permet seleccionar una acció de gestió.

Paràmetres:

idx (int): posició del producte dins dels vectors paral·lels.

Retorn:

No retorna cap valor (void).

Funcionament:

Mostra la fitxa de l'article seleccionat.
Mostra les dades següents:
Identificador.
Nom.
Categoria.
Preu.
Quantitat d'estoc.
Mostra l'historial de vendes del producte mitjançant llistarVendes(-1, producteIds[idx], "").
Mostra un menú d'accions disponibles.
Executa l'acció seleccionada mitjançant un switch.

Menú d'accions

Opció	Acció	Mètode cridat
M	Modificar dades	modificarProducte(idx)
R	Reposar estoc	reposarEstoc(idx)
E	Eliminar del catàleg	eliminarProducte(idx)
INTRO	Tornar al catàleg	No executa cap acció

Si l'usuari introdueix una opció no reconeguda, mostra un missatge d'avís.

2.4. void modificarProducte(int idx)

Descripció:

Permet modificar les dades d'un producte existent, actualitzant el nom, la categoria, el preu i la quantitat d'estoc.

Paràmetres:

idx (int): posició del producte dins dels vectors paral·lels.

Retorn:

No retorna cap valor (void).

Funcionament:

Mostra les dades actuals de l'article que es vol modificar.
Permet introduir un nom nou. El nom ha de contindre almenys 2 caràcters.
Permet modificar la categoria del producte.
Permet modificar el preu unitari, que ha de ser superior a zero.
Permet modificar l'estoc, que no pot ser negatiu.
Si l'usuari prem INTRO, es manté el valor actual del camp corresponent.
Si s'introdueix un format numèric incorrecte, mostra un missatge d'error.
Actualitza directament els valors dels vectors paral·lels corresponents.
Mostra un missatge de confirmació quan finalitza l'operació.

Validacions:

Camp	Validació
Nom	Mínim 2 caràcters
Categoria	Si està buida, es manté l'anterior
Preu	Superior a 0
Estoc	Igual o superior a 0
2.5. void reposarEstoc(int idx)

Descripció:

Permet incrementar la quantitat d'unitats disponibles d'un producte al magatzem.

Paràmetres:

idx (int): posició del producte dins dels vectors paral·lels.

Retorn:

No retorna cap valor (void).

Funcionament:

Mostra el nom del producte i el seu estoc actual.
Demana a l'usuari la quantitat d'unitats que vol afegir.
Comprova que la quantitat introduïda sigui superior a zero.
Si la quantitat és vàlida, incrementa l'estoc mitjançant:

producteEstoc[idx] += quantitat;

Mostra un missatge de confirmació amb el nou estoc disponible.
Si la quantitat és zero o negativa, mostra un missatge d'error.
Si el format numèric és incorrecte, mostra un missatge d'error.

Validacions:

Camp	Validació
Quantitat	Superior a 0
2.6. void eliminarProducte(int idx)

Descripció:

Permet eliminar físicament un producte del catàleg, eliminant les seves dades dels vectors paral·lels.

Paràmetres:

idx (int): posició del producte que es vol eliminar.

Retorn:

No retorna cap valor (void).

Funcionament:

Comprova quantes vendes té registrades el producte a l'historial.
Si existeixen vendes associades, mostra un avís a l'usuari.
Demana confirmació abans d'eliminar el producte.
Si l'usuari no confirma l'operació, la cancel·la sense modificar les dades.
Si confirma l'eliminació, mostra un missatge de confirmació.
Desplaça una posició cap a l'esquerra tots els elements posteriors a la posició eliminada en els vectors:
producteIds
producteNoms
producteCategories
productePreus
producteEstoc
Decrementa el comptador de productes mitjançant:

producteCount--;

Resultat:

El producte desapareix del catàleg i els elements posteriors ocupen les posicions lliures, mantenint la correspondència entre els vectors paral·lels.

2.7. void donarAltaProducte(String nom)

Descripció:

Permet registrar un producte nou al catàleg, introduint el seu nom, categoria, preu i estoc inicial.

Paràmetres:

nom (String): nom inicial del producte que es vol registrar.

Retorn:

No retorna cap valor (void).

Funcionament:

Comprova que el catàleg no haja arribat a la capacitat màxima de 50 productes.
Demana el nom complet del producte i permet modificar el nom inicial.
Comprova que el nom continga almenys 2 caràcters.
Demana la categoria comercial. Si no s'introdueix cap categoria, assigna la categoria General.
Demana el preu unitari i comprova que sigui superior a zero.
Demana l'estoc inicial i comprova que no sigui negatiu.
Calcula el nou identificador buscant el valor màxim dels identificadors existents mitjançant Math.max().

El càlcul de l'identificador es realitza amb:

nouId = Math.max(nouId, producteIds[i]);

Assigna l'identificador següent al màxim existent (nouId + 1).
Registra el producte mitjançant:

afegirProducte(nouId + 1, nom, categoria, preu, estoc);

Mostra un missatge de confirmació amb l'identificador assignat.
Si es produeix un error en el format numèric, mostra un missatge d'error.

Validacions:

Camp	Validació
Capacitat	No superar els 50 productes
Nom	Mínim 2 caràcters
Categoria	Si està buida, s'assigna General
Preu	Superior a 0
Estoc inicial	Igual o superior a 0
Identificador	Màxim identificador existent + 1
3. Resum del mòdul

El mòdul de productes i control d'estoc està format per set mètodes principals:

Mètode	Funció
menuProductes()	Gestiona el menú interactiu i la cerca d'articles.
llistarProductes(String filtre)	Mostra els productes filtrats amb una barra visual d'estoc i una etiqueta de disponibilitat.
gestionarProducte(int idx)	Mostra la fitxa detallada del producte, l'historial de vendes i el menú d'accions.
modificarProducte(int idx)	Permet modificar les dades d'un producte existent.
reposarEstoc(int idx)	Incrementa les unitats disponibles d'un producte.
eliminarProducte(int idx)	Elimina físicament un producte del catàleg.
donarAltaProducte(String nom)	Registra un producte nou al catàleg.

Aquests mètodes utilitzen cinc vectors paral·lels i un comptador per gestionar la informació dels productes del catàleg.

Les operacions de consulta, modificació, reposició d'estoc, eliminació i alta permeten gestionar el catàleg completament.