# Project Memory - KingInstaller

## Stato attuale

- Ultima versione documentata: **2.6.4**. Le modifiche storiche complete sono in `PROJECT_MEMORY_ARCHIVE.md`.
- Il progetto installa APK e bundle XAPK/APKS/APKM, supporta Classic/Shizuku/Root, aggiornamento in-app, log diagnostici e collegamento FAQ/XLauncher secondo la documentazione corrente.
- Prima di ogni commit eseguire `./gradlew :app:compileDebugKotlin --offline`; per modifiche alle risorse anche `:app:processDebugResources --offline`.

## TODO aperti

- Nessun TODO di prodotto esplicitamente aperto nella memoria corrente; verificare `KingInstaller.md` prima di introdurre nuove modifiche.
- Aggiornare `README.md`, `FAQ.md` e `KingInstaller.md` quando cambia il comportamento o una domanda degli utenti diventa ricorrente.

## Decisioni e divieti ancora validi

- Non committare né pushare senza richiesta esplicita. Il remoto predefinito è `gitea`; GitHub solo con autorizzazione esplicita.
- Package name, namespace e firma restano invariati (`com.example.kinginstaller`).
- Shizuku usa sempre `UserService` con Binder IPC/AIDL; mai `Shizuku.newProcess()` o API remote deprecate.
- `installingPackageName` deve essere `com.android.vending`; `initiatingPackageName` non deve essere `com.android.shell`.
- `.OppoTrick` è visibile solo in installazione Oppo; `.ApkHandler` resta disponibile per APK aperti dall’esterno e non va disabilitato durante l’installazione diretta del sistema.
- Usare `startActivity`, non `startActivityForResult` insieme a `FLAG_ACTIVITY_NEW_TASK`; il timeout di sicurezza è 60 s. Il rinvio al package installer va fatto prima di `clearTempFiles` e non deve pulire i file in `onDestroy`.
- Android 15+ nasconde lo switch Oppo/Realme/OnePlus e il suggerimento del package installer; fino ad Android 14 resta il comportamento legacy.
- Su Xiaomi/MIUI/HyperOS la correzione dell’installer è post-installazione tramite comando privilegiato (`set-installer`) e polling reattivo, solo se necessario.
- Ogni nuova stringa va tradotta nelle 11 lingue supportate; lasciare invariati i termini tecnici.

## Dove sono finiti i contenuti precedenti

- Storico integrale delle versioni e dei fix: `PROJECT_MEMORY_ARCHIVE.md`.
- Specifiche tecniche e ragionamenti: `KingInstaller.md`.
