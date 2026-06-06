# 🧞 Capitolo 7: Estensione Architetturale Zero-Trust per Moduli Pubblici (Smart Upload)

---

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

- Il Service Worker blocca il flusso di rete originale, impacchetta i dati strutturati e gli allegati binari in un blob unico, applica la cifratura Master Key, aggiunge l'header di blocco `X-PWA-LOCKED-UPLOAD` e isola il payload nel database locale prima di tentare l'invio.

<details>
<summary><b>🔹Code Example</b>
</summary>
<br>

```javascript
/**
 * 📥 INTERCETTAZIONE E CONFIDENZIALITÀ PERSISTENTE
 * Sigilla immediatamente il modulo nel bunker per prevenire perdite di stato.
 */
self.addEventListener('fetch', (event) => {
    if (event.request.method === 'POST' && event.request.url.includes('/api/submit-modulo')) {
        event.respondWith((async () => {
            const formData = await event.request.formData();
            const moduloFile = formData.get('allegato'); 
            const moduloDati = formData.get('json_data');

            // 🔐 1. Impacchettamento, cifratura Master Key e marcatura header forense
            const recordBunkerId = await sigillaEStivaNelBunker(moduloDati, moduloFile, {
                'X-PWA-LOCKED-UPLOAD': 'TRUE',
                'Status': 'PENDING'
            });

            // 📡 2. Controllo immediato dello stato della rete
            const isOnline = await checkRealOnline('fetch');
            if (isOnline) {
                // Tenta l'invio istantaneo svuotando il singolo record appena creato
                const spedito = await transCrittaESpedisci(recordBunkerId);
                if (spedito) {
                    return new Response(JSON.stringify({ status: "SUCCESS", msg: "Modulo inviato e bonificato con successo." }), {
                        status: 200,
                        headers: { 'Content-Type': 'application/json' }
                    });
                }
            }

            // 🔴 3. Stato offline: il record rimane nel bunker, la palla passa a RET_DB
            return new Response(JSON.stringify({ status: "OFFLINE_QUEUED", msg: "Canale saturo o offline. Preso in carico da RET_DB." }), {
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
- Al ripristino della connettività reale, l'evento sync sveglia il modulo RET_DB. Viene eseguita l'analisi telemetrica del profilo di connessione per determinare il livello di parallelismo ottimale delle richieste (Smart Upload), evitando la saturazione del thread primario.

<details>
<summary><b>🔹Code Example</b>
</summary>
<br>

```javascript
/**
 * 🔄 RET_DB BACKGROUND SYNC GATEWAY
 * Ridesta il motore di upload al rilevamento dell'integrità del canale.
 */
self.addEventListener('sync', (event) => {
    if (event.tag === 'RET_DB_UPLOAD') {
        event.waitUntil(motoreSmartUpload());
    }
});

/**
 * 🚀 MOTORE SMART UPLOAD
 * Sfrutta il profilo di rete per calcolare il parallelismo di invio ottimale.
 */
async function motoreSmartUpload() {
    if (!(await checkRealOnline('sync'))) return;

    // 📋 Recupera tutti i record marchiati per l'upload con header specifico
    const codaSpedizione = await estraiRecordDaBunkerPerHeader('X-PWA-LOCKED-UPLOAD');
    if (codaSpedizione.length === 0) return;

    // 🏎️ Rilevamento del profilo di rete (Network Telemetry)
    const networkInfo = navigator.connection || { downlink: 2, rtt: 100 };
    let maxParallelRequests = 2; // Default prudenziale (3G o reti instabili)

    if (networkInfo.downlink > 10 && networkInfo.rtt < 30) {
        maxParallelRequests = 5; // Profilo BroadBand (Fibra / 5G performante)
    } else if (networkInfo.downlink > 5) {
        maxParallelRequests = 3; // Profilo Medium (4G Standard)
    }

    console.log(`🏎️ RET_DB: Rilevato profilo di rete. Parallelismo impostato a: ${maxParallelRequests}`);

    // 📊 Segmentazione ed esecuzione della coda in parallelo controllato
    for (let i = 0; i < codaSpedizione.length; i += maxParallelRequests) {
        const chunk = codaSpedizione.slice(i, i + maxParallelRequests);
        
        // Esecuzione parallela del blocco di inviabili
        await Promise.all(chunk.map(async (record) => {
            if (await checkRealOnline('sync')) {
                await transCrittaESpedisci(record.id);
            }
        }));
    }
}
```

</details>

---

## 🤝 5. Protocollo di Trans-Crittazione e Annichilimento Volatile (Zero-Trust Crypto Loop)

- Nessun pacchetto dati lascia l'ambiente isolato della PWA utilizzando le chiavi locali persistite. Il transito verso l'infrastruttura dell'ente prevede un handshake preliminare e una rotazione crittografica istantanea in memoria volatile.

```mermaid
sequenceDiagram
    autonumber
    participant B as 📦🛡️ Bunker RET_DB (IndexedDB)
    participant SW as 🧠 Service Worker (RAM)
    participant S as 🖥️ Server Remoto (PA)

    SW->>S: 🚪 1. Bussa-Server (POST /api/crypto-handshake)
    S-->>SW: 🔑 2. Ritorna X-Session-Token + SessionKey (Effimera)
    B->>SW: 📥 3. Estrazione Payload Cifrato (Master Key)
    Note over SW: 🔄 4. Decrittazione con Master Key<br/>& Ricrittazione con SessionKey
    Note over SW: 🧼 5. Bonifica Perentoria RAM (fill(0))
    SW->>S: 🚀 6. Spedizione Trans-Cifrata (POST /api/secure-upload)
    S-->>SW: 📋 7. HTTP 200 OK (Ricevuto e Validato)
    SW->>B: 🗑️ 8. Cancellazione Definitiva Record da RET_DB
```

<details>
<summary><b>🔹Code Example</b>
</summary>
<br>

```javascript
/**
 * 🛡️ CORE DI TRANS-CRITTAZIONE E BONIFICA RAM
 * Esegue il passaggio di cifratura Zero-Trust e pulisce la memoria volatile.
 */
async function transCrittaESpedisci(recordId) {
    let plainBuffer = null;
    let sessionCipherBuffer = null;
    let recordBunker = null;
    
    try {
        console.log(`🤝 SW: Handshake crittografico avviato con il server per il record: ${recordId}`);
        
        // 1. Handshake preliminare con il server della Pubblica Amministrazione
        const handshakeRes = await fetch(`${CONFIG.ROOT}api/crypto-handshake`, { method: 'POST' });
        if (!handshakeRes.ok) return false;
        
        const { sessionKeyRaw } = await handshakeRes.json();
        const sessionToken = handshakeRes.headers.get('X-Session-Token');
        
        // Importazione volatile della chiave simmetrica monouso del server
        const serverSessionKey = await crypto.subtle.importKey(
            "raw", new TextEncoder().encode(sessionKeyRaw), { name: "AES-GCM" }, false, ["encrypt"]
        );

        // 2. Estrazione dal Bunker locale (Ancora cifrato con Master Key)
        recordBunker = await leggiRecordDalBunker(recordId);
        const cifratoBunkerBuffer = await recordBunker.blob.arrayBuffer();

        // 3. Decrittazione Master Key -> Generazione Plaintext temporaneo in RAM
        plainBuffer = await decryptWithMasterKey(cifratoBunkerBuffer); 

        console.log(`🔄 SW: Avvio trans-crittazione per il record: ${recordId}`);

        // 4. Ricrittazione immediata tramite la Chiave di Sessione Server
        const ivSession = crypto.getRandomValues(new Uint8Array(12));
        const encryptedPayload = await crypto.subtle.encrypt(
            { name: "AES-GCM", iv: ivSession },
            serverSessionKey,
            plainBuffer
        );

        // 🧼 5. BONIFICA PERENTORIA DELLA RAM (Annichilimento del Plaintext)
        if (plainBuffer) {
            new Uint8Array(plainBuffer).fill(0); // Sovrascrittura fisica dei byte in memoria
            plainBuffer = null; // Sgancio del puntatore per il Garbage Collector
            console.log(`🧼🛡️ SW: Annichilimento RAM plaintext eseguito.`);
        }

        // Assemblaggio del buffer finale di transito (IV + Ciphertext)
        sessionCipherBuffer = new Uint8Array(ivSession.length + encryptedPayload.byteLength);
        sessionCipherBuffer.set(ivSession);
        sessionCipherBuffer.set(new Uint8Array(encryptedPayload), ivSession.length);

        // 6. Spedizione e trasmissione telematica
        console.log(`🚀 RET_DB: Spedizione telematica in corso...`);
        const serverResponse = await fetch(`${CONFIG.ROOT}api/secure-upload`, {
            method: 'POST',
            headers: {
                'Content-Type': recordBunker.mimeType,
                'X-PWA-Transfer-Token': sessionToken
            },
            body: sessionCipherBuffer
        });

        // 7. Se l'invio è andato a buon fine (HTTP 200 OK), distruggi la persistenza locale
        if (serverResponse.status === 200) {
            await eliminaDefinitivamenteDaBunker(recordId);
            console.info(`🗑️🛡️ RET_DB: Record ${recordId} bonificato e rimosso definitivamente.`);
            return true;
        }

    } catch (err) {
        console.error(`🚨 Errore critico nel ciclo Zero-Trust sul record ${recordId}: `, err.message);
    } finally {
        // 🧼 Barriera di sicurezza finale contro i crash improvvisi di runtime
        if (plainBuffer) new Uint8Array(plainBuffer).fill(0);
        if (sessionCipherBuffer) sessionCipherBuffer.fill(0);
        recordBunker = null;
    }
    return false;
}
```

</details>

---

> [!TIP]
> 🌌🛡️
>
> VERIFICA FORENSE DELLO SMART UPLOAD:
>
> 🎚️ Per testare la coda parallela, disconnetti la rete dal pannello Network dei DevTools ("Offline") e compila 5 moduli consecutivi sul frontend. Controlla in Application -> IndexedDB che siano presenti i 5 record marchiati X-PWA-LOCKED-UPLOAD.
>
> Riattivando la rete, vedrai il motore RET_DB ridestarsi, negoziare le chiavi effimere una ad una, ripulire la RAM a colpi di .fill(0) e svuotare IndexedDB senza lasciare alcuna traccia residua sui dischi locali dell'ente.

***

[↩ Torna alla Home](home)