+-----------------------------------------------------------------------+
| 1. INTERFÍCIE DE TERMINAL (UI) — Únics mètodes amb codis ANSI         |
|   [Colors i Badges]  [Missatges: titol, ok, error, avis, pregunta...] |
|   [Taules i Targetes: mostrarTargetes, mostrarTaula, imprimirTiquet]  |
+-----------------------------------------------------------------------+
^
|
+-----------------------------------------------------------------------+
| 2. NAVEGACIÓ I MÒDULS DE NEGOCI                                       |
|   [main: mostrarCapcaleraPrincipal, mostrarResumGeneral,              |
|          mostrarMenuPrincipal]                                        |
|      |---> [Mòdul Clients: menuClients, llistar, gestionar,           |
|      |      modificar, eliminar, donarAlta]                           |
|      |---> [Mòdul Productes: menuProductes, llistar, gestionar,       |
|      |      modificar, reposarEstoc, eliminar, donarAlta]             |
|      +---> [Mòdul Vendes: menuVendes, mostrarEstadistiques, llistar,  |
|             cercar, registrarVenda]                                   |
+-----------------------------------------------------------------------+
|
v
+-----------------------------------------------------------------------+
| 3. ESTRUCTURES DE DADES EN MEMÒRIA (Vectors Paral·lels, màx. 50)      |
|   [Vectors Clients: clientIds, clientNoms, clientEmails,              |
|    clientTelefons, clientActius, clientCount]                         |
|   [Vectors Productes: producteIds, producteNoms, producteCategories,  |
|    productePreus, producteEstoc, producteCount]                       |
|   [Vectors Vendes: vendaIds, vendaClientIds, vendaProducteIds,        |
|    vendaQuantitats, vendaTotals, vendaDates, vendaCount]              |
|   [Cerca i Alta: cercarIndexClientPerId, cercarIndexProductePerId,    |
|    afegirClient, afegirProducte, afegirVenda]                         |
+-----------------------------------------------------------------------+
^
|
+-----------------------------------------------------------------------+
| 4. PERSISTÈNCIA I DADES BASE                                          |
|   [inicialitzarDadesBase]   [guardarDadesFitxer / carregarDadesFitxer]|
|                                         <---> [(dades_botiga.txt)]    |
+-----------------------------------------------------------------------+