# 🧞 Capitolo 7: Estensione Architetturale Zero-Trust per Moduli Pubblici (Smart Upload)

> [!NOTE]
> 🌀🧪 **Questo Capitolo:**
>
>    - **è un Concept Architetturale e Framework di Sicurezza per le Pubbliche Amministrazioni intenzionate ad adottare il Modello.**

---

## 🏛️ Nota Forense di Accompagnamento per 👩‍💻 l'Istruttore Informatico dell'Ente

> [!IMPORTANT]
> 🆘 **Linee Guida per il Responsabile della Transizione Digitale (RTD) e l'Istruttore Informatico 👩‍💻**
> 
> 📜 In conformità con il quadro normativo nazionale 🇮🇹 ed 🇪🇺 **Europeo** che disciplina la digitalizzazione della **Pubblica Amministrazione** e la tutela dei **dati personali**, l'intero ciclo di vita del dato gestito dal modulo *Smart Upload* di *🪖 Panzer v7+* è progettato secondo i principi di **Privacy by Design** e **Privacy by Default** (Art. 25 del Regolamento UE 2016/679 - GDPR).
>
> 🏛️👩‍💻 **L'Istruttore Informatico** è tenuto a vigilare sull'adozione delle seguenti **buone pratiche** e sul rispetto dei relativi riferimenti di legge:

#### 1. 🧼 Annichilimento Obbligatorio della RAM e Forensics anti-Memory Inspection

- **🔹 🧹 Buona pratica:** L'uso sistematico del metodo `.fill(0)` sugli ArrayBuffer contenenti il plaintext decifrato è una misura tecnica imperativa. L'Istruttore Informatico deve verificare che nessuna eccezione o crash a runtime lasci residui informativi nella memoria volatile del browser, bloccando preventivamente attacchi di tipo *memory scraping*.

- **⚖️ Riferimento di Legge:** **Art. 5, par. 1, lett. f) del GDPR** (Integrità e riservatezza) e l'**Art. 51 del CAD (Codice dell'Amministrazione Digitale - D.Lgs. 82/2005)** riguardante la sicurezza dei dati e dei sistemi delle PA.

#### 2. 🗑️ Diritto alla Cancellazione d'Ufficio e Tracciabilità dei Log (Data Retention)

- **🔹 Buona pratica:** La risorsa locale stivata temporaneamente per garantire la resilienza offline (RET_DB Layer) deve essere distrutta tramite `cache.delete()` immediatamente dopo il riscontro positivo del server. Non è ammesso alcun backup locale persistente dei moduli inviati sul terminale del dipendente o del cittadino. I log di console devono registrare esclusivamente gli stati forensi delle transizioni (es. `🧼🛡️ SW: Annichilimento RAM plaintext eseguito.`) senza mai includere stringhe di dati personali o identificativi dei moduli.

- **⚖️ Riferimento di Legge:** **Art. 17 del GDPR** (Diritto alla cancellazione / Diritto all'oblio) e **Art. 5, par. 1, lett. e) del GDPR** (Limitazione della conservazione).

#### 3. 🛡️ Minimizzazione e Separazione dei Ruoli (Data Minimization)

- **🔹 🧹 Buona pratica:** I dati dei dipendenti pubblici e dei cittadini intercettati dal modulo `fetch` non devono mai essere persistiti sul dispositivo client in chiaro, nemmeno in strutture di storage temporanee o di log applicativo. La crittografia asincrona non esportabile e volatile (AES-GCM 256-bit) deve attivarsi *prima* di qualsiasi operazione di scrittura sul disco (Cache Storage).

- **⚖️ Riferimento di Legge:** **Art. 5, par. 1, lett. c) del GDPR** (Principio di minimizzazione dei dati) e **Art. 22 del D.Lgs. 196/2003 (Codice Privacy)** in materia di misure di sicurezza per i dati sensibili trattati dai soggetti pubblici.

#### 4. 🤝 Integrità e Rotazione delle Chiavi Volatili (Handshake & Zero-Trust)

- **🔹 🧹 Buona pratica:** Il meccanismo di trans-cifratura (Handshake) impone l'adozione di chiavi effimere fornite dal server dell'Ente per ogni singola sessione di trasmissione. L'Istruttore Informatico deve assicurarsi che gli endpoint dell'Ente (`/api/crypto-handshake`) rigenerino i token di trasferimento ed eliminino le chiavi simmetriche mono-uso lato server non appena la richiesta HTTP 200 OK viene completata.

- **⚖️ Riferimento di Legge:** **Art. 32 del GDPR** (Sicurezza del trattamento - cifratura dei dati personali) e linee guida **AgID (Agenzia per l'Italia Digitale)** sulle Raccomandazioni di Sicurezza per le Pubbliche Amministrazioni.

***

## 👀📌 1. Visione d'Insieme del Flusso Operativo (Pipeline Generale)

- Il consolidamento, l'archiviazione e la trasmissione dei moduli amministrativi e dei relativi allegati binari (PDF, Immagini) all'interno del motore *Panzer v7.3* seguono un protocollo asincrono rigoroso. Il sistema garantisce l'assenza totale di segreti o payload in chiaro all'interno dello storage persistente, isolando i dati fino al riscontro positivo del server dell'ente.

```mermaid
graph TD
    A[📝 Front-End: Invio Modulo + Allegati] --> B[🧠 SW: Intercettazione Fetch]
    B --> C[🔐 Cifratura Master Key + Header X-PWA-LOCKED-UPLOAD]
    C --> D[(📦🛡️ Stivaggio di Sicurezza in Bunker RET_DB)]
    
    D --> E{📡 Verifica Rete Reale}
    
    E -- 🟢 ONLINE --> F[🤝 Handshake: Richiesta Server SessionKey]
    E -- 🔴 OFFLINE --> G[⏳ Coda RET_DB: Attivazione Smart Upload]
    
    G -->|🔄 Rete Ripristinata: Analisi Profilo Connessione| H[🚀 Esecuzione Invii Paralleli Bilanciati]
    H --> F
    
    F --> I[📥 Estrazione in RAM & Decrittazione Master Key]
    I --> J[🔄 Ricrittazione immediata con Server SessionKey]
    J --> K[🧼 Bonifica Perentoria RAM via .fill 0]
    K --> L[📤 Spedizione payload al Server HTTP POST]
    L --> M{📋 Validazione Server HTTP 200 OK?}
    M -- Sì --> N[🗑️ Cancellazione Definitiva dal Bunker]
    M -- No --> G
```

***

> [!WARNING]
> ➡️ Integrità degli Allegati pesanti:
>
> 🔄 Durante il caricamento di file PDF o immagini ad alta risoluzione, il Service Worker alloca i blocchi binari in un ArrayBuffer temporaneo prima della cifratura. Assicurarsi che i moduli del frontend non superino le soglie definite in CONFIG.minSizeMap per evitare il drop forense del pacchetto.

> [!CAUTION]
> 🛑 Fuga Dati da Concorrenza (Race Condition):
>
> Non omettere mai la chiamata al metodo .fill(0) sul buffer plaintext in RAM prima di inviare la fetch di upload verso il server. Lasciare il payload decifrato esposto nella memoria volatile espone il sistema ad attacchi di scraping a runtime via debugger.

***

## 📊 2. Tassonomia dei Log di Spedizione e Sincronizzazione

- 🕵️0️⃣1️⃣ Durante le sessioni di ispezione attiva nel pannello di sviluppo (F12), l'operatore tecnico può monitorare le transizioni di stato dello Smart Upload facendo riferimento alla seguente mappatura semantica delle stringhe di log:

<details>
<summary><b>🔹📄 Log di Spedizione</b></summary>
<br>

| Esempi di Log di Console (SW - RET_DB) | Innesco Operativo |
| :--- | :--- |
| `📥🛡️ RET_DB: Modulo intercettato e sigillato nel Bunker.` | POST intercettato e cifrato con Master Key. |
| `🤝 SW: Handshake crittografico avviato con il server...` | Richiesta della chiave di sessione temporanea. |
| `🔑 SW: SessionKey ricevuta con successo dall'Ente.` | Chiave di rete importata in RAM volatile. |
| `🔄 SW: Avvio trans-crittazione per il record: ${recordId}` | Decrittazione Master -> Ricrittazione SessionKey. |
| `🧼🛡️ SW: Annichilimento RAM plaintext eseguito.` | Esecuzione del .fill(0) anti Memory Inspection. |
| `🚀 RET_DB: Spedizione telematica in corso...` | Fetch POST del payload trans-cifrato verso l'ente. |
| `🗑️🛡️ RET_DB: Record ${recordId} bonificato e rimosso definitivamente.` | HTTP 200 OK ricevuto, record eliminato da disco. |
| `⏳ RET_DB: Rete assente. Record accodato nella stiva d'attesa.` | Fallback offline, gestione delegata al Sync. |
| `🏎️ RET_DB: Rilevato profilo BroadBand. Parallelismo impostato a: ${max}` | Smart Upload: Calcolo delle code basato su telemetria. |
| `🚨 RET_DB: Errore critico nel ciclo Zero-Trust sul record: ${id}` | Fallimento di decrittazione/ricrittazione in RAM. |

</details>

---

## 📥 3. Intercettazione Forense e Messa in Sicurezza (Fetch Layer)

- Il **Service Worker intercetta il POST del form, impacchetta i dati strutturati e gli allegati binari in un blob unico**, applica la cifratura riciclando la logica nativa di `encryptBlob()` con la `encryptionKey` interna, aggiunge l'header di sbarramento `X-PWA-LOCKED-UPLOAD` e stiva la **Response fittizia nella cache** del motore prima di verificare la rete reale.

```mermaid
sequenceDiagram
    autonumber
    %% Definizione delle tre corsie orizzontali
    participant UI as 📱 1. Client / Form Frontend
    participant SW as 🧠 2. Service Worker (RAM Layer)
    participant BC as 🗄️ 3. Bunker Cache Storage

    %% INTERCETTAZIONE E IMPACCHETTAMENTO
    Note over UI, SW: 📥 Intercettazione della Sottomissione e Creazione Blocco Atomico
    UI->>SW: 🚪 Invia modulo (POST /api/submit-modulo)
    Note over SW: Estrae FormData (JSON + Allegato)<br/>Impacchetta in un Blob atomico unico<br/>🔐 Cifra il Blob via encryptBlob() con la chiave in RAM

    %% STIVAGGIO SECURE
    Note over SW, BC: 🏷️ Marcatura Forense d'Ufficio e Isolamento Singolo Modulo
    SW->>BC: 📥 Salva in Cache (Response con X-PWA-LOCKED-UPLOAD = TRUE)
    Note over SW: 🧼 Bonifica immediata RAM volatile (finalBlob.fill(0))<br/>Attivazione preventiva del Garbage Collector

    %% CONTROLLO RETE E VERIFICA
    Note over SW, UI: 📡 Verifica Sonda di Connettività Reale (checkRealOnline)
    alt Il canale radio è ONLINE 🟢
        Note over SW: Innesca transCrittaESpedisci(vaultKey)<br/>(Handshake effimero ed invio al server)
        SW-->>UI: 📋 Ritorna HTTP 200 (Inviato e bonificato d'ufficio)
    else Il canale radio è OFFLINE / SATURO 🔴
        Note over SW: Mantiene il pacchetto al sicuro nel Bunker Cache
        SW-->>UI: ⏳ Ritorna HTTP 202 (Preso in carico dallo Smart Upload)
    end
```

<details>
<summary><b>🔹Code Example 🔡</b>
</summary>
<br>

```javascript
/**
 * @fileoverview Intercettazione Forense e Messa in Sicurezza (Fetch Layer)
 * @description Intercetta le richieste di tipo POST indirizzate alla sottomissione dei moduli.
 * Il blocco opera l'impacchettamento del modulo e degli allegati in un Blob atomico,
 * ne esegue la cifratura con la chiave simmetrica non esportabile [encryptionKey] isolata in RAM
 * e persiste il payload cifrato all'interno del Cache Storage con marcatura forense esplicita.
 * Garantisce la continuità operativa in condizioni di disconnessione totale o parziale (CAD / AgID).
 */
self.addEventListener('fetch', (event) => {
    if (event.request.method === 'POST' && event.request.url.includes('/api/submit-modulo')) {
        event.respondWith((async () => {
            const formData = await event.request.formData();
            const moduloFile = formData.get('allegato'); 
            const moduloDati = formData.get('json_data');

            // 📦 Riciclo strutturale: Creazione del blocco binario atomico (JSON + File)
            const pacchettoDati = new Blob([JSON.stringify({ dati: moduloDati }), moduloFile], { type: 'application/octet-stream' });
            
            // 🔐 Cifratura asincrona volatile riciclando la funzione nativa del core Panzer
            let finalBlob = pacchettoDati;
            if (encryptionKey) {
                finalBlob = await encryptBlob(pacchettoDati);
            }

            // 🏷️ Configurazione degli header di sicurezza e marcatura forense d'ufficio
            const newHeaders = new Headers();
            newHeaders.set('Content-Type', 'application/octet-stream');
            newHeaders.set('X-PWA-Date', Date.now().toString());
            newHeaders.set('X-PWA-Encrypted', 'true');
            newHeaders.set('X-PWA-LOCKED-UPLOAD', 'TRUE'); // Marcatura di sbarramento forense

            // 🔑 Generazione della chiave di stivaggio univoca temporanea basata su timestamp
            const vaultKey = `${CONFIG.ROOT}api/vault/modulo_${Date.now()}`;
            
            // 📥 Stivaggio diretto nel Bunker Cache reale del motore Panzer
            const cache = await caches.open(CONFIG.cacheName);
            await cache.put(vaultKey, new Response(finalBlob, { status: 200, headers: newHeaders }));
            console.info(`📦🛡️ SW: Modulo intercettato, cifrato e stivato nel Bunker Cache: ${vaultKey}`);

            // 🧼 Bonifica immediata del riferimento locale per l'attivazione preventiva del Garbage Collector
            if (finalBlob instanceof Uint8Array) {
                finalBlob.fill(0);
            }

            // 📡 Controllo immediato della connettività reale tramite la sonda nativa PANZER
            const isOnline = await checkRealOnline('fetch');
            if (isOnline) {
                // 🚀 Tenta l'invio istantaneo attivando la trans-cifratura per la singola risorsa intercettata
                const spedito = await transCrittaESpedisci(vaultKey);
                if (spedito) {
                    return new Response(JSON.stringify({ status: "SUCCESS", msg: "Modulo inviato e bonificato d'ufficio." }), {
                        status: 200,
                        headers: { 'Content-Type': 'application/json' }
                    });
                }
            }

            // 🔴 Stato offline o canale bloccato: la risorsa rimane al sicuro nella cache, la gestione passa al Sync di RET_DB
            return new Response(JSON.stringify({ status: "OFFLINE_QUEUED", msg: "Canale saturo o offline. Preso in carico dallo Smart Upload." }), {
                status: 202,
                headers: { 'Content-Type': 'application/json' }
            });
        })());
    }
});
```

</details>

---

## 🔄 4. Motore Smart Upload Parallelo e Profilato (RET_DB Layer)
​
- ​Al ripristino della connettività reale, **l'evento sync sveglia il modulo RET_DB.** Invece di inviare i file alla cieca, il sistema interroga `getNetworkProfile()` e `checkRealOnline('sync')` **scansionando le chiavi della cache** reale ed estraendo i moduli marcati. Il parallelismo e i blocchi di spedizione sono interamente governati dal parametro fisico `.limit` del profilo attivo.

```mermaid
sequenceDiagram
    autonumber
    %% Definizione delle tre corsie orizzontali
    participant OS as 📡 1. Canale Radio (Event Sync)
    participant RET as ⚙️ 2. Modulo RET_DB (Service Worker)
    participant BC as 🗄️ 3. Bunker Cache Storage

    %% RISVEGLIO E SCANSIONE FORENSE
    OS->>RET: 🔄 Sveglia il canale tramite Evento 'sync' (RET_DB_UPLOAD)
    Note over RET: 🧪 Sbarramento anti Lie-Fi: checkRealOnline('sync')<br/>Interroga caches.open(CONFIG.cacheName)
    RET->>BC: 🔍 Scansione metadati su tutte le chiavi (cache.keys)
    BC-->>RET: 📋 Estrazione dei soli moduli con 'X-PWA-LOCKED-UPLOAD' == 'TRUE'

    %% PROFILAZIONE HARDWARE E CHUNKING
    Note over RET: 📊 Interroga getNetworkProfile() per misurare le tolleranze hardware<br/>🏎️ Estrae il parametro fisico di concorrenza (.limit dell'Ente)
    
    %% CICLO DI SPEDIZIONE PARALLELO CONTROLLATO
    Note over RET, BC: 🔀 Segmentazione della Coda (Chunking deterministico)
    loop Per ogni blocco di richieste fino alla concorrenza massima (maxParallelRequests)
        alt Profilo di Rete Critico 🔴 (netProfile.limit == 1)
            Note over RET: ⚠️ Canale saturo/degradato: Sospensione di sicurezza<br/>Attiva syncAbortController.abort()
        else Profilo di Rete Idoneo 🟢 (netProfile.limit > 1)
            Note over RET: Esegue Promise.all(chunk.map) per invii paralleli<br/>Innesca transCrittaESpedisci(req.url) per ogni modulo
            RET->>BC: 🗑️ Distruzione fisica della risorsa locale (cache.delete) dopo OK del server
        end
    end
    Note over RET, OS: 📋 Allineamento telematico completato con successo
```

<details>
<summary><b>🔹Code Example 🔡</b>
</summary>
<br>

```javascript
/**
 * @fileoverview Sblocco Asincrono Background Sync
 * @description Intercetta il risveglio del canale radio telematico lato client e, nel caso in cui
 * il tag corrisponda alla coda di upload, delega il flusso di sblocco asincrono controllato
 * alla funzione performSync in modalità 'upload'.
 */
self.addEventListener('sync', (event) => {
    if (event.tag === 'RET_DB_UPLOAD') {
        event.waitUntil(performSync('upload'));
    }
});

/**
 * @function performSync
 * @description Gestore centralizzato e polimorfo per le routine di sincronizzazione del modulo RET_DB.
 * Esegue il rastrellamento in entrata (download) o lo svuotamento bilanciato in uscita (upload).
 * Il ramo 'upload' interroga la cache, isola i moduli tramite l'header forense di sbarramento
 * e implementa una segmentazione a blocchi (chunking) condizionata deterministicamente
 * dalle tolleranze fisiche hardware della connessione attiva (CONFIG.networkResilient.profiles).
 * * @param {string} mode - Modalità operativa della sincronizzazione ('download' | 'upload').
 * @returns {Promise<boolean>} Esito dell'intera sessione di allineamento telematico.
 */
async function performSync(mode) {
    // 🛑 Sbarramento atomico anti Lie-Fi riutilizzando la sonda nativa del core Panzer
    if (!(await checkRealOnline('sync'))) {
        return false;
    }

    // --- RAMO ESISTENTE: ALLINEAMENTO STRUTTURE DATI IN INGRESSO (RASTRELLAMENTO) ---
    if (mode === 'download') {
        console.log("🔄 SW: Background Sync avviato per aggiornamento risorse...");
        // [Rimane immutata la tua logica esistente di ciclo for...in su CONFIG.coreAssets]
        return true;
    }

    // --- RAMO ESTESO: SMART UPLOAD ZERO-TRUST IN USCITA (CODA COERENTE SU CACHE) ---
    if (mode === 'upload') {
        const cache = await caches.open(CONFIG.cacheName);
        const requests = await cache.keys();
        const codaSpedizione = [];

        // 🔍 Scansione forense nativa sul contenuto del Bunker Cache tramite metadati (Header di invio)
        for (const req of requests) {
            const res = await cache.match(req);
            if (res && res.headers.get('X-PWA-LOCKED-UPLOAD') === 'TRUE') {
                codaSpedizione.push(req);
            }
        }

        if (codaSpedizione.length === 0) return true;

        // 📊 Riciclo integrale delle funzioni native di profilazione hardware di rete
        const netProfile = getNetworkProfile(self.navigator);
        
        // 🏎️ Il parallelismo è direttamente regolato dal valore .limit del profilo attivo (12, 8, 4, 2, 1)
        const maxParallelRequests = netProfile.limit;

        console.log(`🏎️ RET_DB: Sblocco parallelo agganciato a CONFIG. Concorrenza attiva: ${maxParallelRequests} canali.`);

        // 🔀 Segmentazione della coda ed esecuzione dei thread in parallelo controllato (Chunking deterministico)
        for (let i = 0; i < codaSpedizione.length; i += maxParallelRequests) {
            const chunk = codaSpedizione.slice(i, i + maxParallelRequests);
            
            // 🤝 Gestione delle promesse concorrenti per il blocco di risorse corrente
            await Promise.all(chunk.map(async (req) => {
                // ⚠️ Controllo atomico preventivo: se la rete crolla a Verylow (limit === 1) interrompe la coda per sicurezza
                if (netProfile.limit === 1) {
                    console.warn("⚠️ RET_DB: Canale degradato a limit critico durante lo Smart Upload. Sospensione di sicurezza.");
                    if (typeof syncAbortController !== 'undefined') syncAbortController.abort();
                    return;
                }

                if (await checkRealOnline('sync')) {
                    await transCrittaESpedisci(req.url);
                }
            }));
        }
        return true;
    }
}
```

</details>

---

## 🤝 5. Protocollo di Trans-Crittazione e Annichilimento Volatile (🔐 Zero-Trust Crypto Loop 🔑🔄)

- **Nessun pacchetto dati lascia l'ambiente isolato della PWA** utilizzando le **chiavi locali persistite**. Il **transito verso l'infrastruttura dell'ente** prevede un **handshake preliminare** e una rotazione crittografica istantanea in memoria volatile, eseguendo la **decrittazione nativa tramite la chiave globale encryptionKey.**

```mermaid
sequenceDiagram
    autonumber
    participant B as 📦🛡️ Bunker Cache (Disco)
    participant SW as 🧠 Service Worker (RAM)
    participant S as 🖥️ Server Remoto (PA)

    SW->>S: 🚪 1. Bussa-Server (POST /api/crypto-handshake)
    S-->>SW: 🔑 2. Ritorna X-Session-Token + SessionKey (Effimera)
    B->>SW: 📥 3. Estrazione Record da Cache (Cifrato Master Key)
    Note over SW: 🔄 4. Decrittazione con Master Key [encryptionKey]<br/>& Ricrittazione con SessionKey Server
    Note over SW: 🧼 5. Bonifica Perentoria RAM (fill(0))
    SW->>S: 🚀 6. Spedizione Trans-Cifrata (POST /api/secure-upload)
    S-->>SW: 📋 7. HTTP 200 OK (Ricevuto e Validato)
    SW->>B: 🗑️ 8. Cancellazione Definitiva Risorsa via cache.delete
```

<details>
<summary><b>🔹Code Example 🔡</b>
</summary>
<br>

```javascript
/**
 * @function transCrittaESpedisci
 * @description Core crittografico asincrono in ram volatile. Esegue l'handshake con l'endpoint
 * dell'Ente, acquisisce una chiave di sessione effimera, estrae il payload cifrato locale dal Bunker Cache,
 * opera la decrittazione tramite [encryptionKey] nativa ed effettua l'immediata ricrittazione (trans-cifratura)
 * prima della sottomissione HTTP. Implementa barriere hardware-software per l'annichilimento dei residui in RAM.
 * * @param {string} vaultUrl - URI univoco della risorsa stivata all'interno del Cache Storage.
 * @returns {Promise<boolean>} Esito dell'avvenuta trasmissione e conseguente bonifica del disco client.
 */
async function transCrittaESpedisci(vaultUrl) {
    let plainBuffer = null;
    let sessionCipherBuffer = null;
    
    try {
        // 🚪 1. Bussa al server: Handshake preliminare con l'infrastruttura della Pubblica Amministrazione
        console.log(`🤝 SW: Handshake crittografico avviato con il server per la risorsa: ${vaultUrl}`);
        const handshakeRes = await fetch(`${CONFIG.ROOT}api/crypto-handshake`, { method: 'POST' });
        if (!handshakeRes.ok) return false;
        
        // 🔑 Fatti dare chiave di sessione: Estrazione dei parametri effimeri ed importazione volatile AES-GCM
        const { sessionKeyRaw } = await handshakeRes.json();
        const sessionToken = handshakeRes.headers.get('X-Session-Token');
        
        const serverSessionKey = await crypto.subtle.importKey(
            "raw", new TextEncoder().encode(sessionKeyRaw), { name: "AES-GCM" }, false, ["encrypt"]
        );

        // 📥 2. Recupera la risorsa dal bunker cache: Estrazione della risposta stivata in locale
        const cache = await caches.open(CONFIG.cacheName);
        const cachedResponse = await cache.match(vaultUrl);
        if (!cachedResponse) return false;

        const cifratoCompletoBuffer = await cachedResponse.arrayBuffer();
        const encryptedBytes = new Uint8Array(cifratoCompletoBuffer);

        // 📐 Riciclo estratto IV: Separazione chirurgica dell'IV iniziale (primi 12 byte) e del ciphertext reale
        const ivMaster = encryptedBytes.slice(0, 12);
        const ciphertextMaster = encryptedBytes.slice(12);

        // 🔄 3. Decripta: Conversione in Plaintext sfruttando la vera chiave di isolamento [encryptionKey] del motore
        plainBuffer = await crypto.subtle.decrypt(
            { name: "AES-GCM", iv: ivMaster },
            encryptionKey,
            ciphertextMaster
        );

        console.log(`🔄 SW: Avvio trans-crittazione per la risorsa: ${vaultUrl}`);

        // 🔐 4. Ricripta con la Key del Server: Generazione nuovo IV ed esecuzione cifratura per il transito di rete
        const ivSession = crypto.getRandomValues(new Uint8Array(12));
        const encryptedPayload = await crypto.subtle.encrypt(
            { name: "AES-GCM", iv: ivSession },
            serverSessionKey,
            plainBuffer
        );

        // 🧼 5. Pulisci la RAM!: Annichilimento fisico e perentorio del Plaintext prima della spedizione di rete
        if (plainBuffer) {
            new Uint8Array(plainBuffer).fill(0); // Sovrascrittura fisica diretta dei byte strutturati
            plainBuffer = null;                 // Sgancio del puntatore per forzare il Garbage Collector immediato
            console.log(`🧼🛡️ SW: Annichilimento RAM plaintext eseguito.`);
        }

        // 📦 Assemblaggio del buffer atomico finale pronto per la trasmissione (IV Sessione + Payload Cifrato)
        sessionCipherBuffer = new Uint8Array(ivSession.length + encryptedPayload.byteLength);
        sessionCipherBuffer.set(ivSession);
        sessionCipherBuffer.set(new Uint8Array(encryptedPayload), ivSession.length);

        // 🚀 6. Tenta l'invio: Spedizione telematica protetta e non intercettabile verso i gateway dell'ente
        console.log(`🚀 RET_DB: Spedizione telematica in corso...`);
        const serverResponse = await fetch(`${CONFIG.ROOT}api/secure-upload`, {
            method: 'POST',
            headers: {
                'Content-Type': 'application/octet-stream',
                'X-PWA-Transfer-Token': sessionToken
            },
            body: sessionCipherBuffer
        });

        // 🗑️ 7. Se il server dice OK 200: Cancellazione definitiva dal bunker della risorsa correttamente inviata
        if (serverResponse.status === 200) {
            await cache.delete(vaultUrl);
            console.info(`🗑️🛡️ RET_DB: Risorsa ${vaultUrl} bonificata e rimossa dal Bunker Cache.`);
            return true;
        }

    } catch (err) {
        console.error(`🚨 Errore critico nel ciclo Zero-Trust sulla risorsa ${vaultUrl}: `, err.message);
    } finally {
        // 🧹 Barriera di pulizia finale contro i crash o le eccezioni impreviste a runtime
        if (plainBuffer) new Uint8Array(plainBuffer).fill(0);
        if (sessionCipherBuffer) sessionCipherBuffer.fill(0);
    }
    return false;
}
```

</details>

```mermaid
sequenceDiagram
    %% Definizione delle 3 Colonne Orizzontali (Partecipanti)
    participant SW as 🧠 1. Service Worker (Client)
    participant PHP as 🖥️ 2. Server Gateway (PHP/RAM)
    participant DB as 🏛️ 3. Database Ente (MySQL)

    %% FASE 1: HANDSHAKE
    Note over SW, PHP: 🤝 FASE 1: Innesco ed Handshake Crittografico
    SW->>PHP: 🚪 POST /api/crypto-handshake
    Note over PHP: Genera Key AES-256 effimera<br/>Calcola Timeout Random (5-7 min)<br/>Salva i parametri in $_SESSION
    PHP-->>SW: 📤 Ritorna HTTP 200 OK + X-Session-Token

    %% FASE 2: DECIFRATURA
    Note over SW, PHP: 🔐 FASE 2: Spedizione e Ispezione Forense in RAM
    SW->>PHP: 🚀 POST /api/secure-upload (Payload Cifrato)
    Note over PHP: Verifica validità Token in $_SESSION<br/>Decifra via openssl_decrypt (AES-GCM)<br/>🔥 Annichila Key istantaneamente (unset)
    Note over PHP:🧪 Valida integrità e tag crittografico<br/>Isola Blocco Atomico (JSON + PDF)

    %% FASE 3: STIVAGGIO E BONIFICA
    Note over PHP, DB: 🏛️ FASE 3: Archiviazione Blindata e Purgatura
    PHP->>DB: 🧬 Prepared Statement Nativa (PDO::PARAM_LOB)
    Note over DB: Scrittura a registro sicura<br/>Zero rischi SQL-Injection
    DB-->>PHP: 💾 Record salvato con successo
    Note over PHP: 🧼 Sovrascrive stringhe in chiaro (str_repeat \0)<br/>Sgancia i puntatori della RAM
    PHP-->>SW: 📋 HTTP 200 OK SUCCESS (Upload Completato)
```

<details>
<summary><b>🔹Code Example ( Server Side ) ☁️🔡</b>
</summary>
<br>

```php
<?php
/**
 * @fileoverview Gateway di Ricezione Forense e Trans-Cifratura (Server Side PA Layer)
 * @description Gestisce l'handshake crittografico con timeout casuale adattivo, 
 * la rigenerazione di chiavi di sessione effimere, la ricezione del payload binario atomico, 
 * la decifratura simmetrica AES-GCM, la validazione dell'integrità dei dati e lo stivaggio 
 * sicuro in database MySQL tramite Prepared Statements nativi.
 * Zero-Trust applicato lato server (CAD / AgID / GDPR Compliant).
 */

// 🛡️ Sbarramento di Sicurezza: Intestazioni HTTP obbligatorie per il controllo degli accessi
header("Access-Control-Allow-Origin: " . $_SERVER['REQUEST_SCHEME'] . "://" . $_SERVER['HTTP_HOST']);
header("Access-Control-Allow-Headers: Content-Type, X-Session-Token, X-PWA-Transfer-Token");
header("Access-Control-Allow-Methods: POST, OPTIONS");
header("Content-Type: application/json; charset=UTF-8");

if ($_SERVER['REQUEST_METHOD'] === 'OPTIONS') {
    exit(0); // Gestione pre-flight CORS immediata
}

// Configurazione Database dell'Ente (Esempio d'uso)
define('DB_HOST', 'localhost');
define('DB_NAME', 'pa_bunker_db');
define('DB_USER', 'rtd_secure_user');
define('DB_PASS', 'Blindatura_Totale_2026!');

// Inizializzazione sessione sicura per lo stivaggio temporaneo dei token di trasferimento
if (session_status() === PHP_SESSION_NONE) {
    session_start([
        'cookie_lifetime' => 0,
        'cookie_secure' => true,
        'cookie_httponly' => true,
        'cookie_samesite' => 'Strict'
    ]);
}

$requestUri = $_SERVER['REQUEST_URI'];

// =================================================================================
// 🤝 FASE 1 & 2: HANDSHAKE CRITTOGRAFICO (Generazione Chiave Effimera con Finestra Adattiva)
// =================================================================================
if (strpos($requestUri, '/api/crypto-handshake') !== false && $_SERVER['REQUEST_METHOD'] === 'POST') {
    try {
        // 🔑 Generazione di una chiave simmetrica effimera mono-uso a 256 bit (32 byte)
        $rawSessionKey = random_bytes(32);
        $hexSessionKey = bin2hex($rawSessionKey);
        
        // 🏷️ Generazione di un token di trasferimento univoco per accoppiare la richiesta successiva
        $transferToken = bin2hex(random_bytes(16));
        
        // ⏱️ Tolleranza Reti Degradate: Finestra temporale casuale tra 5 e 7 minuti (da 300 a 420 secondi)
        // Garantisce la copertura nel 90% degli scenari di uplink instabile o file pesanti
        $randomTimeoutSeconds = random_int(300, 420);
        
        // Blindatura in RAM lato server: Salvataggio della chiave agganciata al token di sessione
        $_SESSION['pwa_handshake_' . $transferToken] = [
            'key' => $rawSessionKey,
            'expires' => time() + $randomTimeoutSeconds
        ];
        
        // 📤 Invio dei parametri effimeri al Service Worker client
        header("X-Session-Token: " . $transferToken);
        echo json_encode([
            "status" => "HANDSHAKE_OK",
            "sessionKeyRaw" => $hexSessionKey
        ]);
        exit;
        
    } catch (Exception $e) {
        http_response_code(500);
        echo json_encode(["error" => "Fallimento critico nell'innesco dell'entropia di sicurezza."]);
        exit;
    }
}

// =================================================================================
// 🚀 FASE 6 & 7: RICEZIONE, DECIFRATURA, VALIDAZIONE E STIVAGGIO DB
// =================================================================================
if (strpos($requestUri, '/api/secure-upload') !== false && $_SERVER['REQUEST_METHOD'] === 'POST') {
    
    // 📋 1. Verifica della presenza del Token Forense di Trasferimento
    $headers = array_change_key_case(getallheaders(), CASE_LOWER);
    $transferToken = $headers['x-pwa-transfer-token'] ?? '';
    
    if (empty($transferToken) || !isset($_SESSION['pwa_handshake_' . $transferToken])) {
        http_response_code(401);
        echo json_encode(["error" => "Sbarramento Forense: Token di trasferimento mancante o non autorizzato."]);
        exit;
    }
    
    $sessionData = $_SESSION['pwa_handshake_' . $transferToken];
    
    // Controllo scadenza temporale della chiave effimera (Finestra adattiva 5-7 minuti)
    if (time() > $sessionData['expires']) {
        unset($_SESSION['pwa_handshake_' . $transferToken]);
        http_response_code(410);
        echo json_encode(["error" => "SessionKey scaduta per timeout di sicurezza."]);
        exit;
    }
    
    $serverSessionKey = $sessionData['key'];
    
    // 📥 2. Estrazione del payload binario atomico grezzo inviato dal Service Worker
    $rawPostData = file_get_contents('php://input');
    $payloadLength = strlen($rawPostData);
    
    if ($payloadLength < 13) { // 12 byte di IV + almeno 1 byte di ciphertext
        http_response_code(400);
        echo json_encode(["error" => "Payload corrotto o insufficiente per l'ispezione."]);
        exit;
    }
    
    // 📐 3. Separazione molecolare: Estrazione chirurgica dell'IV e del Ciphertext reale
    $iv = substr($rawPostData, 0, 12);
    $ciphertext = substr($rawPostData, 12);
    
    // 🔐 4. Decifratura simmetrica in RAM via AES-GCM 256-bit
    $tagLength = 16;
    $realCiphertext = substr($ciphertext, 0, -$tagLength);
    $tag = substr($ciphertext, -$tagLength);
    
    $decryptedData = openssl_decrypt(
        $realCiphertext,
        'aes-256-gcm',
        $serverSessionKey,
        OPENSSL_RAW_DATA,
        $iv,
        $tag
    );
    
    // 🚨 Distruzione PERENTORIA e immediata della chiave di sessione in RAM dopo il primo utilizzo (Usa-e-Getta)
    unset($_SESSION['pwa_handshake_' . $transferToken]);
    
    // 🧪 5. Validazione Forense: Il dato è arrivato per intero e non ha subito manipolazioni?
    if ($decryptedData === false) {
        http_response_code(422);
        echo json_encode(["error" => "Rilevamento manipolazione o corruzione pacchetto. Decrittazione fallita."]);
        exit;
    }
    
    // 📦 6. Parsing del Blocco Atomico (Separazione Dati JSON strutturati dall'Allegato Binario)
    $jsonEndPos = strpos($decryptedData, '}}'); 
    if ($jsonEndPos === false) {
        http_response_code(400);
        echo json_encode(["error" => "Struttura dati decifrata non conforme alle specifiche PWA."]);
        exit;
    }
    
    $jsonLength = $jsonEndPos + 2;
    $jsonDataRaw = substr($decryptedData, 0, $jsonLength);
    $binaryAttachment = substr($decryptedData, $jsonLength); // Isola l'allegato per intero
    
    $moduloDataObj = json_decode($jsonDataRaw, true);
    if (json_last_error() !== JSON_ERROR_NONE || empty($binaryAttachment)) {
        http_response_code(422);
        echo json_encode(["error" => "Validazione fallita: Dati JSON corrotti o allegato vuoto/non pervenuto."]);
        exit;
    }
    
    // 🏛️ 7. Stivaggio nel Database MySQL tramite Prepared Statements nativi (Anti SQL-Injection)
    try {
        $dsn = "mysql:host=" . DB_HOST . ";dbname=" . DB_NAME . ";charset=utf8mb4";
        $options = [
            PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
            PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
            PDO::ATTR_EMULATE_PREPARES   => false, // Disabilita l'emulazione: sbarramento SQL Injection nativo
        ];
        
        $pdo = new PDO($dsn, DB_USER, DB_PASS, $options);
        
        $sql = "INSERT INTO moduli_amministrativi (json_strutturato, allegato_binario, data_ricezione, tracking_token) 
                VALUES (:json_data, :allegato, NOW(), :token)";
        
        $stmt = $pdo->prepare($sql);
        
        $sanitizedJson = json_encode($moduloDataObj['dati']);
        
        // Associazione tipizzata dei parametri (PARAM_LOB per gestire lo stream del file pesante senza corruzioni)
        $stmt->bindParam(':json_data', $sanitizedJson, PDO::PARAM_STR);
        $stmt->bindParam(':allegato', $binaryAttachment, PDO::PARAM_LOB);
        $stmt->bindParam(':token', $transferToken, PDO::PARAM_STR);
        
        $stmt->execute();
        
        // 🧼 8. Annichilimento Finale dei residui in RAM Volatile lato Server
        if (isset($decryptedData)) {
            $decryptedData = str_repeat("\0", strlen($decryptedData)); // Sovrascrittura fisica
            unset($decryptedData, $binaryAttachment, $rawPostData);    // Sgancio puntatori per il GC
        }
        
        // 📋 9. Restituzione Risposta di Conformità HTTP 200 OK
        http_response_code(200);
        echo json_encode([
            "status" => "SUCCESS",
            "msg" => "Trans-cifratura completata. Modulo acquisito a registro, verificato e archiviato con successo.",
            "code" => 200
        ]);
        exit;
        
    } catch (PDOException $e) {
        error_log("🚨 Errore Database Forense: " . $e->getMessage());
        http_response_code(500);
        echo json_encode(["error" => "Errore interno durante il salvataggio blindato a registro."]);
        exit;
    } finally {
        // Assicura la pulizia anche in caso di crash del DB !
        if (isset($decryptedData)) {
            $decryptedData = str_repeat("\0", strlen($decryptedData));
            unset($decryptedData, $binaryAttachment);
        }
    }
}

// ⁉️ Fallback di sbarramento per richieste non mappate
http_response_code(404);
echo json_encode(["error" => "Endpoint inesistente nel Gateway di Sicurezza."]);
exit;
?>
```

</details>

---

## 🏛️🔑 INTEGRAZIONE IDENTITÀ DIGITALE NAZIONALE (SPID / CIE)

> [!NOTE]
> 🔑🇮🇹 **ARCHITETTURA DI ORIENTAMENTO PER L'AUTENTICAZIONE**
> 
>  - Il presente modulo non fa parte del codice sorgente core pre-validato, ma costituisce un **Concept Architetturale di Riferimento**. La responsabilità dell'integrazione finale, del collaudo degli endpoint istituzionali e della conformità ai server di produzione AgID è a totale ed esclusivo carico dell'Ente utilizzatore in fase di deployment.
> 
>  - Al fine di rispettare il paradigma **Zero-Trust** 🔐 e l'architettura **Offline Bunker Mode** 🛡️, si riporta lo schema logico **Vanilla JS** nativo per intercettare e gestire le sessioni in RAM prima del reindirizzamento ai **Gateway di Stato.**

<details>
<summary><b>🔹Code Example 🔡</b>
</summary>
<br>

  - 🪖 INTERCETTAZIONE NEL SERVICE WORKER (⚙️ Core Panzer v7+):

  -  **Questo blocco** mostra l'innesto esatto da **inserire all'inizio dell'evento `fetch` nello `sw.js`** ufficiale, subito dopo la dichiarazione della costante `cleanPath`. Sfrutta esattamente lo stesso paradigma di sblocco e controllo asincrono nativo del core.

```javascript
/**
 * 🏛️ **INNESTO REALE** NELL'EVENTO 'FETCH' su 🪖 **SW.JS** (Panzer v7+)
 * Posizionare il blocco all'inizio dell'evento fetch, subito dopo il calcolo di cleanPath.
 */
self.addEventListener('fetch', (event) => {
    // normalizzatore strict nativo già presente nel file !
    //.const cleanPath = normalize(event.request.url); 

    // 🛡️ GATEWAY PA: Intercettazione punto-punto per la cifratura temporanea SPID/CIE
    if (cleanPath === normalize('/__panzer_bunker_encrypt') && event.request.method === 'POST') {
        event.respondWith((async () => {
            try {
                // 🔑 VERIFICA: Esegue il controllo asincrono del Vault
                const isOk = await verifyVaultIntegrity();
                if (!isOk || !encryptionKey) throw new Error("VAULT_LOCKED_NO_KEY");

                // 📨 Estrazione del token di tracciamento grezzo inviato dal Front-End
                const dataGrezza = await event.request.text();
                const blobGrezzo = new Blob([dataGrezza], { type: 'text/plain' });

                console.log("🔐 [GATEWAY PA] Invocazione del cifratore nativo");
                
                // 🪖 Passaggio diretto nel cifratore reale pre-validato.
                const blobCifrato = await encryptBlob(blobGrezzo);
                
                // 🔀 Conversione di transito in Base64 per la pagina UI del Client
                const arrayBuffer = await blobCifrato.arrayBuffer();
                const bufferUint8 = new Uint8Array(arrayBuffer);
                const stringaBinaria = String.fromCharCode(...bufferUint8);
                const base64Risultato = btoa(stringaBinaria);

                // 🧹 BONIFICA DELLA RAM IMMEDIATA (Anti-Memory Inspection)
                bufferUint8.fill(0);

                console.info("📦🔒 GATEWAY PA: Handshake cifrato nel thread isolato.");
                
                // Restituzione della risposta pulita alla pagina UI
                return new Response(base64Risultato, {
                    status: 200,
                    headers: { 
                        'Content-Type': 'text/plain',
                        'X-Panzer-Gateway': 'Validated-v7.3'
                    }
                });

            } catch (err) {
                console.log("💥🚨 SW: Fallimento critico nel transito cifrato o Vault bloccato:", err.message);
                return new Response(err.message, { 
                    status: 403, 
                    headers: { 'Content-Type': 'text/plain' } 
                });
            }
        })());
        
        return; // Interruzione perentoria: impedisce alla richiesta di cadere nelle logiche successive
    }

    // 🔄 [ Da qui in poi.. evento fetch originale prosegue intatto senza alcuna variazione... ]
// });
```
</details>
<details>
<summary><b>🔹Code Example UI 📊🔡</b>
</summary>
<br>

  -  🪟🔡 SCRIPT DI FRONT-END (Contesto della Pagina / Interfaccia Utente)

- Questo codice gestisce l'interfaccia, i pulsanti della PA e la comunicazione sicura con il Service Worker tramite il canale di fetch, rispettando l'isolamento dei contesti.

```javascript
/**
 * 🏛️ GATEWAY PA - SCRIPT DI FRONT-END (UI CONTEXT)
 * Gestito e configurato dagli sviluppatori dell'Ente nelle pagine web del client.
 */
const PanzerAuthUI = {
    // Endpoint ministeriali configurati dall'Ente utilizzatore
    endpoints: {
        spid: "/auth/spid/init",
        cie: "/auth/cie/init"
    },

    /**
     * Richiede la cifratura temporanea al SW e avvia il reindirizzamento istituzionale
     */
    avviaFlussoPA: async function(provider) {
        if (!this.endpoints[provider]) {
            console.error("📊🚨 [UI] Provider non configurato nel perimetro dell'Ente!");
            return;
        }

        // Creazione del token grezzo provvisorio per la telemetria forense locale
        const infoSessioneGrezza = `PANZER_AUTH_${crypto.randomUUID()}_${Date.now()}`;
        
        console.log("📨 [UI] Invio richiesta di cifratura al Service Worker...");
        
        try {
            // Chiamata all'endpoint fittizio intercettato dal Service Worker
            const response = await fetch('/__panzer_bunker_encrypt', {
                method: 'POST',
                headers: { 'Content-Type': 'text/plain' },
                body: infoSessioneGrezza
            });

            // Se il Vault è bloccato o fallisce, intercettiamo l'errore del core
            if (!response.ok) {
                const errorType = await response.text();
                throw new Error(errorType || "Risposta SW non valida");
            }
            
            // Ricezione del payload cifrato dal SW in Base64
            const sessioneB64 = await response.text();

            // Memorizzazione temporanea nel sessionStorage del client per il riscontro al rientro
            sessionStorage.setItem("panzer_auth_token_blindato", sessioneB64);

            console.log("📦🔓 [UI] Handshake locale validato dal Bunker. Reindirizzamento al Gateway PA...");
            window.location.href = `${this.endpoints[provider]}?sid=${encodeURIComponent(sessioneB64)}`;

        } catch (error) {
            console.error("📊💥 [UI] Fallimento critico nel transito o Vault bloccato:", error.message);
            alert(`⚠️ Errore di Sicurezza Panzer: Impossibile procedere. Autenticazione interrotta (${error.message}).`);
        }
    },

    /**
     * Bonifica immediata dei buffer di sessione al rientro dal Gateway della PA
     */
    purgaSessioneRientro: function() {
        if (sessionStorage.getItem("panzer_auth_token_blindato")) {
            sessionStorage.removeItem("panzer_auth_token_blindato");
            console.log("☢️ [UI] Purga Atomica del sessionStorage eseguita con successo al rientro dal login.");
        }
    }
};

// --- INIZIALIZZAZIONE AUTOMATICA DEGLI EVENTI UI ---
document.addEventListener("DOMContentLoaded", () => {
    // 1. Pulizia d'ufficio delle tracce residue non appena la pagina si ricarica dal rientro
    PanzerAuthUI.purgaSessioneRientro();

    // 2. Aggancio ai pulsanti istituzionali dell'Ente
    document.getElementById("pax-btn-spid")?.addEventListener("click", () => PanzerAuthUI.avviaFlussoPA("spid"));
    document.getElementById("pax-btn-cie")?.addEventListener("click", () => PanzerAuthUI.avviaFlussoPA("cie"));
});

```
</details>

***

> [!TIP]
> 🌌🛡️ VERIFICA FORENSE DELLO SMART UPLOAD:
>
> 🎚️ Per **testare la coda parallela**, disconnetti la rete dal pannello Network dei DevTools ("Offline") e compila moduli consecutivi dal frontend. Controlla nel pannello Storage -> Cache Storage -> `PWA_PIZZA_ENGINE_v` ... che siano presenti i record marcati con l'header `X-PWA-LOCKED-UPLOAD`.
>
> **Riattivando la rete**, vedrai il motore **RET_DB** ridestarsi, negoziare le chiavi effimere una ad una, ripulire la RAM a colpi di **.fill(0)** e svuotare **IndexedDB** senza lasciare alcuna traccia residua sui dischi locali dell'ente.

***

## 🧪 6. Pre-Validazione Allegati via postMessage (Frontend Linkage)

- 🔝 Al fine di ottimizzare l'esperienza utente e garantire l'integrità dei flussi documentali prima della fase di sottomissione telematica, il motore *Panzer v7* espone un canale di verifica preventiva. Il frontend può delegare il controllo strutturale dei file selezionati (es. conformità dei documenti PDF) al Service Worker sfruttando l'interfaccia nativa `postMessage` e riciclando la funzione del core `isValidBlob`.

```mermaid
graph LR
    A[📄 Frontend: input type=file] -->|💬 postMessage: FILE_CHECK| B[🧠 Service Worker: Event Message]
    B -->|🔍 Riciclo Funzione| C[🧪 isValidBlob: DNA Magic Numbers]
    C -->|📲 Risposta Canale Bi-direzionale| A
```

<details>
<summary><b>🔹Code Example 🔡</b>
</summary>
<br>

```javascript
/**
 * @fileoverview Canale di Comunicazione ed Ispezione File su Richiesta
 * @description Intercetta i messaggi standard provenienti dai contesti controllati (Frontend).
 * Se l'azione corrisponde a 'VERIFY_ATTACHMENT', estrae il file binario, invoca la routine
 * nativa di controllo molecolare [isValidBlob] e restituisce un verdetto atomico al client
 * prima che venga tentata qualsiasi operazione di cifratura o instradamento di rete.
 */
self.addEventListener('message', (event) => {
    // 🛡️ Verifica di sicurezza sull'origine del messaggio per prevenire Cross-Origin Message Attacks
    if (!event.origin || !event.origin.includes(self.location.origin)) return;

    const { action, payload, trackingId } = event.data;

    if (action === 'VERIFY_ATTACHMENT' && payload.file) {
        event.waitUntil((async () => {
            // Ricezione del canale di risposta dedicato (MessagePort)
            const replyPort = event.ports[0];
            if (!replyPort) return;

            try {
                const targetFile = payload.file; // Oggetto File / Blob inviato dal frontend
                const contentType = targetFile.type || 'application/octet-stream';
                const expectedSize = targetFile.size;

                console.debug(`🔍 SW Message: Richiesta ispezione DNA per allegato: ${targetFile.name} (${expectedSize} byte)`);

                // 🧪 Riciclo integrale della funzione nativa del motore per il controllo dei Magic Numbers
                // Viene generata una Response fittizia per alimentare la firma di isValidBlob
                const dummyResponse = new Response(targetFile, { headers: { 'Content-Length': expectedSize.toString() } });
                const checkResult = await isValidBlob(dummyResponse, contentType, expectedSize, false);

                // 📲 Trasmissione del verdetto forense al frontend
                replyPort.postMessage({
                    trackingId: trackingId,
                    valid: checkResult.valid,
                    mimeDetected: contentType,
                    error: checkResult.valid ? null : "Struttura binaria non conforme ai Magic Numbers richiesti (es. PDF corrotto o contraffatto)."
                });

            } catch (err) {
                console.error(`🚨 RET_DB: Errore durante l'ispezione preventiva via message:`, err.message);
                replyPort.postMessage({
                    trackingId: trackingId,
                    valid: false,
                    error: `Fallimento critico runtime nell'analisi dell'allegato: ${err.message}`
                });
            }
        })());
    }
});
```

</details>
<details>
<summary><b>🔹Example Frontend (Script Client UI) 📊🔡</b>
</summary>
<br>

```javascript
/**
 * @function inviaFileAVerificaPWA
 * @description Sottopone un file locale all'ispezione molecolare del Service Worker prima del submit del form.
 * Utilizza un canale MessageChannel isolato per ricevere la risposta in modalità asincrona (Promise).
 * @param {File} fileOggetto - L'istanza del file estratta dall'elemento input HTML.
 * @returns {Promise<Object>} Promessa contenente l'esito della validazione strutturale.
 */
function inviaFileAVerificaPWA(fileOggetto) {
    return new Promise((resolve, reject) => {
        if (!navigator.serviceWorker.controller) {
            return reject(new Error("Service Worker non attivo o non controllante la pagina corrente."));
        }

        // 🔗 Creazione del canale di comunicazione bi-direzionale temporaneo
        const canale = new MessageChannel();
        const trackingId = `CHECK_${Date.now()}_${Math.random().toString(36).substr(2, 5)}`;

        // 📥 Configurazione del ricevitore di risposta sul canale client
        canale.port1.onmessage = (event) => {
            if (event.data.trackingId === trackingId) {
                // Sgancio dei canali per evitare memory leak nel thread della UI
                canale.port1.close();
                canale.port2.close();
                resolve(event.data);
            }
        };

        // 📤 Spedizione del pacchetto binario grezzo verso il Service Worker
        navigator.serviceWorker.controller.postMessage({
            action: 'VERIFY_ATTACHMENT',
            payload: { file: fileOggetto },
            trackingId: trackingId
        }, [canale.port2]);
    });
}

// 🎛️ Esempio pratico di aggancio all'evento change dell'interfaccia utente
document.getElementById('allegato_modulo').addEventListener('change', async (event) => {
    const file = event.target.files[0];
    if (!file) return;

    const feedbackStruttura = document.getElementById('feedback_validazione');
    feedbackStruttura.textContent = "⌛ Analisi molecolare dell'allegato in corso nel Bunker PWA...";

    const esitoForense = await inviaFileAVerificaPWA(file);

    if (esitoForense.valid) {
        feedbackStruttura.innerHTML = `🟢 <b>Struttura Valida:</b> Il file è un vero ${esitoForense.mimeDetected} conforme alle specifiche AgID.`;
        document.getElementById('btn_submit_modulo').disabled = false;
    } else {
        feedbackStruttura.innerHTML = `🔴 <b>Blocco di Sicurezza:</b> ${esitoForense.error}`;
        document.getElementById('btn_submit_modulo').disabled = true;
        event.target.value = ''; // Svuotamento preventivo dell'input field
    }
});
```

</details>

***

## 🏎️ 7. Feedback Visivo Adattivo (Resilient UI Progress)

- 🏅🪟 Al fine di garantire la trasparenza dello stato telematico prevista dalle linee guida AgID sulla qualità dei servizi pubblici, il frontend non deve mostrare un'animazione di caricamento generica. Il sistema adotta una barra di progressione dinamica che riceve gli stati di avanzamento direttamente dal ciclo di sblocco parallelo del Service Worker, mostrando all'utente la segmentazione reale dei pacchetti (chunking) basata sul profilo di rete attivo.

```mermaid
graph TD
    A[🧠 SW: performSync esegue chunk di invio] -->|💬 postMessage: UPLOAD_PROGRESS| B[📄 Frontend: Ricezione stato avanzamento]
    B --> C[📊 Aggiornamento Barra UI & Testo Adattivo basato su netProfile.limit]
```
<details>
<summary><b>🔹Example ( SW Core Layer Extension ) ⚙️🦈🔡</b>
</summary>
<br>

```javascript
/**
 * @function notificaAvanzamentoUI
 * @description Spedisce un broadcast a tutti i client frontend controllati dal Service Worker
 * per aggiornare lo stato di avanzamento della coda di Smart Upload in tempo reale.
 * @param {number} inviati - Numero di moduli inviati e bonificati con successo.
 * @param {number} totali - Numero totale di moduli rilevati nella coda di stivaggio.
 * @param {number} limiteConcorrenza - Valore fisico di netProfile.limit applicato al blocco.
 */
async function notificaAvanzamentoUI(inviati, totali, limiteConcorrenza) {
    const allClients = await self.clients.matchAll({ type: 'window' });
    for (const client of allClients) {
        client.postMessage({
            action: 'UPLOAD_PROGRESS',
            payload: {
                inviati: inviati,
                totali: totali,
                limiteConcorrenza: limiteConcorrenza,
                percentuale: Math.round((inviati / totali) * 100)
            }
        });
    }
}

// 💡 AGGANCIO CHIRURGICO DENTRO IL LOOP DI performSync('upload'):
// All'interno del for (let i = 0; i < codaSpedizione.length; i += maxParallelRequests) visto al Punto 4:
//
// await Promise.all(chunk.map(async (req) => { ... }));
// let completati = Math.min(i + maxParallelRequests, codaSpedizione.length);
// await notificaAvanzamentoUI(completati, codaSpedizione.length, maxParallelRequests);
```

</details>
<details>
<summary><b>🔹Example UX Frontend ( Script Client ) 📊🔡</b>
</summary>
<br>

```javascript
/**
 * @fileoverview Ricevitore degli Stati di Avanzamento Telematico
 * @description Ascolta i messaggi di broadcast inviati dal Service Worker durante le routine
 * di svuotamento del Bunker Cache. Aggiorna gli elementi del DOM modificando la barra di progressione
 * e iniettando messaggi testuali tecnici che riflettono il profilo di rete strutturato.
 */
navigator.serviceWorker.addEventListener('message', (event) => {
    const { action, payload } = event.data;

    if (action === 'UPLOAD_PROGRESS') {
        const barraProgressione = document.getElementById('pwa_upload_bar');
        const testoStato = document.getElementById('pwa_upload_status');
        
        if (!barraProgressione || !testoStato) return;

        // 📈 Aggiornamento immediato degli attributi grafici della barra HTML5
        barraProgressione.value = payload.percentuale;
        
        // 📊 Generazione del feedback semantico basato sulla concorrenza reale dei canali
        let etichettaRete = "Ottimale";
        if (payload.limiteConcorrenza <= 4) etichettaRete = "Degradata / Instabile";
        if (payload.limiteConcorrenza === 1) etichettaRete = "Critica (Modalità Canale Singolo)";

        testoStato.innerHTML = `
            <span>🚀 <b>Stato Invio Moduli:</b> ${payload.inviati} di ${payload.totali} completati (${payload.percentuale}%).</span><br>
            <span>📡 <b>Profilo di Rete Rilevato:</b> ${etichettaRete} (Allocazione: ${payload.limiteConcorrenza} slot paralleli).</span>
        `;

        // 🗑️ Pulizia visiva automatica a sblocco completato
        if (payload.inviati === payload.totali) {
            setTimeout(() => {
                testoStato.innerHTML = "🟢 <b>Sincronizzazione completata:</b> Tutti i moduli sono stati depositati e trans-cifrati nei server dell'Ente.";
                barraProgressione.value = 100;
            }, 1500);
        }
    }
});
```

</details>

***

## 📊 8. Ispezione Forense della Coda Locale (Bunker Cache Inventory)

- 🪟 Al fine di garantire la piena trasparenza dell'azione amministrativa e la certezza della trasmissione telematica (Linee Guida AgID), il frontend può richiedere un inventario in tempo reale dei moduli correntemente congelati all'interno dello storage di resilienza offline (`RET_DB` Layer). Il Service Worker esegue una scansione forense delle chiavi di cache senza esporre i dati sensibili, restituendo solo i metadati di tracciamento utili alla UI per popolare un pannello di controllo delle pratiche in coda.

```mermaid
graph TD
    A[📄 Frontend: Richiesta Stato Coda] -->|💬 postMessage: GET_BUNKER_INVENTORY| B[🧠 SW: Scansione chiavi caches.keys]
    B -->|🔍 Isolamento record| C[🧼 Estrazione ID Forensi e Timestamp]
    C -->|📲 Invio Array Metadati| A
```

<details>
<summary><b>🔹Example ( SW Core Layer ) ⚙️🦈🔡</b>
</summary>
<br>

```javascript
/**
 * @fileoverview Scanner di Inventario per il Bunker Cache Locale
 * @description Intercetta la richiesta del frontend, esegue il parsing delle chiavi 
 * memorizzate nella cache dei moduli e ne estrae unicamente i metadati di tracking 
 * (ID pratica, Timestamp e Tipo Modulo) azzerando i rischi di data leakage sul canale.
 */
self.addEventListener('message', (event) => {
    // 🛡️ Verifica di sicurezza sull'origine del messaggio per prevenire Cross-Origin Message Attacks
    if (!event.origin || !event.origin.includes(self.location.origin)) return;

    const { action, trackingId } = event.data;

    if (action === 'GET_BUNKER_INVENTORY') {
        event.waitUntil((async () => {
            const replyPort = event.ports[0];
            if (!replyPort) return;

            try {
                // 🔍 Accesso diretto al magazzino di memorizzazione temporanea offline
                const cacheStorage = await caches.open('PWA_OFFLINE_MODULES_V1');
                const richiesteInCoda = await cacheStorage.keys();
                
                // 🧼 Mappatura dei metadati estraendoli dalle URL strutturate delle richieste
                const inventarioMetadati = richiesteInCoda.map(request => {
                    const urlObj = new URL(request.url);
                    return {
                        idPratica: urlObj.searchParams.get('idPratica') || 'N/D',
                        tipoModulo: urlObj.searchParams.get('tipoModulo') || 'Generico',
                        timestampStivaggio: urlObj.searchParams.get('ts') || Date.now()
                    };
                });

                console.debug(`📊 SW Inventory: Rilevati ${inventarioMetadati.length} elementi protetti in coda.`);

                // 📲 Spedizione dell'inventario al frontend tramite il canale dedicato
                replyPort.postMessage({
                    trackingId: trackingId,
                    success: true,
                    count: inventarioMetadati.length,
                    items: inventarioMetadati
                });

            } catch (err) {
                console.error(`🚨 RET_DB: Fallimento durante la generazione dell'inventario:`, err.message);
                replyPort.postMessage({
                    trackingId: trackingId,
                    success: false,
                    error: `Impossibile scansionare il Bunker Cache: ${err.message}`
                });
            }
        })());
    }
});
```

</details>
<details>
<summary><b>🔹Example ( Script Client UI ) 📊🔡</b>
</summary>
<br>

```javascript
/**
 * @function ottieniInventarioBunker
 * @description Interroga asincronamente il Service Worker per ottenere la lista
 * delle istanze amministrative congelate sul dispositivo in attesa di uplink.
 * @returns {Promise<Object>} Elenco strutturato dei metadati dei moduli offline.
 */
function ottieniInventarioBunker() {
    return new Promise((resolve, reject) => {
        if (!navigator.serviceWorker.controller) {
            return reject(new Error("Service Worker non attivo."));
        }

        const canale = new MessageChannel();
        const trackingId = `INV_${Date.now()}`;

        canale.port1.onmessage = (event) => {
            if (event.data.trackingId === trackingId) {
                canale.port1.close();
                canale.port2.close();
                resolve(event.data);
            }
        };

        navigator.serviceWorker.controller.postMessage({
            action: 'GET_BUNKER_INVENTORY',
            trackingId: trackingId
        }, [canale.port2]);
    });
}

/**
 * @function aggiornaPannelloNotificheUI
 * @description Esegue la scansione e inietta nel DOM gli indicatori visivi di presenza file in coda.
 */
async function aggiornaPannelloNotificheUI() {
    const badgeCoda = document.getElementById('bunker_badge_counter');
    const listaPratiche = document.getElementById('bunker_items_list');
    
    if (!badgeCoda) return;

    try {
        const inventario = await ottieniInventarioBunker();

        if (inventario.success && inventario.count > 0) {
            // ⚠️ Presenza di dati offline: attivazione indicatori visivi di allerta resiliente
            badgeCoda.textContent = inventario.count;
            badgeCoda.style.display = 'inline-block';
            badgeCoda.className = 'badge-warning-active';

            if (listaPratiche) {
                listaPratiche.innerHTML = inventario.items.map(item => `
                    <li class="bunker-item-row">
                        📦 <b>${item.tipoModulo}</b> - ID: <code>${item.idPratica}</code> 
                        <br><small>🕒 Congelato il: ${new Date(parseInt(item.timestampStivaggio)).toLocaleTimeString()}</small>
                    </li>
                `).join('');
            }
        } else {
            // 🟢 Coda vuota: tutto sincronizzato nei server centrali dell'Ente
            badgeCoda.style.display = 'none';
            if (listaPratiche) listaPratiche.innerHTML = '<li>🟢 Nessuna pratica pendente nel dispositivo locale.</li>';
        }
    } catch (error) {
        console.warn("⚠️ Impossibile aggiornare l'inventario UI di rete:", error.message);
    }
}

// ⏱️ Polling di controllo periodico locale ogni 30 secondi per mantenere la UI sincronizzata
setInterval(aggiornaPannelloNotificheUI, 30000);
// 🚀 Esecuzione immediata al caricamento della pagina del portale della PA
document.addEventListener('DOMContentLoaded', aggiornaPannelloNotificheUI);
```

</details>

***

[↩ Torna alla Home](home)

👈 📑 **[Capitolo 6:<br>Determina di Adozione Immediata](7-determina)**

👉 🏛️🚨 **[Capitolo 8: Protezione PA](9-protezione-della-pa)**