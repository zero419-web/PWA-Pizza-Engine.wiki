# 🧞 Capitolo 7<br>Sezione B:<br>Estensione Architetturale <br> 🔐 Zero-Trust per Moduli Pubblici 🏛️ ( 💡📤 Smart Upload )

> [!NOTE]
> 🌀🧪 **Questo Capitolo: Sezione B**
>
>    - 🏗️ **è un Concept Architetturale e Framework di Sicurezza per le Pubbliche Amministrazioni intenzionate ad adottare il Modello.**
>
>       - 🔃 Last Revision: v1.1

---

## 🎯 13. Offline Rate-Limiting & Dynamic HMAC Audit Chain ( Protezione DoS & Catena di Custodia in RAM )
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

***

[↩ Torna alla Home](home) 🏠

👈 🧞 **[Capitolo 7:<br>Estensione Architetturale Zero-Trust 🔐](8-architettura-di-transito)**
 - 🌀🧪 **Concept: architetturale e framework di sicurezza** per le **Pubbliche Amministrazioni** 🏛️ intenzionate ad adottare il modello.


👉 🏛️🚨 **[Capitolo 8: Protezione PA](9-protezione-della-pa)**
 - 📖 Disciplinare Tecnico di Tutela dell'Ente con linee guida 📑 per Affidamenti Esterni.