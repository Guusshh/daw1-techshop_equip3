## 2. Casos d'ús

```mermaid
flowchart LR
    Actor(["👤 Usuari / Administrador"])

    subgraph SG1["1. Clients"]
        CU01["CU-01: Consultar directori de clients"]
        CU02["CU-02: Cercar client i consultar fitxa/historial"]
        CU03["CU-03: Donar d'alta un nou client"]
        CU04["CU-04: Modificar dades d'un client"]
        CU05["CU-05: Donar de baixa un client"]
    end

    subgraph SG2["2. Productes i estoc"]
        CU06["CU-06: Consultar catàleg i nivell d'estoc"]
        CU07["CU-07: Cercar article i consultar fitxa/vendes"]
        CU08["CU-08: Donar d'alta un nou article"]
        CU09["CU-09: Modificar dades d'un article"]
        CU10["CU-10: Reposar estoc o eliminar article"]
    end

    subgraph SG3["3. Vendes"]
        CU11["CU-11: Consultar mètriques i historial de vendes"]
        CU12["CU-12: Cercar vendes per client, article o data"]
        CU13["CU-13: Registrar una nova comanda/venda"]
    end

    subgraph SG4["4. Sistema"]
        CU14["CU-14: Guardar dades al fitxer"]
        CU15["CU-15: Carregar dades en iniciar i eixir"]
    end

    Actor --> CU01
    Actor --> CU02
    Actor --> CU03
    Actor --> CU04
    Actor --> CU05

    Actor --> CU06
    Actor --> CU07
    Actor --> CU08
    Actor --> CU09
    Actor --> CU10

    Actor --> CU11
    Actor --> CU12
    Actor --> CU13

    Actor --> CU14
    Actor --> CU15
4. Navegació entre pantalles
Fragmento de código
stateDiagram-v2
    [*] --> Inici
    Inici : inicialitzarDadesBase()
    Inici : carregarDadesFitxer()
    Inici : mostrarCapcaleraPrincipal()

    Inici --> MenuPrincipal

    MenuPrincipal --> ModulClients : [1] Gestió de Clients
    MenuPrincipal --> ModulProductes : [2] Catàleg i Estoc
    MenuPrincipal --> ModulVendes : [3] Vendes i Facturació
    MenuPrincipal --> GuardarDades : [4] Guardar Dades
    MenuPrincipal --> Fi : [5] Eixir del Sistema

    GuardarDades --> MenuPrincipal : Fitxer desat
    Fi --> [*]

    state ModulClients {
        [*] --> LlistaClients
        LlistaClients --> FitxaClient : Coincidència exacta
        LlistaClients --> AltaClient : Sense coincidència + [S]
        FitxaClient --> FitxaClient : [M] Modificar / [E] Baixa
        FitxaClient --> LlistaClients : [INTRO] Tornar
        AltaClient --> LlistaClients : Client registrat
    }
    ModulClients --> MenuPrincipal : [INTRO] Tornar

    state ModulProductes {
        [*] --> LlistaProductes
        LlistaProductes --> FitxaProducte : Coincidència exacta
        LlistaProductes --> AltaProducte : Sense coincidència + [S]
        FitxaProducte --> FitxaProducte : [M] Modificar / [R] Reposar / [E] Eliminar
        FitxaProducte --> LlistaProductes : [INTRO] Tornar
        AltaProducte --> LlistaProductes : Article registrat
    }
    ModulProductes --> MenuPrincipal : [INTRO] Tornar

    state ModulVendes {
        [*] --> PanellVendes
        PanellVendes --> CercaVendes : Filtrar per client, article o data
        PanellVendes --> RegistrarVenda : [N] Nova comanda
        CercaVendes --> PanellVendes : [INTRO] Tornar
        RegistrarVenda --> PanellVendes : Venda registrada i estoc actualitzat
    }
    ModulVendes --> MenuPrincipal : [INTRO] Tornar