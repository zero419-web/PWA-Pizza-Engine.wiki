# 🔥 Capitolo 4: La Prova del Battesimo di Fuoco (Debug & Log)

Il collaudo e la manutenzione del motore *Panzer v7.1* all'interno delle infrastrutture della Pubblica Amministrazione richiedono un monitoraggio rigoroso tramite la console dei moduli di sviluppo del browser (F12 / DevTools).

## 📊 Tassonomia dei Log di Logistica e Storage

Durante le sessioni di ispezione attiva, l'operatore tecnico deve fare riferimento alla seguente mappatura semantica delle stringhe generate nativamente dal Service Worker:

### 📦 Identificazione dei Magazzini di Memoria
*   `📦🛡 (Bunker)`: Indica operazioni di lettura, scrittura o ripristino di un asset di sistema. Questa zona è protetta, isolata e vitale per il funzionamento offline.
*   `📦🔓 (Magazzino)`: Indica la gestione delle risorse utente sussidiarie. È un'area di storage dinamica, volatile e sacrificabile in caso di emergenza.

### 🚨 Gestione delle Emergenze e Stati Critici
In presenza di anomalie hardware sul client o di degrado severo dei canali di comunicazione, la console registrerà i seguenti comportamenti automatici di sicurezza:

1. **`🚨 SW: Storage Pieno! Emergency Clean...`**
   * **Causa:** Il dispositivo client ha esaurito lo spazio disco allocato dal browser per l'applicazione (`QuotaExceededError`).
   * **Azione del software:** Il Service Worker avvia immediatamente una purga selettiva del `Magazzino` volatile (cache utente), preservando l'integrità assoluta dei file ospitati nel `Bunker`.

2. **`🚨 Errore Grave in Intercettazione / Vault:`**
   * **Causa:** Fallimento critico nel recupero della chiave crittografica all'interno di IndexedDB o corruzione fisica dei descrittori di sistema.
   * **Stato logico:** Il motore entra nello stato di blocco **`VAULT_LOCKED_NO_KEY`**. Ogni funzionalità logica interattiva viene interrotta per prevenire la corruzione dei dati, isolando l'applicazione in modalità *Stealth*.

## 🛠️ Protocollo di Debug Consigliato

Per forzare la verifica delle routine di rete, si raccomanda di configurare il pannello *Network* dei DevTools emulando profili di connessione degradati (es. *Fast 3G* o *Slow 3G*). Questo permette di validare visivamente il corretto funzionamento della routine `getNetworkProfile` e lo scatto automatico dei relativi timeout dinamici.

[↩ Torna alla Home](home)
