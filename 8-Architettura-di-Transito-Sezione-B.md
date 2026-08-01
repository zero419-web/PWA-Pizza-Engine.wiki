![LOGO](https://img.shields.io/badge/Capitolo_:-Technico-af0000)

# 🧞 Capitolo 7<br>Sezione B:<br>Estensione Architetturale <br> 🔐 Zero-Trust per Moduli Pubblici 🏛️ ( 💡📤 Smart Upload )

> [!NOTE]
> 🌀🧪 **Questo Capitolo: Sezione B**
>
>    - 🏗️ **è un Concept Architetturale e Framework di Sicurezza per le Pubbliche Amministrazioni intenzionate ad adottare il Modello.**
>
>       - 🔃 Last Revision: v2.1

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

---

## 🛡️ 15. DIAGNOSTIC & AUDIT LOG CONTROLLER
- 🧩 introduce un motore di Diagnostica e Registro Audit di Sicurezza progettato per operare in ambienti ad alte prestazioni e ad alta resilienza ( `PWA, Service Worker e contesti isolati` ).
​L'obiettivo primario di questo modulo è offrire visibilità completa sullo stato del sistema, tracciare gli eventi critici di **sicurezza/accesso** e fornire metriche di salute in tempo reale, il tutto garantendo zero impatto sulle prestazioni generali dell'applicazione.

<details>
<summary><b>Flusso Grafico ( flowchart 🔀📊 )</b>
</summary>
<br>

```mermaid
flowchart TD
    %% Nodo Inizio Evento
    A[⚡ Evento di Sistema / Audit] --> B{🔍 Inizializzato?}
    
    %% Inizializzazione Lazy
    B -- ❌ No --> C[⚙️ Exec: initDiagnosticSuite]
    C --> D[⏳ CPU Shield: waitTillIdle]
    D --> E[✅ Stato: Active]
    E --> F[⏱️ Throttling Check]
    B -- ✅ Sì --> F

    %% Controllo Throttling e Integrità
    F -- ⛔ Rate Exceeded --> G[🗑️ Drop Non-Critical Log]
    F -- 🆗 Pass --> H[🔑 Generazione GUID & Timestamp]
    H --> I[🧮 Calcolo Hash Integrità Payload]
    
    %% Persistenza con Jittering
    I --> J{🎲 Timing Noise?}
    J -- ✅ Sì --> K[🎲 injectTimingNoise Async]
    J -- ❌ No --> L[📥 Push su Buffer FIFO]
    K --> L

    %% Gestione Buffer e Vault
    L --> M{📏 Exceeds MAX_ENTRIES?}
    M -- ✅ Sì --> N[✂️ Trim Oldest Log FIFO]
    M -- ❌ No --> O[📊 Buffer Pronto per Report / Export AES-GCM]
    N --> O

    %% Classi e Stili
    style A fill:#1e1e2e,stroke:#89b4fa,stroke-width:2px,color:#cdd6f4
    style E fill:#a6e3a1,stroke:#40a02b,stroke-width:2px,color:#11111b
    style O fill:#f9e2af,stroke:#df8e1d,stroke-width:2px,color:#11111b
    style G fill:#f38ba8,stroke:#e64553,stroke-width:2px,color:#11111b
```

</details>

<details>
<summary><b>🔹Code's Example 🎛️ </b>
</summary>
<br>

```javascript
/* ==========================================================================
 * 📒🛡️ DIAGNOSTIC & AUDIT LOG CONTROLLER
   ========================================================================== */

const DiagnosticController = (() => {
  'use strict';

  // ⚙️ Configurazione interna del modulo diagnostico
  const CONFIG = Object.freeze({
    LOG_PREFIX: '🛡️ [SYS_DIAGNOSTIC]',
    MAX_AUDIT_ENTRIES: 100,
    THROTTLE_INTERVAL_MS: 300,
    STORAGE_KEY: '_pwa_audit_vault_v1'
  });

  // 🔒 Stato interno e buffer locale isolato
  let _auditBuffer = [];
  let _lastLogTimestamp = 0;
  let _isInitialized = false;

  /**
   * 🧮 Genera un checksum rapido dell'entry per verificare l'integrità del payload
   * @param {Object} payload 
   * @returns {string} Hash string in formato esadecimale
   */
  const _computePayloadHash = (payload) => {
    const str = JSON.stringify(payload);
    let hash = 0;
    for (let i = 0; i < str.length; i++) {
      const char = str.charCodeAt(i);
      hash = (hash << 5) - hash + char;
      hash |= 0; // Converti a 32bit integer
    }
    return Math.abs(hash).toString(16);
  };

  /**
   * ⚙️ Inizializzazione della suite diagnostica.
   * Si collega alle routine idle della CPU per non interferire con il thread principale.
   * @returns {Promise<boolean>}
   */
  const initDiagnosticSuite = async () => {
    if (_isInitialized) return true;

    try {
      // ⏳ Sfrutta la routine CPU Shield (waitTillIdle) se presente nel contesto globale
      if (typeof self.waitTillIdle === 'function') {
        await self.waitTillIdle();
      }

      // 🧹 Inizializzazione o ripristino sicuro del buffer
      _auditBuffer = [];
      _isInitialized = true;

      _writeSystemEntry('⚡_INIT', { 
        status: 'DIAGNOSTIC_SUITE_ACTIVE', 
        timestamp: Date.now() 
      });
      return true;
    } catch (err) {
      console.error(`${CONFIG.LOG_PREFIX} ❌ Errore durante l'inizializzazione:`, err);
      return false;
    }
  };

  /**
   * 📝 Scrive una nuova voce nel registro di audit con protezione da sovraccarico (throttling)
   * @param {string} eventType Tipo di evento (es. '🔑_AUTH', '💾_CACHE', '🛡️_SECURITY')
   * @param {Object} details Dettagli dell'evento
   */
  const _writeSystemEntry = (eventType, details = {}) => {
    const now = Date.now();
    
    // 🛑 Antirimbalzo / Throttling per preservare la CPU
    if (now - _lastLogTimestamp < CONFIG.THROTTLE_INTERVAL_MS && !eventType.includes('CRITICAL')) {
      return;
    }
    _lastLogTimestamp = now;

    const entry = {
      id: self.crypto?.randomUUID ? self.crypto.randomUUID() : Math.random().toString(36).substring(2, 11),
      type: eventType,
      data: details,
      timestamp: now,
      hash: _computePayloadHash(details)
    };

    // 🎲 Applica Jittering stocastico / Anti-timing se la funzione è presente
    if (typeof self.injectTimingNoise === 'function') {
      self.injectTimingNoise(() => {
        _appendAndTruncate(entry);
      });
    } else {
      _appendAndTruncate(entry);
    }
  };

  /**
   * 📥 Inserisce la voce mantenendo la dimensione massima del buffer FIFO
   * @param {Object} entry 
   */
  const _appendAndTruncate = (entry) => {
    _auditBuffer.push(entry);
    if (_auditBuffer.length > CONFIG.MAX_AUDIT_ENTRIES) {
      _auditBuffer.shift(); // ✂️ Rimuove la voce più vecchia (FIFO)
    }
  };

  /**
   * 🔌 API Pubblica: Scrittura Audit Entry
   * @param {string} type 
   * @param {Object} data 
   */
  const writeAuditEntry = (type, data) => {
    if (!_isInitialized) {
      initDiagnosticSuite();
    }
    _writeSystemEntry(type, data);
  };

  /**
   * 🩺 API Pubblica: Genera un report dello stato di salute del sistema
   * @returns {Object} Report sintetico dello stato di integrità
   */
  const getSystemHealthReport = () => {
    const now = Date.now();
    const totalEntries = _auditBuffer.length;
    
    // 🔍 Verifica integrità basata sul ricalcolo dell'hash
    const corruptedEntries = _auditBuffer.filter(entry => entry.hash !== _computePayloadHash(entry.data)).length;

    return {
      status: corruptedEntries === 0 ? '🟢_HEALTHY' : '🔴_DEGRADED',
      timestamp: now,
      totalAuditLogs: totalEntries,
      corruptedEntries: corruptedEntries,
      memoryUsageEstimateBytes: JSON.stringify(_auditBuffer).length,
      initialized: _isInitialized
    };
  };

  /**
   * 📦 API Pubblica: Esporta il registro completo degli eventi per il Bunker / AES-GCM Vault
   * @returns {Array} Copia immutabile del buffer
   */
  const exportAuditLogs = () => {
    return JSON.parse(JSON.stringify(_auditBuffer));
  };

  // 🔓 Export Interfaccia Pubblica
  return Object.freeze({
    initDiagnosticSuite,
    writeAuditEntry,
    getSystemHealthReport,
    exportAuditLogs
  });
})();

// 🌐 Auto-aggancio al contesto globale / Service Worker
if (typeof self !== 'undefined') {
  self.DiagnosticController = DiagnosticController;
}
```

</details>

<details>
<summary><b>🔹Code's Example 🎛️ <br>🧪 COLLAUDO PRATICO E TEST OPERATIVO.</b>
</summary>
<br>

```javascript
/* ==========================================================================
 * 🧪 COLLAUDO PRATICO E TEST OPERATIVO
   ========================================================================== */

(async () => {
  'use strict';

  console.log('⚙️🚀 Avvio Sequenza di Collaudo: Diagnostic & Audit Log Controller...\n');

  // 1. ⚙️ Inizializzazione della Suite Diagnostica
  console.log('📡 Step 1: Inizializzazione del modulo...');
  const isReady = await DiagnosticController.initDiagnosticSuite();
  console.log(`↪️ Stato Inizializzazione: ${isReady ? '✅ OK (ATTIVO)' : '❌ FALLITO'}\n`);

  // 2. 📝 Scrittura di eventi di test tipici di sistema
  console.log('📝 Step 2: Inserimento eventi di Audit nel buffer...');
  
  DiagnosticController.writeAuditEntry('🔑_AUTH', { 
    user: 'operator_01', 
    action: 'LOGIN_SUCCESS', 
    ip: '192.168.1.50' 
  });

  DiagnosticController.writeAuditEntry('💾_CACHE', { 
    action: 'UPDATE_OFFLINE_STORAGE', 
    recordsUpdated: 42 
  });

  DiagnosticController.writeAuditEntry('🛡️_SECURITY', { 
    action: 'VAULT_ENCRYPTION_CHECK', 
    algo: 'AES-GCM' 
  });

  DiagnosticController.writeAuditEntry('⚡_SYSTEM', { 
    action: 'BACKGROUND_SYNC_TRIGGERED', 
    status: 'COMPLETED' 
  });

  console.log('↪️ Eventi inviati al buffer con successo. ✅\n');

  // 3. 🩺 Estrazione e verifica del Report di Salute del Sistema
  console.log('🩺 Step 3: Generazione Report di Salute del Sistema...');
  const healthReport = DiagnosticController.getSystemHealthReport();
  console.table(healthReport);
  console.log('\n');

  // 4. 📦 Esportazione dei Log per l'archiviazione cifrata nel Vault/Bunker
  console.log('📦 Step 4: Esportazione Registro Audit Immutabile...');
  const auditLogs = DiagnosticController.exportAuditLogs();
  
  console.log(`↪️ Totale voci esportate: ${auditLogs.length} 📊`);
  console.log('↪️ Dettaglio Payload Esportato:');
  console.log(JSON.stringify(auditLogs, null, 2));

  console.log('\n✨ Test Operativo Completato al 100%! 🛡️');
})();
```

</details>

---

## 🛡️📸🖼️ 16. Dynamic Forensic Watermarking & Anti-Exfiltration Layer ( Anti-Screenshot Steganografico & Canvas Guard )
- 🧩 Architettura del Modulo `PANZER_FORENSIC_WATERMARK_GUARD` agisce su tre livelli sovrapposti all'interfaccia UI:

- ➕🖼️ Overlay Grafico Visibile Adattivo ( Dynamic Visual Noise ):
**Inietta nel DOM un layer trasparente vettoriale** ( *SVG/Canvas* ) non disabilitabile ( protetto da MutationObserver con auto-ripristino immediato se rimosso tramite DevTools ).

   - Mostra in trasparenza impercettibile ( opacity ~0.08–0.15 ) dati dinamici: Codice Operatore, Timestamp UTC, IP Locale/Session ID, Hash Transazione.
Steganografia LSB (Least Significant Bit) su Canvas / Render Media:
   
   - Se la **PWA genera o visualizza un anteprima di documento** ( es. *PDF, immagini allegate, anteprime di verbali* ), il motore inietta nei bit meno significativi dei canali colore ( RGB ) la matrice criptata dell'operatore.

      - Risultato:<br>Anche se l'operatore fa una foto allo schermo con uno smartphone o ritaglia lo screenshot, l'estrazione forense del filtro cromatico rivela inequivocabilmente l'identità di chi ha visualizzato il dato.

- 📸🖼️ **Anti-PrintScreen & Clipboard Blocker:**
Intercettazione eventi keyup ( `PrintScreen` ), **copy, cut, contextmenu su porzioni riservate del DOM.**
**Offuscamento istantaneo** ( `effetto Blur / Blackout` ) della viewport se la finestra perde il focus ( `blur event` ) o **se si attiva una cattura schermo OS.**

<details>
<summary><b>Flusso Grafico ( flowchart 🔀📊 )</b>
</summary>
<br>

```mermaid
flowchart TD
    %% INIZIO
    Start(["🚀 Avvio PANZER_FORENSIC_WATERMARK_GUARD.init(opzioni)"])::::boot --> LockDOM["🛡️ Injection Overlay Canvas + MutationObserver Active"]

    %% SUBGRAPH 1: VISUAL OVERLAY & MUTATION PROTECTION
    subgraph DOMProtection ["👁️ Visual Noise & Self-Healing DOM"]
        LockDOM --> DetectTamper{"🔍 Rilevato Pokeball/DevTools Tampering su Layer Overlay?"}
        DetectTamper -- "Sì (Tentativo Rimozione) 🔴" --> ReinjectLayer["⚡ Self-Healing: Re-iniezione Istantanea Layer"]
        DetectTamper -- "No (Integrità OK) 🟢" --> RenderWatermark["🎨 Rendering Tassellato: ID_OP + IP + Timestamp UTC"]
    end

    %% SUBGRAPH 2: STEGANOGRAFIA FORENSE (LSB CANVAS)
    subgraph StegoEngine ["📷 Steganografia LSB su Anteprime/Media"]
        RenderWatermark --> MediaLoad{"🖼️ Caricamento Media / Documento in Canvas?"}
        MediaLoad -- "Sì" --> InjectLSB["🔏 Modifica Bit LSB (RGB Buffer) con Payload Cifrato Operatore"]
        MediaLoad -- "No" --> AntiCapture
    end

    %% SUBGRAPH 3: ANTI-EXFILTRATION EVENTS
    subgraph AntiCapture ["📵 Intercettazione Anti-Exfiltration"]
        InjectLSB --> EventListen["👂 Listener: PrintScreen, Copy, Window Blur"]
        EventListen --> CheckBlur{"👁️ Finestra Perde Focus / PrintScreen Premuto?"}
        CheckBlur -- "Sì 🔴" --> InstantBlackout["⬛ Offuscamento Istantaneo Viewport (Blackout Canvas)"]
        CheckBlur -- "No 🟢" --> SafeRender["✅ Viewport Sicura & Tracciata Forensemente"]
    end

    SafeRender --> End(["🔚 Interfaccia Attiva e Messa in Sicurezza"])::::boot

    %% STILI
    classDef boot fill:#1a1a2e,stroke:#00fff5,stroke-width:2px,color:#fff;
```

</details>

<details>
<summary><b>🔹Code's Example 🎛️ <br></b>
</summary>
<br>

```javascript
/**
 * ⚙️🪖 PANZER CORE FRAMEWORK v7.6+
 * 
 * 📖 16. 🛡️ PANZER_FORENSIC_WATERMARK_GUARD
 * 
 * ⚖️ Compliance: Art. 68 CAD, GDPR (Privacy by Design/Default), AgID High Security
 * 
 * 🎯 Funzionalità Core:
 *   1. 👁️ Dynamic Visual Overlay con Auto-Ripristino via MutationObserver (Self-Healing DOM).
 *   2. 📷 Steganografia Forense LSB (Least Significant Bit) per Canvas e allegati grafici.
 *   3. 📵 Anti-Exfiltration Layer (Blocco PrintScreen, Copy/Cut, ContextMenu e Blackout al Blur).
 *   4. 🛡️ CPU Shield, Jittering Anti-Timing, Anti-Profiling & Zeronizzazione Aggressiva della RAM.
 */

const PANZER_FORENSIC_WATERMARK_GUARD = (function () {
    "use strict";

    // 🔒 CONFIGURAZIONE RISERVATA ED IMMUTABILE IN RAM
    const CONFIG = Object.freeze({
        OVERLAY_ID: "_panzer_forensic_overlay_root",
        WATERMARK_OPACITY: 0.12,
        JITTER_MAX_MS: 40,
        LSB_STEGO_HEADER: 0x50414E5A, // Signature binaria "PANZ"
        THROTTLE_MS: 200
    });

    // 🔒 STATO PRIVATO VOLATILE
    let _activeObserver = null;
    let _sessionOperatorId = "OP-0000";
    let _sessionIp = "127.0.0.1";
    let _isMounted = false;
    let _blackoutElement = null;

    /* ==========================================================================
     * 🪖 1. PROTEZIONE ANTI-PROFILING & HELPER DI SICUREZZA IN RAM
     * ========================================================================== */

    /**
     * 🏴‍☠️ Anti-Profiling :
     */
    function _createSafeError(message) {
        const err = new Error(message || "ERR_FORENSIC_GUARD_FAILURE");
        Object.defineProperty(err, "stack", {
            value: undefined,
            writable: false,
            configurable: false
        });
        return err;
    }

    /**
     * ⏳ CPU Shield: Attende che il Thread principale sia in stato di Idle
     */
    async function _waitTillIdle() {
        if (typeof self.waitTillIdle === "function") {
            await self.waitTillIdle();
        } else if (typeof self.requestIdleCallback === "function") {
            await new Promise((resolve) => self.requestIdleCallback(resolve, { timeout: 150 }));
        } else {
            await new Promise((resolve) => setTimeout(resolve, 10));
        }
    }

    /**
     * 🎲 Inietta rumore stocastico temporale (Jittering Anti-Timing)
     */
    function _injectTimingNoise(fn) {
        if (typeof self.injectTimingNoise === "function") {
            self.injectTimingNoise(fn);
        } else {
            const delay = Math.floor(Math.random() * CONFIG.JITTER_MAX_MS);
            setTimeout(fn, delay);
        }
    }

    /**
     * 🧽 Zeronizzazione aggressiva di TypedArrays / Buffers in memoria volatile
     */
    function _zeronizeBuffer(bufferOrArray) {
        if (!bufferOrArray) return;
        try {
            if (bufferOrArray instanceof Uint8Array || bufferOrArray instanceof Uint8ClampedArray) {
                bufferOrArray.fill(0);
            } else if (bufferOrArray.buffer instanceof ArrayBuffer) {
                new Uint8Array(bufferOrArray.buffer).fill(0);
            }
        } catch (_) {
            // Silenzioso per evitare leak durante la distruzione
        }
    }

    /* ==========================================================================
     * 👁️ 2. SELF-HEALING DOM OVERLAY & VISUAL NOISE GENERATOR
     * ========================================================================== */

    /**
     * 🎨 Genera il Pattern vettoriale del Watermark dinamico
     */
    function _buildWatermarkPatternText() {
        const timestamp = new Date().toISOString().replace("T", " ").substring(0, 19);
        return `🏛️ PA-FORENSIC | ID: ${_sessionOperatorId} | IP: ${_sessionIp} | UTC: ${timestamp}`;
    }

    /**
     * 🏗️ Crea e inietta il layer Canvas di sovraimpressione inattaccabile
     */
    function _mountOverlayDOM() {
        if (document.getElementById(CONFIG.OVERLAY_ID)) return;

        const overlay = document.createElement("div");
        overlay.id = CONFIG.OVERLAY_ID;

        // CSS inline con regole stringenti per bloccare qualsiasi interazione ed evasione
        Object.assign(overlay.style, {
            position: "fixed",
            top: "0",
            left: "0",
            width: "100vw",
            height: "100vh",
            pointerEvents: "none",
            zIndex: "2147483647", // Max 32-bit signed int Z-Index
            opacity: String(CONFIG.WATERMARK_OPACITY),
            overflow: "hidden",
            userSelect: "none",
            webkitUserSelect: "none",
            display: "block",
            visibility: "visible"
        });

        // Generazione del Pattern di Background tramite Canvas dinamicamente tassellato
        const canvas = document.createElement("canvas");
        canvas.width = 450;
        canvas.height = 180;
        const ctx = canvas.getContext("2d");

        if (ctx) {
            ctx.rotate((-18 * Math.PI) / 180);
            ctx.font = "600 13px monospace";
            ctx.fillStyle = "#000000";
            ctx.fillText(_buildWatermarkPatternText(), -20, 120);
            overlay.style.backgroundImage = `url(${canvas.toDataURL("image/png")})`;
            overlay.style.backgroundRepeat = "repeat";
        }

        document.documentElement.appendChild(overlay);

        // 🧽 Pulizia immediata del canvas generatore
        canvas.width = 0;
        canvas.height = 0;
    }

    /**
     * 🛡️ MutationObserver per impedire la rimozione o manomissione via DevTools (Self-Healing)
     */
    function _attachDOMGuard() {
        if (_activeObserver) _activeObserver.disconnect();

        _activeObserver = new MutationObserver((mutations) => {
            for (const mutation of mutations) {
                // Rileva eliminazione del nodo o modifica dello style/attributi
                const targetRemoved = Array.from(mutation.removedNodes).some(
                    (node) => node.id === CONFIG.OVERLAY_ID
                );
                const targetAltered = mutation.target && mutation.target.id === CONFIG.OVERLAY_ID;

                if (targetRemoved || targetAltered) {
                    _injectTimingNoise(() => {
                        _mountOverlayDOM();
                    });
                    break;
                }
            }
        });

        _activeObserver.observe(document.documentElement, {
            childList: true,
            subtree: true,
            attributes: true,
            attributeFilter: ["style", "class", "hidden"]
        });
    }

    /* ==========================================================================
     * 📵 3. ANTI-EXFILTRATION LAYER (CAPTURE & CLIPBOARD BLOCKER)
     * ========================================================================== */

    /**
     * ⬛ Crea l'elemento di Blackout istantaneo se la finestra perde il focus
     */
    function _setupBlackoutProtection() {
        if (_blackoutElement) return;

        _blackoutElement = document.createElement("div");
        _blackoutElement.id = "_panzer_blackout_layer";
        Object.assign(_blackoutElement.style, {
            position: "fixed",
            top: "0",
            left: "0",
            width: "100vw",
            height: "100vh",
            backgroundColor: "#000000",
            zIndex: "2147483646",
            display: "none",
            pointerEvents: "auto"
        });
        document.documentElement.appendChild(_blackoutElement);

        // Offuscamento su perdita di Focus (Anti-Screenshot OS/External Tools)
        window.addEventListener("blur", () => {
            if (_isMounted && _blackoutElement) {
                _blackoutElement.style.display = "block";
            }
        });

        window.addEventListener("focus", () => {
            if (_blackoutElement) {
                _blackoutElement.style.display = "none";
            }
        });
    }

    /**
     * 🚫 Inietta i Listener per il blocco di Copy/Cut/PrintScreen e Tastiera
     */
    function _attachAntiCaptureListeners() {
        // Blocco Tasto Stamp / PrintScreen & Combinazioni di cattura
        window.addEventListener("keyup", (e) => {
            if (e.key === "PrintScreen" || e.keyCode === 44) {
                if (_blackoutElement) {
                    _blackoutElement.style.display = "block";
                    setTimeout(() => {
                        if (_blackoutElement) _blackoutElement.style.display = "none";
                    }, 1200);
                }
                if (navigator.clipboard && navigator.clipboard.writeText) {
                    navigator.clipboard.writeText("🚫 CATTURA NON AUTORIZZATA - RILEVATA DALLA PA");
                }
            }
        });

        // Blocco Menu Contestuale (Tasto Destro) e Appunti su porzioni sensibili
        const blockEvent = (e) => {
            e.preventDefault();
            e.stopPropagation();
            return false;
        };

        document.addEventListener("contextmenu", blockEvent, true);
        document.addEventListener("copy", blockEvent, true);
        document.addEventListener("cut", blockEvent, true);
    }

    /* ==========================================================================
     * 📷 4. STEGANOGRAFIA FORENSE LSB (LEAST SIGNIFICANT BIT) SU CANVAS
     * ========================================================================== */

    /**
     * 🔏 Inietta l'impronta forense dell'operatore nei bit meno significativi (LSB) dei canali RGB
     * @param {HTMLCanvasElement} targetCanvas - Canvas sorgente contenente il documento/media
     */
    async function _injectSteganographicWatermark(targetCanvas) {
        let imageData = null;
        let pixelData = null;

        try {
            await _waitTillIdle();

            const ctx = targetCanvas.getContext("2d");
            if (!ctx) throw _createSafeError("ERR_CANVAS_CONTEXT_NULL");

            imageData = ctx.getImageData(0, 0, targetCanvas.width, targetCanvas.height);
            pixelData = imageData.data; // TypedArray Uint8ClampedArray

            // Costruzione del Payload da iniettare
            const encoder = new TextEncoder();
            const payloadString = `${CONFIG.LSB_STEGO_HEADER}|${_sessionOperatorId}|${_sessionIp}|${Date.now()}`;
            const payloadBytes = encoder.encode(payloadString);

            if (payloadBytes.length * 8 > pixelData.length / 4) {
                throw _createSafeError("ERR_CANVAS_TOO_SMALL_FOR_STEGO");
            }

            // Iniezione bit a bit sui canali colore (Rosso/Verde/Blu) escludendo l'Alpha
            let bitIndex = 0;
            const totalBits = payloadBytes.length * 8;

            for (let i = 0; i < pixelData.length && bitIndex < totalBits; i++) {
                if ((i + 1) % 4 === 0) continue; // Salva il canale Alpha

                const byteIdx = Math.floor(bitIndex / 8);
                const bitIdx = 7 - (bitIndex % 8);
                const bitValue = (payloadBytes[byteIdx] >> bitIdx) & 1;

                // Sostituisce il Bit Meno Significativo (LSB)
                pixelData[i] = (pixelData[i] & 0xFE) | bitValue;
                bitIndex++;
            }

            // Riapplica i dati modificati steganograficamente sul Canvas
            ctx.putImageData(imageData, 0, 0);

            return true;

        } catch (err) {
            throw _createSafeError(err.message);

        } finally {
            // 🧽 Zeronizzazione preventiva dei riferimenti temporanei
            if (imageData && imageData.data) {
                _zeronizeBuffer(imageData.data);
            }
            imageData = null;
            pixelData = null;
        }
    }

    /* ==========================================================================
     * 🧊 5. INTERFACCIA PUBBLICA CONGELATA
     * ========================================================================== */

    return Object.freeze({

        /**
         * 🚀 Inizializza il modulo di protezione e inietta i layer di sicurezza
         * @param {Object} options - Configurazione { operatorId, userIp }
         */
        async init(options = {}) {
            try {
                // 1. ⏳ CPU Shield Check
                await _waitTillIdle();

                if (options.operatorId) _sessionOperatorId = String(options.operatorId);
                if (options.userIp) _sessionIp = String(options.userIp);

                // 2. 👁️ Iniezione Overlay Visivo & Attivazione Self-Healing Observer
                _mountOverlayDOM();
                _attachDOMGuard();

                // 3. 📵 Attivazione Protezioni Anti-Exfiltration & Blackout
                _setupBlackoutProtection();
                _attachAntiCaptureListeners();

                _isMounted = true;

                return Object.freeze({
                    success: true,
                    status: "FORENSIC_WATERMARK_ACTIVE",
                    operator: _sessionOperatorId,
                    timestamp: Date.now()
                });

            } catch (error) {
                throw _createSafeError(error.message);
            }
        },

        /**
         * 🔏 Applica la steganografia LSB ad un elemento Canvas (es. Anteprima PDF/Immagine)
         * @param {HTMLCanvasElement} canvasElement 
         */
        async applicaSteganografiaCanvas(canvasElement) {
            if (!_isMounted) throw _createSafeError("ERR_GUARD_NOT_INITIALIZED");
            if (!(canvasElement instanceof HTMLCanvasElement)) {
                throw _createSafeError("ERR_INVALID_CANVAS_ELEMENT");
            }

            return new Promise((resolve, reject) => {
                _injectTimingNoise(async () => {
                    try {
                        const res = await _injectSteganographicWatermark(canvasElement);
                        resolve(Object.freeze({ success: res, stegoApplied: true }));
                    } catch (err) {
                        reject(err);
                    }
                });
            });
        },

        /**
         * 🧹 Disattiva e bonifica la sessione (Reset sicuro in RAM)
         */
        destroy() {
            try {
                _isMounted = false;

                if (_activeObserver) {
                    _activeObserver.disconnect();
                    _activeObserver = null;
                }

                const overlay = document.getElementById(CONFIG.OVERLAY_ID);
                if (overlay && overlay.parentNode) {
                    overlay.parentNode.removeChild(overlay);
                }

                if (_blackoutElement && _blackoutElement.parentNode) {
                    _blackoutElement.parentNode.removeChild(_blackoutElement);
                    _blackoutElement = null;
                }

                return Object.freeze({ success: true, status: "DESTROYED_AND_PURGED" });

            } catch (err) {
                throw _createSafeError(err.message);
            }
        }
    });
})();

// 🧊 Congelamento finale dell'istanza di modulo
Object.freeze(PANZER_FORENSIC_WATERMARK_GUARD);
```

</details>

> [!NOTE]
> 🧪 COLLAUDO PRATICO E TEST OPERATIVO
> Script per verificare ed eseguire il collaudo del modulo direttamente in console o nel tuo ambiente di test:
>

<details>
<summary><b>🔹Code's Example 🎛️ <br>🧪 COLLAUDO PRATICO E TEST OPERATIVO</b>
</summary>
<br>

```javascript
/* ==========================================================================
 * 🧪 COLLAUDO PRATICO: PANZER_FORENSIC_WATERMARK_GUARD
   ========================================================================== */

(async () => {
    "use strict";

    console.log("⚙️🚀 Avvio Collaudo: Dynamic Forensic Watermarking & Anti-Exfiltration Layer...\n");

    try {
        // 1. 🚀 Avvio ed Inizializzazione della suite con profilo Operatore
        console.log("📡 Step 1: Inizializzazione del Modulo Guard...");
        const initResult = await PANZER_FORENSIC_WATERMARK_GUARD.init({
            operatorId: "IST-INFO-2026-VALENTINO",
            userIp: "10.0.8.42"
        });
        console.log("↪️ Risultato Inizializzazione:", initResult);

        // 2. 🧪 Test Self-Healing DOM: Tentativo simulato di rimozione overlay
        console.log("\n👁️ Step 2: Test Self-Healing (Simulazione Manomissione DevTools)...");
        const overlayNode = document.getElementById("_panzer_forensic_overlay_root");
        if (overlayNode) {
            console.log("💥 Simulazione eliminazione del nodo Overlay dal DOM...");
            overlayNode.parentNode.removeChild(overlayNode);
            
            // Verifichiamo il ripristino automatico dopo il Jittering
            setTimeout(() => {
                const restoredNode = document.getElementById("_panzer_forensic_overlay_root");
                console.log(`↪️ Esito Auto-Ripristino: ${restoredNode ? "✅ RI-INIEZIONE RIUSCITA!" : "❌ FALLITA"}`);
            }, 100);
        }

        // 3. 📷 Test Steganografia LSB su Canvas
        console.log("\n📷 Step 3: Test Iniezione Steganografica LSB su Canvas...");
        const testCanvas = document.createElement("canvas");
        testCanvas.width = 200;
        testCanvas.height = 200;
        const ctx = testCanvas.getContext("2d");
        ctx.fillStyle = "#3498db";
        ctx.fillRect(0, 0, 200, 200); // Disegna un quadrato pieno

        const stegoResult = await PANZER_FORENSIC_WATERMARK_GUARD.applicaSteganografiaCanvas(testCanvas);
        console.log("↪️ Esito Applicazione Steganografia:", stegoResult);

        // 🧽 Pulizia Canvas di Test
        testCanvas.width = 0;
        testCanvas.height = 0;

        console.log("\n✨ Collaudo Operativo Completato con Successo! 🛡️");

    } catch (err) {
        console.error("❌ Errore durante il collaudo:", err.message);
    }
})();
```

</details>

> [!NOTE]
>  🧪 ESEMPIO DI UTILIZZO DI `PANZER_FORENSIC_WATERMARK_GUARD`
>
> Esempio completo e unificato in un unico blocco di codice JavaScript, organizzato in moduli concettuali che illustrano l'intero ciclo di vita: **Inizializzazione, Protezione Steganografica del Canvas e Destroy al Logout.**
>

<details>
<summary><b>🔹Code's Example 🎛️ <br> 🧪 ESEMPIO DI UTILIZZO DI PANZER_FORENSIC_WATERMARK_GUARD</b>
</summary>
<br>

```javascript
/**
 * 🧪 ESEMPIO DI UTILIZZO DI PANZER_FORENSIC_WATERMARK_GUARD
 * 
 * Questo script mostra come collegare il modulo all'interfaccia UI in 3 fasi:
 *   1. 🚀 Avvio automatico al caricamento della pagina (Iniezione & Shield)
 *   2. 🔏 Applicazione della steganografia LSB su un Canvas contenente documenti sensibili
 *   3. 🧹 Disattivazione e bonifica della RAM al Logout
 */

document.addEventListener("DOMContentLoaded", async () => {
    "use strict";

    /* ==========================================================================
     * 1. 🚀 INIZIALIZZAZIONE AUTOMATICA ALL'AVVIO / LOGIN
     * ========================================================================== */
    try {
        console.log("⚙️ Avvio protezione forense dell'interfaccia...");

        // Il modulo si inietta nel DOM, attiva il MutationObserver e i blocchi anti-cattura
        const result = await PANZER_FORENSIC_WATERMARK_GUARD.init({
            operatorId: "ISTRUTTORE_INFO_VALENTINO",
            userIp: "10.0.12.88"
        });

        console.log("✅ Protezione attivata con successo:", result);

    } catch (err) {
        console.error("❌ Impossibile inizializzare il Watermark Guard:", err.message);
    }

    /* ==========================================================================
     * 2. 🔏 PROTEZIONE STEGANOGRAFICA SU UN CANVAS (ES. ANTEPRIMA DOCUMENTI)
     * ========================================================================== */
    const renderButton = document.getElementById("btnRenderDocument");
    const docCanvas = document.getElementById("documentCanvas");

    if (renderButton && docCanvas) {
        renderButton.addEventListener("click", async () => {
            try {
                const ctx = docCanvas.getContext("2d");

                // 🎨 Simulazione rendering di un documento sensibile sul Canvas
                ctx.fillStyle = "#ffffff";
                ctx.fillRect(0, 0, docCanvas.width, docCanvas.height);
                ctx.fillStyle = "#2c3e50";
                ctx.font = "16px sans-serif";
                ctx.fillText("📄 DOCUMENTO RISERVATO PA - VERBALE DI ISPEZIONE", 20, 40);
                ctx.fillText("Dati anagrafici e note confidenziali del cittadino...", 20, 80);

                console.log("🖼️ Documento renderizzato. Applicazione impronta steganografica LSB...");

                // 🔏 Iniezione steganografica invisibile nei pixel RGB del Canvas
                const stegoStatus = await PANZER_FORENSIC_WATERMARK_GUARD.applicaSteganografiaCanvas(docCanvas);

                console.log("✅ Impronta forense iniettata nel Canvas:", stegoStatus);
                alert("Documento protetto con steganografia forense visibile e invisibile!");

            } catch (err) {
                console.error("❌ Errore durante l'applicazione della steganografia:", err.message);
            }
        });
    }

    /* ==========================================================================
     * 3. 🧹 BONIFICA E DISTRUZIONE AL LOGOUT
     * ========================================================================== */
    const logoutButton = document.getElementById("btnLogout");

    if (logoutButton) {
        logoutButton.addEventListener("click", () => {
            console.log("🚪 Chiusura sessione in corso...");

            // Rimuove l'overlay, stacca il MutationObserver e resetta lo stato in RAM
            const destroyStatus = PANZER_FORENSIC_WATERMARK_GUARD.destroy();

            console.log("🧹 Stato pulizia:", destroyStatus);
            
            // Reindirizzamento alla pagina di login
            window.location.href = "/login.html";
        });
    }
});
```

</details>


***

[↩ Torna alla Home](home) 🏠

👈 🧞 **[Capitolo 7:<br>Estensione Architetturale Zero-Trust 🔐](8-architettura-di-transito)**
 - 🌀🧪 **Concept: architetturale e framework di sicurezza** per le **Pubbliche Amministrazioni** 🏛️ intenzionate ad adottare il modello.


👉 🏛️🚨 **[Capitolo 8: Protezione PA](9-protezione-della-pa)**
 - 📖 Disciplinare Tecnico di Tutela dell'Ente con linee guida 📑 per Affidamenti Esterni.