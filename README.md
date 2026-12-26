<a id="kinginstaller-english"></a>

# KingInstaller: install apps "as Google Play Store"

🇮🇹 [Vai alla versione italiana](#kinginstaller-italiano)

**[⬇️ Download the latest release (APK)](https://github.com/fcaronte/KingInstaller/releases/latest)** · **[❓ FAQ](FAQ.md)**

## Overview

KingInstaller installs APK files in a way that makes the system (and Android Auto) believe the app comes straight from the official Google Play Store. This helps work around the app visibility restrictions of Android Auto: it is the tool I use to install [CarWeb](https://github.com/fcaronte/CarWeb) and other apps that are not on the Play Store.

It works in three steps, from the simplest to the most powerful: the classic method, the Shizuku trick, the Root method (see "Compatibility and recommended workflow" below).

## Main features

* **Install "as Play Store":** KingInstaller passes the stock system package installer the two flags that matter (`Installed by: Play Store` and "not from an unknown source"), so Android Auto shows the app.
* **FAQ and CarWeb in the ⋮ menu (new in 2.6.4):** "Open FAQ" opens the frequently asked questions; "Try CarWeb (direct mode)" is for phones where no method works (for example without the Google package installer), because CarWeb in direct mode needs no installer.
* **No more picking KingInstaller by mistake (new in 2.6.3):** KingInstaller opens the system package installer directly, so no chooser gets in the way (Oppo mode excepted), and other apps such as Morphe can always hand APKs to it.
* **Direct in-app update (new in 2.6.3: the installation starts right away):** the update APK is downloaded inside the app and the system installer opens as soon as it ends.
* **Clearer Shizuku permission handling (2.6.2):** guided messages when Shizuku is not running, is outdated, or the permission was denied.
* **Hybrid installation:** direct intents, Shizuku remote `UserService` (**Shizuku-Next**, **Standard Shizuku**, **ShizukuPlus** and **Plus Drop-In**) and Root.
* **Smart workflow:** the classic method is suggested first, then Shizuku, then Root when needed.
* **Split APKs (.xapk, .apks, .apkm):** extracts, selects and installs multi-part bundles and OBB expansion files. *Note: this is a convenience installer. Split apps **cannot** be made visible in Android Auto, because a multi-APK bundle can't get the Play Store "Requested by" install source.*
* **Smart split selection:** pre-selects the right CPU architecture (ABI), screen density (all DPI splits, such as `mdpi`) and system language (`it`, `en`), and deselects the useless languages. One tap on "Select all / Deselect all".
* **App list reinstaller:** reinstall single and split apps from the in-app package checker list.
* **App diagnostic checker:** shows how the system sees an installed app (`Installed by` and `Requested by`).
* **Diagnostic log:** share a full report (device, ROM, install source, logcat) or let the app save a copy in the public `Downloads` folder. Tap the status box to copy it.
* **Android Auto shortcuts:** a button to jump to Android Auto settings, and a menu entry for XLauncher (an Xposed/LSPosed module that unlocks every Android Auto app), suggested when even Root cannot make an app visible.
* **Material Design 3** interface in **11 languages**, following the system language.

## Compatibility and recommended workflow

To get the best results on different phones and Android versions, go step by step.

### Step 1: the classic method (try it first)

* **How:** select your APK and tap **Install**, with no switch turned on.
* On many stock phones and custom ROMs (especially Android 10 to 16) the system installer honors the flags by itself. Always try this first.

### Step 2: the Shizuku trick (if step 1 fails)

* **When:** if the classic installation does not mark the app as coming from the Play Store, or Android Auto rejects it.
* **Recommended Shizuku:** **[Shizuku-Next](https://github.com/rushiranpise/Shizuku-Next)** by [rushiranpise](https://github.com/rushiranpise): it makes daily use easier because it can **start by itself even without Wi-Fi**.
* **How:** start Shizuku-Next (or another compatible one: Standard, ShizukuPlus, Plus Drop-In), turn on the **Shizuku Trick** switch in KingInstaller and try again.
* **Where it works:** Pixel (Android 17 too), Honor, Realme, RedMagic, Xiaomi / POCO / Redmi (MIUI / HyperOS) and many others.
* **Xiaomi / POCO / Redmi (MIUI / HyperOS):** confirmed working (for example POCO F6 on Android 16). You **MUST turn on these two options in Developer options**, as the Shizuku app itself suggests: **Install via USB** and **USB debugging (Security settings)**.

### Step 3: the Root method (last resort)

* **When:** if both the classic method and Shizuku fail because of heavy vendor restrictions.
* **How:** turn on the **Root Trick** switch and install. KingInstaller uses `su` to start the system package installer **as a privileged shell**, so the Play Store is recorded as the installer *and* the Package Installer stays the initiator.

## Android Auto rules and insights

Based on a lot of real-world testing:

* **The golden rule and KingInstaller's 2 forced options.** For an app to appear and work in Android Auto (even when it does not meet Google's Play Store criteria):
  * The 2 forced extras are **not enough** alone: the system's **`Requested by` (initiatingPackageName)** must be the **stock Package Installer** (or the Play Store) and **never** the shell (`com.android.shell`).
  * That is why KingInstaller **always goes through the stock system package installer** (the confirmation window on screen), and never installs silently or directly from a shell (for example `pm install`): that would register `Requested by: com.android.shell` and Android Auto would reject the app.
  * The two options passed to the stock installer are:
    1. `Intent.EXTRA_INSTALLER_PACKAGE_NAME` = `com.android.vending` (`Installed by`: Google Play Store).
    2. `Intent.EXTRA_NOT_UNKNOWN_SOURCE` = `true` (the package does not come from an unknown source).
* **Where the classic method works best (Samsung A16 / A17, Pixel A16):** on **Samsung with Android 16 and 17 (One UI)** and **Pixel with Android 16** the system installer honors both flags: `Requested by: Package Installer` and `Installed by: Play Store`.
* **Where Shizuku excels (A15, A16, A17) and why it fails on Samsung:** on almost all phones with Android 15, 16 and 17 (Pixel, Xiaomi / POCO / Redmi with HyperOS / MIUI, Honor, OnePlus, Realme, Motorola...) Shizuku works well, because the ADB shell (UID 2000) has the rights (`INSTALL_PACKAGES`) to enforce the flags. **On Samsung it fails:** One UI (Knox and `SecPackageInstaller`) strips or ignores the extras when the intent comes from the shell UID. On Samsung A16 / A17 use the **classic method**.
* **The anomaly on Android 13:** on stock Android 13 with the Google Package Installer, starting the installer as shell (UID 2000) makes `InstallStart` check `REQUEST_INSTALL_PACKAGES`; the shell does not declare it, so it ends at once (`Requesting uid 2000 needs to declare permission...`) and "tapping Install does nothing". On some A13 builds with the March 2023 patch (CVE-2023-21017, bug `A-236687884`) the classic method may also lose the Play Store flag. When both are limited, the **Root method** is the way out.

## Support the project

If KingInstaller helped you, you can buy me a coffee:
* **[Donate via PayPal](https://www.paypal.com/paypalme/FCaronte/4)**
* **[Buy Me a Coffee](http://buymeacoffee.com/fcaronte)**

## Credits

* [Shizuku](https://github.com/RikkaApps/Shizuku) and its forks, in particular **[Shizuku-Next](https://github.com/rushiranpise/Shizuku-Next)** by rushiranpise, recommended for its start without Wi-Fi.
* KingInstaller is listed in [awesome-shizuku](https://github.com/timschneeb/awesome-shizuku).

KingInstaller is not affiliated with or endorsed by Google. Android Auto and Google Play are trademarks of Google LLC.

## License

This project is licensed under the **GNU General Public License v3.0**: see the [LICENSE](LICENSE) file.

---

<a id="kinginstaller-italiano"></a>

# KingInstaller: installa le app «come Google Play Store»

🇬🇧 [Go to the English version](#kinginstaller-english)

**[⬇️ Scarica l'ultima versione (APK)](https://github.com/fcaronte/KingInstaller/releases/latest)** · **[❓ Domande frequenti](FAQ.md#domande-frequenti)**

## Panoramica

KingInstaller installa i file APK in modo da far credere al sistema (e ad Android Auto) che l'app arrivi direttamente dal Google Play Store ufficiale. Serve ad aggirare le restrizioni sulla visibilità delle app di Android Auto: è lo strumento che uso per installare [CarWeb](https://github.com/fcaronte/CarWeb) e altre app che non sono sul Play Store.

Si procede in tre passi, dal più semplice al più potente: il metodo classico, il trucco Shizuku, il metodo Root (vedi «Compatibilità e flusso consigliato» sotto).

## Funzioni principali

* **Installa «come Play Store»:** KingInstaller passa all'installer di sistema le due opzioni che contano (`Installed by: Play Store` e «non da origine sconosciuta»), così Android Auto mostra l'app.
* **FAQ e CarWeb nel menu ⋮ (novità della 2.6.4):** «Apri FAQ» apre le domande frequenti; «Prova CarWeb (modalità diretta)» serve sui telefoni dove non funziona nessun metodo (per esempio senza il gestore pacchetti di Google), perché CarWeb in modalità diretta non usa nessun installer.
* **Basta scegliere KingInstaller per sbaglio (novità della 2.6.3):** KingInstaller apre direttamente l'installer di sistema, senza menù di scelta di mezzo (salvo in modalità Oppo), e le altre app, come Morphe, possono sempre passargli gli APK.
* **Aggiornamento diretto nell'app (novità della 2.6.3: l'installazione parte subito):** l'APK di aggiornamento si scarica dentro l'app e, finito il download, si apre l'installer di sistema.
* **Permesso Shizuku più chiaro (2.6.2):** messaggi guidati se Shizuku non è avviato, è obsoleto o il permesso è stato negato.
* **Installazione ibrida:** intent diretti, `UserService` remoto di Shizuku (**Shizuku-Next**, **Shizuku Standard**, **ShizukuPlus** e **Plus Drop-In**) e Root.
* **Flusso intelligente:** prima si consiglia il metodo classico, poi Shizuku, poi Root se serve.
* **File split (.xapk, .apks, .apkm):** estrae, seleziona e installa pacchetti multi-parte e file di espansione OBB. *Nota: è un installer di comodità. Le app split **non** possono essere rese visibili in Android Auto, perché un bundle multi-APK non può ottenere l'origine d'installazione «Requested by» del Play Store.*
* **Selezione intelligente degli split:** pre-seleziona l'architettura CPU giusta (ABI), la densità dello schermo (tutti gli split DPI, come `mdpi`) e la lingua di sistema (`it`, `en`), deselezionando le lingue inutili. Un tocco su «Seleziona tutto / Deseleziona tutto».
* **Reinstallazione dalla lista app:** reinstalla app singole o split dalla schermata di verifica dei pacchetti.
* **Diagnostica app integrata:** mostra come il sistema vede un'app installata (`Installed by` e `Requested by`).
* **Registro diagnostico:** condividi un report completo (dispositivo, ROM, origine d'installazione, logcat) o fai salvare una copia nella cartella pubblica `Download`. Tocca il riquadro di stato per copiarlo.
* **Scorciatoie per Android Auto:** un pulsante per aprire le impostazioni di Android Auto e una voce di menù per XLauncher (un modulo Xposed/LSPosed che sblocca tutte le app di Android Auto), consigliato quando nemmeno Root riesce a rendere visibile un'app.
* Interfaccia **Material Design 3** in **11 lingue**, che segue la lingua del sistema.

## Compatibilità e flusso consigliato

Per ottenere i risultati migliori su telefoni e versioni di Android diversi, procedi un passo alla volta.

### Passo 1: il metodo classico (provalo per primo)

* **Come:** seleziona l'APK e tocca **Installa**, senza attivare nessun interruttore.
* Su molti telefoni stock e custom ROM (soprattutto Android 10–16) l'installer di sistema rispetta le opzioni da solo. Prova sempre prima questo.

### Passo 2: il trucco Shizuku (se il passo 1 fallisce)

* **Quando:** se l'installazione classica non segna l'app come proveniente dal Play Store, o Android Auto la rifiuta.
* **Shizuku consigliato:** **[Shizuku-Next](https://github.com/rushiranpise/Shizuku-Next)** di [rushiranpise](https://github.com/rushiranpise): rende l'uso di ogni giorno più facile perché può **partire da solo anche senza Wi-Fi**.
* **Come:** avvia Shizuku-Next (o un'altra versione compatibile: Standard, ShizukuPlus, Plus Drop-In), attiva l'interruttore **Shizuku** in KingInstaller e riprova.
* **Dove funziona:** Pixel (anche Android 17), Honor, Realme, RedMagic, Xiaomi / POCO / Redmi (MIUI / HyperOS) e molti altri.
* **Xiaomi / POCO / Redmi (MIUI / HyperOS):** confermato funzionante (per esempio POCO F6 con Android 16). **DEVI attivare queste due opzioni nelle Opzioni sviluppatore**, come suggerisce anche l'app Shizuku: **Installa tramite USB** e **Debug USB (Impostazioni di sicurezza)**.

### Passo 3: il metodo Root (ultima risorsa)

* **Quando:** se sia il metodo classico sia Shizuku falliscono per forti restrizioni del produttore.
* **Come:** attiva l'interruttore **Root** e installa. KingInstaller usa `su` per avviare l'installer di sistema **come shell privilegiata**, così il Play Store risulta l'installer *e* il Package Installer resta l'iniziatore.

## Regole e consigli per Android Auto

Basato su molti test reali:

* **La regola d'oro e le 2 opzioni forzate di KingInstaller.** Perché un'app compaia e funzioni in Android Auto (anche se non rispetta i criteri del Play Store di Google):
  * Le 2 opzioni forzate **da sole non bastano**: il campo **`Requested by` (initiatingPackageName)** deve essere il **Package Installer di sistema** (o il Play Store) e **mai** la shell (`com.android.shell`).
  * Per questo KingInstaller **passa sempre dall'installer di sistema** (la finestra di conferma a schermo) e non installa mai in silenzio né direttamente da una shell (per esempio `pm install`): risulterebbe `Requested by: com.android.shell` e Android Auto rifiuterebbe l'app.
  * Le due opzioni passate all'installer di sistema sono:
    1. `Intent.EXTRA_INSTALLER_PACKAGE_NAME` = `com.android.vending` (`Installed by`: Google Play Store).
    2. `Intent.EXTRA_NOT_UNKNOWN_SOURCE` = `true` (il pacchetto non viene da un'origine sconosciuta).
* **Dove il metodo classico funziona meglio (Samsung A16 / A17, Pixel A16):** su **Samsung con Android 16 e 17 (One UI)** e **Pixel con Android 16** l'installer di sistema rispetta entrambe le opzioni: `Requested by: Package Installer` e `Installed by: Play Store`.
* **Dove Shizuku eccelle (A15, A16, A17) e perché fallisce sui Samsung:** su quasi tutti i telefoni con Android 15, 16 e 17 (Pixel, Xiaomi / POCO / Redmi con HyperOS / MIUI, Honor, OnePlus, Realme, Motorola...) Shizuku funziona bene, perché la shell ADB (UID 2000) ha i permessi (`INSTALL_PACKAGES`) per imporre le opzioni. **Sui Samsung fallisce:** One UI (Knox e `SecPackageInstaller`) toglie o ignora gli extra quando l'intent arriva dall'UID shell. Sui Samsung con A16 / A17 usa il **metodo classico**.
* **Il caso anomalo di Android 13:** su Android 13 stock con il Package Installer di Google, avviare l'installer come shell (UID 2000) fa controllare a `InstallStart` il permesso `REQUEST_INSTALL_PACKAGES`; la shell non lo dichiara, quindi termina subito (`Requesting uid 2000 needs to declare permission...`) e «tocco Installa e non succede niente». Su alcune build A13 con la patch di marzo 2023 (CVE-2023-21017, bug `A-236687884`) anche il metodo classico può perdere l'opzione del Play Store. Quando entrambi sono limitati, la via d'uscita è il **metodo Root**.

## Supporta il progetto

Se KingInstaller ti è stato utile, puoi offrirmi un caffè:
* **[Dona via PayPal](https://www.paypal.com/paypalme/FCaronte/4)**
* **[Offrimi un caffè (Buy Me a Coffee)](http://buymeacoffee.com/fcaronte)**

## Crediti

* [Shizuku](https://github.com/RikkaApps/Shizuku) e i suoi fork, in particolare **[Shizuku-Next](https://github.com/rushiranpise/Shizuku-Next)** di rushiranpise, consigliato per l'avvio senza Wi-Fi.
* KingInstaller è nella lista [awesome-shizuku](https://github.com/timschneeb/awesome-shizuku).

KingInstaller non è affiliato né approvato da Google. Android Auto e Google Play sono marchi di Google LLC.

## Licenza

Questo progetto è sotto la **GNU General Public License v3.0**: vedi il file [LICENSE](LICENSE).
