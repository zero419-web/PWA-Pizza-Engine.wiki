![LOGO](https://img.shields.io/badge/Core_PANZER_v7-Logo-1f4e79)
<p align="center"><img src="https://raw.githubusercontent.com/zero419-web/PWA-Pizza-Engine/main/sw_logo.svg" width="200" alt="Panzer v7 Core Logo"></p>

---

# 📚 Wiki Ufficiale:<br>🍕 PWA-Pizza-Engine

- Benvenuti nella documentazione tecnica ufficiale.   
Questo **⚙️ Motore** applica la filosofia 🔐 **Zero-Trust** e di **SW Forensics** alla connettività di rete, garantendo l'isolamento dei 🔀 flussi e la continuità in contesti isolati.

<p align="center">
  <a href="https://zero419-web.github.io/PWA-Pizza-Engine/">
    📱 Prova la Demo Live
  </a>
</p>

> [!IMPORTANT]
> 🤝 **Contribuire**:
> - Per bug o migliorie CAD <br> apri una [Issue](https://github.com) o una Pull Request.

> [!NOTE]
> ℹ️ **Stato del Progetto**:
>   - Stable:
>     - **Service Worker:**
>       - ⚙️ **CORE:**
>          - 🪖 Panzer v7.3
> - 📄 **Licenza**:
>   - 🇪🇺📜 👉 [EUPL-1.2](https://interoperable-europe.ec.europa.eu/collection/eupl/eupl-text-eupl-12)
>
> - 🏛️ **PA Compliance**:
>   - 📜 AgID / CAD Art. 68-69.
>
> - 🔒 **Security**:
>   - 🔐 Zero-Trust
>   - 🔑 AES-GCM 256-bit
>   - 🧹 RAM Isolation
>   - 🐤 Canary String 💎
>

> [!WARNING]
> 📦🚨 **PROTOCOLLO DI BLINDATURA IN PRODUZIONE (OVERRIDE NATIVO DEGLI INTERCETTORI GLOBALI)**
> 
> Al fine di garantire la massima conformità ai paradigmi di sicurezza logica 🔐 **Zero-Trust** e impedire operazioni non autorizzate di **Reverse Engineering**, manipolazione dei flussi o la fuga di informazioni sensibili tramite la 📊🛠️ **console del browser** in ambiente di produzione:
>
> 🏛️ **Tale architettura consente  all'Istruttore Informatico 🧑‍💻 dell'Amministrazione o ai tecnici ispettivi** degli organi preposti (**AgID / Developers Italia / ACN**) 🏛️  
> di eseguire il collaudo visivo e l'audit completo nei **DevTools** 🛠️ e, successivamente, **attivare la blindatura nativa** dell'applicazione per l'esercizio pubblico.
>
> **L'Ente in fase di deployment definitivo deve applicare perentoriamente questo interruttore di inibizione globale.** O usare inibitori simili, per la **blindatura di sicurezza.**
> 

<details>
<summary><b>🔹 ⚙️🔨🏛️ Logica di inibizione a carico dell'Ente e dell'Appaltatore (OVERRIDE DEI CANALI DI TELEMETRIA E LOGGING FORENSE):</b></summary>
<br>

```javascript
/**
 * @function blindaTelemetriaPA
 * @description ⚙️🔨🏛️ Inibisce i canali di logging ordinari per prevenire l'esposizione di dati 
 * sensibili in ambiente di produzione. Forza l'intercettazione e l'elevazione forense 
 * di anomalie (Warning) ed eccezioni bloccanti (Errori Fatali), garantendo l'immutabilità
 * dei flussi e l'obbligo di tracciabilità a carico dell'Ente e dell'Appaltatore.
 */
function blindaTelemetriaPA() {
    // ⚠️ Inibizione dei canali diagnostici standard per prevenire data leakage in locale
    console.log = function() {};
    console.info = function() {};

    // 💾 Memorizzazione dei descrittori nativi per i canali di severity elevata
    const originaleConsoleWarn = console.warn;
    const originaleConsoleError = console.error;

    /**
     * @method console.warn
     * @description ⚠️ Intercettore globale dei messaggi di avviso e anomalie di transito.
     * Garantisce la massima ispezione preventiva inoltrando la traccia al sistema centralizzato.
     */
    console.warn = function(...args) {
        // 🔒 Incapsulamento del log sul canale nativo mediante identificativo rigido
        originaleConsoleWarn.apply(console, ["[⚠️ WARNING PA ADAPTER]", ...args]);
        
        const messaggioWarn = args.join(" ");
        
        // 📡 Inoltro condizionale al sottosistema di persistenza remota
        if (typeof spedisciLogAllEnte === "function") {
            spedisciLogAllEnte({
                timestamp: Date.now(),
                livello: "WARN_SECURITY_INSPECTION",
                payload: messaggioWarn
            });
        }
    };

    /**
     * @method console.error
     * @description 🚨 Intercettore globale delle eccezioni fatali e delle violazioni di integrità.
     * Vincola l'amministrazione alla tracciabilità perentoria del crash ai fini della responsabilità oggettiva.
     */
    console.error = function(...args) {
        // 🔒 Incapsulamento dell'errore sul canale nativo per finalità di audit forense
        originaleConsoleError.apply(console, ["[🚨 CRITICAL PA ADAPTER]", ...args]);
        
        const messaggioErrore = args.join(" ");
        
        // 📡 Inoltro obbligatorio del payload critico all'endpoint di controllo
        if (typeof spedisciLogAllEnte === "function") {
            spedisciLogAllEnte({
                timestamp: Date.now(),
                livello: "FATAL_SECURITY",
                payload: messaggioErrore
            });
        }
    };
}

/**
 * @function spedisciLogAllEnte
 * @description 🏛️📊 Modello architetturale di riferimento per la trasmissione asincrona dei log.
 * Deve essere implementato dall'Ente o dalla ditta affidataria per garantire la persistenza 
 * e la non ripudiabilità dei registri di sicurezza su server centralizzato.
 * @param {Object} logPayload - Oggetto strutturato contenente i metadati dell'evento.
 */
function spedisciLogAllEnte(logPayload) {
    // 🌐 Endpoint istituzionale deputato alla raccolta della telemetria di sicurezza
    const ENDPOINT_TELEMETRIA = "https://sicurezza.comune.local/api/v1/telemetry";

    // ⏱️ Inizializzazione del meccanismo di interruzione per prevenire saturazione di memoria
    const controller = new AbortController();
    const timeoutId = setTimeout(() => controller.abort(), 3000); // Soglia di tolleranza: 3000ms

    fetch(ENDPOINT_TELEMETRIA, {
        method: "POST",
        headers: {
            "Content-Type": "application/json",
            "X-PA-Audit-Origin": "Bunker-Engine-Panzer",
            "X-PA-Security-Token": "SECURE_AUDIT_SIGNATURE_HERE" // Token di autenticazione del nodo applicativo
        },
        body: JSON.stringify(logPayload),
        signal: controller.signal
    })
.then(risposta => {
        if (!risposta.ok) {
            // 🚨 CRITICO: Usa il descrittore ORIGINARIO per evitare il loop ricorsivo se il server è giù
            originaleConsoleError.apply(console, ["[🚨 PA AUDIT - LOOP BREAK]", "Mancata persistenza del log sul server centrale. Codice Stato:", risposta.status ]);
            // Qui opzionalmente puoi salvare l'evento fallito dentro IndexedDB per non perderlo
        }
    })
    .catch(errore => {
        // 🛑 Gestione delle anomalie di rete o del superamento del timeout
        if (errore.name === "AbortError") {          originaleConsoleWarn.apply(console, ["[⚠️ PA AUDIT - TIMEOUT]", "L'infrastruttura ricevente dell'Ente non ha garantito i tempi di risposta minimi (Timeout 3000ms)." ]);
        } else {           originaleConsoleError.apply(console, ["[🚨 PA AUDIT - NETWORK FAILURE]", "Impossibile raggiungere l'endpoint di telemetria:", errore.message ]);
        }
    })
    .finally(() => {
        // 🧹 Rilascio delle risorse di temporizzazione temporanee
        clearTimeout(timeoutId);
    });
}
```

</details>
        
> [!TIP]
> ➡️ Benvenuto!
> - Se riscontri crash...
>   - pulisci la cache o forza l'aggiornamento dei Service Worker per riallineare la stiva alla v7.3.

***

# ⚖️ Licenza della: 📚 Wiki

> [!CAUTION]
> Il codice sorgente di **PWA Pizza Engine** è rilasciato sotto licenza [**EUPL-1.2**].
>
> 📜 I **testi e i diagrammi contenuti in questa Wiki 📚** sono distribuiti in modalità aperta secondo le **linee guida Nazionali 🇮🇹 per il riuso della Pubblica Amministrazione.**

***

```mermaid
timeline
    title ⚡ Ciclo Operativo di 🍕 PWA-Pizza-Engine (⚙️ Core: 🪖 panzer v7) 📦
    Fase 1 : 🌐 Caricamento della Root : ⚙️ Identificazione di CONFIG.ROOT : 🚷 Intercettazione Proxy Globale
    Fase 2 : 🔄 Attivazione del SW : 🔬 deepVaultValidation : 🛡️ Canary Check (Vettore KANARY) : 🔐 Sblocco Master Key AES-GCM
    Fase 3 : 📱 Navigazione Utente : 🚥 getNetworkProfile (Analisi RTT/Downlink) : 🏎️ Fetch asincrona parallela
    Fase 4 : 🏭 Operazioni di Sfondo : 🎯 Validazione isValidBlob : 🔑 Cifratura Hardware : ⏳ Hot Update / TTL 7d
    Fase 5 : 🪨 Scenario d'Emergenza : 🏦 Bunker Mode immediato : 📜 Decrittazione ArrayBuffer : ❌ Fallback su Error Page 503
```

## 🛡️ Modulo di Sicurezza Avanzata e Conformità AgID.

- A partire dalla v7.3, l'engine introduce la **Protezione dei Dati a livello locale ai massimi standard previsti dal CAD e dall'AgID** per la gestione delle informazioni nei servizi pubblici digitali:

- 🔐 **Isolamento dei Flussi (Zero-Trust):** Separazione netta tra il magazzino di cache utente volatile in chiaro e il Bunker Core cifrato.

- 🇪🇺📜 **Licenza EUPL 1.2:** Il codice è interamente conforme al modello di riuso software (Art. 69 CAD), garantendo la massima interoperabilità e la tracciabilità delle modifiche.

### ⚙️ I Tre Pilastri Tecnologici

<details>
<summary><b>🔹📱💻 Progressive Web App (PWA) Nativa</b></summary>
<br>* Sviluppo puro (Vanilla JavaScript) da zero, senza l'ausilio di framework di terze parti, per garantire il massimo controllo del ciclo di vita del software, assenza di debito tecnologico e prestazioni ottimali anche su dispositivi datati.
<br><br>
🔹 Installazione nativa cross-platform senza intermediazione o dipendenza dagli store proprietari.
</details>

<details>
<summary><b>🔹 📦🛡️ Bunker Mode (Resilienza Network-First con Profilazione Dinamica e SW Forensics)</b></summary>
<br>
🔹 🌐🏎️ Network-First con Race Condition: Massima freschezza dei dati in tempo reale, regolata da timeout dinamici (da 15 a 120 secondi) calcolati dall'algoritmo `getNetworkProfile` in base alla qualità della connessione (RTT e downlink).
<br><br>
🔹 🕵️‍♂️🔬 SW Forensics & Validazione Strict: Controllo dimensionale preventivo e analisi binaria dei file (*Magic Numbers*) tramite la routine `isValidBlob` per bloccare sul nascere attacchi di Cache Poisoning o corruzioni da captive portal.
<br><br>
🔹 🗄️ Separazione dei Magazzini:
Isolamento logico stringente tra l'area protetta dei file di sistema (`📦🛡️ Bunker`) e quella volatile delle risorse utente (`📦🔓 Magazzino`), con routine automatiche di auto-rigenerazione e tabula rasa controllata via `postMessage` in caso di corruzione del Vault.
</details>
<details>
<summary><b>🔹Conformità e Riuso Open Source</b></summary>
<br>
🔹 🇪🇺📜 Rilascio sotto licenza [EUPL-1.2], che garantisce la libera condivisione, la modifica e il riuso del codice da parte di qualsiasi altro Ente o Pubblica Amministrazione, azzerando i costi di licensing e promuovendo la sovranità tecnologica digitale.<br><br>
🔹 🏷️ Metadati nativi integrati tramite file `publiccode.yml` per l'indicizzazione automatica nei motori di ricerca AgID.
</details>

```mermaid
mindmap
  root((⚙️ Core: 🪖 Panzer v7.3))
    🌐 Scope Globale
      ⚙️ CONFIG.ROOT
      🚷 Intercettazione Proxy
    🔄 Network Resilient
      🧬 assegnaFlussoPolimorfo
      ⏳ Timeout Profili Hardware
      📥 Smart Sync Differito
    🕵️‍♂️ SW Forensics
      🔬🛡️ DNA Check
      📊 CONFIG.minSizeMap
      📜 Magic Numbers Hex
    🏦 Vault Sec
      🔑 AES GCM 256 bit RAM
      🧹 Bonifica fill(0)
      🐤🛡️ Canary Check KANARY
    Storage Logico
      📦🛡️ Bunker Core
      📦🔓 Magazzino Volatile
```
---

### 📊 Stato del Progetto e Inserimento a Catalogo

Il monitoraggio dell'indicizzazione e l'evoluzione dei requisiti sono tracciati pubblicamente:

- 🔀 **Repository Sorgente:** Ospitato su GitHub con pipeline pronte per il deployment.

- 📣 **Canale di Validazione:** Tracciato tramite la [Issue ufficiale di inserimento nel catalogo di Developers Italia.](https://github.com/italia/developers.italia.it/issues/1678)

***

## 🗂️ Indice Rapido delle Pagine

👉 📄 **[Capitolo 1:<br>Introduzione alla PWA ed EUPL-1.2](1-introduzione)**
 - Analisi dei requisiti legali, conformità al CAD (Art. 68/69) e filosofia dello sviluppo Vanilla JS senza framework esterni.

👉 ⚙️ **[Capitolo 2:<br>Architettura e Funzionamento (Bunker Mode)](2-funzionamento)**
 - Flussi logici di intercettazione, crittografia AES-GCM del Vault e logica dei timeout di rete.

👉 💡 **[Capitolo 3:<br>Note Finali ed Esempi di Utilizzo nella PA](3-utilizzo)**
 - Casi d'uso reali per la digitalizzazione degli Enti Locali e gestione dei servizi offline sul territorio.

👉 🏛️ **[Perché la PA deve adottare l'Architettura Panzer v7](4-vantaggi-pa)**
 - Studio comparativo sul risparmio economico, indipendenza tecnologica (No Vendor Lock-in) e sicurezza dei dati dei cittadini.

👉 🔥 **[Capitolo 4:<br>La Prova del Battesimo di Fuoco (Debug & Log)](5-collaudo-devtools)**
 - Telemetria di console, log (`📦🛡️`, `📦🔓`, ... ) e diagrammi di sequenza per la gestione delle emergenze.

👉 🛡️ **[Capitolo 5:<br>Paradigma Difensivo Avanzato e Logiche di Autodifesa](6-paradigma-difensivo)**
 - Ingegneria inversa del rischio applicata al web. Analisi dei vettori d'attacco client-side, mitigazione del tampering e protocolli di Zeroization (Purga Atomica).

👉 📑 **[Capitolo 6:<br>Determina di Adozione Immediata](7-determina)**
 - Modello documentale pronto ed esecutivo per i dirigenti della Pubblica Amministrazione.

👉 🧞 **[Capitolo 7:<br>Estensione Architetturale Zero-Trust](8-architettura-di-transito)**
 - Concept architetturale e framework di sicurezza per le **Pubbliche Amministrazioni** intenzionate ad adottare il modello.


👉 🏛️🚨 **[Capitolo 8: Protezione PA](9-protezione-della-pa)**
 - Disciplinare Tecnico di Tutela dell'Ente con linee guida per Affidamenti Esterni.