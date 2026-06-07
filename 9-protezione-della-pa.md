# 🏛️🚨 Capitolo 8: Protezione PA

>[!NOTE]
> 📜 Disciplinare Tecnico di Tutela dell'Ente con linee guida per Affidamenti Esterni.
> 
> 🏛️ **La PA Commissiona e Impone i seguenti Standard di Sicurezza:**
> Di **Grado elevato** simile allo Standard **Militari** 🪖
>
> * 🧼💻 **REQ-01 (Annichilimento RAM):** Bonifica perentoria e immediata della memoria volatile post-transazione per l'azzeramento totale del plaintext.
>
> * 🚨🛡️ **REQ-02 (Canarino Crittografico):** Sistemi attivi di monitoraggio anti-tampering sulla Master Key con autodistruzione controllata del buffer.
>
> * 📶🌀 **REQ-03 (Resilienza di Rete):** Presa in carico offline d'ufficio e chunking parallelo vincolato deterministicamente alle tolleranze hardware.
>
> * 🌳⚙️ **REQ-04 (Sovranità Vanilla):** Sviluppo tassativamente nativo ("Vanilla Code") per l'eliminazione totale di framework di terze parti e lock-in commerciali.

### 🌀📌 Questo Capitolo:

- Costituisce il Vincolo contrattuale e il capitolato d'oneri imperativo che l'Ente *deve* imporre a qualsiasi **ditta o fornitore esterno software**, sia per l'estensione del presente ecosistema sia per lo sviluppo di qualsiasi applicativo futuro.

---

## 👨‍⚖️📌 1. Ratio Giuridico-Amministrativa del Disciplinare

- 📖 Ai sensi dell'**Articolo 68 del CAD** (Analisi di comparazione e soluzioni riusabili) e in conformità con i requisiti di sovranità digitale imposti dalla **Direttiva NIS 2**, l'Ente detiene il diritto e il dovere di definire i propri standard di sicurezza. 

- 🏢 L'affidamento di servizi software a ditte esterne non solleva l'Amministrazione dalle proprie responsabilità penali e civili in materia di protezione dei dati (Art. 5 e 32 GDPR). Pertanto, il presente capitolo funge da **Sbarramento Tecnico d'Ufficio**: i fornitori privati non possono imporre soluzioni proprietarie con standard inferiori a quelli del motore **Panzer v7** 🪖

---

## 🛠️ 2. Requisiti Tecnici Imperativi d'Appalto (Grado Militare 🎖️)

- 🧑‍💻🧩 Ogni **Software o Modulo** integrativo **sviluppato da terzi per l'Ente** deve soddisfare, a livello di codice sorgente, i seguenti **requisiti minimi di sicurezza forense.** La mancata conformità anche a uno solo di questi punti comporta l'**esclusione automatica dalla procedura di gara** o, se a contratto avviato, la **risoluzione immediata per inadempimento senza indennizzo**.

### 🧼 REQ-01: Annichilimento della Memoria Volatile (Anti-Scraping)

- ⚠️ **Specifica:** È vietato lasciare tracce di plaintext, credenziali, token o chiavi di cifratura all'interno della RAM del client o del server dopo il completamento della transazione HTTP.

- 🚨 **Obbligo contrattuale:** Il fornitore deve implementare cicli espliciti di azzeramento dei buffer in memoria nativa (es. `.fill(0)` su ArrayBuffer lato client e `str_repeat("\0")` lato server) prima di rilasciare le variabili al Garbage Collector.

### 🚨 REQ-02: Integrità Strutturale via "Canarino Crittografico" (Anti-Tampering)

- ⚠️ **Specifica:** Qualsiasi modulo che tratti dati sensibili o gestisca chiavi crittografiche (Master Key) deve includere un sistema proattivo di monitoraggio della coerenza interna della memoria (Canary Value).

- 🚨 **Obbligo contrattuale:** Se un utente malintenzionato o un software terzo tenta di manipolare le variabili a runtime via debugger o iniezione di codice, il sistema deve intercettare la discrepanza, autodistruggere la RAM volatile e bloccare la trasmissione telematico-forense verso il server per impedire la fuga di dati parziali.

### 📶 REQ-03: Resilienza di Rete e Chunking Deterministico (Anti-Lie-Fi)

- ⚠️ **Specifica:** L'applicativo non deve mai andare in crash, perdere dati o bloccarsi in loop infiniti in condizioni di connettività degradata, instabile o assente.

- 🚨 **Obbligo contrattuale:** Il software deve implementare sonde di connettività reale e un sistema di accodamento locale cifrato temporaneo. Lo svuotamento della coda verso il server deve essere spezzato in blocchi (chunking) regolati matematicamente dalle tolleranze fisiche hardware e dal profilo di rete del terminale operatore.

### 🌳 REQ-04: Sovranità del Codice Nativo (No Framework Lock-in)

- ⚠️ **Specifica:** Per garantire la massima efficienza cache-first, la stabilità a lungo termine e l'assenza di vulnerabilità nascoste nella catena di approvvigionamento (*Supply Chain Vulnerabilities*).

- 🚨 **Obbligo contrattuale:** Il codice core deve essere scritto in modalità 100% Nativa **("Vanilla Code")**. È **tassativamente vietato l'uso di framework** pesanti commerciali di terze parti, **librerie esterne non validate dall'Istruttore Informatico 👨‍💻 dell'Ente** o script di tracciamento esterni.

---

## 📊 3. Protocollo di Verifica e Inversione dell'Onere della Prova

- 🚚 Al momento della **consegna del software** da parte della **ditta esterna**, 👨‍💻 **l'Istruttore Informatico dell'Ente** procederà al collaudo forense secondo le seguenti modalità:

```mermaid
sequenceDiagram
    autonumber
    participant Ditta as 🏢 Fornitore Privato Esterno
    participant Ist as 👨‍💻 Istruttore Informatico (Ente)
    participant Dev as 🧪 DevTools & Forensics Sandbox

    Ditta->>Ist: 📦 Consegna Codice Sorgente e Applicativo
    Note over Ist, Dev: Avvio Protocollo di Carotaggio RAM (Heap Snapshot)
    Ist->>Dev: Ispezione Memoria post-transazione modulo
    alt Rilevato Plaintext o Chiave residua in chiaro nella RAM 🔴
        Dev-->>Ist: Anomalia Forense Riscontrata
        Ist->>Ditta: ❌ RESPINTA: Violazione REQ-01 / REQ-02 (Risoluzione Contratto)
    else RAM completamente bonificata a zeri 🟢
        Note over Ist, Dev: Stress-Test Network Throttling (Offline/Lie-Fi)
        Ist->>Dev: Simulazione caduta linea e verifica Canarino
        alt Il sistema va in crash o perde pacchetti 🔴
            Dev-->>Ist: Mancata resilienza hardware
            Ist->>Ditta: ❌ RESPINTA: Violazione REQ-03 (Mancata conformità)
        else Coda gestita in parallelo controllato e protetta 🟢
            Ist-->>Ditta: ✔️ COLLAUDO APPROVATO: Consegna conforme agli standard dell'Ente
        end
    end
```

## ⚖️ Clausola d'Onere Giuridico:

- 👨🚚 Il **fornitore esterno** accetta esplicitamente che l'onere della prova contraria ricade interamente sulla ditta stessa. **Qualora 🧑‍💻 l'Istruttore dell'Ente rilevi tramite ispezione dei DevTools (Heap Snapshot o monitoraggio di console) una violazione ⚠️🪱 degli standard militari 🎖️ sopra descritti**, la ditta non potrà addurre come scusa i limiti dei propri **framework** o l'impossibilità tecnica, essendo **l'architettura nativa di riferimento, (Panzer v7 🪖) la prova matematica che tali standard sono raggiungibili** ed efficienti.

## 📑 4. Formula di Sbarramento Amministrativo (Inclusione nei Bandi)

- 🏛️ La PA inserisce nei bandi di gara e nelle lettere di invito il seguente testo vincolante:

   - "I servizi di sviluppo software oggetto del presente affidamento dovranno obbligatoriamente integrarsi e uniformarsi agli **standard crittografici di grado militare 🎖️**, di resilienza hardware e di **bonifica della memoria RAM** che sono già adottati dal **(⚙️🪖 Core Engine Panzer v7).** 
Non saranno ammesse soluzioni **proprietarie o framework che compromettano la sovranità tecnologica** e i **principi di Privacy by Design dell'Amministrazione.**
Ogni onere di validazione forense è a carico dell'aggiudicatario."

---

# 🚨🛡️ NOTA DI SICUREZZA: Controllo Centralizzato della Telemetria Forense

> [!WARNING]
> 📦🚨 PROTOCOLLO DI BLINDATURA PRODUZIONE (OVERRIDE NATIVO).
> 
> 🔝 Al fine di garantire la massima conformità al paradigma:   
> 🔐 **Zero-Trust** e impedire operazioni di **Reverse Engineering** o la fuga di informazioni sensibili tramite la   
> **📊🛠️ console del browser o log** in ambiente di produzione, il Disciplinare Tecnico prevede la centralizzazione di tutti i 🔀📊 flussi di log (`log`, `info`, `alert`, notifiche di errore) ecc...
> 
> **Per evitare la manipolazione** manuale del sorgente approvato e mantenere l'integrità assoluta del: **Codice** 🧠, **l'Ente o l'azienda incaricata, di implementare e integrare in fase di deployment**, interruttori di inibizione globale.
> **Questo consente all'Istruttore Informatico 🧑‍💻 dell'Ente o ai tecnici ispettivi tipo: [ AgID / ACN ]** 🏛️ di eseguire il collaudo visivo completo dei log 📊🛠️ e, successivamente, **applicare il codice per blindare** l'applicazione per l'esercizio pubblico.
> 
> **⚙️🧑‍💻 Logica di inibizione (Override di esempio per: js codex):**
>   - di cui il: **⚙️🪖 Core Engine Panzer v7** che e un Service Worker in linguaggio vannila JavaScript (js).
> Qui sotto e riportato il codice di **inibizione dei log DevTool del Browser:** 📊🛠️
> ```javascript
> function disabilitaTelemetria() {
>     console.log = function() {};
>     console.info = function() {};
>     console.warn = function() {};
>
> // 🚨 A discrezione del Ente omettere questo blocco finale:
>     console.error = function() {};
> }
> 

---

[↩ Torna alla Home](home)

👈 🧞 **[Capitolo 7:<br>Estensione Architetturale Zero-Trust](8-architettura-di-transito)**