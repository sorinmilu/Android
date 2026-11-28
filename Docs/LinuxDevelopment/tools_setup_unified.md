# Dezvoltare Android pe platforma Linux, fara Android Studio

Varianta aceasta foloseste [Android CLI](https://developer.android.com/tools/agents/android-cli/download), comanda `android`. Ea inlocuieste descarcarea arhivei Command-Line Tools si utilitarele `sdkmanager` si `avdmanager`.

Pachetele SDK se instaleaza cu `android sdk`. Dispozitivele virtuale se creeaza si se pornesc cu `android emulator`. `adb` ramane comanda din pachetul `platform-tools`.

<!-- TOC -->

- [Dezvoltare Android pe platforma Linux, fara Android Studio](#dezvoltare-android-pe-platforma-linux-fara-android-studio)
- [Instalarea Java Development Kit](#instalarea-java-development-kit)
- [Instalarea Android CLI](#instalarea-android-cli)
  - [Instalare locala](#instalare-locala)
  - [Verificati instalarea](#verificati-instalarea)
  - [Calea catre SDK si PATH](#calea-catre-sdk-si-path)
- [Instalati pachetele esentiale ale SDK-ului](#instalati-pachetele-esentiale-ale-sdk-ului)
  - [Care sunt restul instrumentelor](#care-sunt-restul-instrumentelor)
  - [Versiuni Android](#versiuni-android)
  - [Instalarea propriu-zisa](#instalarea-propriu-zisa)
  - [Adaugati calea catre emulator in PATH](#adaugati-calea-catre-emulator-in-path)
- [Instalarea Gradle](#instalarea-gradle)
- [Acces la KVM](#acces-la-kvm)
- [Initializarea emulatorului](#initializarea-emulatorului)
- [Acces telefon hardware](#acces-telefon-hardware)
  - [Pregatirea dispozitivului](#pregatirea-dispozitivului)
    - [Activarea optiunilor de dezvoltare](#activarea-optiunilor-de-dezvoltare)
    - [Cateva comenzi adb](#cateva-comenzi-adb)
    - [adb shell pm list packages](#adb-shell-pm-list-packages)
    - [adb logcat](#adb-logcat)
    - [screenshot](#screenshot)
    - [screen recording](#screen-recording)
    - [adb shell getprop](#adb-shell-getprop)
    - [adb shell settings put](#adb-shell-settings-put)
    - [Alte comenzi](#alte-comenzi)
- [Scrcpy](#scrcpy)
  - [Instalare](#instalare)
  - [Utilizare](#utilizare)

<!-- /TOC -->

# Instalarea Java Development Kit

Pe versiuni recente de Linux puteti instala pachetul disponibil in distributie (OpenJDK). Android CLI este un binar nativ, dar Gradle si construirea aplicatiilor au in continuare nevoie de un JDK.

Ubuntu sau derivatele acestuia:

```bash
sudo apt update
sudo apt upgrade
sudo apt install default-jdk
```

Verificati disponibilitatea comenzilor `java` si `javac`:

```bash
java -version
javac -version
```

# Instalarea Android CLI

Documentatia si linkurile de descarcare sunt la:

https://developer.android.com/tools/agents/android-cli/download

Instalarea locala nu cere `sudo`. Scriptul descarca binarul `android` si il pune in `PATH` pentru utilizatorul curent (de obicei `~/.local/bin`).

## Instalare locala

Pe un PC Linux x86-64:

```bash
curl -fsSL https://dl.google.com/android/cli/latest/linux_x86_64/install.sh | bash
```

Pe Linux ARM64:

```bash
curl -fsSL https://dl.google.com/android/cli/latest/linux_arm64/install.sh | bash
```

Daca `android` nu este gasit imediat dupa instalare, deschideti un terminal nou sau reincarcati profilul:

```bash
source ~/.bashrc
```

Pentru instalare globala, aceeasi pagina ofera `install_root.sh`. Varianta aceea scrie in directoare de sistem si cere `sudo`. Pentru lucrul la curs este suficienta instalarea locala.

## Verificati instalarea

```bash
android --version
android info
```

`android info` afiseaza versiunea CLI si calea SDK-ului pe care o foloseste comanda. Calea SDK, singura, se obtine cu:

```bash
android info sdk
```

Pe Linux, locatia implicita este `$HOME/Android/Sdk`.

## Calea catre SDK si PATH

`ANDROID_HOME` este variabila pe care o citesc Gradle, `adb` si emulatorul. `ANDROID_SDK_ROOT` este varianta veche; folositi `ANDROID_HOME`.

Editati `~/.bashrc`:

```bash
nano ~/.bashrc
```

Adaugati la final, aliniat cu ce a afisat `android info sdk`:

```bash
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools
export PATH=$PATH:$ANDROID_HOME/emulator
```

Salvati si inchideti (`Ctrl+X`, apoi `Y`, apoi Enter in nano), apoi:

```bash
source ~/.bashrc
```

`platform-tools` si `emulator` inca nu exista pe disc. Apar dupa instalarea pachetelor din sectiunea urmatoare. Daca doriti un SDK in alt director, pastrati aceeasi cale si in `~/.androidrc`:

```bash
echo '--sdk='"$HOME/Android/Sdk" >> ~/.androidrc
```

O singura comanda poate primi alta cale, fara sa schimbe configuratia permanenta:

```bash
android --sdk=$HOME/Android/Sdk info
```

# Instalati pachetele esentiale ale SDK-ului

## Care sunt restul instrumentelor

Pentru dezvoltarea aplicatiilor Android sunt necesare mai multe tipuri de componente: biblioteci, platforme, imagini de sistem. Lista lor, impreuna cu versiunile, se vede cu:

```bash
android sdk list --all
```

Puteti filtra dupa un tipar. Exemple:

```bash
android sdk list --all "platforms/*"
android sdk list --all "build-tools/*"
android sdk list --all "system-images/*"
```

`android sdk list`, fara `--all`, arata doar ce este deja instalat. `--all-versions` arata toate versiunile unui pachet, nu doar pe cea mai noua.

Caile pachetelor folosesc `/`. Exemplu: `platforms/android-36`, `build-tools/36.0.0`. Formele vechi cu `;` (`platforms;android-36`) inca sunt acceptate.

Componentele care apar in lista:

**add-ons/addon-google_apis-google**

Contine API-urile Google necesare pentru simularea serviciilor Google Play pe dispozitivele Android. Este folosit pentru a dezvolta aplicatii care se bazeaza pe serviciile Google, cum ar fi autentificarea, notificarile push si altele.

**build-tools**

Include un set de instrumente necesare pentru a construi aplicatii Android, cum ar fi aapt (Android Asset Packaging Tool), d8/r8 si zipalign. Este esential pentru procesul de construire a aplicatiilor.

**cmake**

CMake este un sistem de automatizare a constructiilor, folosit pentru a compila aplicatiile C/C++ pe platformele Android. Este necesar pentru construirea aplicatiilor native in Android.

**cmdline-tools**

Pachetul vechi de instrumente de linie de comanda (`sdkmanager`, `avdmanager`). Gestionarea SDK-ului si a dispozitivelor virtuale se face acum cu `android sdk` si `android emulator`. Nu mai este nevoie sa descarcati si sa mutati manual acest pachet ca sa incepeti.

**emulator**

Pachetul Emulator contine emulatorul Android, care permite rularea aplicatiilor Android intr-un mediu virtualizat.

**extras**

Contine pachete suplimentare care nu sunt esentiale pentru construirea aplicatiilor, dar pot oferi functionalitati aditionale.

**ndk**

NDK (Native Development Kit) este un set de instrumente care permite dezvoltarea aplicatiilor Android folosind limbaje native, cum ar fi C si C++.

**platforms**

Contine platformele Android necesare pentru a construi aplicatii pentru diverse versiuni ale sistemului de operare. Fiecare platforma este asociata cu un nivel API. Exemplu de cale: `platforms/android-36`.

**skiaparser**

Instrument care analizeaza fisierele .skia utilizate de Android pentru gestionarea graficii.

**sources**

Sursele sistemului de operare Android, utile pentru a studia codul platformei. Exemplu: `sources/android-36`.

**system-images**

Imagini de sistem folosite pentru dispozitive virtuale Android (AVD). Includ imagini pentru diverse versiuni Android si arhitecturi (`x86_64`, `arm64-v8a` si altele).

Pentru dezvoltarea aplicatiilor Android este nevoie de cateva dintre aceste elemente:

- build-tools
- emulator
- platform-tools
- imagini de sistem
- platforme

Daca aplicatia are cod nativ (C/C++), mai sunt necesare `cmake` si `ndk`.

## Versiuni Android

Fiecare versiune de Android are unul sau mai multe niveluri API. Din punct de vedere al dezvoltarii, aplicatia se compileaza pentru un nivel API (`compileSdk`). Ca sa ruleze pe mai multe dispozitive, `minSdk` poate fi un nivel mai mic decat cel folosit la compilare.

La momentul scrierii acestui ghid, platforma stabila curenta documentata de Google este Android 16, API level 36. Android 15 este API 35, Android 14 este API 34. Lista versiunilor se actualizeaza aici:

https://developer.android.com/tools/releases/platforms

https://apilevels.com/

In comenzile de mai jos, `36` este nivelul folosit la curs. Daca `android sdk list --all "platforms/*"` arata un nivel mai nou pe care il vreti, inlocuiti `36` peste tot cu acel numar. Platforma, build-tools si imaginea de sistem trebuie sa fie din aceeasi familie de API.

## Instalarea propriu-zisa

La prima rulare, `android sdk install` afiseaza termenii licentei SDK si ii inregistreaza. Nu mai exista pasul separat `sdkmanager --licenses`.

```bash
android sdk install platform-tools emulator platforms/android-36 build-tools/36.0.0
```

Daca versiunea `build-tools/36.0.0` nu apare in lista, instalati ultima versiune 36 afisata de:

```bash
android sdk list --all "build-tools/*"
```

Apoi, de exemplu:

```bash
android sdk install build-tools/36.0.0
```

Omiterea versiunii dupa `@` instaleaza ultima versiune stabila a pachetului. `@` fixeaza o versiune anume:

```bash
android sdk install platforms/android-36
android sdk install platforms/android-36@1
```

Actualizarea pachetelor deja instalate:

```bash
android sdk update
```

Un singur pachet:

```bash
android sdk update platforms/android-36
```

Stergerea unui pachet:

```bash
android sdk remove platforms/android-34
```

## Adaugati calea catre emulator in PATH

Liniile pentru `platform-tools` si `emulator` sunt deja in sectiunea [Calea catre SDK si PATH](#calea-catre-sdk-si-path). Dupa instalarea pachetelor, reincarcati profilul si verificati:

```bash
source ~/.bashrc
adb version
emulator -version
```

# Instalarea Gradle

Gradle este sistemul de automatizare a construirii aplicatiilor. Android CLI nu il inlocuieste. Proiectele Android il folosesc pentru compilare, testare si impachetare, de obicei prin wrapper-ul `./gradlew` generat in proiect. O instalare de sistem este utila ca sa puteti rula `gradle` inainte sa existe un proiect.

## Descarcati Gradle

https://gradle.org/releases/

Alegeti varianta Binary-only. Documentatia este oricum disponibila online. In comenzile de mai jos, inlocuiti `X.Y` cu versiunea din numele arhivei descarcate (de exemplu `9.2.0` devine directorul `gradle-9.2.0`).

## Dezarhivati arhiva in /opt

Din directorul in care s-a descarcat arhiva:

```bash
sudo unzip gradle-X.Y-bin.zip -d /opt
```

## Creati un symlink de la versiune catre /opt/gradle

```bash
sudo ln -sfn /opt/gradle-X.Y /opt/gradle
```

`-sfn` inlocuieste un symlink vechi, asa ca aceeasi comanda foloseste si la o versiune noua.

## Adaugati directorul bin in PATH

In `~/.bashrc`:

```bash
export PATH=$PATH:/opt/gradle/bin
```

Apoi:

```bash
source ~/.bashrc
```

## Testati instalarea

```bash
gradle -v
```

Iesirea trebuie sa contina versiunea pe care ati despachetat-o, plus versiunea de JVM folosita la lansare.

# Acces la KVM

Emulatorul pe Linux foloseste KVM. Adaugati utilizatorul curent in grupul `kvm`, apoi delogati-va si autentificati-va din nou (un terminal nou nu este suficient):

```bash
sudo usermod -aG kvm "$USER"
```

Verificare, dupa reconectare:

```bash
groups
```

Lista trebuie sa contina `kvm`.

# Initializarea emulatorului

Imaginea de sistem se instaleaza separat. Pe un PC x86-64 cu KVM, alegeti o imagine `x86_64`, nu `arm64-v8a`.

Vedeti ce imagini exista pentru API-ul instalat:

```bash
android sdk list --all "system-images/*android-36*"
```

Instalati o imagine Google APIs pentru x86-64. Daca aceasta cale exacta lipseste din lista, folositi una afisata de comanda de mai sus, cu `google_apis` (sau `google_apis_playstore`, daca aveti nevoie de Play Store) si `x86_64`:

```bash
android sdk install system-images/android-36/google_apis/x86_64
```

Dispozitivul virtual se creeaza dintr-un profil de forma, nu dintr-un model de telefon (`pixel_7` nu mai este un argument). Profilul este un argument positional. Numele AVD-ului este numele profilului.

```bash
android emulator create --list-profiles
```

Profiluri uzuale: `small_phone`, `medium_phone`, `medium_tablet`, `small_desktop`, `medium_desktop`, `large_desktop`.

```bash
android emulator create medium_phone
```

Fara argument, aceeasi comanda creeaza profilul implicit `medium_phone`. Comanda alege singura imaginea de sistem; nu mai primeste id-ul pachetului si nu mai primeste un nume liber, cum facea `avdmanager create avd -n ... -k ...`.

Listati dispozitivele create:

```bash
android emulator list
android emulator list --long
```

Porniti emulatorul. Comanda asteapta pana cand dispozitivul a terminat boot-ul si accepta `adb`:

```bash
android emulator start medium_phone
```

Pornire fara snapshot-ul salvat (echivalentul practic al vechiului `-no-snapshot-save` / cold boot):

```bash
android emulator start --cold medium_phone
```

Fara fereastra grafica:

```bash
android emulator start --headless medium_phone
```

Oprire:

```bash
android emulator stop medium_phone
```

Stergere:

```bash
android emulator remove medium_phone
```

Daca a ramas doar fisierul `.ini`, fara directorul `.avd`:

```bash
android emulator remove --force medium_phone
```

Binarul `emulator` din `$ANDROID_HOME/emulator` poate fi apelat in continuare direct (`emulator -list-avds`, `emulator -avd medium_phone`). Pentru lucrul de zi cu zi folositi `android emulator`, care creeaza, listeaza, porneste, opreste si sterge AVD-ul.

# Acces telefon hardware

## Pregatirea dispozitivului

Pentru a putea conecta telefonul la computer in scopul operatiilor de dezvoltare sunt necesare cateva operatii de pregatire pe terminalul Android.

### Activarea optiunilor de dezvoltare

Cautati in grupul de setari pe telefon o optiune numita "About phone".

![About phone](images/device_about_phone.jpg)

In interiorul acesteia, identificati intrarea numita "Build number".

![Build number](images/device_build_number.jpg)

Apasati de 7 ori pe optiunea "Build number". Dupa cateva apasari, va aparea o atentionare care va spune ca mai aveti un anumit numar de apasari pana cand deveniti developer:

![Developer mode tapping](images/device_build_tapping.jpg)

Dupa finalizarea celor 7 apasari, apare o alta atentionare care spune ca ati devenit developer. Optiunile pentru dezvoltatori au fost activate.

![Developer mode active](images/device_developer_active.jpg)

Optiunile pentru dezvoltare sunt disponibile sub forma unui meniu suplimentar in zona de setari a telefonului:

![Developer options](images/device_developer_options.jpg)

Daca intrati in sectiunea la care duce acest meniu, veti observa in primul rand un slider care permite oprirea acestor optiuni:

![Developer options toggle](images/device_devoptions_toggle.jpg)

si apoi o serie de optiuni care trebuie activate pentru a putea accesa telefonul de pe computer. Cea mai importanta este USB debugging:

![USB debugging](images/device_usb_debugging.jpg)

La activarea acestei optiuni va aparea un dialog care solicita o confirmare. Aceasta trebuie acceptata.

![USB debugging confirmation](images/device_usb_debugging_permissions.jpg)

Alte optiuni utile in acelasi ecran (dar nu obligatorii) sunt OEM unlocking, Stay awake, Allow mock locations. O parte dintre ele sunt insotite de dialoguri de confirmare.

Dupa activarea acestor optiuni, conectati telefonul la PC folosind un cablu USB. Va aparea un nou dialog de confirmare, de aceasta data legat de PC-ul conectat:

![Allow USB debugging](images/device_allow_usb_debugging.jpg)

Confirmati aceasta conexiune, apoi verificati tipul de conexiune USB. Aceasta este de obicei disponibila dupa conectare in sectiunea de notificari:

![USB connection type](images/device_usb_connection_type_access.jpg)

De cele mai multe ori, la o conexiune noua, modul este "Charging". Modificati-l in "Transfer files" / "File transfer".

![Select USB connection type](images/device_usb_connection_type_select.jpg)

Daca conexiunea este corecta, veti observa o notificare de la sistemul de operare:

![Device ready](images/device_ready.jpg)

Dupa instalarea pachetului `platform-tools`, `adb` trebuie sa fie in `PATH`. Dispozitivul conectat apare asa:

```bash
adb devices
```

```text
List of devices attached
ZY224F8Q2G      device
```

Ocazional, dispozitivul este afisat ca neautorizat. Verificati telefonul: apare un nou dialog de confirmare.

```text
* daemon not running; starting now at tcp:5037
* daemon started successfully
List of devices attached
ZY224F8Q2G      unauthorized
```

### Cateva comenzi adb

### adb shell pm list packages

```bash
adb shell pm list packages
```

```text
package:com.android.cts.priv.ctsshim
package:com.google.android.youtube
package:com.google.android.ext.services
package:com.android.providers.telephony
package:com.android.providers.calendar
package:com.android.providers.media
...
```

### adb logcat

```bash
adb logcat
```

```text
--------- beginning of system
12-07 23:47:59.505   638   843 I SFPerfTracer:      triggers: (rate: 0:6) (8441 sw vsyncs) (0 skipped) (588:6468 vsyncs) (590:15013)
12-07 23:48:01.124  2777  2777 I chatty  : uid=1000 system_server expire 11 lines
```

### screenshot

```bash
adb shell screencap -p /sdcard/screen.jpg
adb pull /sdcard/screen.jpg
```

### screen recording

Inregistrarea ecranului se opreste automat dupa 3 minute sau poate fi oprita cu Ctrl-C.

```bash
adb shell screenrecord /sdcard/screen.mp4
adb pull /sdcard/screen.mp4
```

### adb shell getprop

Android mentine o baza de proprietati care poate fi vizualizata:

```bash
adb shell getprop
```

```text
[DEVICE_PROVISIONED]: [1]
[af.fast_track_multiplier]: [1]
[audio.deep_buffer.media]: [true]
[audio.offload.buffer.size.kb]: [64]
[audio.offload.disable]: [false]
...
```

### adb shell settings put

Valorile din aceasta baza pot fi modificate:

```bash
adb shell settings put system screen_off_timeout 60000
```

### Alte comenzi

```bash
adb shell ps
adb shell input tap 500 500
```

```bash
adb shell dumpsys battery
```

```text
Current Battery Service state:
  AC powered: false
  USB powered: true
  Wireless powered: false
  status: 5
  health: 2
  present: true
  level: 100
  scale: 100
  voltage: 4378
  temperature: 260
  technology: Li-ion
```

```bash
adb shell ifconfig wlan0
```

```text
wlan0     Link encap:UNSPEC
          inet addr:192.168.27.110  Bcast:192.168.27.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
```

```bash
adb shell ps
```

```text
USER           PID  PPID     VSZ    RSS WCHAN            ADDR S NAME
root             1     0   18232   1976 SyS_epoll_wait      0 S init
root             2     0       0      0 kthreadd            0 S [kthreadd]
```

# Scrcpy

## Instalare

Scrcpy este un utilitar open-source care afiseaza ecranul unui dispozitiv mobil pe ecranul unui PC, prin conexiunea USB debugging deja deschisa pentru dezvoltare. Cu un telefon fizic, puteti lucra in conditii similare cu un emulator.

https://scrcpy.org/

Pe Ubuntu sau derivate:

```bash
sudo apt install scrcpy
```

Daca instalati din arhiva de pe site, dezarhivati-o intr-un director oarecare. Puteti porni `scrcpy` din acel director, il puteti adauga in `PATH`, sau puteti pune un symlink pe desktop.

## Utilizare

Dupa ce conexiunea USB este stabilita si `adb devices` arata dispozitivul ca `device`:

```bash
scrcpy
```

`scrcpy --help` afiseaza toate optiunile.

`scrcpy --max-size 1024` reduce dimensiunea ferestrei afisate.

`scrcpy --bit-rate 2M` reduce latimea de banda video.

`scrcpy --record file.mp4` porneste inregistrarea ecranului.

`scrcpy --stay-awake` mentine ecranul telefonului pornit.

`scrcpy --crop 1080:1920:0:0` afiseaza doar o portiune din ecranul telefonului.
