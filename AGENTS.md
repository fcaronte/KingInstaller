# AGENTS.md — Istruzioni per agenti AI su KingInstaller

Questo file vale per qualsiasi agente AI che lavora su questo repository.
Le specifiche tecniche complete stanno in **`KingInstaller.md`**. Qui ci sono solo il metodo di lavoro, le regole sulla memoria di progetto e le invarianti da non rompere.

## File di riferimento

| File | Scopo | Quando aggiornarlo |
|---|---|---|
| `KingInstaller.md` | Specifiche tecniche, architettura, fix e ragionamenti | Quando cambi comportamento, architettura o aggiungi un fix |
| `PROJECT_MEMORY.md` | Memoria di progetto recente (versioni e cambiamenti) | A ogni release o fix rilevante |
| `PROJECT_MEMORY_ARCHIVE.md` | Storico delle versioni più vecchie | Solo quando `PROJECT_MEMORY.md` supera il limite |
| `CLAUDE.md` | Linee guida per Claude Code | Raramente |

## Workflow (sempre)

- **Un commit per ogni fix diverso.** Niente commit "misti": ogni correzione o feature logicamente distinta ha il suo commit, con messaggio chiaro in italiano.
- **Non committare né pushare** se l'utente non lo chiede esplicitamente.
- **Se sei sul branch principale (`master`)**, valuta prima di lavorare su un branch dedicato quando la modifica è non banale.
- **Compila prima di committare:**
  - `./gradlew :app:compileDebugKotlin --offline` deve uscire con codice 0.
  - Per modifiche alle stringhe, valida anche `./gradlew :app:processDebugResources --offline`.
- **Rispondi e commenta il codice in italiano.**
- **Non versionare file locali.** `local.properties` (percorso SDK della macchina) è nel `.gitignore`: non va mai aggiunto al repo. Su una macchina nuova basta impostare `ANDROID_HOME` oppure lasciare che Android Studio lo generi.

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
- Durante "Installa con King", l'alias `.ApkHandler` è **disabilitato**, così King non compare nel chooser dell'installer di sistema. Gestito da `updateComponentStates(installing)`.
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
