```mermaid
flowchart TB

    subgraph UI["1. INTERFÍCIE DE TERMINAL (UI)"]
        U1["Colors i Badges"]
        U2["Missatges: títol, ok, error, avis, pregunta..."]
        U3["Taules i Targets: mostrarTargets, mostrarTaula, imprimirTiquet"]
    end

    subgraph APP["2. NAVEGACIÓ I MÒDULS DE NEGOCI"]
        A1["main: mostrarCapcaleraPrincipal, mostrarResumGeneral, mostrarMenuPrincipal"]
        A2["Mòdul Clients: menuClients, llistar, gestionar, modificar, eliminar, donarAlta"]
        A3["Mòdul Productes: menuProductes, llistar, gestionar, modificar, reposarEstoc, eliminar, donarAlta"]
        A4["Mòdul Vendes: menuVendes, mostrarEstadistiques, llistar, cercar, registrarVenda"]
    end

    subgraph DATA["3. ESTRUCTURES DE DADES EN MEMÒRIA"]
        D1["Vectors Clients: clientIds, clientNoms, clientEmails, clientTelefons, clientActius, clientCount"]
        D2["Vectors Productes: producteIds, producteNoms, producteCategories, productePreus, producteEstoc, producteCount"]
        D3["Vectors Vendes: vendaIds, vendaClientIds, vendaProducteIds, vendaQuantitats, vendaTotals, vendaDates, vendaCount"]
        D4["Cerca i Alta: cercarIndexClientPerId, cercarIndexProductePerId, afegirClient, afegirProducte, afegirVenda"]
    end

    subgraph IO["4. PERSISTÈNCIA I DADES BASE"]
        I1["Inicialitzar dades base"]
        I2["guardarDadesFitxer / carregarDadesFitxer"]
        I3["dades_botiga.txt"]
    end

    UI --> APP
    APP --> DATA
    DATA --> IO
```