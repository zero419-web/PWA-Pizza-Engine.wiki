![LOGO](https://img.shields.io/badge/Capitolo_:-Technico-af0000)

# 🔥 Capitolo 4 : La Prova del Battesimo di Fuoco <br> ( Debug & Log 🐞📊 )

Il collaudo e la manutenzione del motore *⚙️🪖 Panzer v7.x+* all'interno delle infrastrutture della Pubblica Amministrazione richiedono un monitoraggio rigoroso tramite i **DevTools ( F12 )**, applicando il protocollo di hardening e la sterilizzazione forense dei log ( 🕳️ **Black-Hole** ).

> [!WARNING]
> ➡️ **Falsi Positivi in Debug**:
> Quando i **DevTools di Chrome** sono aperti con l'opzione **🚫💾 "Disable cache"** attiva, il *Service Worker* potrebbe bypassare le logiche del Bunker. Disattiva questa opzione per i test di resilienza reale.
>
> ⚠️ **Configurazione :**  `getNetworkProfile` richiede monitoraggio RTT. 
Non disabilitare le API di rete.

> [!CAUTION]
> 🛑 **NOTA : ⚙️🪖 Panzer v7.x+** : Non alterare le costanti di cifratura var `encryptionKey` o le soglie `minAbsoluteByte` in fase di runtime;
> il protocollo 🕳️ **Black-Hole** interpretando la manipolazione come tentata iniezione, attiverà automaticamente la Purga Atomica.

***

## 📊 Tassonomia dei Log di Logistica e Storage

- ⏯️🕵️ Durante le sessioni di ispezione attiva, 👩‍💻 l'operatore tecnico deve fare riferimento alla seguente **🗺️ mappatura semantica delle stringhe generate** nativamente dal Service-Worker nei log di console :
<details>
<summary><b>🔹📄 Log</b></summary>
<br>

| Alcuni esempi di Log di Console ( SW Core Panzer v7.x+ ⚙️🪖) | ▶️ Innesco Operativo |
| :--- | :--- |
| `📦🛡️ SW: Risorsa validata e salvata: ${targetUrl}` | Successo cache. |
| `💾🛡️ SW: Risorsa estratta dal, ${targetCache}` | Decrittazione in RAM. |
| `🛡️🧹 SW: Bonifica RAM eseguita per: ${finalPath}` | fill(0) anti Memory ispection |
| `⚠️ SW Security: Firma fallita per ${url}` | Errore firma. |
| `📄❌ SW: Fallimento validazione/download su: ${url}` | Violazione soglie/dimensioni. |
| `🌐❌ SW: Offline in ${mode} (Profilo: ${profileName})` | Stato resilienza. |
| `🔄 SW: Background Sync avviato...` | Sincronizzazione async. |
| `🚨 SW: Storage Pieno! - Emergency Clean...` | Gestione QuotaExceeded. |
| `⚠️ SW: ErrorPage B64 Not Blob...` | Errore fallback grafico. |
| `🗄️🚨 SW: COMPROMISSIONE RILEVATA! ACTIVATION_ABORTED_SECURITY_BREACH` | Purga atomica. |
| `🗄️🔥 SW: Tabula rasa completata con successo.` | Risultato della Purga atomica. |
| `⚠️💣 ANOMALIA CRITICA: Vault compromesso, chiave sparita!` | DB presente ma chiave assente... |
| `❌🛡️ SW: Errore durante la cifratura del file.` | Errore di Cifratura con (throw err).per il chiamante try/catch |
| `❌🛡️ SW: Fallimento decrittazione. Dati non integri o chiave errata.` | throw new Error("VAULT_LOCKED_DECRYPTION", { cause: err }. |
| `📜📦 SW: TTL Scaduto, Del: ${request.url}` | Pulizia dei dati non cifrati ogni X giorni. |
| `🧹 SW: UserCache svuotata, recupera spazio critico.` | Usata quado interviene: QuotaExceeded |
| `🔑 SW: Primo avvio, inizializzazione chiave.` | Creazione Della Key_master. |
| `🛡️🔍 SW: Check di Sicurezza...` | Avvio Controllo di Integrità sulla Key_master . |
| `🛡️✅ SW: Integrità Bunker confermata.` | Controllo di Integrità sulla Key_master, Riscontro negativo di Manipolazione/Corruzione. |
| `🌐👮‍♂️ SW: Rete Degradata, [ ${profileName} ].\n SWR(Stale-While-Revalidate), ON per continuità operativa...` | profili di rete degradati Low & VeryLow forzati ad usare SWR come strategia di resilienza... |

</details>

***

### 📦 Identificazione dei Magazzini di Memoria :

<details>
<summary><b>🔹📦🛡️ ( Bunker ), ( mappato in `CONFIG.cacheName` )</b></summary>
<br>Indica operazioni di lettura, scrittura o ripristino di un asset di sistema core. 
<br><br>
🔹 Questa zona è protetta da cifratura hardware-assisted AES-GCM 🔑, isolata e vitale per il funzionamento offline.
<br><br>
🔹 Il frontend riceve queste risorse marchiate dall'header personalizzato :<br>
<b>`X-PWA-Source: Bunker-Decrypted`</b>
</details>
<details>
<summary><b>🔹📦🔓 ( Magazzino ), ( mappato in `CONFIG.userCacheName` )</b></summary>
<br>🔹 Indica la gestione delle risorse utente sussidiarie. 
È un'area di storage dinamica, volatile, non cifrata e sacrificabile in caso di emergenza, vincolata al ciclo di vita di `CONFIG.userCacheTTL`.
</details>

***

## 🚨 Protocollo di Emergenza e Purga :

- 🤨 In presenza di anomalie hardware o tentativi di manipolazione ( es: iniezione di chiavi corrotte 🔑🪱 ), il motore esegue il protocollo distruttivo definito nel diagramma sottostante:

<details>
<summary><b>🔹💾🚨 Scattato `QuotaExceededError` ( Memoria Piena )</b></summary>
<br>
🔹 ❗ Causa : Il dispositivo client ha esaurito lo spazio disco. 💾 
Durante il download o la cifratura degli asset pesanti la scrittura fallisce.
<br><br>
🔹 ✅ Azione : Poiché il test del canarino 🐤 eseguito all'avvio in RAM ha già dovuto convalidare l'integrità del Vault 🗄️, il sistema interrompe la sincronizzazione in modo pulito.
<br><br>
🔹 <b>❌☢️ Nessuna purga viene avviata</b>, preservando l'integrità dei file già archiviati.
</details>

<details>
<summary><b>🔹🗄️🚨💣 `VAULT_SECURITY_BREACH_INTEGRITY` ( Purga Atomica ☢️ )</b></summary>
<br>
🔹 ❗ Causa : Rilevata alterazione strutturale dei byte della chiave master 🔑, fallimento del test crittografico di decrittazione sul Canary Data, oppure totale e inspiegabile assenza del record della chiave da IndexedDB a Service-Worker già inizializzato.
<br><br>
🔹 ✅ Azione del software ( Tabula Rasa & Reset ☢️🔄 ) : Il Service-Worker attiva il protocollo distruttivo immediato :
<br>
Cancellazione radicale di tutte le cache ( `CONFIG.cacheName` e `CONFIG.userCacheName` ), rasa al suolo l'intera struttura di IndexedDB ( `PWA_Vault` ), azzera le variabili in RAM ed emette un segnale broadcast.

```mermaid
sequenceDiagram
    participant SW as ⚙️ Guardiano (SW)
    participant CA as 💾 Magazzino (Cache)
    participant DB as 🗄️ Caveau (DB)
    participant FE as 🖥️ Schermo (App)

    Note over SW: Rilevato pericolo/corruzione
    SW->>CA: 🧹 "Butta via tutto!"
    SW->>DB: 🧨 "Distruggi il caveau!"
    SW->>SW: 🧠 "Pulisci la memoria RAM"
    SW->>FE: 📢 "Ricarica tutto da zero!"
```

</details>

<details>
<summary><b>🔹🏗️⚙️ Effetto Nuova Installazione :</b></summary>
<br>🔹 🌐🆕 Il browser si ritrova davanti a una tabula rasa assoluta e avvia un ciclo di re-installazione ex-novo.
<br><br>
🔹 ℹ️ Se la comunicazione diretta con il frontend dovesse fallire durante la crisi, l'effetto si concretizza in modo deterministico alla primissima riapertura o aggiornamento manuale dell'applicazione da parte dell'utente, costringendo il sistema a ripartire da uno stato nativo pulito e a riscaricare tutti gli asset core integri direttamente dal server d'origine.
<br><br>
🔹 📵 Nel caso limite in cui la rete sia totalmente assente e il re-fetch fallisca, il motore si isolerà definitivamente nello stato logico protetto <b>`VAULT_LOCKED_NO_KEY`</b>, dirottando l'erogazione verso `CONFIG.fallbackImage` o stampando la pagina d'emergenza HTML 503.
</details>

***

### 🛠️ Protocollo di Collaudo Operativo :

- 👤 Chiunque può testare la reattività e l'affidabilità del sistema seguendo questa batteria di test guidati direttamente dai `DevTools` del browser.

<details>
<summary><b>🔹1. 🏋️‍♂️ Test di Stabilità Asincrona ( Cold Start ) :</b></summary>
<br>🔹 Verifica che il riavvio forzato del motore non provochi perdite di dati o falsi positivi.
<br><br>
🔹 Apri i DevTools (`F12`) -> scheda <b>Application</b> -> <b>Service Workers</b>.
<br><br>
🔹 Clicca sul pulsante <b>Stop</b> ( il pallino verde diventerà bianco, svuotando la RAM del Worker ).
<br><br>
🔹 Torna sulla pagina e premi <b>`F5`</b> per ricaricare.
<br><br>
🔹 <b>✅ Risultato atteso :</b>
<br>
Il Service-Worker si riavvia, rileva `lastVaultCheck = 0`, esegue immediatamente `deepVaultValidation()`, estrae la 🔑 chiave intatta dal disco e convalida il canarino.
<br>
L'applicazione si avvia normalmente senza alcun errore crittografico.
</details>

<details>
<summary><b>🔹2. ⚠️📦 Test di Isolamento per Spazio Pieno ( Quota Exceeded ) :</b></summary>
<br>🔹 Verifica che la saturazione della memoria non inneschi per errore la purga.
<br><br>
🔹 Nei DevTools, vai sulla scheda <b>Application</b> -> menu <b>Storage</b> (Archiviazione).
<br><br>
🔹 Spunta la casella <b>"Simulate custom storage quota"</b> e imposta il limite a <b>1 MB</b>.
<br><br>
🔹 Svuota la cache e ricarica la pagina (`F5`) per forzare la sincronizzazione `performSync`.
<br><br>
🔹 <b>✅ Risultato atteso :</b>
<br>
La scrittura dei file pesanti fallisce generando un'eccezione, ma la console mostra che il Vault è stato promosso come integro. <b>Nessun log di purga compare</b>, le vecchie cache non vengono toccate.
</details>

<details>
<summary><b>🔹3. 🗝️ Test di Violazione per Chiave Rimossa ( NOVITÁ dalla v7.6+ 🪖 )</b></summary>
<br>🔹 <b>Obiettivo Forense :</b> Verificare la reazione autonoma del <b>Service-Worker</b> in caso di <b>🔑❌💾 Rimozione dolosa della chiave master dal disco</b>, distinguendo tra rallentamenti hardware ( I/O Throttle ) e attacchi reali.
<br><br>
🔹 <b>Procedura Operativa di Test :</b>
<br>1. Nei DevTools di Chrome, navigare nel pannello <b>Application</b> -> <b>IndexedDB</b> -> `PWA_Vault` -> `keys`.
<br>2. Selezionare il record <code>master_key</code> e premere il tasto <b>Canc</b>.
<br>3. In <b>Service-Workers</b>, cliccare su <b>Stop</b> per forzare il kill del processo e la purga della RAM.
<br>4. Ricaricare la pagina con <b>`F5`</b>.
<br><br>
🔹 <b>✅ Risultato Atteso :</b>
<br>Al boot, <code>deepVaultValidation()</code> attiva una <b>Promise.race</b> tra la query al database e <code>waitTillIdle()</code> con <b>🎲 Jittering ( 250ms-600ms )</b>.
<br><br>
Il sistema isola lo stato in due scenari :
<br><br>
🧱 <b>SCENARIO A ( Falso Positivo - I/O Stress ) :</b> Se l'I/O del dispositivo è bloccato, lo 🌡️🛡️ Scudo Termico vince la gara. Il Panzer attiva il <b>Bunker Shield ( Blocco 403 )</b> per congelare la sessione a scopo cautelativo, <b>MA NON esegue la purga ⛔💣</b>, preservando l'integrità dei dati cifrati in attesa di ripristino stabilità.
<br><br>
💥 <b>SCENARIO B ( Vero Attacco - I/O Stabile ) :</b> L'anomalia dolosa è confermata al 100% 🚨, Il canale risponde istantaneamente, confermando l'assenza della chiave ( <code>isIOStable = true</code> ). Il protocollo dalla v7.6+ 🪖 scatta immediatamente :
<br>• <b>Attivazione Black-Hole 🕳️ :</b> Sterilizzazione forense dell'errore tramite oggetto <code>SecurityOrchestrationError</code> anonimizzato.
<br>• <b>💣 Purga Atomica Immediata :</b> Esegue <code>Destroy_ALL_Caches("VAULT_COMPROMISED")</code> e <code>indexedDB.deleteDatabase("PWA_Vault")</code>.
<br>• <b>Bonifica & Blocco :</b> Sovrascrittura RAM ( `.fill(0)` ) 🧼🧹, chiusura sessione e rendering forzato di <code>HTTP 403 Forbidden</code>, impedendo ogni ricostruzione forense della logica violata.
</details>

<details>
<summary><b>🔹4. 🪱🔑 Test di Violazione per Chiave Corrotta ( 💉 Iniezione di Codice ) :</b></summary>
<br>🔹 Verifica la reazione se i byte della chiave vengono manipolati dall'esterno.
<br>
Poiché la chiave è <b>protetta nativamente in sandbox hardware/software con `extractable: false`</b>, per simulare la corruzione è necessario iniettare un <b>Oggetto sostitutivo fasullo tramite console.</b>
<br><br>
🔹 Nei DevTools, posizionati sulla scheda <b>Console</b>
<br><br>
🔹 <b>Sblocco del Browser ( Protezione Self-XSS ) :</b>
<br>
Se la console blocca l'incolla 🚫📋, <b>digita manualmente a schermo</b> la stringa <b>`consenti incolla`</b> ( o <b>`allow pasting`</b> se il browser è in inglese ) e premi <b>Invio</b>.
<br><br>
🔹 Copia e incolla il seguente script d'iniezione e premi <b>Invio</b> :
<br>

```javascript
let req = indexedDB.open("PWA_Vault", 1);
req.onsuccess = function(e) {
    let db = e.target.result;
    let tx = db.transaction("keys", "readwrite");
    let putReq = tx.objectStore("keys").put({ finta_chiave: "dati_corrotti_12345" }, "master_key");
    putReq.onsuccess = function() {
        console.log("🪱🔑🎯 Chiave corrotta iniettata con successo nel DB!");
        db.close();
    };
};
```

</details>

***

 - 🎯 Per forzare la verifica delle routine di rete, si raccomanda di configurare il pannello *Network* dei `DevTools` emulando profili di connessione degradati ( es. *Fast 3G* o *Slow 3G* ). 

 - ✅ Questo permette di validare visivamente il corretto funzionamento della routine `getNetworkProfile`, l'estrazione dei limiti da `CONFIG.networkResilient.profiles` e lo scatto automatico dei relativi timeout dinamici.

> [!TIP]
> 🌌🛡️
> **SIMULAZIONE DEL TOTAL BLACKOUT NEI TEST DI COLLAUDO :**
>
> 🎚️ Nel pannello **Application** -> **Service-Workers** dei **DevTools**, spunta la casella **"Offline"** e monitora i log.
>
> Se il sistema è a regime, vedrai comparire esclusivamente stringhe con il marcatore 📦🛡️ [Bunker-Decrypted], a testimonianza del fatto che la **PWA** sta girando in **Totale isolamento** dal server e decifrando le risorse al volo via **Web Crypto API.**

***

[↩ Torna alla Home](home) 🏠

👈 🏛️ **[Perché la PA deve adottare<br>l'Architettura 🪖 Panzer v7+](4-vantaggi-pa)**
 - 🍃 Studio comparativo sul risparmio economico, indipendenza tecnologica (No Vendor Lock-in 🚫🔒) e sicurezza dei dati dei cittadini.

👉 🛡️ **[Capitolo 5:<br>Paradigma Difensivo Avanzato<br>e Logiche di Autodifesa](6-paradigma-difensivo)**
 - Ingegneria inversa del rischio applicata al web. Analisi dei vettori d'attacco client-side, mitigazione del tampering e protocolli di 🧽 Zeroization (Purga Atomica 💣💥).