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

filtre (String): text utilitzat per filtrar els productes segons el seu identificador, nom o categoria.
Una cadena buida ("") mostra tots els productes.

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

Exemple:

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

Les operacions de modificar, reposar estoc i eliminar són provisionals i es completaran en la Tasca 6.

3. Resum del mòdul

El mòdul de productes i control d'estoc està format per tres mètodes principals:

menuProductes(): gestiona el menú interactiu i la cerca d'articles.
llistarProductes(String filtre): mostra els productes filtrats amb una barra visual d'estoc i una etiqueta de disponibilitat.
gestionarProducte(int idx): mostra la fitxa detallada del producte, l'historial de vendes i el menú d'accions.

Aquests mètodes utilitzen sis estructures de dades (cinc vectors i un comptador) per gestionar la informació dels productes del catàleg.