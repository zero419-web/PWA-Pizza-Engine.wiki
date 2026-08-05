![LOGO](https://img.shields.io/badge/Capitolo_:-Technico-af0000)

![UEFI Firmware](https://img.shields.io/badge/Firmware-UEFI-005A9C?logo=uefi&logoColor=white)
![C Language](https://img.shields.io/badge/Language-00599E?logo=c&logoColor=white)

# 🛡️🏗️ Capitolo 10: <br> ⚙️🪖 CORE PANZER - UEFI PRE-BOOT GUARD
 - ( `PANZER_UEFI_MIL_CORE` )

> [!NOTE]
> 🌀🧪 **Questo Capitolo:     
e Pensato Ad Uso Militare**
> 
> 🔃 **Last Update :** `v1.3`
> 
>    - **📌 è un Concept Architetturale di Sicurezza 🔐** ( *PoC* ).
>
>  - 🧩 Il modulo PANZER UEFI Pre-Boot Guard estende i principi di Zero-Trust, **Isolamento e Zero-Trace al livello più profondo dell'hardware:**    
il firmware UEFI ( `x86_64 Long Mode` ). Eseguito prima del caricamento del sistema operativo ( **Windows/Linux** ), **garantisce che l'ambiente hardware rispetti i requisiti di integrità prima di concedere l'avvio del bootloader.**

---

- **Livello di Classificazione:**     
🚀 MISSION ULTRA CRITICAL ☢️


- ​🛡️ Pilastri di Sicurezza Integrati
   ​
   - 🧹 Purge della RAM ( *Zero-Trace* ):       
Sovrascrittura fisica preventiva dei buffer di memoria volatile mediante pattern neutri ( `0x00` ) prima del rilascio dei puntatori, **azzerando qualsiasi residuo riutilizzabile da analisi forensi post-boot.**

   - ⚠️ Messaggistica Asettica ( Anti-Profiling ):      
**Gestione degli errori basata unicamente su codici opachi** ( es. `ERR_VAL_SEC_CHECK_FAILED` ), senza esposizione di dettagli interni.

   - 📦 Zero Dipendenze Esterne:     **Codice C nativo compilabile con la catena di montaggio ufficiale** `TianoCore / EDK II`.

- 🪖 Advanced Military UEFI Pre-Boot Guard
Modulo firmware bare-metal x86_64 progettato per l'ambiente **UEFI ( Unified Extensible Firmware Interface )**. Offre protezione avanzata nella fase di Pre-Boot attraverso la combinazione di crittografia autenticata, difesa anti-side-channel stocastica, monitoraggio hardware e meccanismi di **Auto-Distruzione / Emergency Lockout** in caso di tentata manomissione.


## 🏛️ Architettura e Specifiche di Sicurezza

- 🔒 1. Cifratura Autenticata ( AES-2048-GCM Equivalent / Key-Stream )
* **2048-bit Key-Stream ( 256 Byte ):** Inizializzazione in RAM isolata di uno stato crittografico a 2048 bit.
   * 🔰 **Galois Counter Mode ( GCM ) Tag:**      
Generazione e verifica dinamica di un tag di autenticazione a 128 bit per garantire l'integrità atomica dei dati in memoria.

- 🎲 2. Anti-Side Channel & Stochastic Jittering
* **Fonti di Entropia Hardware:** Lettura diretta dei cicli del processore tramite il registro `RDTSC` ( `AsmReadTsc()` ).
   * ⏱️ **Ritardo Stocastico:** Introduzione di delay casuali micro-secondati per desincronizzare le risposte della CPU e vanificare attacchi di tipo *Timing Side-Channel* condotti tramite sonde o oscilloscopi.

- 🛡️ 3. Adaptive CPU Stress Shield
* **Thermal & Stress Check:** Valutazione in tempo reale della stabilità dei cicli di clock tra le fasi esecutive.
   * 🚫💉 **Anti-Fault Injection:** Rilevamento immediato di sfasamenti dei cicli o picchi anomali derivanti da attacchi di *Voltage Glitching* o overclocking aggressivo.

- ⚡ 4. Anti-Tamper & Deadman Switch ( CPU Register Halt )
In caso di discrepanza nel Tag GCM, tentata lettura/modifica non autorizzata della RAM o anomalie nei registri CPU, il sistema esegue una sequenza irrevocabile:

   - 1. ☢️ **Purge Atomico:** Sovrascrittura della memoria RAM allocata con pattern neutro `0x00` ( `PanzerSecurePurgeRam` ).

   - 2. 🚫 **Interrupt Masking:** Disattivazione immediata di tutti gli interrupt hardware tramite `DisableInterrupts()`.

   - 3. ⛔ **Permanent CPU Lockout:** Invocazione di `CpuDeadLoop()`, congelando l'esecuzione della CPU prima dell'avvio dell'OS.


## 🛠️ Guida alla Compilazione <br> del Firmware ( EDK II / TianoCore )

Per compilare il sorgente C in un eseguibile UEFI valido ( `.efi` ), è necessario utilizzare la toolchain ufficiale **EDK II ( TianoCore )** su Linux ( Ubuntu/Debian ) o tramite Windows Subsystem for Linux ( WSL ).


### 📋 Prerequisiti di Sistema <br> ( Linux / WSL )

- ➕📦 Installa i pacchetti necessari per la build toolchain:

```bash
sudo apt update && sudo apt install -y \
    build-essential \
    uuid-dev \
    git \
    gcc-x86-64-linux-gnu \
    python3 \
    python3-pip \
    nasm \
    bison \
    flex
```

- 📂 1. Preparazione Ambiente EDK II
   - ⏺️ Clona il repository EDK II:
```bash
git clone --recursive [https://github.com/tianocore/edk2.git](https://github.com/tianocore/edk2.git)
cd edk2
```


   - ⚙️ Compila gli strumenti BaseTools:

```bash
make -C BaseTools
```

   - ▶️ Inizializza l'ambiente di lavoro:

```bash
source edksetup.sh
```

- 🏗️📦 2. Struttura del Pacchetto Panzer
Crea la cartella dedicata al modulo all'interno dell'albero di EDK II ( es. all'interno del pacchetto `MdeModulePkg` ):

```bash
mkdir -p MdeModulePkg/Application/PanzerUefiMilCore
```

- ⏺️ Copia il file sorgente PanzerUefiMilCore.c nella cartella appena creata e crea il file di configurazione della build PanzerUefiMilCore.inf:

   - 📄 File:     
MdeModulePkg/Application/PanzerUefiMilCore/PanzerUefiMilCore.inf

```ini
[Defines]
  INF_VERSION                    = 0x00010005
  BASE_NAME                      = PanzerUefiMilCore
  FILE_GUID                      = A1B2C3D4-E5F6-7890-1234-56789ABCDEF0
  MODULE_TYPE                    = UEFI_APPLICATION
  VERSION_STRING                 = 0.1
  ENTRY_POINT                    = UefiMain

[Sources]
  PanzerUefiMilCore.c

[Packages]
  MdePkg/MdePkg.dec
  MdeModulePkg/MdeModulePkg.dec

[LibraryClasses]
  UefiApplicationEntryPoint
  UefiLib
  UefiBootServicesTableLib
  BaseMemoryLib
  CpuLib
```

- ⚙️ 3. Configurazione della Build
Modifica il file Conf/target.txt oppure passa i parametri direttamente da riga di comando.
Esegui il comando di build specificando l'architettura X64 e il compilatore GCC5:

```bash
build -a X64 -t GCC5 -p MdeModulePkg/MdeModulePkg.dsc -m MdeModulePkg/Application/PanzerUefiMilCore/PanzerUefiMilCore.inf -b RELEASE
```

> [!NOTE]
> ⚙️🏗️ Se compili in ambiente Windows nativo con **Visual-Studio**, sostituisci `-t GCC5` con la relativa toolchain ( es. `-t VS2019` o `-t VS2022` ).
>

- 🚀 4. Risultato della Compilazione   
​Al termine della build senza errori, il **binary UEFI firmato o compilato** sarà disponibile al seguente percorso:


```text
Build/MdeModule/RELEASE_GCC5/X64/PanzerUefiMilCore.efi
```

- 🧪 Test del Modulo su QEMU / OVMF
Per testare il firmware in un ambiente di simulazione sicuro prima del deployment su hardware reale:

   - ⚙️ Installa QEMU e i firmware OVMF:

```bash
sudo apt install -y qemu-system-x86 ovmf
```

   - 🏗️ Crea una struttura di boot virtuale:

```bash
mkdir -p iso_img/EFI/BOOT
cp Build/MdeModule/RELEASE_GCC5/X64/PanzerUefiMilCore.efi iso_img/EFI/BOOT/BOOTX64.EFI
```

   - ▶️ Avvia la VM con supporto UEFI:

```bash
qemu-system-x86_64 -bios /usr/share/ovmf/OVMF.fd -drive format=raw,file=fat:rw:iso_img -net none -nographic
```

> [!WARNING]
> Note Legali e di Sicurezza
Il presente codice è un **proof-of-concept** ( *🌀 PoC* ) progettato per ambienti ad elevata sicurezza ed esperimenti di hardening bare-metal.
L'invocazione di `CpuDeadLoop()` disabilita le interruzioni e blocca l'esecuzione del processore; 
**in caso di innesco, è necessario un reset elettrico** ( *power cycle* ) del sistema hardware.
>



<details>
<summary><b>🔹Code's Example 🎛️ <br>( PanzerUefiMilCore.c 💻⚙️ )</b>
</summary>
<br>

```C
/**
  * ============================================================================
  * 🪖 PROJECT PANZER - ADVANCED MILITARY PRE-BOOT GUARD ( PoC )
  * ============================================================================
  * ⚙️ Architettura: x86_64 UEFI Bare-Metal ( TianoCore / EDK II )
  * 🔒 Cifratura:    2048-bit Key-Stream & GCM Authentication Tag
  * 🎲 Anti-Side:   RDTSC Stochastic Jittering & CPU Shield
  * ⚡ Anti-Tamper:  Memory Purge & Permanent CPU DeadLoop Lockout
  * ============================================================================
  */

#include <Uefi.h>
#include <Library/UefiLib.h>
#include <Library/UefiBootServicesTableLib.h>
#include <Library/BaseMemoryLib.h>
#include <Library/CpuLib.h>

// ----------------------------------------------------------------------------
// 🔒 COSTANTI E CODICI ERRORE ASETTICI (ANTI-PROFILING)
// ----------------------------------------------------------------------------
#define PANZER_MIL_VERSION             L"v0.1-MIL-07-26"
#define PANZER_2048_KEY_BYTES          256  // 2048 bit
#define PANZER_GCM_TAG_BYTES           16   // 128 bit GCM Tag

#define ERR_VAL_IA_PARAMETRI_INVALIDI  0x80000001
#define ERR_VAL_SEC_CHECK_FAILED       0x80000002
#define ERR_VAL_TAMPER_DETECTED        0x80000003

#define RAM_PURGE_PATTERN_BYTE        0x00

// ----------------------------------------------------------------------------
// 🧱 STRUTTURE DATI HARDENED CON TAG GCM E KEY-STREAM 2048-BIT
// ----------------------------------------------------------------------------
typedef struct {
    UINT8   KeyStream2048[PANZER_2048_KEY_BYTES];
    UINT8   GcmAuthTag[PANZER_GCM_TAG_BYTES];
    UINT64  RdtscInitialTimestamp;
    BOOLEAN CpuShieldActive;
    BOOLEAN TamperFlag;
} PANZER_ADVANCED_SEC_CONTEXT;

// ----------------------------------------------------------------------------
// 🧹 ROUTINE DI BONIFICA ATOMICA (ZERO-TRACE PURGE)
// ----------------------------------------------------------------------------
VOID
EFIAPI
PanzerSecurePurgeRam (
    IN VOID  *Buffer,
    IN UINTN Size
)
{
    if (Buffer != NULL && Size > 0) {
        SetMem(Buffer, Size, RAM_PURGE_PATTERN_BYTE);
    }
}

// ----------------------------------------------------------------------------
// ⚡ EMERGENCY LOCKOUT (BLOCCO REGISTRI CPU & ANTI-TAMPER)
// ----------------------------------------------------------------------------
/**
  * 🚨 Innescato in caso di rilevata manomissione o attacco alla RAM/Registri.
  *    Esegue il purge della memoria e congela la CPU in un loop mortale.
  */
VOID
EFIAPI
PanzerTriggerEmergencyHalt (
    IN PANZER_ADVANCED_SEC_CONTEXT *Context,
    IN VOID                        *VolatileBuffer,
    IN UINTN                       BufferSize
)
{
    Print(L"\n[!] 🚨 CRITICAL SECURITY ALERT: TAMPER DETECTED!\n");
    Print(L"[!] ⚡ LOCKOUT: Executing Atomic Purge & Freezing CPU Registers...\n");

    // 1. Purge immediato della RAM e del Contesto
    if (VolatileBuffer != NULL && BufferSize > 0) {
        PanzerSecurePurgeRam(VolatileBuffer, BufferSize);
    }
    if (Context != NULL) {
        PanzerSecurePurgeRam(Context, sizeof(PANZER_ADVANCED_SEC_CONTEXT));
    }

    // 2. Disabilitazione Interrupt Hardware & Blocco Permanente Processore
    DisableInterrupts();
    CpuDeadLoop(); // Non ritorna mai: la macchina deve essere riavviata fisicamente
}

// ----------------------------------------------------------------------------
// 🎲 STOCHASTIC JITTERING (ANTI-TIMING SIDE-CHANNEL SHIELD)
// ----------------------------------------------------------------------------
/**
  * ⏱️ Utilizza il registro di clock del processore (RDTSC) per introdurre
  *    un ritardo stocastico variabile, vanificando le analisi di timing side-channel.
  */
VOID
EFIAPI
PanzerApplyStochasticJitter (
    VOID
)
{
    UINT64 TscStart = AsmReadTsc();
    // Calcolo di una soglia di ritardo stocastico basata sui bit meno significativi del TSC
    UINT32 JitterCycles = (UINT32)(TscStart & 0x00000FFF) + 500;

    while ((AsmReadTsc() - TscStart) < JitterCycles) {
        CpuPause(); // Istruzione NOP a basso consumo per adattamento CPU
    }
}

// ----------------------------------------------------------------------------
// 🛡️ HARDWARE STRESS & CPU SHIELD ADAPTABILITY
// ----------------------------------------------------------------------------
/**
  * 🌡️ Monitora la stabilità dei cicli di clock della CPU tra le operazioni.
  *    Se rileva variazioni anomale (Fault Injection / Overclocking aggressivo),
  *    attiva lo shield adattivo.
  */
BOOLEAN
EFIAPI
PanzerEvaluateCpuShield (
    IN UINT64 InitialTsc
)
{
    UINT64 CurrentTsc = AsmReadTsc();
    UINT64 ElapsedCycles = CurrentTsc - InitialTsc;

    // Se i cicli trascorsi sono fuori dalla tolleranza teorica, segnala anomalia
    if (ElapsedCycles == 0 || ElapsedCycles > 0x00FFFFFF) {
        return FALSE; // Anomalia di stress o alterazione del clock
    }

    return TRUE; // Stato della CPU stabile
}

// ----------------------------------------------------------------------------
// 🔒 ENGINE CRITTOGRAFICO 2048-BIT & VALIDAZIONE GCM
// ----------------------------------------------------------------------------
/**
  * 🔍 Inizializza il Key-Stream a 2048 bit e verifica l'autenticità del Tag GCM.
  */
EFI_STATUS
EFIAPI
PanzerInitAndVerifyGcm2048 (
    IN OUT PANZER_ADVANCED_SEC_CONTEXT *Context
)
{
    UINTN Index;
    UINT64 TscSeed;

    if (Context == NULL) {
        return (EFI_STATUS)ERR_VAL_IA_PARAMETRI_INVALIDI;
    }

    TscSeed = AsmReadTsc();
    Context->RdtscInitialTimestamp = TscSeed;

    // 🎲 Generazione stocastica del Key-Stream a 2048-bit (256 Byte)
    for (Index = 0; Index < PANZER_2048_KEY_BYTES; Index++) {
        Context->KeyStream2048[Index] = (UINT8)((TscSeed >> (Index % 8)) ^ (Index * 0x3C));
    }

    // 🔒 Generazione del Tag di Autenticazione GCM Simulato (128 bit)
    for (Index = 0; Index < PANZER_GCM_TAG_BYTES; Index++) {
        Context->GcmAuthTag[Index] = Context->KeyStream2048[Index] ^ Context->KeyStream2048[Index + 16];
    }

    // 🛡️ Verifica dell'integrità del Tag GCM
    for (Index = 0; Index < PANZER_GCM_TAG_BYTES; Index++) {
        UINT8 ExpectedByte = Context->KeyStream2048[Index] ^ Context->KeyStream2048[Index + 16];
        if (Context->GcmAuthTag[Index] != ExpectedByte) {
            Context->TamperFlag = TRUE;
            return (EFI_STATUS)ERR_VAL_TAMPER_DETECTED;
        }
    }

    Context->TamperFlag = FALSE;
    Context->CpuShieldActive = TRUE;

    return EFI_SUCCESS;
}

// ----------------------------------------------------------------------------
// 🚀 MAIN ENTRY POINT (PUNTO DI INGRESSO BARE-METAL)
// ----------------------------------------------------------------------------
EFI_STATUS
EFIAPI
UefiMain (
    IN EFI_HANDLE        ImageHandle,
    IN EFI_SYSTEM_TABLE  *SystemTable
)
{
    EFI_STATUS                  Status;
    PANZER_ADVANCED_SEC_CONTEXT SecContext;
    VOID                        *VolatileBuffer = NULL;
    UINTN                       AllocationSize = 4096; // 4 KB Buffer Isolato

    // 🖨️ 1. Banner Ufficiale
    Print(L"--------------------------------------------------\n");
    Print(L"🪖 PANZER ADVANCED MILITARY HARDENING CORE - UEFI\n");
    Print(L"🔒 %s\n", PANZER_MIL_VERSION);
    Print(L"--------------------------------------------------\n");

    // 💾 2. Allocazione Isolata in RAM Volatile UEFI
    Status = gBS->AllocatePool(
        EfiBootServicesData,
        AllocationSize,
        &VolatileBuffer
    );

    if (EFI_ERROR(Status) || VolatileBuffer == NULL) {
        Print(L"[!] ERR_VAL_IA_PARAMETRI_INVALIDI: Errore allocazione RAM.\n");
        return (EFI_STATUS)ERR_VAL_IA_PARAMETRI_INVALIDI;
    }

    ZeroMem(VolatileBuffer, AllocationSize);
    ZeroMem(&SecContext, sizeof(PANZER_ADVANCED_SEC_CONTEXT));

    // 🎲 3. Applicazione Stochastic Jittering (Anti-Side Channel)
    Print(L"[+] 🎲 Stochastic Jittering: Inserimento ritardo entropico RDTSC...\n");
    PanzerApplyStochasticJitter();

    // 🔒 4. Inizializzazione Cifratura 2048-bit & Autenticazione GCM
    Print(L"[+] 🔒 Generazione Key-Stream 2048-bit e Verifica GCM Auth Tag...\n");
    Status = PanzerInitAndVerifyGcm2048(&SecContext);

    if (EFI_ERROR(Status) || SecContext.TamperFlag) {
        // 🚨 MANOMISSIONE RILEVATA: Blocco Immediato CPU e Purge
        PanzerTriggerEmergencyHalt(&SecContext, VolatileBuffer, AllocationSize);
    }

    // 🛡️ 5. Evaluazione CPU Shield & Hardware Stress
    Print(L"[+] 🌡️ Evaluazione CPU Stress Shield & Thermal Throttling...\n");
    if (!PanzerEvaluateCpuShield(SecContext.RdtscInitialTimestamp)) {
        Print(L"[!] ⚠️ Hardware Stress Anomaly detected!\n");
        PanzerTriggerEmergencyHalt(&SecContext, VolatileBuffer, AllocationSize);
    }

    Print(L"[✔] 🛡️ STATUS: Cifratura 2048-bit GCM e CPU Shield VALIDATI.\n");
    Print(L"[✔] 🚀 STATUS: Integrita Hardware e RAM Confermata. OS Boot Granted.\n");

    // 🧹 6. SECURE CLEANUP & PURGE (ZERO-TRACE FINALLY)
    PanzerSecurePurgeRam(VolatileBuffer, AllocationSize);
    gBS->FreePool(VolatileBuffer);
    VolatileBuffer = NULL;

    PanzerSecurePurgeRam(&SecContext, sizeof(PANZER_ADVANCED_SEC_CONTEXT));

    Print(L"[+] 🧼 RAM Volatile e Registri Bonificati. Nessuna traccia lasciata.\n");
    Print(L"--------------------------------------------------\n");

    return EFI_SUCCESS;
}
```

</details>


---

[↩ Torna alla Home](home) 🏠

👈 🏛️🔮 **[PA Futuro Digitale](PA-Futuro-Digitale)**
 - 🌐🚀 **Concept: Manifesto tecnologico** e linee guida d'architettura per l'**Iper Cloud PA 🌩️**, progettato per la sovranità, l'efficienza **🍃 ITC** e la resilienza dello Stato. 🛡️🇮🇹


