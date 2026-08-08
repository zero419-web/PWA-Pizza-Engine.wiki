![LOGO](https://img.shields.io/badge/Capitolo_:-Legislativo-1f4e79)

# 📄 Capitolo 1 : <br> Introduzione al 🪖 Core Panzer v7.x+

> [!NOTE]
> 📚🏛️ **Documenti Semplificati** <br> **( RTD / Dipendenti PA ) :**
> 
> - 👉 [DOC Sintetico 🇮🇹](https://github.com/zero419-web/PWA-Pizza-Engine/blob/main/Panzer_Simple_DOC_for_PA/PWA_Pizza_Engine_Doc_Sintetico_per_PA.pdf)
>
> - 👉 [DOC Sintetico EN 🇬🇧](https://github.com/zero419-web/PWA-Pizza-Engine/blob/main/Panzer_Simple_DOC_for_PA/PWA_Pizza_Engine_Doc_Sintetic_of_PA_ENG.pdf)

## 🎯 Obiettivo del Progetto :

- ⚙️🌐 La stragrande maggioranza delle applicazioni web della Pubblica Amministrazione fallisce o restituisce errori bloccanti non appena la connessione internet dell'ufficio subisce un micro-taglio, un rallentamento o fenomeni di captive portal ( 🤥 *Lie-Fi* ). 

- 🍕 `PWA-Pizza-Engine` <br> ( Potenziato dal Core **Panzer v7.x+** 🪖 ) nasce per dimostrare che è possibile programmare interfacce pubbliche resilienti che **non crashano mai 🚫💥**, spostando il baricentro dell'applicazione e delle routine di sicurezza direttamente sul client ( *edge computing* ), azzerando il debito tecnologico e blindando l'integrità del dato contro ogni profilo di minaccia.

***

## 💡 PWA e Service Worker, Spiegati in Parole Semplici :

- ❌👨‍🔧 **Per i non addetti ai lavori, per i Responsabili della Transizione Digitale ( RTD 🎬 ) o per il personale amministrativo dell'Ente**, ecco cosa significano queste tecnologie nella pratica quotidiana dello sportello pubblico:

<details>
<summary><b>🔹 📱💻 Cos'è una PWA ( Progressive Web App 📲 ) :</b></summary>
<br>È un'applicazione web di ultima generazione che si comporta esattamente come un programma installato nativamente sul PC dell'ufficio o sullo smartphone del cittadino. Non richiede installazioni complesse da parte dell'amministratore di sistema, non grava sulle risorse hardware ed è progettata secondo una filosofia "offline-first" per funzionare anche quando la rete del Comune salta completamente.
</details>

<details>
<summary><b>🔹 ⚙️🚷 Cos'è il Service Worker ( SW ) e l'Erogazione Polimorfa 🎭 :</b></summary>
<br>È un "operatore invisibile" che lavora in background nel browser del dipendente, agendo come un vero e proprio Proxy di rete isolato. Dalla versione <b>🪖 Panzer v7.6+</b>, questo assistente esegue un'<b>Erogazione Polimorfa 🎭</b> basata su profili hardware : misura istante per istante la qualità della connessione, commuta istantaneamente sul cassetto blindato locale (<b>Stale-While-Revalidate</b>) in caso di degrado e applica il protocollo di sicurezza <b>"🕳️ Black-Hole"</b> per la sterilizzazione forense di ogni eccezione operativa.
</details>

<details>
<summary><b>🔹 🔬🧬 Cos'è la SW Forensics e il DNA Check:</b></summary>
<br>È il sistema di controllo interno del Service-Worker che analizza scientificamente ogni file ricevuto dalla rete prima di memorizzarlo o mostrarlo all'utente. <br> Come un reparto di scientifica digitale, ne verifica la dimensione minima e la firma binaria reale ( <i>Magic Numbers Hex</i> ). <br> Se un file è corrotto, tronco o alterato da reti 🛜 Wi-Fi pubbliche difettose, il Service-Worker lo blocca d'ufficio per impedire il malfunzionamento dell'interfaccia.
</details>

***

### 🛡️ Specifiche Tecniche e Conformità PA 🏛️ ( 📜 CAD / AgID ) :

<details>
<summary><b>🔹 📐🛠️ Architettura e Sviluppo Puro :</b></summary>
<br>Sviluppato interamente in <b>Vanilla JavaScript</b> ( Codice nativo al 100%, nessun framework pesante di terze parti come React, Angular o Vue ). Questo garantisce il totale controllo del ciclo di vita del software, l'assenza totale di dipendenze esterne vulnerabili e la massima longevità del codice ( Zero Vendor Lock-in ).
</details>

<details>
<summary><b>🔹 🛡️🔐 Massimi Standard di Sicurezza dei Dati ( CAD ) :</b></summary>
<br>In linea con i requisiti del Codice dell'Amministrazione Digitale, da Panzer v7.3+ implementa la protezione locale tramite algoritmo di cifratura simmetrica <b>🔑 AES-GCM a 256 bit</b>. Le chiavi crittografiche sono isolate nella memoria RAM volatile del browser e i canali operativi sono protetti da un meccanismo di <i>Watchdog Canary</i>. Al termine di ogni elaborazione, i buffer binari vengono bonificati forzatamente ( <code>Uint8Array.fill(0)</code> ) per azzerare il rischio di ispezione della memoria.
<br>
<b>NOVITÀ 🪖 v7.6+ :</b> Il sistema adotta il protocollo di sterilizzazione degli errori ( 🕳️ Black-Hole ), che annulla l'esposizione di stack trace, impedendo attacchi di <i>🏴‍☠️ side-channel profiling</i>.
</details>

<details>
<summary><b>🔹 🇪🇺📜 Licenza di Riuso : EUPL v1.2 ( European Union Public Licence )</b></summary>
<br>Il software è rilasciato in conformità all'<b>Art. 69 del CAD 📜</b> ( Riuso delle soluzioni tecnologiche tra Pubbliche Amministrazioni ). <br> La licenza 🇪🇺 EUPL v1.2 garantisce la condivisione gratuita del codice tra Enti Locali, obbligando a mantenere la modalità aperta per le modifiche future e proteggendo i diritti d'autore della stesura originaria.
</details>

<details>
<summary><b>🔹 📖 Indicizzazione e Catalogo Developers Italia :</b></summary>
<br>Il codice è nativamente predisposto per il censimento automatico nel Catalogo Nazionale dei programmi riutilizzabili di AgID. L'architettura include i metadati standardizzati descritti nel file <code>publiccode.yml</code>, permettendo a qualsiasi Comune o Ente Pubblico di importare e riadattare l'engine per le proprie esigenze sul territorio.
</details>

---
[↩ Torna alla Home](home) 🏠

👉 ⚙️ **[Capitolo 2:<br>Architettura e Funzionamento<br>( *Bunker Mode* 🛡️📦) ](2-funzionamento)**
 - 🔀🎛️ Flussi logici di intercettazione, crittografia AES-GCM del Vault e logica dei timeout di rete.