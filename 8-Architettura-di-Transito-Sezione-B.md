# 🧞 Capitolo 7<br>Sezione B:<br>Estensione Architetturale <br> 🔐 Zero-Trust per Moduli Pubblici 🏛️ ( 💡📤 Smart Upload )

> [!NOTE]
> 🌀🧪 **Questo Capitolo: Sezione B**
>
>    - 🏗️ **è un Concept Architetturale e Framework di Sicurezza per le Pubbliche Amministrazioni intenzionate ad adottare il Modello.**
>
>       - 🔃 Last Revision: v1.1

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

## 📄✂️ 14. Client-Side Modular Redaction & 📡 Inter-Office P2P Sync Engine
- 🔐 In contesti ad alta riservatezza ( *Zero-Trust* ), il trasferimento di estratti di atti amministrativi tra postazioni di lavoro ( `es. scambio inter-ufficio in Intranet` ) richiede una disciplina rigorosa:

- 📄✂️ Censura Modulare & Estensibile in RAM:<br>I filtri di mascheramento non sono rigidi, ma definiti tramite un registry dinamico di regole e 🏛️ Profili Ufficio ( `es. Ufficio Tributi, Polizia Locale, Anagrafe` ).     
Il documento sorgente viene censurato in RAM in base al profilo di destinazione e il buffer originale viene subito azzerato tramite .fill(0).

- 📄📡 Handshake P2P Zero-Server ( WebRTC + DTLS ):<br>La trasmissione avviene direttamente tra le **due postazioni tramite un'architettura P2P pura.**.   
Non vi sono server *STUN/TURN* o intermediari:<br>l'Handshake di rete e di cifratura ( `DTLS/ECDHE` ) avviene scambiando due stringhe compatte ( `Base64` ) tra l'ufficio mittente e quello destinatario.


<details>
<summary><b>Flusso Grafico ( flowchart 🔀📊 )</b>
</summary>
<br>

```mermaid
sequenceDiagram
    autonumber
    actor PCA as 💻 PC A ( es. Mittente: Uff. Anagrafe )
    participant RED as 📄✂️RedactionEngine Modulare
    participant RAMA as 🧠 RAM PC A
    actor PCB as 💻 PC B (Ricevente: Uff. Tributi)

    Note over PCA,RED: 1. ⚙️ REGISTRAZIONE REGOLAMENTARE & PROFILO
    PCA->>RED: 🎯 Selezione Profilo Censura (es. "UFF_TRIBUTI")
    RED->>RAMA: 🧹 Applica regole dinamiche associate (CF, IBAN, ecc.)

    Note over PCA,RAMA: 2. 🧽 BONIFICA SORGENTE IN RAM
    RAMA->>RAMA: 💥 Zeronizzazione memoria buffer originale (.fill(0))

    Note over PCA,PCB: 3. 🤝 HANDSHAKE P2P ZERO-SERVER WEBRTC
    PCA->>PCA: 🔑 Genera OFFERTA SDP + Certificato DTLS in RAM
    PCA->>PCB: 📦 Invia OFFERTA ( Base64 ) con meta ( es. Mittente: Anagrafe -> Tributi )
    PCB->>PCB: 🔍 Valida profilo destinazione e genera RISPOSTA SDP
    PCB->>PCA: 📨 Invia RISPOSTA ( Base64 )

    Note over PCA,PCB: 4. 🔒 CANALE DTLS E TRASMISSIONE CIFRATA
    PCA->>PCB: 🔗 Connessione DTLS/ECDHE stabilita in RAM
    PCA->>PCB: 📤 Invio Payload Censurato Modulare
    PCA->>PCA: 🗑️ Chiusura canale e distruzione chiavi di sessione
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
 * 🛡️ Modulo PWA Zero-Trust per la censura modulare/estensibile di dati sensibili in RAM
 * 📡 e lo scambio P2P cifrato (WebRTC/DTLS) diretto tra uffici della PA senza server intermedi.
 */

const PANZER_REDACT_P2P_SYNC = (function () {
    "use strict";

    // =========================================================================
    // ✂️ REGISTRY MODULARE DI CENSURA ( Estensibile per vario tipo e Ufficio )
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
     * 🏛️ Associa un profilo d'ufficio ad un insieme specifico di regole di censura
     * @param {string} idUfficio - Es. "UFF_TRIBUTI", "UFF_ANAGRAFE", "UFF_LEGALE"
     * @param {Array<string>} listaIdRegole - Regole attive per l'ufficio
     */
    function definisciProfiloUfficio(idUfficio, listaIdRegole) {
        if (!idUfficio || !Array.isArray(listaIdRegole)) {
            throw new Error("❌ ERR_PROFILO_UFFICIO_INVALIDO");
        }
        _officeProfiles.set(idUfficio, Object.freeze([...listaIdRegole]));
    }

    // 📌 Regole di base pre-caricate
    registraRegolaCensura("CF", /[A-Z]{6}\d{2}[A-Z]\d{2}[A-Z]\d{3}[A-Z]/gi, "[CF_OSCURATO]");
    registraRegolaCensura("IBAN", /IT\d{2}[A-Z]\d{10}[0-9A-Z]{12}/gi, "[IBAN_OSCURATO]");
    registraRegolaCensura("EMAIL", /[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}/gi, "[EMAIL_OSCURATA]");
    registraRegolaCensura("PHONE", /(?:\+39\s?)?3\d{2}[\s\-]?\d{6,7}/g, "[TEL_OSCURATO]");
    registraRegolaCensura("TARGA", /[A-Z]{2}\d{3}[A-Z]{2}/gi, "[TARGA_OSCURATA]");

    // 🏬 Profili Ufficio Predefiniti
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
    // 📡 CORE WEBRTC P2P HANDSHAKE ENGINE ( ZERO-SERVER INTER-UFFICIO )
    // =========================================================================

    /**
     * 🤝 FASE 1 ( PC A - MITTENTE ): Genera l'Offerta SDP e il DataChannel
     */
    async function avviaHandshakeMittente() {
        // 🛑 Server STUN/TURN disabilitati per vincolare il traffico alla sola rete locale
        const pc = new RTCPeerConnection({ iceServers: [] });
        const dc = pc.createDataChannel("panzer-inter-office-p2p", { ordered: true });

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
    // 🚀 INTERFACCIA PUBBLICA
    // =========================================================================
    return Object.freeze({

        /**
         * ⚙️ API Estensione Regole: Registra nuove regole o profili custom
         */
        aggiungiRegolaCensura: registraRegolaCensura,
        aggiungiProfiloUfficio: definisciProfiloUfficio,

        /**
         * 📦 1. PREPARAZIONE, CENSURA MODULARE & OFFERTA ( PC A - Ufficio Mittente )
         */
        async creaSessioneInizioP2P(idPratica, plainBuffer, opzioni = { daUfficio: "GENERICO", aUfficio: "GENERICO", profiloCensura: "STANDARD_PA" }) {
            let estrattoTestuale = null;
            let testoCensurato = null;

            try {
                if (!idPratica || !plainBuffer || plainBuffer.byteLength === 0) {
                    throw new Error("❌ ERR_PARAMETRI_INVALIDI");
                }

                // 🧠 Censura Modulare in RAM basata sul profilo scelto
                const decoder = new TextDecoder("utf-8");
                estrattoTestuale = decoder.decode(new Uint8Array(plainBuffer, 0, Math.min(plainBuffer.byteLength, 4096)));
                testoCensurato = eseguiCensuraModulare(estrattoTestuale, opzioni.profiloCensura);

                const payload = Object.freeze({
                    idPratica: idPratica,
                    daUfficio: opzioni.daUfficio,
                    aUfficio: opzioni.aUfficio,
                    profiloCensuraApplicato: opzioni.profiloCensura,
                    contenutoCensurato: testoCensurato,
                    timestamp: Date.now()
                });

                // 🤝 Avvio Handshake P2P
                const { peerConnection, dataChannel, offerSignal } = await avviaHandshakeMittente();

                return Object.freeze({
                    success: true,
                    offerSignal: offerSignal, // 🔑 Stringa Base64 per PC B
                    _internalCtx: { peerConnection, dataChannel, payload }
                });

            } finally {
                // 💥 Bonifica aggressiva in RAM dei buffer temporanei
                if (plainBuffer && plainBuffer.byteLength > 0) {
                    try { new Uint8Array(plainBuffer).fill(0); } catch (_) {}
                }
                estrattoTestuale = null;
                testoCensurato = null;
                plainBuffer = null;
            }
        },

        /**
         * 📤 2. TRASMISSIONE P2P FINALE ( PC A )
         */
        async trasmettiPayloadInP2P(ctxSessione, answerSignalBase64) {
            if (!ctxSessione || !ctxSessione._internalCtx || !answerSignalBase64) {
                throw new Error("❌ ERR_SESSIONE_O_RISPOSTA_NON_VALIDA");
            }

            const { peerConnection, dataChannel, payload } = ctxSessione._internalCtx;

            return new Promise((resolve, reject) => {
                dataChannel.onopen = () => {
                    // 🔐 Invio dati sul canale cifrato DTLS
                    dataChannel.send(JSON.stringify(payload));

                    // 🗑️ Chiusura pulita delle risorse e rimozione chiavi dalla RAM
                    setTimeout(() => {
                        try {
                            dataChannel.close();
                            peerConnection.close();
                        } catch (_) {}
                        resolve(Object.freeze({ status: "P2P_TRANSMITTED_SUCCESSFULLY", officeVerified: true }));
                    }, 300);
                };

                dataChannel.onerror = (err) => reject(new Error("❌ ERR_P2P_CHANNEL_ERROR: " + err));

                completaHandshakeMittente(peerConnection, answerSignalBase64).catch(reject);
            });
        },

        /**
         * 📥 3. RICEZIONE & ACCETTAZIONE INTER-UFFICIO (PC B - Ufficio Destinatario)
         */
        async accettaOffertaERiceviP2P(offerSignalBase64) {
            if (!offerSignalBase64) throw new Error("❌ ERR_OFFERTA_MANCANTE");

            const { peerConnection, answerSignal } = await rispondiHandshakeRicevente(offerSignalBase64);

            const promiseRicezioneData = new Promise((resolve, reject) => {
                const timeout = setTimeout(() => reject(new Error("⏱️ ERR_P2P_RECEIVE_TIMEOUT")), 30000);

                peerConnection.ondatachannel = (evt) => {
                    const receiveChannel = evt.channel;
                    receiveChannel.onmessage = (msgEvt) => {
                        clearTimeout(timeout);
                        const payloadRicevuto = Object.freeze(JSON.parse(msgEvt.data));

                        // 🗑️ Auto-distruzione del canale dopo la lettura
                        setTimeout(() => {
                            try {
                                receiveChannel.close();
                                peerConnection.close();
                            } catch (_) {}
                        }, 200);

                        resolve(payloadRicevuto);
                    };
                    receiveChannel.onerror = (err) => reject(new Error("❌ ERR_RECEIVE_CHANNEL_ERROR: " + err));
                };
            });

            return Object.freeze({
                answerSignal: answerSignal, // 📨 Stringa Base64 da restituire a PC A
                inAscolto: promiseRicezioneData // ⏳ Promise che restituisce il dato
            });
        }
    });
})();

Object.freeze(PANZER_REDACT_P2P_SYNC);
```

</details>

***

[↩ Torna alla Home](home) 🏠

👈 🧞 **[Capitolo 7:<br>Estensione Architetturale Zero-Trust 🔐](8-architettura-di-transito)**
 - 🌀🧪 **Concept: architetturale e framework di sicurezza** per le **Pubbliche Amministrazioni** 🏛️ intenzionate ad adottare il modello.


👉 🏛️🚨 **[Capitolo 8: Protezione PA](9-protezione-della-pa)**
 - 📖 Disciplinare Tecnico di Tutela dell'Ente con linee guida 📑 per Affidamenti Esterni.