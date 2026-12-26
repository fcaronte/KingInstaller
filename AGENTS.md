# AGENTS.md — Istruzioni per agenti AI su KingInstaller

Questo file vale per qualsiasi agente AI che lavora su questo repository.
Le specifiche tecniche complete stanno in **`KingInstaller.md`**. Qui ci sono solo il metodo di lavoro, le regole sulla memoria di progetto e le invarianti da non rompere.

## File di riferimento

| File | Scopo | Quando aggiornarlo |
|---|---|---|
| `KingInstaller.md` | Specifiche tecniche, architettura, fix e ragionamenti | Quando cambi comportamento, architettura o aggiungi un fix |
| `PROJECT_MEMORY.md` | Memoria di progetto recente (versioni e cambiamenti) | A ogni release o fix rilevante |
| `PROJECT_MEMORY_ARCHIVE.md` | Storico delle versioni più vecchie | Solo quando `PROJECT_MEMORY.md` supera il limite |
| `README.md` | Pagina pubblica (inglese poi italiano) | A ogni release e quando cambia una funzione |
| `FAQ.md` | Domande frequenti (inglese poi italiano) | Quando una domanda degli utenti si ripete |
| `CLAUDE.md` | Linee guida per Claude Code | Raramente |

## Workflow (sempre)

- **Un commit per ogni fix diverso.** Niente commit "misti": ogni correzione o feature logicamente distinta ha il suo commit, con messaggio chiaro in italiano.
- **Non committare né pushare** se l'utente non lo chiede esplicitamente. Le regole sui remoti sono nella sezione seguente.
- **Se sei sul branch principale (`master`)**, valuta prima di lavorare su un branch dedicato quando la modifica è non banale.
- **Compila prima di committare:**
  - `./gradlew :app:compileDebugKotlin --offline` deve uscire con codice 0.
  - Per modifiche alle stringhe, valida anche `./gradlew :app:processDebugResources --offline`.
- **Rispondi e commenta il codice in italiano.**
- **Non versionare file locali.** `local.properties` (percorso SDK della macchina) è nel `.gitignore`: non va mai aggiunto al repo. Su una macchina nuova basta impostare `ANDROID_HOME` oppure lasciare che Android Studio lo generi.

## Remoti e pubblicazione

Il repo ha due remoti, entrambi con utente `fcaronte`:

| Remoto | URL | Ruolo |
|---|---|---|
| `gitea` | `https://gitea.fcaronte.duckdns.org/fcaronte/KingInstaller.git` | **Predefinito** (`remote.pushDefault`) |
| `github` | `https://github.com/fcaronte/KingInstaller.git` | Solo su autorizzazione esplicita |

Regole:
- **Push automatico solo su `gitea`**, il remoto predefinito. Si può fare dopo i commit, senza chiedere conferma.
- **Mai pushare su `github` di propria iniziativa.** Si pubblica lì solo quando l'utente autorizza esplicitamente, al momento del rilascio dell'aggiornamento.
- Un'autorizzazione dell'utente vale solo per l'azione richiesta, non per i push successivi.
- Non usare `origin`: il remoto si chiama `gitea`.

## README, FAQ e rilascio (stile uguale a CarWeb)

- **`README.md` e `FAQ.md` seguono lo stile di CarWeb**: un file, inglese prima e italiano dopo, ancore `kinginstaller-english` / `kinginstaller-italiano`, riga con download e FAQ in alto, funzioni come punti con titolo in grassetto, novità segnate «(novità della X.Y.Z)». Regole complete in `KingInstaller.md` §6.1 e §6.2.
- Una domanda degli utenti che si ripete va nella `FAQ.md` (in entrambe le lingue). `FAQ.md` deve essere già su GitHub prima di una release.
- **Note di rilascio**: formato fisso in `KingInstaller.md` §5 (link di download, link alle FAQ, italiano poi inglese, donazioni in fondo).
- **Cartella `Release/`** (fuori dal repo, `/mnt/Code-Server/Progetti/Release/`): tutta in comune con CarWeb, senza sottocartelle: APK di prova e di rilascio (`KingInstaller-v<versione>.apk`, stesso nome, sovrascrivendo) e note di rilascio; a rilascio fatto la ripulisce l'utente. Niente di personale, mai chiavi.
- **Procedura di rilascio** (versione, memoria, note, APK `release` firmato, push, pubblicazione con le API di GitHub, verifica): `KingInstaller.md` §6.3. **Si tocca GitHub solo con il via esplicito dell'utente**; l'APK pubblicato è uno solo e il tag è il numero di versione, perché `UpdateChecker` lo legge così.

## Memoria di progetto: `PROJECT_MEMORY.md` e archivio

Regole obbligatorie per chi modifica la memoria:

1. **Limite: 100.000 caratteri** per `PROJECT_MEMORY.md` (conteggio dei caratteri del file, non dei byte).
2. Quando aggiungi una voce e il file **supererebbe 100.000 caratteri**, prima sposta le versioni più vecchie in fondo a `PROJECT_MEMORY_ARCHIVE.md`, in modo che `PROJECT_MEMORY.md` torni sotto il limite.
3. Le sezioni di versione vanno spostate **intere**, senza riscriverle, a partire dalla più vecchia.
4. In `PROJECT_MEMORY_ARCHIVE.md` le versioni restano in ordine decrescente, con la più recente in cima alla sezione archiviata.
5. Verifica il limite con `wc -m PROJECT_MEMORY.md` prima del commit.
6. Il trasferimento all'archivio va fatto in un commit separato dalla nuova voce.

## Vincoli di progetto (NON modificare)

- **Package name**: `com.example.kinginstaller` resta invariato (compatibilità firma e aggiornamenti). Idem per `namespace` e firma di debug.
- **IPC Shizuku**: usare sempre `UserService` con Binder IPC (AIDL). Mai `Shizuku.newProcess()` né API remote deprecate, che risultano `null` su One UI e HyperOS.
- **Regola d'oro Android Auto**:
  - "Installed by" (`installingPackageName`) **deve** essere `com.android.vending`.
  - "Requested by" (`initiatingPackageName`) non deve mai essere `com.android.shell`.
  - Dettagli in `KingInstaller.md` §1.

## Invarianti UI dell'installer (NON regredire)

- Il **finto installer di King** (`.OppoTrick`, schema `package`) è visibile **solo** durante l'installazione in **modalità Oppo**.
- Durante l'installazione King chiama direttamente l'installer di sistema (intent con componente esplicito), quindi non compare nessun menù e `.ApkHandler` **resta abilitato** per le app esterne (es. Morphe). L'alias viene **disabilitato** solo se un menù può aprirsi: modalità Oppo o nessun installer di sistema individuato. Gestito da `updateComponentStates(installing)`.
- L'installer va lanciato con `startActivity`, **mai** `startActivityForResult` insieme a `FLAG_ACTIVITY_NEW_TASK` (risultato "annullato" immediato → King ricompare nel chooser). Il timeout di sicurezza è di 60 s.
- Se King viene comunque scelto nel chooser per un proprio APK, `forwardToSystemInstaller` rinvia l'intent al package installer di sistema. Va fatto in `onCreate` **prima** di `clearTempFiles`, e l'istanza di rinvio non deve pulire i file in `onDestroy`.
- Aprendo un APK **dall'esterno** (file manager o "condividi") deve restare possibile **aprire con King** e caricare l'APK pronto: `.ApkHandler` è abilitato a riposo e riabilitato in `onResume`.

## Policy per versione Android

- **Android 15+ (API 35)**: nascondere lo switch Oppo/Realme/OnePlus e non mostrare il suggerimento basato sul package installer rilevato.
- **Fino ad Android 14 (API 34)**: comportamento legacy, con il suggerimento `isGooglePackageExist` visibile.

## Fix Xiaomi / MIUI / HyperOS (riassunto)

MIUI ignora gli extra dell'intent. La correzione dell'installer quindi avviene **dopo** l'installazione, con un comando privilegiato (`set-installer` via Shizuku `UserService` o Root). Viene lanciato **reattivamente** dal polling di `packageAddedReceiver`, solo se l'app non è già `isAACompatible`. Dettagli in `KingInstaller.md` §1.4.

## Stringhe multilingue

Il progetto è multilingue: **ogni nuova stringa va tradotta in tutte le lingue**.

File da aggiornare:
- `values/` (inglese, default)
- `values-it`, `values-de`, `values-es`, `values-fr`, `values-ru`, `values-hu`, `values-hi`, `values-pt`, `values-ar`, `values-zh-rCN`

Regole:
- Lascia invariati i termini tecnici: Shizuku, Root, KingInstaller, logcat.
- In francese, escludi l'apostrofo con `\'`.
