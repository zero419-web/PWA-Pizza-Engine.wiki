# 🔥 Capitolo 4: La Prova del Battesimo di Fuoco (Debug & Log)

Il collaudo e la manutenzione del motore *Panzer v7* all'interno delle infrastrutture della Pubblica Amministrazione richiedono un monitoraggio rigoroso tramite la console dei moduli di sviluppo del browser (F12 / DevTools).
***
## 📊 Tassonomia dei Log di Logistica e Storage

Durante le sessioni di ispezione attiva, l'operatore tecnico deve fare riferimento alla seguente mappatura semantica delle stringhe generate nativamente dal Service Worker:
***
### 📦 Identificazione dei Magazzini di Memoria
*   `📦🛡 (Bunker)`: Indica operazioni di lettura, scrittura o ripristino di un asset di sistema. Questa zona è protetta, isolata e vitale per il funzionamento offline.
*   `📦🔓 (Magazzino)`: Indica la gestione delle risorse utente sussidiarie. È un'area di storage dinamica, volatile e sacrificabile in caso di emergenza.
***
### 🚨 Gestione delle Emergenze e Stati Critici
In presenza di anomalie hardware sul client o di degrado severo dei canali di comunicazione, la console registrerà i seguenti comportamenti automatici di sicurezza:

1. **`🚨 SW: Storage Pieno! Emergency Clean...`**
   * **Causa:** Il dispositivo client ha esaurito lo spazio disco allocato dal browser per l'applicazione (`QuotaExceededError`).
   * **Azione del software:** Il Service Worker avvia immediatamente una purga selettiva del `Magazzino` volatile (cache utente), preservando l'integrità assoluta dei file ospitati nel `Bunker`.

2. **`🚨 Errore Grave in Intercettazione / Vault: ... Tabula Rasa e Riparto Pulito!`**
   * **Causa:** Rilevata corruzione irreversibile, alterazione strutturale o totale assenza delle chiavi logiche del Vault all'interno di IndexedDB.
   * **Azione del software (Wipe, Messaggistica & Refresh):** Il Service Worker attiva un protocollo distruttivo-rigenerativo immediato. Esegue un *Factory Reset* totale cancellando istantaneamente tutte le cache attive (`Bunker` e `Magazzino`) e invia una notifica broadcast via `postMessage` a tutte le finestre aperte del frontend. L'interfaccia intercetta il segnale e forza un ricaricamento immediato della pagina (`window.location.reload()`).
   * **Effetto Nuova Installazione:** Il browser si ritrova davanti a una tabula rasa assoluta e avvia un ciclo di re-installazione ex-novo. Se la comunicazione diretta con il frontend dovesse fallire durante la crisi, l'effetto si concretizza in modo deterministico alla primissima riapertura o aggiornamento manuale dell'applicazione da parte dell'utente, costringendo il sistema a ripartire da uno stato nativo pulito e a riscaricare tutti gli asset integri direttamente dal server d'origine. Nel caso limite in cui la rete sia totalmente assente e il re-fetch fallisca, il motore si isolerà definitivamente nello stato logico **`VAULT_LOCKED_NO_KEY`**.
***
### 🛠️ Protocollo di Debug Consigliato

Per forzare la verifica delle routine di rete, si raccomanda di configurare il pannello *Network* dei DevTools emulando profili di connessione degradati (es. *Fast 3G* o *Slow 3G*). Questo permette di validare visivamente il corretto funzionamento della routine `getNetworkProfile` e lo scatto automatico dei relativi timeout dinamici.

[↩ Torna alla Home](home)