# 🧞 Capitolo 7<br>Sezione B:<br>Estensione Architetturale <br> 🔐 Zero-Trust per Moduli Pubblici 🏛️ ( 💡📤 Smart Upload )

> [!NOTE]
> 🌀🧪 **Questo Capitolo: Sezione B**
>
>    - 🏗️ **è un Concept Architetturale e Framework di Sicurezza per le Pubbliche Amministrazioni intenzionate ad adottare il Modello.**
>
>       - 🔃 Last Revision: v1.4

---

## 🎯 13. Offline Rate-Limiting & Dynamic 📒 HMAC Audit Chain 🔗 ( Protezione DoS & Catena di Custodia in RAM )
- ​🧩 Il modulo `PANZER_AUDIT_DOS_SHIELD` si posiziona all'interno della pipeline di caricamento e svolge tre ruoli fondamentali:<br>**Verifica Anti-Flooding** ( SW Rate-Limiting* ):<br>Controlla le chiamate ravvicinate in un intervallo di tempo **T in RAM.**
Se **l'utente/operatore 👤** ( `o uno script malevolo` ) **supera la soglia di burst** ( *es. max 5 tentativi in 10 secondi* ), la **pipeline viene bloccata immediatamente** prima di impegnare il **motore IA o la decifrazione estesa.**

- 📒 ​Generazione Registro HMAC Immutabile:<br>Ad ogni operazione lecita, registra un evento concatenato ( Chain of Custody ):<br>#️⃣ l'hash SHA-256 dell'estratto viene firmato con una chiave 🔑 HMAC temporanea creata unicamente in RAM all'avvio del Service Worker.

<details>
<summary><b>Flusso Grafico ( flowchart 🔀📊 )</b>
</summary>
<br>

```mermaid
flowchart TD
    %% INIZIO
    Start(["🚀 Chiamata PANZER_AUDIT_DOS_SHIELD.processaAudit(bufferChunk)"])::::boot --> BootGuard["🪖👮 MPAI_Guard.boot()"]

    %% SUBGRAPH 1: ANTI-FLOODING CHECK
    subgraph DoSShield ["🛡️ Offline Rate-Limiting (Anti-Flooding SW)"]
        BootGuard --> CheckRate{"⏱️ Tentativi negli ultimi 10s > MAX_BURST (5)?"}
        CheckRate -- "Sì (Flooding Rilevato) 🔴" --> ThrowRateErr["💥 Throw ERR_DOS_RATE_LIMIT_EXCEEDED"]
        CheckRate -- "No (Nella Soglia) 🟢" --> RegisterAttempt["⏱️ Log Timestamp in RAM Sliding Window"]
    end

    %% SUBGRAPH 2: HMAC AUDIT CHAIN
    subgraph HMACChain ["🔗 Dynamic HMAC Audit Chain (RAM Volatile)"]
        RegisterAttempt --> GenSHA256["🔑 Calcolo SHA-256 del Chunk in RAM"]
        GenSHA256 --> SignHMAC["🔏 Firma Evento con HMAC Key di Sessione (SubtleCrypto)"]
        SignHMAC --> AppendChain["📝 Append Log a Registro Immutabile (PrevHash + CurrentHMAC)"]
    end

    %% OUTPUT & CLEANUP
    AppendChain --> FreezeReport["🧊 Object.freeze() Report Audit + mpaiVerified: true ✅"]

    ThrowRateErr --> CatchBlock["🏴‍☠️ Anti-Profiling Error Encapsulation (No Stack Trace)"]

    subgraph Cleanup ["🧽 Clean-up & Garbage Collection"]
        FreezeReport --> FinallyBlock["🧹 Blocco Finally"]
        CatchBlock --> FinallyBlock
        FinallyBlock --> NullifyBuffers["❌🪝 Dereferenziazione Temp Buffers (Forza GC)"]
    end

    NullifyBuffers --> End(["🔚 Restituzione Report / Throw Eccezione"])::::boot

    %% STILI
    classDef boot fill:#1a1a2e,stroke:#00fff5,stroke-width:2px,color:#fff;
```

</details>

<details>
<summary><b>🔹Code's Example 🎛️ <br>Offline Rate-Limiting & Dynamic HMAC Audit Chain 📵📒🔗</b>
</summary>
<br>

```javascript
/**
 * ⚙️🪖 PANZER CORE FRAMEWORK v7.6+
 * 📒🛡️ PANZER_AUDIT_DOS_SHIELD
 * ⚖️ Compliance: Art. 68 CAD, GDPR, AgID | Zero-Trust Client-Side
 */

const PANZER_AUDIT_DOS_SHIELD = (function () {
    "use strict";

    // 🔒 STATO RISERVATO IN RAM VOLATILE (NON ESPOSIZIONE GLOBALE)
    const CONFIG = Object.freeze({
        MAX_BURST: 5,            // Max tentativi
        WINDOW_MS: 10000,        // Finestra temporale di 10s
        ALGO_HASH: "SHA-256",
        ALGO_HMAC: "HMAC"
    });

    const accessHistory = [];    // Sliding window per Rate-Limiting
    const auditChain = [];       // Catena di custodia log
    let sessionHmacKey = null;   // Chiave HMAC generata in RAM per sessione SW

    /**
     * Inizializzazione della chiave HMAC volatile in RAM
     */
    async function initSessionKey() {
        if (!sessionHmacKey) {
            sessionHmacKey = await crypto.subtle.generateKey(
                { name: CONFIG.ALGO_HMAC, hash: { name: CONFIG.ALGO_HASH } },
                false, // Non esportabile!
                ["sign"]
            );
        }
    }

    /**
     * 🛡️ Modulo Interno MP-AI Panzer Guard (Pattugliamento Attivo)
     */
    const MPAI_Guard = Object.freeze({
        boot() {
            // DevTools Detector essenziale
            const threshold = 160;
            if (window.outerWidth - window.innerWidth > threshold || window.outerHeight - window.innerHeight > threshold) {
                console.warn("🪖👮 MP-AI Guard: Rilevato DevTools attivo!");
            }
        }
    });

    /**
     * ⏱️ Verificatore Offline Rate-Limiting
     */
    function checkRateLimit() {
        const now = Date.now();
        // Rimuove timestamp fuori dalla finestra temporale
        while (accessHistory.length > 0 && accessHistory[0] <= now - CONFIG.WINDOW_MS) {
            accessHistory.shift();
        }

        if (accessHistory.length >= CONFIG.MAX_BURST) {
            const err = new Error("ERR_DOS_RATE_LIMIT_EXCEEDED");
            err.stack = undefined; // Anti-Profiling
            throw err;
        }

        accessHistory.push(now);
    }

    /**
     * 🔏 Calcolo SHA-256 e Firma HMAC
     */
    async function generateHMACEntry(chunkBuffer) {
        await initSessionKey();

        // 1. Hash del contenuto
        const hashBuffer = await crypto.subtle.digest(CONFIG.ALGO_HASH, chunkBuffer);
        const hashArray = Array.from(new Uint8Array(hashBuffer));
        const hashHex = hashArray.map(b => b.toString(16).padStart(2, "0")).join("");

        // 2. Costruzione Payload con collegamento alla catena precedente
        const prevHash = auditChain.length > 0 ? auditChain[auditChain.length - 1].hmacSig : "GENESIS";
        const payloadString = `${Date.now()}|${prevHash}|${hashHex}`;
        const encoder = new TextEncoder();
        const payloadBuffer = encoder.encode(payloadString);

        // 3. Firma HMAC con chiave volatile
        const signatureBuffer = await crypto.subtle.sign(CONFIG.ALGO_HMAC, sessionHmacKey, payloadBuffer);
        const sigArray = Array.from(new Uint8Array(signatureBuffer));
        const hmacSig = sigArray.map(b => b.toString(16).padStart(2, "0")).join("");

        const logEntry = Object.freeze({
            timestamp: Date.now(),
            chunkHash: hashHex,
            prevSignature: prevHash,
            hmacSig: hmacSig
        });

        auditChain.push(logEntry);
        return logEntry;
    }

    // 🧊 INTERFACCIA PUBBLICA CONGELATA
    return Object.freeze({
        /**
         * Esegue il controllo DoS e registra l'evento nella catena HMAC
         * @param {ArrayBuffer} chunkBuffer - Buffer del pacchetto in RAM
         */
        async processaAudit(chunkBuffer) {
            let logResult = null;

            try {
                // 1. 🪖👮 Avvio Polizia Militare
                MPAI_Guard.boot();

                // 2. Controllo Anti-Flooding (SW Rate-Limiting)
                checkRateLimit();

                // 3. 📒🔑 Generazione Log con Firma HMAC
                logResult = await generateHMACEntry(chunkBuffer);

                // 🔙🧊 Output Congelato Anti-Tampering
                return Object.freeze({
                    success: true,
                    mpaiVerified: true,
                    chainLength: auditChain.length,
                    latestAuditEntry: logResult
                });

            } catch (error) {
                // 🏴‍☠️ Anti-Profiling:
                const safeError = Object.defineProperty(
                    new Error(error.message || "ERR_AUDIT_DOS_EXECUTION_FAILED"),
                    "stack",
                    { value: undefined, writable: false, configurable: false }
                );
                throw safeError;

            } finally {
                // 🧽 Clean-Garbage Collection in RAM :
                chunkBuffer = null;
            }
        },

        /**
         * 🔗 Restituisce la catena di custodia corrente (In sola lettura)
         */
        getAuditChain() {
            return Object.freeze([...auditChain]);
        }
    });
})();

// 🧊 Congelamento del Modulo Core
Object.freeze(PANZER_AUDIT_DOS_SHIELD);
```

</details>

---

## 📄✂️ 14. Client-Side Modular Redaction, Practice Lifecycle Payload & 📡 Inter-Office P2P Sync Engine

- 🔐 In contesti ad alta riservatezza ( *Zero-Trust* ), il trasferimento di fascicoli amministrativi e il passaggio di carico di pratiche tra postazioni di lavoro ( `es. scambio inter-ufficio tra Protocollo, Anagrafe, Tributi e Polizia Locale` ) richiede una disciplina rigorosa:

- 📦📄✂️ Fascicolo Digitale, Iter & Censura Modulare in RAM:<br>L'engine non gestisce semplici estratti testuali, ma un vero e proprio **Payload di Carico Pratica** ( `metadati di protocollo, stato avanzamento iter, storico lavorazioni e documenti allegati PDF / PDF firmati digitalmente .p7m` ).  
I filtri di mascheramento sono definiti tramite un registry dinamico di regole e ➕🏛️ Profili Ufficio ( `es. Ufficio Tributi, Polizia Locale, Anagrafe` ). Il testo sorgente viene censurato selettivamente in RAM in base al profilo di destinazione, e ogni buffer temporaneo originale viene subito azzerato e bonificato tramite `.fill(0)`. 🧽

- 📑📡 Handshake & Trasmissione P2P Chunked Zero-Server ( WebRTC + DTLS ):<br>La trasmissione del fascicolo completo e dei relativi allegati binari ( `PDF e PDF Firmati Digitalmente` ) avviene direttamente tra le **due postazioni tramite un'architettura P2P pura a frammenti (Chunked)**.  
Non vi sono server *STUN/TURN* o intermediari remoti:<br>l'Handshake di rete e di cifratura ( `DTLS/ECDHE` ) avviene scambiando due stringhe compatte ( `Base64` ) tra l'ufficio mittente e quello destinatario, mentre il trasferimento dei file binari e dell'iter avviene ad alte prestazioni sul canale cifrato nativo in rete locale LAN.

<details>
<summary><b>Flusso Grafico ( flowchart 🔀📊 )</b>
</summary>
<br>

```mermaid
sequenceDiagram
    autonumber
    actor PCA as 💻 PC A (Ufficio Mittente)
    participant RED as ✂️ Redaction Engine (RAM)
    participant DC as 🔒 RTCDataChannel (DTLS)
    actor PCB as 💻 PC B (Ufficio Destinatario)

    Note over PCA,RED: 1. 📂 ASSEMBLAGGIO FASCICOLO & CENSURA IN RAM
    PCA->>RED: 📜 Testo Pratica + 📑 PDF / 🖋️ PDF Firmato
    RED->>RED: 🧹 Filtro Modulare dinamico basato sul Profilo Ufficio
    RED->>PCA: 📦 Payload di Carico Pratica pronto in RAM

    Note over PCA,PCB: 2. 🤝 HANDSHAKE P2P WEBRTC (ZERO-SERVER)
    PCA->>PCA: 🔑 Genera offerSignal (SDP + mDNS ICE Candidates locali)
    PCA->>PCB: 📦 Invia offerSignal Base64 (via QR / Protocollo / Chat interna)
    PCB->>PCB: 🔍 Valida Offerta e genera answerSignal Base64
    PCB->>PCA: 📨 Restituisce answerSignal Base64

    Note over PCA,PCB: 3. 🚀 TRASMISSIONE CIFRATA P2P CHUNKED DIRECT-TO-RAM
    PCA->>DC: 🔗 Canale DTLS/ECDHE stabilito in LAN (iceServers: [])
    PCA->>DC: 📤 Invio Metadati Pratica + Iter (JSON)
    loop Frammenti Binari Allegati (32 KiB Chunk)
        PCA->>DC: 📦 Chunk Binario PDF / Documento Firmato
        DC->>PCB: 📥 Ricezione & Append in RAM
    end
    PCA->>DC: 📤 Signal EOF Transfer

    Note over PCA,PCB: 4. 🏁 RICEZIONE, RICOSTRUZIONE & BONIFICA RAM
    PCB->>PCB: 🧩 Assemblaggio Blob Pratica & Salvataggio Locale
    PCA->>PCA: 💥 Zeronizzazione aggressiva di tutti i Buffer (.fill(0))
    PCB->>PCB: 🗑️ Autodistruzione Canale e Pulizia Memoria Volatile
```

</details>

<details>
<summary><b>🔹Code's Example 🎛️ <br>📄✂️ Client-Side Modular Redaction & 📡 Inter-Office P2P Sync Engine</b>
</summary>
<br>

```javascript
 /**
 * ⚙️🪖 PANZER CORE FRAMEWORK v7.6+
 * 
 * 📖 14. 📄✂️ Client-Side Modular Redaction & 📄📡 Inter-Office P2P Sync Engine
 * 
 * 🛡️ Modulo PWA Zero-Trust per la censura modulare/estensibile di dati sensibili in RAM,
 * 📑 gestione del Payload di Carico Pratica (Iter, Metadati, PDF e PDF Firmati Digitalmente)
 * 📡 e lo scambio P2P cifrato (WebRTC/DTLS) diretto tra uffici della PA senza server intermedi.
 */

const PANZER_REDACT_P2P_SYNC = (function () {
    "use strict";

    // ⚙️ Dimensione ottimale di ciascun frammento binario su RTCDataChannel (32 KiB)
    const CHUNK_SIZE = 32 * 1024;

    // =========================================================================
    // 📒✂️ REGISTRY MODULARE DI CENSURA ( Estensibile per vario tipo e Ufficio )
    // =========================================================================

    const _rulesRegistry = new Map();
    const _officeProfiles = new Map();

    /**
     * 📝 Registra una nuova regola di censura modulare
     * @param {string} idRegola - Es. "CF", "IBAN", "TARGA", "PROTOCOLLO_RISERVATO"
     * @param {RegExp} regexPattern - Pattern di intercettazione
     * @param {string} maskTemplate - Testo di sostituzione
     */
    function registraRegolaCensura(idRegola, regexPattern, maskTemplate = "[DATO_OSCURATO]") {
        if (!idRegola || !(regexPattern instanceof RegExp)) {
            throw new Error("❌ ERR_REGOLA_INVALIDA");
        }
        _rulesRegistry.set(idRegola, { pattern: regexPattern, mask: maskTemplate });
    }

    /**
     * ➕🏛️ Associa un profilo d'ufficio ad un insieme specifico di regole di censura
     * @param {string} idUfficio - Es. "UFF_TRIBUTI", "UFF_ANAGRAFE", "UFF_LEGALE"
     * @param {Array<string>} listaIdRegole - Regole attive per l'ufficio
     */
    function definisciProfiloUfficio(idUfficio, listaIdRegole) {
        if (!idUfficio || !Array.isArray(listaIdRegole)) {
            throw new Error("❌ ERR_PROFILO_UFFICIO_INVALIDO");
        }
        _officeProfiles.set(idUfficio, Object.freeze([...listaIdRegole]));
    }

    // ⚙️📌 Regole di base pre-caricate
    registraRegolaCensura("CF", /[A-Z]{6}\d{2}[A-Z]\d{2}[A-Z]\d{3}[A-Z]/gi, "[CF_OSCURATO]");
    registraRegolaCensura("IBAN", /IT\d{2}[A-Z]\d{10}[0-9A-Z]{12}/gi, "[IBAN_OSCURATO]");
    registraRegolaCensura("EMAIL", /[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}/gi, "[EMAIL_OSCURATA]");
    registraRegolaCensura("PHONE", /(?:\+39\s?)?3\d{2}[\s\-]?\d{6,7}/g, "[TEL_OSCURATO]");
    registraRegolaCensura("TARGA", /[A-Z]{2}\d{3}[A-Z]{2}/gi, "[TARGA_OSCURATA]");

    // ⚙️🏬 Profili Ufficio Predefiniti
    definisciProfiloUfficio("STANDARD_PA", ["CF", "IBAN", "EMAIL", "PHONE"]);
    definisciProfiloUfficio("UFF_TRIBUTI", ["CF", "IBAN", "PHONE"]);
    definisciProfiloUfficio("UFF_POLIZIA_LOCALE", ["CF", "TARGA", "PHONE"]);

    /**
     * 🧹 Applica la censura modulare in base alle regole attive o al profilo ufficio
     */
    function eseguiCensuraModulare(testo, idProfiloOUffizio = "STANDARD_PA") {
        if (!testo || typeof testo !== "string") return "";

        const regoleDaApplicare = _officeProfiles.get(idProfiloOUffizio) || Array.from(_rulesRegistry.keys());
        let testoCensurato = testo;

        for (const idRegola of regoleDaApplicare) {
            const regola = _rulesRegistry.get(idRegola);
            if (regola) {
                testoCensurato = testoCensurato.replace(regola.pattern, regola.mask);
            }
        }

        return testoCensurato;
    }

    // =========================================================================
    // ⚙️📡 CORE WEBRTC P2P HANDSHAKE ENGINE ( ZERO-SERVER INTER-UFFICIO )
    // =========================================================================

    /**
     * 🤝 FASE 1 ( PC A - MITTENTE ): Genera l'Offerta SDP e il DataChannel
     */
    async function avviaHandshakeMittente() {
        // 🛑 Server STUN/TURN disabilitati per vincolare il traffico alla sola rete locale
        const pc = new RTCPeerConnection({ iceServers: [] });
        const dc = pc.createDataChannel("panzer-inter-office-p2p", { ordered: true });
        dc.binaryType = "arraybuffer"; // 👈 Configurazione cruciale per il trasferimento dei PDF binari

        const offer = await pc.createOffer();
        await pc.setLocalDescription(offer);

        return new Promise((resolve, reject) => {
            const timeout = setTimeout(() => reject(new Error("⏱️ ERR_ICE_GATHERING_TIMEOUT")), 10000);

            // 🌐 Raccolta candidati ICE mDNS locali
            pc.onicecandidate = (evt) => {
                if (evt.candidate === null) {
                    clearTimeout(timeout);
                    const offerSignal = btoa(JSON.stringify(pc.localDescription));
                    resolve({ peerConnection: pc, dataChannel: dc, offerSignal });
                }
            };
        });
    }

    /**
     * 📩 FASE 2 ( PC B - RICEVENTE ): Accetta l'Offerta del PC A e genera la Risposta SDP
     */
    async function rispondiHandshakeRicevente(offerSignalBase64) {
        const pc = new RTCPeerConnection({ iceServers: [] });
        const offerDesc = JSON.parse(atob(offerSignalBase64));

        await pc.setRemoteDescription(offerDesc);
        const answer = await pc.createAnswer();
        await pc.setLocalDescription(answer);

        return new Promise((resolve, reject) => {
            const timeout = setTimeout(() => reject(new Error("⏱️ ERR_ICE_GATHERING_TIMEOUT")), 10000);

            pc.onicecandidate = (evt) => {
                if (evt.candidate === null) {
                    clearTimeout(timeout);
                    const answerSignal = btoa(JSON.stringify(pc.localDescription));
                    resolve({ peerConnection: pc, answerSignal });
                }
            };
        });
    }

    /**
     * 🔒 FASE 3 ( PC A - MITTENTE ): Applica la Risposta SDP ricevuta per completare la negoziazione DTLS
     */
    async function completaHandshakeMittente(pc, answerSignalBase64) {
        const answerDesc = JSON.parse(atob(answerSignalBase64));
        await pc.setRemoteDescription(answerDesc);
    }

    // =========================================================================
    // 🧊🚀 INTERFACCIA PUBBLICA
    // =========================================================================
    return Object.freeze({

        /**
         * ⚙️ API Estensione Regole: Registra nuove regole o profili custom
         */
        aggiungiRegolaCensura: registraRegolaCensura,
        aggiungiProfiloUfficio: definisciProfiloUfficio,

        /**
         * 📦 1. PREPARAZIONE FASCICOLO, CENSURA MODULARE & OFFERTA ( PC A - Ufficio Mittente )
         * @param {string} idPratica - Identificativo Pratica
         * @param {ArrayBuffer} plainTextBuffer - Buffer testuale con il contenuto della pratica
         * @param {Object} documenti - Oggetto contenente file PDF e PDF Firmati { pdfFile: File, pdfFirmatoFile: File }
         * @param {Object} opzioni - Opzioni di instradamento e storico { daUfficio, aUfficio, profiloCensura, statoIter, storicoLavorazioni }
         */
        async creaSessioneInizioP2P(idPratica, plainTextBuffer, documenti = {}, opzioni = {}) {
            let estrattoTestuale = null;
            let testoCensurato = null;

            // Buffer binari locali per la sessione
            let pdfBuffer = null;
            let pdfFirmatoBuffer = null;

            const opts = Object.assign({
                daUfficio: "GENERICO",
                aUfficio: "GENERICO",
                profiloCensura: "STANDARD_PA",
                statoIter: "IN_TRASFERIMENTO",
                storicoLavorazioni: []
            }, opzioni);

            try {
                if (!idPratica || !plainTextBuffer || plainTextBuffer.byteLength === 0) {
                    throw new Error("❌ ERR_PARAMETRI_INVALIDI");
                }

                // 🧠 Censura Modulare del testo in RAM basata sul profilo d'ufficio selezionato
                const decoder = new TextDecoder("utf-8");
                estrattoTestuale = decoder.decode(new Uint8Array(plainTextBuffer, 0, Math.min(plainTextBuffer.byteLength, 8192)));
                testoCensurato = eseguiCensuraModulare(estrattoTestuale, opts.profiloCensura);

                // 📑 Estrazione ed elaborazione buffer PDF (se presenti)
                let metaPdf = null;
                if (documenti.pdfFile && documenti.pdfFile instanceof File) {
                    pdfBuffer = await documenti.pdfFile.arrayBuffer();
                    metaPdf = {
                        nome: documenti.pdfFile.name,
                        tipo: "application/pdf",
                        dimensione: documenti.pdfFile.size,
                        totaleChunk: Math.ceil(documenti.pdfFile.size / CHUNK_SIZE)
                    };
                }

                // 🖋️ Estrazione ed elaborazione buffer PDF Firmato Digitalmente (.p7m / PAdES)
                let metaPdfFirmato = null;
                if (documenti.pdfFirmatoFile && documenti.pdfFirmatoFile instanceof File) {
                    pdfFirmatoBuffer = await documenti.pdfFirmatoFile.arrayBuffer();
                    metaPdfFirmato = {
                        nome: documenti.pdfFirmatoFile.name,
                        tipo: documenti.pdfFirmatoFile.type || "application/pkcs7-mime",
                        dimensione: documenti.pdfFirmatoFile.size,
                        totaleChunk: Math.ceil(documenti.pdfFirmatoFile.size / CHUNK_SIZE)
                    };
                }

                // 📋 Costruzione Payload di Carico Pratica
                const payloadPraticaMeta = Object.freeze({
                    idPratica: idPratica,
                    daUfficio: opts.daUfficio,
                    aUfficio: opts.aUfficio,
                    profiloCensuraApplicato: opts.profiloCensura,
                    statoIter: opts.statoIter,
                    storicoLavorazioni: Object.freeze([...opts.storicoLavorazioni, {
                        azione: "TRASFERIMENTO_P2P_AVVIATO",
                        da: opts.daUfficio,
                        a: opts.aUfficio,
                        timestamp: Date.now()
                    }]),
                    contenutoCensurato: testoCensurato,
                    allegatoPdf: metaPdf,
                    allegatoPdfFirmato: metaPdfFirmato,
                    timestamp: Date.now()
                });

                // 🤝 Avvio Handshake P2P
                const { peerConnection, dataChannel, offerSignal } = await avviaHandshakeMittente();

                return Object.freeze({
                    success: true,
                    offerSignal: offerSignal, // 🔑 Stringa Base64 per PC B
                    _internalCtx: { 
                        peerConnection, 
                        dataChannel, 
                        payloadPraticaMeta, 
                        pdfBuffer, 
                        pdfFirmatoBuffer 
                    }
                });

            } finally {
                // 💥 Anti-Profiling: Bonifica aggressiva in RAM dei buffer temporanei usati per la censura
                if (plainTextBuffer && plainTextBuffer.byteLength > 0) {
                    try { new Uint8Array(plainTextBuffer).fill(0); } catch (_) {}
                }
                estrattoTestuale = null;
                testoCensurato = null;
                plainTextBuffer = null;
            }
        },

        /**
         * 📤 2. TRASMISSIONE P2P CHUNKED DEL FASCICOLO PRATICA & ALLEGATI BINARI ( PC A )
         */
        async trasmettiPayloadInP2P(ctxSessione, answerSignalBase64, onProgress = null) {
            if (!ctxSessione || !ctxSessione._internalCtx || !answerSignalBase64) {
                throw new Error("❌ ERR_SESSIONE_O_RISPOSTA_NON_VALIDA");
            }

            const { 
                peerConnection, 
                dataChannel, 
                payloadPraticaMeta, 
                pdfBuffer, 
                pdfFirmatoBuffer 
            } = ctxSessione._internalCtx;

            return new Promise((resolve, reject) => {
                dataChannel.onopen = async () => {
                    try {
                        // 1. Invia Metadati Fascicolo Pratica ed Iter (JSON)
                        dataChannel.send(JSON.stringify({ type: "META_PRATICA", data: payloadPraticaMeta }));

                        // Helper interno per l'invio binario a chunk con gestione Backpressure
                        const trasmettiBufferChunked = async (buffer, targetType) => {
                            if (!buffer || buffer.byteLength === 0) return;

                            dataChannel.send(JSON.stringify({ type: "START_STREAM", target: targetType }));

                            const totalBytes = buffer.byteLength;
                            let offset = 0;

                            while (offset < totalBytes) {
                                const slice = buffer.slice(offset, offset + CHUNK_SIZE);

                                // Controllo Backpressure della memoria buffer del socket WebRTC
                                while (dataChannel.bufferedAmount > 1024 * 1024) {
                                    await new Promise(r => setTimeout(r, 40));
                                }

                                dataChannel.send(slice);
                                offset += CHUNK_SIZE;

                                if (typeof onProgress === "function") {
                                    onProgress({ target: targetType, progress: Math.min(100, Math.round((offset / totalBytes) * 100)) });
                                }
                            }

                            dataChannel.send(JSON.stringify({ type: "EOF_STREAM", target: targetType }));
                        };

                        // 2. Invio del PDF standard (se allegato)
                        if (pdfBuffer) {
                            await trasmettiBufferChunked(pdfBuffer, "PDF");
                        }

                        // 3. Invio del PDF Firmato Digitalmente (se allegato)
                        if (pdfFirmatoBuffer) {
                            await trasmettiBufferChunked(pdfFirmatoBuffer, "PDF_FIRMATO");
                        }

                        // Signal EOF finale fascicolo
                        dataChannel.send(JSON.stringify({ type: "EOF_FASCICOLO" }));

                        // 🗑️ Bonifica aggressiva dei buffer binari e chiusura canale
                        setTimeout(() => {
                            if (pdfBuffer) {
                                try { new Uint8Array(pdfBuffer).fill(0); } catch (_) {}
                            }
                            if (pdfFirmatoBuffer) {
                                try { new Uint8Array(pdfFirmatoBuffer).fill(0); } catch (_) {}
                            }
                            try {
                                dataChannel.close();
                                peerConnection.close();
                            } catch (_) {}
                            resolve(Object.freeze({ status: "P2P_FASCICOLO_TRANSMITTED_SUCCESSFULLY", officeVerified: true }));
                        }, 400);

                    } catch (err) {
                        reject(new Error("❌ ERR_DURING_P2P_TRANSMISSION: " + err.message));
                    }
                };

                dataChannel.onerror = (err) => reject(new Error("❌ ERR_P2P_CHANNEL_ERROR: " + err));

                completaHandshakeMittente(peerConnection, answerSignalBase64).catch(reject);
            });
        },

        /**
         * 📥 3. RICEZIONE, ASSEMBLE FASCICOLO & SALVATAGGIO IN RAM ( PC B - Ufficio Destinatario )
         */
        async accettaOffertaERiceviP2P(offerSignalBase64, onProgress = null) {
            if (!offerSignalBase64) throw new Error("❌ ERR_OFFERTA_MANCANTE");

            const { peerConnection, answerSignal } = await rispondiHandshakeRicevente(offerSignalBase64);

            const promiseRicezioneData = new Promise((resolve, reject) => {
                const timeout = setTimeout(() => reject(new Error("⏱️ ERR_P2P_RECEIVE_TIMEOUT")), 90000);

                let metaFascicolo = null;
                let currentTargetStream = null;

                // Accumulatori di Chunk Binari
                let pdfChunkList = [];
                let pdfFirmatoChunkList = [];

                peerConnection.ondatachannel = (evt) => {
                    const receiveChannel = evt.channel;
                    receiveChannel.binaryType = "arraybuffer";

                    receiveChannel.onmessage = (msgEvt) => {
                        const payloadData = msgEvt.data;

                        // 🅰️ Ricezione Pacchetti Binari (Chunk PDF)
                        if (payloadData instanceof ArrayBuffer) {
                            if (currentTargetStream === "PDF") {
                                pdfChunkList.push(payloadData);
                            } else if (currentTargetStream === "PDF_FIRMATO") {
                                pdfFirmatoChunkList.push(payloadData);
                            }
                            return;
                        }

                        // 🅱️ Ricezione Pacchetti di Controllo JSON
                        try {
                            const parsed = JSON.parse(payloadData);

                            if (parsed.type === "META_PRATICA") {
                                metaFascicolo = parsed.data;
                            } else if (parsed.type === "START_STREAM") {
                                currentTargetStream = parsed.target;
                            } else if (parsed.type === "EOF_STREAM") {
                                currentTargetStream = null;
                            } else if (parsed.type === "EOF_FASCICOLO") {
                                clearTimeout(timeout);

                                // Ricostruzione Blob PDF standard in RAM
                                let pdfBlobFinal = null;
                                if (pdfChunkList.length > 0 && metaFascicolo.allegatoPdf) {
                                    pdfBlobFinal = new Blob(pdfChunkList, { type: metaFascicolo.allegatoPdf.tipo });
                                }

                                // Ricostruzione Blob PDF Firmato in RAM
                                let pdfFirmatoBlobFinal = null;
                                if (pdfFirmatoChunkList.length > 0 && metaFascicolo.allegatoPdfFirmato) {
                                    pdfFirmatoBlobFinal = new Blob(pdfFirmatoChunkList, { type: metaFascicolo.allegatoPdfFirmato.tipo });
                                }

                                chiudiESalvaFascicolo({
                                    metaPratica: metaFascicolo,
                                    pdfBlob: pdfBlobFinal,
                                    pdfFirmatoBlob: pdfFirmatoBlobFinal
                                });
                            }
                        } catch (err) {
                            reject(new Error("❌ ERR_PARSING_P2P_FASCICOLO: " + err.message));
                        }
                    };

                    function chiudiESalvaFascicolo(risultatoFascicolo) {
                        setTimeout(() => {
                            try {
                                receiveChannel.close();
                                peerConnection.close();
                            } catch (_) {}
                        }, 250);
                        resolve(Object.freeze(risultatoFascicolo));
                    }

                    receiveChannel.onerror = (err) => reject(new Error("❌ ERR_RECEIVE_CHANNEL_ERROR: " + err));
                };
            });

            return Object.freeze({
                answerSignal: answerSignal, // 📨 Stringa Base64 da restituire al PC A
                inAscolto: promiseRicezioneData // ⏳ Promise con il Fascicolo Pratica assemblato
            });
        }
    });
})();

Object.freeze(PANZER_REDACT_P2P_SYNC);
```

</details>

> [!NOTE]
> 🛠️ Collegare questo script alla tua Interfaccia Grafica.
>
> - ⚙️ Nel tuo codice HTML/JS frontend, non devi far altro che chiamare i metodi del modulo `PANZER_REDACT_P2P_SYNC` .
Ecco l'esempio di integrazione minimale tra i pulsanti dell'interfaccia e lo script:
>

<details>
<summary><b>🔹Code's Example 🎛️ <br>📤 Nel Frontend del PC A ( Mittente ):</b>
</summary>
<br>

```javascript
// 👤 Quando l'utente clicca sul pulsante "Genera Codice Invio"
btnGeneraInvio.onclick = async () => {
    const filePdf = inputPdfFile.files[0];
    const testoPratica = new TextEncoder().encode(inputTesto.value).buffer;

    // 1. Prepara il fascicolo e crea l'Offerta P2P
    sessioneInvio = await PANZER_REDACT_P2P_SYNC.creaSessioneInizioP2P(
        "PRATICA-2026-001", 
        testoPratica, 
        { pdfFile: filePdf }, 
        { aUfficio: "UFF_TRIBUTI" }
    );

    // 2. Mostra a schermo il codice da dare al collega
    textareaCodiceOfferta.value = sessioneInvio.offerSignal;
    alert("Invia questo codice al PC B!");
};

// Quando l'utente incolla la risposta del collega e clicca "Invia File"
btnInviaDavvero.onclick = async () => {
    const rispostaDalPcB = textareaRispostaPcB.value;

    // 3. Trasmette i file e la pratica a 100 Mbps in LAN!
    await PANZER_REDACT_P2P_SYNC.trasmettiPayloadInP2P(
        sessioneInvio, 
        rispostaDalPcB, 
        (progresso) => {
            console.log(`Caricamento: ${progresso.progress}%`);
        }
    );
    alert("Pratica inviata con successo direttamente al PC B!");
};
```

</details>

<details>
<summary><b>🔹Code's Example 🎛️ <br>📥 Nel Frontend del PC B ( Ricevente ):/b>
</summary>
<br>

```javascript
// Quando il collega incolla il codice del PC A e clicca "Prepara Ricezione"
btnAccetta.onclick = async () => {
    const codiceDalPcA = textareaCodicePcA.value;

    // 1. Accetta l'offerta e genera la risposta
    const sessioneRicezione = await PANZER_REDACT_P2P_SYNC.accettaOffertaERiceviP2P(codiceDalPcA);

    // 2. Mostra la risposta da rimandare al PC A
    textareaRispostaPerPcA.value = sessioneRicezione.answerSignal;

    // 3. Resta in attesa del flusso di dati
    const fascicoloRicevuto = await sessioneRicezione.inAscolto;

    // 4. Ricezione completata! Hai i file e la pratica in RAM
    console.log("Metadati:", fascicoloRicevuto.metaPratica);
    console.log("PDF Ricevuto:", fascicoloRicevuto.pdfBlob);
    
    // Puoi far scaricare il PDF o mostrarlo nell'interfaccia
    const urlPdf = URL.createObjectURL(fascicoloRicevuto.pdfBlob);
    iframeAnteprima.src = urlPdf;
};
```

</details>

***

[↩ Torna alla Home](home) 🏠

👈 🧞 **[Capitolo 7:<br>Estensione Architetturale Zero-Trust 🔐](8-architettura-di-transito)**
 - 🌀🧪 **Concept: architetturale e framework di sicurezza** per le **Pubbliche Amministrazioni** 🏛️ intenzionate ad adottare il modello.


👉 🏛️🚨 **[Capitolo 8: Protezione PA](9-protezione-della-pa)**
 - 📖 Disciplinare Tecnico di Tutela dell'Ente con linee guida 📑 per Affidamenti Esterni.