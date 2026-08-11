![LOGO](https://img.shields.io/badge/Capitolo_:-Legislativo-1f4e79)

# 🏛️🚨 Capitolo 8 : Protezione PA

> [!NOTE]
> 📜 Disciplinare Tecnico di Tutela dell'Ente con linee guida per Affidamenti Esterni.
> 
> 🏛️ **La PA Commissiona e Impone i seguenti Standard di Sicurezza :**
>      
> - Di **Grado elevato** simile allo Standard **Militari** 🪖🎖️
>
> * 🧼💻 **REQ-01 ( Annichilimento RAM 🧽 ) :** Bonifica perentoria e immediata della memoria volatile post-transazione per l'azzeramento totale del plaintext.
>
> * 🚨🛡️ **REQ-02 ( 🐤 Canarino Crittografico ) :** Sistemi attivi di monitoraggio anti-tampering sulla Master Key con autodistruzione controllata del buffer.
>
> * 📶🌀 **REQ-03 ( Resilienza e Telemetria 📵📊 ) :** Presa in carico offline d'ufficio, salvataggio sicuro dei log, telemetria asincrona zero-impact e chunking parallelo vincolato deterministicamente alle tolleranze hardware.
>
> * 🌳⚙️ **REQ-04 ( Sovranità Vanilla 🍦 ) :** Sviluppo tassativamente nativo ( "Vanilla Code" ) per l'eliminazione totale di framework di terze parti e protezione da Supply Chain Attacks. ⛓️⛓️‍💥

### 🌀📌 Questo Capitolo :

- 🔒🪶📜 Costituisce il Vincolo contrattuale e il capitolato d'oneri imperativo che l'Ente *deve* imporre a qualsiasi **ditta o fornitore esterno software**, sia per l'estensione del presente ecosistema sia per lo sviluppo di qualsiasi applicativo futuro.
   - Garantendo la sovranità tecnologica ed evitando il *vendor lock-in*.

---

## 👨‍⚖️📌 1. Ratio Giuridico-Amministrativa :

- 📖 Ai sensi dell'**Articolo 68 del CAD** ( Analisi di comparazione e soluzioni riusabili ) e in conformità con i requisiti di sovranità digitale imposti dalla **Direttiva NIS 2**, l'Ente definisce gli standard di sicurezza.    

- 🏢 **L'affidamento di servizi software a ditte esterne non solleva l'Amministrazione dalle proprie responsabilità penali e civili in materia di protezione dei dati ( Art. 5 e 32 GDPR ).**     
Pertanto, il presente capitolo funge da **🚧 Sbarramento Tecnico d'Ufficio 🏛️** : i fornitori privati non possono imporre soluzioni proprietarie con standard inferiori a quelli del motore **Panzer v7.x+** 🪖

---

## 🛠️ 2. Requisiti Tecnici Imperativi ( *Grado Militare* 🎖️ ) :

- 🧑‍💻🧩 Ogni **Software o Modulo** integrativo **sviluppato da terzi per l'Ente** deve soddisfare, a livello di codice sorgente, i seguenti **requisiti minimi di sicurezza forense e compliance.** La mancata conformità anche a uno solo di questi punti comporta l'**esclusione automatica dalla procedura di gara** o, se a contratto avviato, la **risoluzione immediata per inadempimento senza indennizzo**.

### 🧼 REQ-01 : Annichilimento della Memoria Volatile ( Anti-Scraping 🚫🕵️ )

- ⚠️ **Specifica :** È vietato lasciare tracce di plaintext, credenziali, token o chiavi di cifratura all'interno della RAM del client o del server dopo il completamento della transazione HTTP.

- 🚨 **Obbligo contrattuale :** Il fornitore deve implementare cicli espliciti di azzeramento dei buffer in memoria nativa ( es. `.fill(0)` su ArrayBuffer lato client e `$buffer[$i] = "\0"` lato server ) prima di rilasciare le variabili al Garbage Collector.

### 🚨 REQ-02 : Integrità Strutturale via "Canarino Crittografico" ( 🚫💉 Anti-Tampering )

- ⚠️ **Specifica :** Qualsiasi modulo che tratti dati sensibili o gestisca chiavi crittografiche ( Master Key ) deve includere un sistema proattivo di monitoraggio della coerenza interna della memoria ( Canary Value ).

- 🚨 **Obbligo contrattuale :** Se un utente malintenzionato o un software terzo tenta di manipolare le variabili a runtime via debugger o iniezione di codice, il sistema deve intercettare la discrepanza, autodistruggere la RAM volatile e bloccare la trasmissione telematico-forense verso il server per impedire la fuga di dati parziali.

### 📶 REQ-03 : Resilienza di Rete, Chunking Deterministico e Autoguarigione della Telemetria ( Anti-Lie-Fi & Asynchronous Logging )

- ⚠️ **Specifica :** L'applicativo non deve mai andare in crash, perdere dati o bloccarsi in loop infiniti in condizioni di connettività degradata, instabile o assente. L'attività di tracciamento e l'invio della telemetria non devono mai impattare sulle prestazioni percepite dall'utente o ritardare la risposta visiva ( es. flussi UI sincroni o blocchi impropri in `event.respondWith` ).

- 🚨 **Obbligo contrattuale :** Il software deve implementare sonde di connettività reale e un sistema di accodamento locale cifrato temporaneo. Se il server centrale di telemetria è temporaneamente irraggiungibile, il software deve conservare i log in modo sicuro e protetto in un ambiente locale isolato ( es. Cache Storage o database locali isolati ). Lo svuotamento della coda verso il server deve avvenire in modo totalmente asincrono ( senza impatto prestazionale ) e spezzato in blocchi ( chunking ) regolati matematicamente dalle tolleranze fisiche hardware, non appena la funzione di rete rileva un gateway valido.

### 🌳 REQ-04 : Sovranità del Codice Nativo e Isolamento della Telemetria ( No Framework Lock-in & Anti-Supply Chain Attacks )

- ⚠️ **Specifica :** Per garantire la massima efficienza cache-first, la stabilità a lungo termine e l'assenza totale di vulnerabilità nascoste nella catena di approvvigionamento ( ⛓️ *Supply Chain Vulnerabilities* ).

- 🚨 **Obbligo contrattuale :** Il codice core e tutte le funzioni di monitoraggio, tracciamento e telemetria devono essere scritti in modalità 100% Nativa **( 🍦 "Vanilla Code" JavaScript nativo )**. È **tassativamente vietato l'uso di framework** pesanti commerciali di terze parti, **librerie esterne non validate dall'Istruttore Informatico 👨‍💻 dell'Ente** o script di tracciamento esterni di terze parti per le funzioni di monitoraggio, al fine di prevenire attacchi alla catena di approvvigionamento ( ⚔️⛓️ *Supply Chain Attacks* ).

---

## 📊 3. Protocollo di Verifica ( Inversione Onere della Prova ) :

- 🚚 Al momento della **consegna del software** da parte della **🏢 ditta esterna**, 👨‍💻🏛️ **l'Istruttore Informatico dell'Ente** procederà al collaudo forense secondo le seguenti modalità :

```mermaid
sequenceDiagram
    autonumber
    participant Ditta as 🏢 Fornitore
    participant Ist as 👨‍💻🏛️ Istruttore (Ente)
    participant Dev as 🧪 Sandbox Forense
    Ditta->>Ist: 📦 Consegna Codice e Applicativo
    Ist->>Dev: Ispezione Heap Snapshot post-transazione
    alt Rilevato Plaintext residuo 🔴
        Ist->>Ditta: ❌ RESPINTA (Violazione REQ-01/02)
    else RAM bonificata 🟢
        Ist->>Dev: Stress-Test Network (Offline/Lie-Fi)
        alt Crash o perdita dati 🔴
            Ist->>Ditta: ❌ RESPINTA (Violazione REQ-03)
        else Coda gestita correttamente 🟢
            Ist-->>Ditta: ✔️ COLLAUDO APPROVATO
        end
    end
```

## ⚖️ Clausola d'Onere Giuridico :

- 👨🚚 Il **fornitore esterno** accetta esplicitamente che l'onere della prova contraria ricade interamente sulla ditta stessa. **Qualora 🧑‍💻🏛️ l'Istruttore dell'Ente rilevi tramite ispezione dei DevTools ( Heap Snapshot o monitoraggio di console ) una violazione ⚠️🪱 degli standard militari 🎖️ sopra descritti**, la ditta non potrà addurre come scusa i limiti dei propri **Framework** o l'impossibilità tecnica, essendo **l'architettura nativa di riferimento, ( Panzer v7.x+ 🪖 ) la prova matematica che tali standard ✅ sono raggiungibili** ed efficienti.

## 📑 4. Formula di Sbarramento Amministrativo ( Inclusione nei Bandi ) :

- 🏛️ La PA inserisce nei bandi di gara e nelle lettere di invito il seguente testo vincolante :

   - ⛽⚙️ "I servizi di sviluppo software oggetto del presente affidamento dovranno obbligatoriamente integrarsi e uniformarsi agli **standard crittografici di grado militare 🎖️**, di resilienza hardware e di **bonifica della memoria RAM 🧼** che sono già adottati dal **( ⚙️🪖 Core Engine Panzer v7.x+ ).** 
Non saranno ammesse soluzioni **proprietarie o framework che compromettano la sovranità tecnologica** e i **principi di Privacy by Design dell'Amministrazione.**
Ogni onere di validazione forense è a carico dell'aggiudicatario."

---

# 🚨🛡️ NOTA DI SICUREZZA :<br>Controllo Centralizzato della Telemetria Forense

> [!WARNING]
> 📦🚨 **PROTOCOLLO DI BLINDATURA IN PRODUZIONE ( OVERRIDE NATIVO E CENTRALIZZAZIONE FLUSSI DIAGNOSTICI )**
> 
> 🔝 Al fine di garantire la massima conformità ai paradigmi di sicurezza logica 🔐 **Zero-Trust** e impedire operazioni non autorizzate di **Reverse Engineering**, manipolazione dei flussi o la fuga di informazioni sensibili tramite la **📊🛠️ console del browser o registri di log** in ambiente di produzione, il presente Disciplinare Tecnico prevede la centralizzazione e la cifratura di tutti i 🔀📊 flussi diagnostici ( `log`, `info`, `warn`, `error` ).
> 
> **Per evitare la manipolazione** manuale o la ricompilazione del sorgente validato e mantenere l'integrità assoluta del **Codice** 🧠,    
> **l'Ente o l'azienda affidataria hanno l'obbligo di implementare e integrare, in fase di deployment definitivo**, gli appositi interruttori di inibizione globale dei canali di output.    
> Tale architettura **consente all'Istruttore Informatico 🧑‍💻 dell'Amministrazione o ai tecnici ispettivi** degli organi preposti ( 🏛️ **AgID / ACN**, ecc... )  
> di eseguire il collaudo visivo completo dei log 📊🛠️ in ambiente di staging e, successivamente, **applicare l'override per blindare** l'applicazione per l'esercizio pubblico.

<details>
<summary><b>⚙️🧑‍💻 Logica di inibizione e trasmissione ( es. Override: js codex ) per Software e Service Worker PA ( Vanilla JavaScript ):</b></summary>
<br>

```javascript
/**
 * @function eseguiOverrideCanaliPA
 * @description ⚙️🔨🏛️ Modello di riferimento istituzionale per la disattivazione dei canali 
 * di output standard sui DevTools del browser e reindirizzamento dei flussi critici.
 * Assicura che l'applicazione in ambiente di produzione non esponga dati di transito in locale.
 */
function eseguiOverrideCanaliPA() {
    // 🛡️ Salvataggio dei puntatori originali per gestione anomalie forensi
    console.error._orig = console.error;
    console.warn._orig = console.warn;

    // ⚠️ Inibizione perentoria dei flussi informativi ordinari per prevenire data leakage
    console.log = function() {};
    console.info = function() {};
    console.debug = function() {};
    
    /**
     * @method console.warn
     * @description Intercettore globale per le anomalie di runtime. Eleva l'avviso 
     * e lo instrada automaticamente verso il sottosistema di persistenza remota o locale.
     */
    console.warn = function(...args) {
        console.warn._orig.apply(console, ["[⚠️ TELEMETRIA PA - ATTENZIONE]", ...args]);
        
        const messaggioWarn = args.join(" ");
        if (typeof spedisciLogCentralePA === "function") {
            spedisciLogCentralePA({
                timestamp: Date.now(),
                livello: "WARN_SECURITY_INSPECTION",
                payload: messaggioWarn
            });
        }
    };

    /**
     * @method console.error
     * @description Intercettore globale per i crash di sistema e violazioni di integrità.
     * Forza il log blindato e l'invio immediato a tutela della tracciabilità forense.
     */
    console.error = function(...args) {
        console.error._orig.apply(console, ["[🚨 TELEMETRIA PA - ERRORE FATALE]", ...args]);
        
        const messaggioErrore = args.join(" ");
        if (typeof spedisciLogCentralePA === "function") {
            spedisciLogCentralePA({
                timestamp: Date.now(),
                livello: "FATAL_SECURITY",
                payload: messaggioErrore
            });
        }
    };
}

/**
 * @function spedisciLogCentralePA
 * @description 🏛️📊 Infrastruttura di trasmissione asincrona dei dati di audit.
 * Configurazione di riferimento obbligatoria per l'Ente o l'Appaltatore per garantire 
 * l'immutabilità dei registri su server di monitoraggio centralizzato.
 * @param {Object} logPayload - Contenitore strutturato dei metadati dell'evento.
 * @param {Object} syncAbortController - Integrazione segnali di abort per gestione profili rete degradati e sincronizzazione thread.
 */
async function spedisciLogCentralePA(logPayload, syncAbortController = null) {
    const ENDPOINT_TELEMETRIA = "https://sicurezza.comune.local/api/v1/telemetry";

    // 🛡️ ADATTAMENTO DINAMICO: Il timeout segue il profilo di rete rilevato
    const profile = getNetworkProfile(self.navigator);
    const dynamicTimeout = (profile.timeout * 1000);
    
    const controller = new AbortController();
    const timeoutId = setTimeout(() => controller.abort(), dynamicTimeout);

    // 🔗 UNIONE SEGNALI: Sincronizzazione con eventuale controller esterno di thread
    const fetchSignal = syncAbortController 
        ? AbortSignal.any([syncAbortController.signal, controller.signal])
        : controller.signal;

    try {
        const risposta = await fetch(ENDPOINT_TELEMETRIA, {
            method: "POST",
            headers: {
                "Content-Type": "application/json",
                "X-PA-Audit-Origin": "Bunker-Engine-Panzer",
                "X-PA-Security-Token": "SECURE_AUDIT_SIGNATURE_HERE"
            },
            body: JSON.stringify(logPayload),
            signal: fetchSignal
        });

        if (!risposta.ok) {
            // 🚨 CRITICO: Usa il descrittore ORIGINARIO per evitare il loop ricorsivo se il server è giù
            console.error._orig.apply(console, ["[🚨 PA AUDIT - LOOP BREAK]", "Mancata persistenza del log sul server centrale. Codice Stato:", risposta.status ]);
        }
    } catch (errore) {
        // 🛑 Gestione delle anomalie di rete o del superamento del timeout ⏱️
        if (errore.name === "AbortError") {          
            console.warn._orig.apply(console, ["[⚠️ PA AUDIT - TIMEOUT]", "L'infrastruttura ricevente dell'Ente non ha garantito i tempi di risposta minimi (Timeout 3000ms)." ]);
        } else {            
            console.error._orig.apply(console, ["[🚨 PA AUDIT - NETWORK FAILURE]", "Impossibile raggiungere l'endpoint di telemetria:", errore.message ]);
        }
    } finally {
        clearTimeout(timeoutId);
    }
}
```

</details>

***

## 🛠️ **LINEE GUIDA PER L'INNESTO DEL PROTOCOLLO NEI COMPONENTI DI RETE ( Es. Service-Worker )**

- 🔛 Al fine di **istruire correttamente i programmatori dell'Ente o i fornitori esterni** su come agganciare questa **telemetria in modo non bloccante**, viene riportato di seguito **l'esempio pratico di integrazione** all'interno del ciclo di intercettazione di rete dell'applicazione.

- 🔍 ESEMPIO DI CODICE ANTE-INNESTO ( Struttura Standard )

   - Nello sviluppo di applicativi resilienti capaci di operare offline, l'intercettore di rete analizza lo stato della connettività prima di decidere la strategia di instradamento degli asset. La struttura originaria si presenta solitamente così:

```javascript
// 🌐 SEZIONE: FLUSSO DI INSTRADAMENTO RETE ATTIVA (ONLINE GATEWAY)
// L'applicativo esegue i controlli di rete e, se online, interroga i server remoti.
const isOnline = await checkRealOnline();
if (isOnline) {
    // [Logica standard preesistente dell'applicativo per il recupero dei dati da remoto]
    // ...
}
```

- 🪖 B. ESEMPIO DI CODICE POST-INNESTO ( Struttura Modificata secondo le Buone Pratiche PA )
   - Per integrare la telemetria protetta senza alterare le performance e senza bloccare il caricamento utente, la routine di svuotamento dei log accumulati in locale va inserita immediatamente dentro la condizione di rete confermata, delegando l'operazione in background tramite il controllo del thread ( event.waitUntil se ci si trova in un contesto di Service Worker ):

```javascript
// 🌐 SEZIONE: FLUSSO DI INSTRADAMENTO RETE ATTIVA (ONLINE GATEWAY)
// L'applicativo esegue i controlli di rete e, se online, interroga i server remoti.
const isOnline = await checkRealOnline('fetch');
if (isOnline) {

    // 🏛️ INNESTO FORMALE COMPLIANT PA: SCARICO ASINCRONO DELLA CODA LOG
    // Sfrutta la portante della connettività autentica appena verificata per trasmettere i dati all'Ente
    if (typeof svuotaCodaLogDallaCache === "function") {
        /**
         * @description event.waitUntil impedisce lo spegnimento precoce del thread,
         * delegando la sottomissione seriale dei log protetti all'endpoint dell'Ente
         * in totale background, senza generare latenze o blocchi sul flusso principale.
         */
        event.waitUntil(svuotaCodaLogDallaCache());
    }

    // ⚙️ DA QUI IN POI IL CODICE ORIGINALE DEL SOFTWARE PROSEGUE INALTERATO
    // [Gli algoritmi proprietari o preesistenti riprendono la normale esecuzione]
    // ...
}
```

---

[↩ Torna alla Home](home) 🏠

👈 🧞 **[Capitolo 7:<br>Estensione Architetturale Zero-Trust 🔐](8-architettura-di-transito)**
 - 🌀🧪 Concept architetturale e framework di sicurezza per le **Pubbliche Amministrazioni** 🏛️ intenzionate ad adottare il modello.

👉 🚀☢️ **[Capitolo 9:<br>La Difesa Oltre il Confine 🛰️](PoC-oltre-il-confine)**
 - 🌀🧪 Concept: Sistema di difesa attiva progettato per operare in modalità *Out-of-Sandbox* 🔝🫙 per la **salvaguardia dell'integrità del framework:**   
**Panzer v7.x+ 🪖**