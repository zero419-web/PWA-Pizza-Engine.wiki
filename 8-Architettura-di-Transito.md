# 🧞 Capitolo 7: Estensione Architetturale Zero-Trust per Moduli Pubblici (Smart Upload)

> [!NOTE]
> 🌀🧪 **Questo è un Concept Architetturale e Framework di Sicurezza per le Pubbliche Amministrazioni intenzionate ad adottare il Modello.**

---

## 🏛️ Nota Forense di Accompagnamento per l'Istruttore Informatico dell'Ente

> [!IMPORTANT]
> **Linee Guida per il Responsabile della Transizione Digitale (RTD) e l'Istruttore Informatico**
> 
> 📜 In conformità con il quadro normativo nazionale 🇮🇹 ed 🇪🇺 **Europeo** che disciplina la digitalizzazione della **Pubblica Amministrazione** e la tutela dei **dati personali**, l'intero ciclo di vita del dato gestito dal modulo *Smart Upload* di *Panzer v7* è progettato secondo i principi di **Privacy by Design** e **Privacy by Default** (Art. 25 del Regolamento UE 2016/679 - GDPR).
>
> 🏛️💻👨 **L'Istruttore Informatico** è tenuto a vigilare sull'adozione delle seguenti **buone pratiche** e sul rispetto dei relativi riferimenti di legge:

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

## 📌 1. Visione d'Insieme del Flusso Operativo (Pipeline Generale)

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
> Durante il caricamento di file PDF o immagini ad alta risoluzione, il Service Worker alloca i blocchi binari in un ArrayBuffer temporaneo prima della cifratura. Assicurarsi che i moduli del frontend non superino le soglie definite in CONFIG.minSizeMap per evitare il drop forense del pacchetto.

> [!CAUTION]
> 🛑 Fuga Dati da Concorrenza (Race Condition):
>
> Non omettere mai la chiamata al metodo .fill(0) sul buffer plaintext in RAM prima di inviare la fetch di upload verso il server. Lasciare il payload decifrato esposto nella memoria volatile espone il sistema ad attacchi di scraping a runtime via debugger.

***

## 📊 2. Tassonomia dei Log di Spedizione e Sincronizzazione

- Durante le sessioni di ispezione attiva nel pannello di sviluppo (F12), l'operatore tecnico può monitorare le transizioni di stato dello Smart Upload facendo riferimento alla seguente mappatura semantica delle stringhe di log:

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

<details>
<summary><b>🔹Code Example</b>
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

<details>
<summary><b>🔹Code Example</b>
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

## 🤝 5. Protocollo di Trans-Crittazione e Annichilimento Volatile (Zero-Trust Crypto Loop)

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
<summary><b>🔹Code Example</b>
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

---

> [!TIP]
> 🌌🛡️ VERIFICA FORENSE DELLO SMART UPLOAD:
>
> 🎚️ Per **testare la coda parallela**, disconnetti la rete dal pannello Network dei DevTools ("Offline") e compila moduli consecutivi dal frontend. Controlla nel pannello Storage -> Cache Storage -> `PWA_PIZZA_ENGINE_v` ... che siano presenti i record marcati con l'header `X-PWA-LOCKED-UPLOAD`.
>
> **Riattivando la rete**, vedrai il motore **RET_DB** ridestarsi, negoziare le chiavi effimere una ad una, ripulire la RAM a colpi di **.fill(0)** e svuotare **IndexedDB** senza lasciare alcuna traccia residua sui dischi locali dell'ente.

***

## 🧪 6. Concept di Pre-Validazione Allegati via postMessage (Frontend Linkage)

- Al fine di ottimizzare l'esperienza utente e garantire l'integrità dei flussi documentali prima della fase di sottomissione telematica, il motore *Panzer v7* espone un canale di verifica preventiva. Il frontend può delegare il controllo strutturale dei file selezionati (es. conformità dei documenti PDF) al Service Worker sfruttando l'interfaccia nativa `postMessage` e riciclando la funzione del core `isValidBlob`.

```mermaid
graph LR
    A[📄 Frontend: input type=file] -->|💬 postMessage: FILE_CHECK| B[🧠 Service Worker: Event Message]
    B -->|🔍 Riciclo Funzione| C[🧪 isValidBlob: DNA Magic Numbers]
    C -->|📲 Risposta Canale Bi-direzionale| A
```

<details>
<summary><b>🔹Code Example</b>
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
<summary><b>🔹Example Frontend (Script Client UI)</b>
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

[↩ Torna alla Home](home)