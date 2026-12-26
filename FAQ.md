# KingInstaller: FAQ / Domande frequenti

🇮🇹 [Vai alle domande in italiano](#domande-frequenti)

## Frequently asked questions

**Do I need Shizuku or Root?**
No. Try the **classic method** first (no switch turned on): on Samsung and Pixel it is usually enough. [Shizuku](https://shizuku.rikka.app) (best with [Shizuku-Next](https://github.com/rushiranpise/Shizuku-Next), which can start without Wi-Fi) is for the phones where the classic method fails; Root is the last resort.

**Which method should I use on my phone?**
Go in this order and stop at the first one that works:
1. **Classic** (no switch). Works on Samsung with Android 16 and 17 and on Pixel with Android 16, and on many other phones.
2. **Shizuku** (switch on, Shizuku running). Works on almost all phones with Android 15, 16 and 17 (Pixel, Xiaomi / POCO / Redmi, Honor, OnePlus, Realme, Motorola...). **Not on Samsung**: One UI ignores the flags when they come from the shell.
3. **Root** (switch on). For the phones where both fail, such as some Android 13 builds.
Then keep using the method that worked, for every update.

**The app is installed, but the car does not show it.**
Check first with the built-in diagnostic: the app must say `Installed by: Play Store` and `Requested by: Package Installer`. If so, Android Auto hides apps that are not from the Play Store until you turn on **"Unknown sources"** in its own developer settings (a different thing from Android's "install unknown apps", and needed in every case):
1. Open **Android Auto** settings on the phone (Settings > Connected devices > Connection preferences > Android Auto, or search "Android Auto" in Settings). KingInstaller has a shortcut button for it.
2. Scroll down and tap **Version** about **ten times**, until a message says you are now a developer.
3. Tap the three dots at the top right and choose **Developer settings**.
4. Turn on **Unknown sources**.
5. Disconnect and reconnect the phone to the car (or restart Android Auto). If the app is still missing, check that it is not hidden in Android Auto's "Customize launcher".

**What do "Installed by" and "Requested by" mean?**
They are two different fields Android records for every app. **Installed by** must be the Play Store (`com.android.vending`); **Requested by** must be the system Package Installer (or the Play Store) and **never** the shell (`com.android.shell`). Android Auto rejects the app if either is wrong. The built-in diagnostic shows both.

**Why does the system confirmation window always appear? Can't it install silently?**
No, on purpose. A silent install from a shell (for example `pm install`) records `Requested by: com.android.shell`, and Android Auto then rejects the app. KingInstaller always goes through the system Package Installer, so you have to confirm there.

**On my Samsung, Shizuku does not work.**
It is expected: Samsung One UI (Knox and `SecPackageInstaller`) strips or ignores the flags when the install comes from the shell. On Samsung with Android 16 and 17 use the **classic method**.

**On Xiaomi / POCO / Redmi nothing works, or Shizuku fails.**
Turn on these two options in Developer options: **Install via USB** and **USB debugging (Security settings)**. Then start Shizuku again and try. To open Developer options: Settings > About phone, then tap **OS version** (or **MIUI version**) seven times.

**On Android 13, tapping Install with Shizuku does nothing.**
On stock Android 13 the system installer refuses to start when it is launched from the shell (it needs a permission the shell does not have), so nothing opens. On some Android 13 builds with the March 2023 patch the classic method also loses the Play Store flag. Use the **Root method** there.

**Can I make an .xapk / .apks / .apkm app visible in Android Auto?**
No. KingInstaller installs them (with the right CPU, density and languages pre-selected), but a bundle of several APKs cannot get the Play Store "Requested by" source, so Android Auto will not show it.

**KingInstaller appears in the "Open with" list during an installation, or another app (for example Morphe) cannot open it.**
Update to **2.6.3** or later: KingInstaller now opens the system installer directly, so no chooser appears and other apps can always hand APKs to it.

**No method works on my phone (for example a Vivo, or a phone without the Google package installer).**
KingInstaller relies on the system installer of Google; some phones do not have it and none of the three methods can work there. In that case, if what you want is to use web pages or apps on the car screen, try [CarWeb](https://github.com/fcaronte/CarWeb/releases/latest) in **direct mode**: it does not use KingInstaller or the Android Auto "unlocking", because it takes the place of Android Auto and talks to the car itself. The menu ⋮ of KingInstaller has a "Try CarWeb" entry that opens its page.

**How do I update KingInstaller?**
The app checks for updates by itself: it downloads the new APK inside the app and the installation starts right away. You can also take it from the [releases page](https://github.com/fcaronte/KingInstaller/releases/latest).

**How do I report a problem?**
Open an [issue](https://github.com/fcaronte/KingInstaller/issues) and attach the diagnostic log (share it from the app, or take the copy saved in the `Downloads` folder). It contains the device, the ROM, the install source and the logcat: have a look before posting it in public.

---

## Domande frequenti

**Servono Shizuku o Root?**
No. Prova prima il **metodo classico** (nessun interruttore acceso): su Samsung e Pixel di solito basta. [Shizuku](https://shizuku.rikka.app) (meglio con [Shizuku-Next](https://github.com/rushiranpise/Shizuku-Next), che può partire senza Wi-Fi) serve sui telefoni dove il classico fallisce; Root è l'ultima risorsa.

**Quale metodo devo usare sul mio telefono?**
Vai in quest'ordine e fermati al primo che funziona:
1. **Classico** (nessun interruttore). Funziona sui Samsung con Android 16 e 17, sui Pixel con Android 16 e su molti altri telefoni.
2. **Shizuku** (interruttore acceso, Shizuku in esecuzione). Funziona su quasi tutti i telefoni con Android 15, 16 e 17 (Pixel, Xiaomi / POCO / Redmi, Honor, OnePlus, Realme, Motorola...). **Non sui Samsung**: One UI ignora le opzioni quando arrivano dalla shell.
3. **Root** (interruttore acceso). Per i telefoni dove falliscono entrambi, come alcune build di Android 13.
Poi continua a usare il metodo che ha funzionato, a ogni aggiornamento.

**L'app è installata, ma l'auto non la mostra.**
Controlla prima con la diagnostica integrata: l'app deve risultare `Installed by: Play Store` e `Requested by: Package Installer`. Se è così, Android Auto nasconde le app che non vengono dal Play Store finché non attivi **«Origini sconosciute»** nelle sue impostazioni sviluppatore (è una cosa diversa dall'«installa app sconosciute» di Android, e serve in ogni caso):
1. Apri le impostazioni di **Android Auto** sul telefono (Impostazioni > Dispositivi connessi > Preferenze di connessione > Android Auto, oppure cerca «Android Auto» nelle Impostazioni). In KingInstaller c'è il pulsante di scorciatoia.
2. Scorri in fondo e tocca **Versione** circa **dieci volte**, finché un messaggio dice che ora sei uno sviluppatore.
3. Tocca i tre puntini in alto a destra e scegli **Impostazioni sviluppatore**.
4. Attiva **Origini sconosciute**.
5. Scollega e ricollega il telefono all'auto (o riavvia Android Auto). Se l'app manca ancora, controlla che non sia nascosta in «Personalizza l'elenco app» di Android Auto.

**Cosa vogliono dire «Installed by» e «Requested by»?**
Sono due campi diversi che Android registra per ogni app. **Installed by** deve essere il Play Store (`com.android.vending`); **Requested by** deve essere il Package Installer di sistema (o il Play Store) e **mai** la shell (`com.android.shell`). Se uno dei due è sbagliato, Android Auto rifiuta l'app. La diagnostica integrata li mostra entrambi.

**Perché compare sempre la finestra di conferma del sistema? Non si può installare in silenzio?**
No, ed è voluto. Un'installazione silenziosa da una shell (per esempio `pm install`) registra `Requested by: com.android.shell`, e Android Auto rifiuta l'app. KingInstaller passa sempre dal Package Installer di sistema, quindi devi confermare lì.

**Sul mio Samsung Shizuku non funziona.**
È normale: Samsung One UI (Knox e `SecPackageInstaller`) toglie o ignora le opzioni quando l'installazione arriva dalla shell. Sui Samsung con Android 16 e 17 usa il **metodo classico**.

**Su Xiaomi / POCO / Redmi non funziona niente, o Shizuku fallisce.**
Attiva queste due opzioni nelle Opzioni sviluppatore: **Installa tramite USB** e **Debug USB (Impostazioni di sicurezza)**. Poi riavvia Shizuku e riprova. Per aprire le Opzioni sviluppatore: Impostazioni > Informazioni sul telefono, poi tocca sette volte **Versione OS** (o **Versione MIUI**).

**Su Android 13, toccando Installa con Shizuku non succede niente.**
Su Android 13 stock l'installer di sistema rifiuta di avviarsi se è lanciato dalla shell (serve un permesso che la shell non ha), quindi non si apre niente. Su alcune build di Android 13 con la patch di marzo 2023 anche il metodo classico perde l'opzione del Play Store. Lì usa il **metodo Root**.

**Posso rendere visibile in Android Auto un'app .xapk / .apks / .apkm?**
No. KingInstaller le installa (con CPU, densità e lingue giuste già selezionate), ma un pacchetto di più APK non può ottenere l'origine «Requested by» del Play Store, quindi Android Auto non la mostra.

**KingInstaller compare nell'elenco «Apri con» durante un'installazione, o un'altra app (per esempio Morphe) non riesce ad aprirlo.**
Aggiorna alla **2.6.3** o successiva: KingInstaller ora apre direttamente l'installer di sistema, quindi non compare nessun menù di scelta e le altre app possono sempre passargli gli APK.

**Sul mio telefono non funziona nessun metodo (per esempio un Vivo, o un telefono senza il gestore pacchetti di Google).**
KingInstaller si appoggia all'installer di sistema di Google; alcuni telefoni non ce l'hanno e lì nessuno dei tre metodi può funzionare. In quel caso, se ti serve usare pagine web o app sullo schermo dell'auto, prova [CarWeb](https://github.com/fcaronte/CarWeb/releases/latest) in **modalità diretta**: non usa KingInstaller né lo «sblocco» di Android Auto, perché prende il posto di Android Auto e parla da solo con l'auto. Nel menu ⋮ di KingInstaller c'è la voce «Prova CarWeb» che ne apre la pagina.

**Come aggiorno KingInstaller?**
L'app controlla da sola gli aggiornamenti: scarica il nuovo APK dentro l'app e l'installazione parte subito. Puoi anche prenderlo dalla [pagina delle release](https://github.com/fcaronte/KingInstaller/releases/latest).

**Come segnalo un problema?**
Apri una [issue](https://github.com/fcaronte/KingInstaller/issues) e allega il registro diagnostico (condividilo dall'app, oppure prendi la copia salvata nella cartella `Download`). Contiene dispositivo, ROM, origine d'installazione e logcat: dagli un'occhiata prima di pubblicarlo.
