![LOGO](https://img.shields.io/badge/PANZER_ENGINE_v7-Logo-1f4e79)
<p align="center"><img src="https://raw.githubusercontent.com/zero419-web/PWA-Pizza-Engine/main/sw_logo.svg" width="200" alt="Panzer v7 Core Logo"></p>

---

# 🌐 Wiki Ufficiale: PWA-Pizza-Engine (Core: Panzer v7)

Benvenuti nella documentazione tecnica ufficiale del progetto. Questo motore è stato sviluppato applicando la filosofia **Zero Trust** alla connettività di rete, garantendo la continuità operativa dei servizi anche in contesti totalmente isolati o degradati.

   ![Stato](https://img.shields.io/badge/PANZER_ENGINE-v7-1f4e79?style=for-the-badge&logo=sublime-text)
   ![Licenza](https://img.shields.io/badge/Licenza-EUPL--1.2-green?style=for-the-badge)
   ![PA Compliance](https://img.shields.io/badge/Conformità-CAD_Art._68_/_69-orange?style=for-the-badge)
   ![Security](https://img.shields.io/badge/Crypto-AES--GCM_256bit-red?style=for-the-badge&logo=json-web-tokens)

> [!NOTE]
> ➡️ Benvenuto nella documentazione ufficiale. Se riscontri crash visivi, pulisci la cache del browser...

> [!NOTE]
> 🤝 Contribuire al Progetto
Se trovi bug o vuoi proporre miglioramenti per la conformità CAD, apri una [Segnalazione (Issue)](https://github.com) o invia una Pull Request nel repository principale.

---

# ⚖️ Licenza della Documentazione
Il codice sorgente di PWA Pizza Engine è rilasciato sotto licenza [EUPL-1.2].
I testi e i diagrammi contenuti in questa Wiki sono distribuiti in modalità aperta secondo le linee guida nazionali per il riuso della Pubblica Amministrazione.
***

```mermaid
timeline
    title Ciclo Operativo di PWA-Pizza-Engine (Core panzer v7)
    Fase 1 : Caricamento della Root : Identificazione di CONFIG.ROOT : Intercettazione Proxy Globale
    Fase 2 : Attivazione del SW : deepVaultValidation : Canary Check (Vettore KANARY) : Sblocco Master Key AES-GCM
    Fase 3 : Navigazione Utente : getNetworkProfile (Analisi RTT/Downlink) : Fetch asincrona parallela
    Fase 4 : Operazioni di Sfondo : Validazione isValidBlob : Cifratura Hardware : Hot Update / TTL 7d
    Fase 5 : Scenario d'Emergenza : Bunker Mode immediato : Decrittazione ArrayBuffer : Fallback su Error Page 503
```

### ⚙️ I Tre Pilastri Tecnologici

<details>
<summary><b>🔹1. Progressive Web App (PWA) Nativa</b></summary>
<br>* Sviluppo puro (Vanilla JavaScript) da zero, senza l'ausilio di framework di terze parti, per garantire il massimo controllo del ciclo di vita del software, assenza di debito tecnologico e prestazioni ottimali anche su dispositivi datati.
<br><br>
* Installazione nativa cross-platform senza intermediazione o dipendenza dagli store proprietari.
</details>
<details>
<summary><b>🔹2. Bunker Mode (Resilienza Network-First con Profilazione Dinamica e SW Forensics)</b></summary>
<br>
* Network-First con Race Condition: Massima freschezza dei dati in tempo reale, regolata da timeout dinamici (da 15 a 120 secondi) calcolati dall'algoritmo `getNetworkProfile` in base alla qualità della connessione (RTT e downlink).
<br><br>
* SW Forensics & Validazione Strict: Controllo dimensionale preventivo e analisi binaria dei file (*Magic Numbers*) tramite la routine `isValidBlob` per bloccare sul nascere attacchi di Cache Poisoning o corruzioni da captive portal.
* Separazione dei Magazzini:
Isolamento logico stringente tra l'area protetta dei file di sistema (`📦🛡️ Bunker`) e quella volatile delle risorse utente (`📦🔓 Magazzino`), con routine automatiche di auto-rigenerazione e tabula rasa controllata via `postMessage` in caso di corruzione del Vault.
</details>
<details>
<summary><b>🔹3. Conformità e Riuso Open Source</b></summary>
<br>
* Rilascio sotto licenza [EUPL-1.2], che garantisce la libera condivisione, la modifica e il riuso del codice da parte di qualsiasi altro Ente o Pubblica Amministrazione, azzerando i costi di licensing e promuovendo la sovranità tecnologica digitale.<br><br>
* Metadati nativi integrati tramite file `publiccode.yml` per l'indicizzazione automatica nei motori di ricerca AgID.
</details>

```mermaid
mindmap
  root((Panzer v7))
    Scope Globale
      CONFIG.ROOT
      Intercettazione Proxy
    Network Resilient
      getNetworkProfile
      Timeout Dinamici
      Asincronia Background
    SW Forensics
      isValidBlob
      CONFIG.minSizeMap
      Magic Numbers DNA
    Vault Sec
      AES GCM 256 bit
      IndexedDB PWA Vault
      Canary Check KANARY
    Storage Logico
      📦🛡️ Bunker Core
      📦🔓 Magazzino Volatile
```
---

### 📊 Stato del Progetto e Inserimento a Catalogo

Il monitoraggio dell'indicizzazione e l'evoluzione dei requisiti sono tracciati pubblicamente:

* **Repository Sorgente:** Ospitato su GitHub con pipeline pronte per il deployment.
* **Canale di Validazione:** Tracciato tramite la Issue ufficiale di inserimento nel catalogo di Developers Italia.
***
## 🗂️ Indice Rapido delle Pagine

* 📄 **[Capitolo 1: Introduzione alla PWA ed EUPL-1.2](1-introduzione)** - Analisi dei requisiti legali, conformità al CAD (Art. 68/69) e filosofia dello sviluppo Vanilla JS senza framework esterni.
* ⚙️ **[Capitolo 2: Architettura e Funzionamento (Bunker Mode)](2-funzionamento)** - Flussi logici di intercettazione, crittografia AES-GCM del Vault e logica dei timeout di rete.
* 💡 **[Capitolo 3: Note Finali ed Esempi di Utilizzo nella PA](3-utilizzo)** - Casi d'uso reali per la digitalizzazione degli Enti Locali e gestione dei servizi offline sul territorio.
* 🏛️ **[Perché la PA deve adottare l'Architettura Panzer v7](4-vantaggi-pa)** - Studio comparativo sul risparmio economico, indipendenza tecnologica (No Vendor Lock-in) e sicurezza dei dati dei cittadini.
* 🔥 **[Capitolo 4: La Prova del Battesimo di Fuoco (Debug & Log)](5-collaudo-devtools)** - Telemetria di console, tassonomia dei log reali (`📦🛡️`, `📦🔓`, `⚙️`, `🟢`) e diagrammi di sequenza per la gestione delle emergenze.
* 📑 **[Capitolo 5: Determina di Adozione Immediata](6-determina)** - Modello documentale pronto ed esecutivo per i dirigenti della Pubblica Amministrazione.