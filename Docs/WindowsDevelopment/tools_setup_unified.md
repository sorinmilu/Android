# Dezvoltare Android pe platforma Windows, fara Android Studio

Varianta aceasta foloseste [Android CLI](https://developer.android.com/tools/agents/android-cli/download), comanda `android`. Ea inlocuieste descarcarea arhivei Command-Line Tools si utilitarele `sdkmanager.bat` si `avdmanager.bat`.

Pachetele SDK se instaleaza cu `android sdk`. Dispozitivele virtuale se creeaza si se pornesc cu `android emulator`. `adb` ramane comanda din pachetul `platform-tools`.

<!-- TOC -->

- [Dezvoltare Android pe platforma Windows, fara Android Studio](#dezvoltare-android-pe-platforma-windows-fara-android-studio)
- [Instalare JAVA](#instalare-java)
  - [Oracle Java SE](#oracle-java-se)
    - [Descarcarea Java SE](#descarcarea-java-se)
    - [Instalarea Java SE](#instalarea-java-se)
    - [Setarea PATH-ului](#setarea-path-ului)
    - [Verificarea existentei comenzilor](#verificarea-existentei-comenzilor)
  - [install Eclipse OpenJDK using WinGet](#install-eclipse-openjdk-using-winget)
- [Instalarea Android CLI](#instalarea-android-cli)
  - [Instalare locala](#instalare-locala)
  - [Verificati instalarea](#verificati-instalarea)
  - [Calea catre SDK si PATH](#calea-catre-sdk-si-path)
- [Instalati pachetele esentiale ale SDK-ului](#instalati-pachetele-esentiale-ale-sdk-ului)
  - [Care sunt restul instrumentelor](#care-sunt-restul-instrumentelor)
  - [Versiuni Android](#versiuni-android)
  - [Instalarea propriu-zisa](#instalarea-propriu-zisa)
- [Instalarea Gradle](#instalarea-gradle)
- [Verificati disponibilitatea comenzilor](#verificati-disponibilitatea-comenzilor)
- [Emulator](#emulator)
- [Instalari partiale](#instalari-partiale)
- [Acces telefon hardware](#acces-telefon-hardware)
  - [Pregatirea dispozitivului](#pregatirea-dispozitivului)
    - [Activarea optiunilor de dezvoltare](#activarea-optiunilor-de-dezvoltare)
    - [Cateva comenzi adb](#cateva-comenzi-adb)
    - [Conectarea unui dispozitiv USB la o masina virtuala](#conectarea-unui-dispozitiv-usb-la-o-masina-virtuala)
- [Alte instrumente utile](#alte-instrumente-utile)
  - [git](#git)
  - [Windows Terminal](#windows-terminal)
  - [Scrcpy](#scrcpy)

<!-- /TOC -->

# Instalare JAVA

Java este distribuit in doua feluri: JRE (Java Runtime Environment) si JDK (Java Development Kit). Pentru dezvoltare este nevoie de JDK. Android CLI este un binar nativ, dar Gradle si construirea aplicatiilor au in continuare nevoie de un JDK.

La curs folosim Java 21. Alegeti una dintre variantele de mai jos, nu le instalati pe amandoua. Daca exista doua JDK-uri, PowerShell foloseste primul `java` gasit in `PATH`; intrarea `javapath` de la Oracle are adesea prioritate.

## Oracle Java SE

JDK Oracle face parte din distributia "Java Standard Edition" (Java SE). Pasii urmatori folosesc installerul de pe site-ul Oracle.

### Descarcarea Java SE

https://www.oracle.com/java/technologies/downloads/#jdk21-windows

![Oracle JDK Download](images/oracle_jdk_download.jpg)

Descarcati X64 Installer. Obtineti un fisier numit `jdk-21_windows-x64_bin.exe`. Rulati-l. Aveti nevoie de drepturi de administrator pe masina respectiva.

### Instalarea Java SE

![Administrator request](images/admin_request.jpg)

Urmariti pasii installerului.

![Install step 1](images/install_step_1.jpg)

Retineti calea in care va fi instalata distributia. Ea apare in al doilea ecran al installerului.

![Install step 2](images/install_step_2.jpg)

Dupa instalare, in PowerShell:

```powershell
$env:Path -split ';'
```

componentele din `PATH` includ calea adaugata de installer.

![PATH after install](images/paths_post_install.jpg)

### Setarea PATH-ului

Apare calea `C:\Program Files\Common Files\Oracle\Java\javapath`, care face disponibile comenzile `java` si `javac`. Directorul acela contine putine fisiere:

![Minimal Java directory](images/minimal_directory.jpg)

Ele ajung pentru a rula si compila programe Java. Distributia completa mai contine `jar`, `jpackage`, instrumente de semnare si de debug. Adaugati directorul `bin` al JDK-ului (calea retinuta la instalare) in `PATH`-ul utilizatorului curent.

Deschideti variabilele de mediu:

![Environment variables](images/environment_variables_1.jpg)

Alegeti variabila `Path` si apasati Edit:

![Edit Path](images/environment_variables_2.jpg)

Apasati New si scrieti calea catre JDK, inclusiv directorul `bin`:

![New Path entry](images/environment_variables_3.jpg)

Creati si variabila `JAVA_HOME` (utilizator): valoarea este calea JDK retinuta la instalare, fara `\bin` la final.

### Verificarea existentei comenzilor

Inchideti PowerShell si deschideti o sesiune noua.

Verificati variabilele de mediu si comenzile necesare la curs:

```powershell
$env:JAVA_HOME
[Environment]::GetEnvironmentVariable('JAVA_HOME', 'User')
[Environment]::GetEnvironmentVariable('JAVA_HOME', 'Machine')
Test-Path -Path "$env:JAVA_HOME\bin\java.exe"
$env:Path -split ';' | Where-Object { $_ -match 'Java|Oracle|javapath' }

java -version
javac -version
jar --help
jpackage --help
Get-Command java | Format-List Source
```

`$env:JAVA_HOME` este valoarea din sesiunea curenta. Liniile `User` si `Machine` arata ce este salvat in variabilele de mediu. `Test-Path` trebuie sa returneze `True`. Lista filtrata din `Path` trebuie sa contina directorul `bin` al JDK-ului Oracle (calea adaugata manual); poate aparea si `javapath`, dar comanda `java` trebuie rezolvata catre JDK-ul complet.

La `java -version` trebuie sa apara Java 21. La `Get-Command java`, `Source` trebuie sa fie `java.exe` din directorul `bin` al JDK-ului Oracle, nu doar din `javapath`.

## install Eclipse OpenJDK using WinGet

Alternativa este Eclipse Temurin 21, distributia OpenJDK de la Adoptium. Instalarea prin `winget` foloseste MSI-ul oficial, cu drepturi de administrator. Pachetul configureaza `PATH` la nivel de sistem; `JAVA_HOME` poate fi setat automat la ultima versiune a manifestului, dar merita verificat inainte de Gradle si Android CLI.

Rulati in PowerShell (ca administrator, sau acceptati promptul de ridicare a drepturilor):

```powershell
winget install -e --id EclipseAdoptium.Temurin.21.JDK --accept-package-agreements --accept-source-agreements
```

Inchideti PowerShell si deschideti o fereastra noua. Variabilele de mediu nu se reincarca in sesiunea deja deschisa.

Instalatorul pune JDK-ul intr-un subfolder al lui `C:\Program Files\Eclipse Adoptium`. Numele acelui subfolder (coloana `Name`) include build-ul exact si se schimba la fiecare upgrade; nu il putem scrie fix in ghid. Comanda de mai jos listeaza subfolderele care exista acum pe calculatorul vostru:

```powershell
Get-ChildItem 'C:\Program Files\Eclipse Adoptium'
```

Iesire tipica (numele din `Name` poate fi altul la voi):

```text
    Directory: C:\Program Files\Eclipse Adoptium

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----        29/11/2026     00:04                jdk-21.0.13.10002-hotspot
```

Din aceasta lista construiti calea completa a JDK-ului (`JAVA_HOME`) din doua parti:

1. Calea parinte, fixa: `C:\Program Files\Eclipse Adoptium`
2. Numele folderului din coloana `Name`, de exemplu `jdk-21.0.13.10002-hotspot`

Le lipiti cu un backslash intre ele:

```text
C:\Program Files\Eclipse Adoptium\jdk-21.0.13.10002-hotspot
```

Adica: `C:\Program Files\Eclipse Adoptium` + `\` + `jdk-21.0.13.10002-hotspot`. Directorul rezultat trebuie sa contina subfolderul `bin` (verificati cu `Test-Path` mai jos). In dialogul de variabile de mediu, aceasta cale intreaga este valoarea pentru `JAVA_HOME`.

In PowerShell puteti forma aceeasi cale fara sa o scrieti manual:

```powershell
Join-Path 'C:\Program Files\Eclipse Adoptium' (Get-ChildItem 'C:\Program Files\Eclipse Adoptium' | Select-Object -ExpandProperty Name -First 1)
```

Verificati variabilele de mediu:

```powershell
$env:JAVA_HOME
$env:Path -split ';'
```

`JAVA_HOME` trebuie sa fie radacina JDK-ului, nu directorul `bin`. In `Path` trebuie sa apara fie `%JAVA_HOME%\bin`, fie calea completa catre `...\jdk-...\bin`.

Daca `JAVA_HOME` lipseste sau este gresit, deschideti variabilele de mediu:

![Environment variables](images/environment_variables_1.jpg)

Creati o variabila de utilizator (sau de sistem, daca preferati):

- Name: `JAVA_HOME`
- Value: calea concatenata de mai sus (radacina JDK, fara `\bin` la final)

Daca in `Path` nu apare inca `bin`-ul JDK-ului, editati `Path` si adaugati `%JAVA_HOME%\bin`, sau calea completa catre `bin`.

![Edit Path](images/environment_variables_2.jpg)

![New Path entry](images/environment_variables_3.jpg)

Salvati dialogul, inchideti PowerShell si deschideti o sesiune noua.

Verificati variabilele de mediu si comenzile necesare la curs:

```powershell
$env:JAVA_HOME
[Environment]::GetEnvironmentVariable('JAVA_HOME', 'User')
[Environment]::GetEnvironmentVariable('JAVA_HOME', 'Machine')
Test-Path -Path "$env:JAVA_HOME\bin\java.exe"
$env:Path -split ';' | Where-Object { $_ -match 'Java|Eclipse Adoptium|javapath' }

java -version
javac -version
jar --help
jpackage --help
Get-Command java | Format-List Source
```

`$env:JAVA_HOME` este valoarea din sesiunea curenta. Liniile `User` si `Machine` arata ce este salvat in variabilele de mediu. `Test-Path` trebuie sa returneze `True`. Lista filtrata din `Path` trebuie sa contina `...\Eclipse Adoptium\...\bin` (sau `%JAVA_HOME%\bin` extins).

La `java -version` trebuie sa apara OpenJDK 21 si Temurin. La `Get-Command java`, `Source` trebuie sa fie sub `Eclipse Adoptium`.

# Instalarea Android CLI

Documentatia si linkurile de descarcare sunt la:

https://developer.android.com/tools/agents/android-cli/download

Instalarea locala nu cere drepturi de administrator. Scriptul descarca binarul `android` si il pune in `PATH` pentru utilizatorul curent.

## Instalare locala

Din PowerShell:

```powershell
curl.exe -fsSL https://dl.google.com/android/cli/latest/windows_x86_64/install.cmd -o "$env:TEMP\i.cmd"
& "$env:TEMP\i.cmd"
```

Aceeasi instalare din Command Prompt, forma de pe pagina oficiala:

```bat
curl.exe -fsSL https://dl.google.com/android/cli/latest/windows_x86_64/install.cmd -o "%TEMP%\i.cmd" && "%TEMP%\i.cmd"
```

Varianta cu winget:

```powershell
winget install --id Google.AndroidCLI
```

Pentru instalare globala, aceeasi pagina ofera `install_admin.cmd`. Varianta aceea scrie in directoare de sistem si cere administrator. Pentru lucrul la curs este suficienta instalarea locala.

Dupa instalare, inchideti PowerShell si deschideti o fereastra noua. Variabilele de mediu nu se reincarca in sesiunea deja deschisa.

## Verificati instalarea

```powershell
android --version
android info
```

`android info` afiseaza versiunea CLI si calea SDK-ului pe care o foloseste comanda. Calea SDK, singura:

```powershell
android info sdk
```

Retineti calea afisata. Pe Windows ea este, de obicei, `C:\Users\MYUSER\AppData\Local\Android\Sdk`. In comenzile de mai jos, `MYUSER` este numele contului Windows.

## Calea catre SDK si PATH

`ANDROID_HOME` este variabila pe care o citesc Gradle, `adb` si emulatorul. `ANDROID_SDK_ROOT` este varianta veche. Setati doar `ANDROID_HOME`, cu exact valoarea afisata de `android info sdk`.

Dialogul de variabile de mediu este acelasi ca la JDK:

![ANDROID_HOME](images/android_home_env.jpg)

Creati o variabila de utilizator:

- Name: `ANDROID_HOME`
- Value: calea afisata de `android info sdk`

Apoi, in `Path`-ul utilizatorului, adaugati doua intrari. Inlocuiti calea daca `android info sdk` a afisat alt director:

```text
%ANDROID_HOME%\platform-tools
%ANDROID_HOME%\emulator
```

Dialogul de editare arata ca aici. Nu mai adaugati `cmdline-tools\latest\bin`. Comanda `android` este deja in `PATH` dupa scriptul de instalare.

![PATH entries for SDK tools](images/environment_variables_5.jpg)

`platform-tools` si `emulator` inca nu exista pe disc. Apar dupa instalarea pachetelor din sectiunea urmatoare. Deschideti o sesiune noua de PowerShell dupa ce salvati dialogul.

Daca vreti SDK-ul in alt director, de exemplu `C:\Users\MYUSER\Android\Sdk`, setati `ANDROID_HOME` la acea cale inainte de primul `android sdk install`. O singura comanda poate primi alta cale, fara sa schimbe configuratia permanenta:

```powershell
android --sdk="$env:USERPROFILE\Android\Sdk" info
```

# Instalati pachetele esentiale ale SDK-ului

## Care sunt restul instrumentelor

Pentru dezvoltarea aplicatiilor Android sunt necesare mai multe tipuri de componente: biblioteci, platforme, imagini de sistem. Lista lor, impreuna cu versiunile, se vede cu:

```powershell
android sdk list --all
```

Puteti filtra dupa un tipar:

```powershell
android sdk list --all "platforms/*"
android sdk list --all "build-tools/*"
android sdk list --all "system-images/*"
```

`android sdk list`, fara `--all`, arata doar ce este deja instalat. `--all-versions` arata toate versiunile unui pachet, nu doar pe cea mai noua.

Caile pachetelor folosesc `/`. Exemplu: `platforms/android-34`, `build-tools/34.0.0`. Formele vechi cu `;` (`platforms;android-34`) inca sunt acceptate. In PowerShell, un argument care contine `;` trebuie pus intre ghilimele. Cu `/` nu este nevoie.

Componentele care apar in lista:

**add-ons/addon-google_apis-google**

Contine API-urile Google necesare pentru simularea serviciilor Google Play pe dispozitivele Android. Este folosit pentru aplicatii care se bazeaza pe serviciile Google, cum ar fi autentificarea si notificarile push.

**build-tools**

Include instrumentele necesare pentru a construi aplicatii Android, cum ar fi aapt, d8/r8 si zipalign.

**cmake**

CMake este folosit pentru a compila codul C/C++ pe Android. Este necesar pentru aplicatii native.

**cmdline-tools**

Pachetul vechi de instrumente de linie de comanda (`sdkmanager`, `avdmanager`). Gestionarea SDK-ului si a dispozitivelor virtuale se face acum cu `android sdk` si `android emulator`. Nu mai este nevoie sa descarcati arhiva Command-Line Tools si sa mutati manual continutul in `cmdline-tools\latest`.

**emulator**

Pachetul Emulator contine emulatorul Android, care ruleaza aplicatia intr-un dispozitiv virtual.

**extras**

Pachete suplimentare, care nu sunt esentiale pentru construirea aplicatiilor.

**ndk**

NDK (Native Development Kit) permite dezvoltarea aplicatiilor Android in C si C++.

**platforms**

Platformele Android pentru care se compileaza aplicatia. Fiecare platforma este asociata cu un nivel API. Exemplu: `platforms/android-34`.

**skiaparser**

Instrument care analizeaza fisierele .skia utilizate de Android pentru grafica.

**sources**

Sursele platformei Android, utile pentru a studia codul sistemului. Exemplu: `sources/android-34`.

**system-images**

Imagini de sistem pentru dispozitive virtuale (AVD), pentru diverse versiuni Android si arhitecturi (`x86_64`, `arm64-v8a` si altele).

Pentru dezvoltarea aplicatiilor Android este nevoie de:

- build-tools
- emulator
- platform-tools
- imagini de sistem
- platforme

Daca aplicatia are cod nativ (C/C++), mai sunt necesare `cmake` si `ndk`.

## Versiuni Android

Fiecare versiune de Android are unul sau mai multe niveluri API. Aplicatia se compileaza pentru un nivel API (`compileSdk`). Ca sa ruleze pe mai multe dispozitive, `minSdk` poate fi un nivel mai mic decat cel folosit la compilare. Platforma SDK, build-tools si imaginea de sistem folosite la dezvoltare trebuie sa fie din aceeasi familie de API. Ele nu sunt, prin ele insele, versiunea minima pe care poate rula aplicatia.

La curs aplicatiile se compileaza pentru Android 14, API level 34 (`compileSdk 34`). Lista versiunilor:

https://developer.android.com/tools/releases/platforms

https://apilevels.com/

In comenzile de mai jos, `34` este nivelul folosit la curs. Platforma, build-tools si imaginea de sistem sunt toate pentru API 34.

## Instalarea propriu-zisa

La prima rulare, `android sdk install` afiseaza termenii licentei SDK si ii inregistreaza. Nu mai exista pasul separat `sdkmanager.bat --licenses`.

Pe un PC Windows x86-64, imaginea de emulator este `x86_64`:

```powershell
android sdk install platform-tools emulator platforms/android-34 build-tools/34.0.0
android sdk list --all "system-images/*android-34*"
android sdk install system-images/android-34/google_apis/x86_64
```

Daca versiunea `build-tools/34.0.0` sau calea imaginii nu apar in lista, folositi una afisata de `android sdk list`. Pentru imagine, preferati `google_apis` (sau `google_apis_playstore`, daca aveti nevoie de Play Store) si `x86_64`.

Omiterea versiunii dupa `@` instaleaza ultima versiune stabila. `@` fixeaza o versiune anume:

```powershell
android sdk install platforms/android-34
android sdk install platforms/android-34@1
```

Actualizarea pachetelor deja instalate:

```powershell
android sdk update
```

Un singur pachet:

```powershell
android sdk update platforms/android-34
```

Stergerea unui pachet:

```powershell
android sdk remove platforms/android-33
```

Emulatorul foloseste accelerarea hardware din Windows (Windows Hypervisor Platform / Hyper-V). Daca pornirea esueaza cu un mesaj despre accelerare, activati "Windows Hypervisor Platform" din "Turn Windows features on or off", apoi reporniti calculatorul.

# Instalarea Gradle

Gradle este sistemul de automatizare a construirii aplicatiilor. Android CLI nu il inlocuieste. Proiectele Android il folosesc pentru compilare, testare si impachetare, de obicei prin wrapper-ul `gradlew.bat` generat in proiect. O instalare de sistem este utila ca sa puteti rula `gradle` inainte sa existe un proiect.

Descarcati varianta Binary-only a lui Gradle 8.11.1 de la https://gradle.org/releases/. Documentatia este oricum disponibila online. Plugin-ul Android folosit la curs este 8.3.0, iar acesta cere Gradle 8.4 sau mai nou, din linia 8.

Dezarhivati arhiva intr-un director stabil. Arhiva contine deja directorul `gradle-8.11.1`. In `Path` intra directorul `bin` din interiorul lui:

```text
C:\Users\MYUSER\Android\gradle-8.11.1\bin
```

Adaugati directorul `bin` in `Path`-ul utilizatorului:

![Gradle on PATH](images/environment_variables_6.jpg)

Deschideti o sesiune noua de PowerShell dupa salvare.

# Verificati disponibilitatea comenzilor

Dupa setarea `PATH`-ului, inchideti si redeschideti PowerShell.

```powershell
adb version
gradle -v
android emulator list
emulator -version
android sdk list
```

`adb version` trebuie sa arate `adb.exe` din directorul `platform-tools` de sub `ANDROID_HOME`.

`gradle -v` trebuie sa arate Gradle 8.11.1.

`android emulator list` inlocuieste `avdmanager`. Inainte de crearea unui dispozitiv, lista este goala. `emulator -version` confirma binarul din pachetul `emulator`.

`android sdk list` inlocuieste `sdkmanager.bat --list_installed`. Iesirea arata pachetele instalate si, daca exista, actualizarile disponibile. Un rezultat tipic, dupa comenzile de mai sus:

```text
Installed packages:
  build-tools/34.0.0                              Android SDK Build-Tools 34
  emulator                                        Android Emulator
  platform-tools                                  Android SDK Platform-Tools
  platforms/android-34                            Android SDK Platform 34
  system-images/android-34/google_apis/x86_64     Google APIs Intel x86_64 Atom System Image
```

# Emulator

Dispozitivul virtual se creeaza dintr-un profil de forma, nu dintr-un model de telefon. `pixel_7` nu mai este un argument, iar numele AVD-ului este numele profilului.

```powershell
android emulator create --list-profiles
```

Profiluri uzuale: `small_phone`, `medium_phone`, `medium_tablet`, `small_desktop`, `medium_desktop`, `large_desktop`.

```powershell
android emulator create medium_phone
```

Fara argument, aceeasi comanda creeaza profilul implicit `medium_phone`. Comanda alege singura imaginea de sistem. Nu mai primeste id-ul pachetului si nu mai primeste un nume liber, cum facea `avdmanager.bat create avd -n winkril -k ... -d pixel_7`.

Porniti emulatorul. Comanda asteapta pana cand dispozitivul a terminat boot-ul si accepta `adb`:

```powershell
android emulator start medium_phone
```

Pornire fara snapshot-ul salvat:

```powershell
android emulator start --cold medium_phone
```

Fara fereastra grafica:

```powershell
android emulator start --headless medium_phone
```

Lista dispozitivelor virtuale:

```powershell
android emulator list
android emulator list --long
```

Dupa boot, `adb` vede emulatorul:

```text
PS C:\Users\MYUSER> adb devices
List of devices attached
emulator-5554   device
```

Instalati un APK deja construit:

```powershell
adb -s emulator-5554 install .\app\build\outputs\apk\debug\app-debug.apk
```

Verificati ca pachetul este pe dispozitiv. PowerShell nu are `grep`. Folositi `Select-String`:

```powershell
adb shell pm list packages | Select-String nume_aplicatie
```

Oprire si stergere:

```powershell
android emulator stop medium_phone
android emulator remove medium_phone
```

Daca a ramas doar fisierul `.ini`, fara directorul `.avd`:

```powershell
android emulator remove --force medium_phone
```

Binarul `emulator.exe` poate fi apelat in continuare direct (`emulator -list-avds`, `emulator -avd medium_phone`). Pentru lucrul de zi cu zi folositi `android emulator`.

# Instalari partiale

Puteti instala doar o parte din lantul de instrumente. Un caz frecvent: vreti `adb` ca sa accesati un telefon, fara sa compilati aplicatii si fara emulator. `adb` este in pachetul `platform-tools`.

Cu Android CLI, doar acest pachet:

```powershell
android sdk install platform-tools
```

Fara Android CLI, arhiva se descarca de aici:

https://developer.android.com/tools/releases/platform-tools

![Platform tools download](images/isolated_platform_tools_download.jpg)

Arhiva se numeste `platform-tools-latest-windows.zip`. O dezarhivati intr-un director oarecare. Puteti adauga directorul `platform-tools` in `PATH`, sau puteti rula `adb.exe` direct din directorul dezarhivat. Variabila `ANDROID_HOME` nu este obligatorie pentru aceasta folosire limitata.

# Acces telefon hardware

## Pregatirea dispozitivului

Pentru a conecta telefonul la computer in scopul dezvoltarii sunt necesare cateva operatii pe terminalul Android.

### Activarea optiunilor de dezvoltare

Cautati in setari optiunea "About phone".

![About phone](images/device_about_phone.jpg)

In interiorul acesteia, identificati "Build number".

![Build number](images/device_build_number.jpg)

Apasati de 7 ori pe "Build number". Dupa cateva apasari apare o atentionare cu numarul de apasari ramase:

![Developer mode tapping](images/device_build_tapping.jpg)

Dupa cele 7 apasari, optiunile pentru dezvoltatori sunt activate.

![Developer mode active](images/device_developer_active.jpg)

Ele apar ca un meniu suplimentar in setari:

![Developer options](images/device_developer_options.jpg)

In acel ecran exista un slider care opreste optiunile:

![Developer options toggle](images/device_devoptions_toggle.jpg)

Optiunea necesara pentru accesul de pe computer este USB debugging:

![USB debugging](images/device_usb_debugging.jpg)

La activare apare un dialog de confirmare. Acceptati-l.

![USB debugging confirmation](images/device_usb_debugging_permissions.jpg)

Alte optiuni utile, dar nu obligatorii: OEM unlocking, Stay awake, Allow mock locations.

Conectati telefonul la PC prin USB. Apare un dialog legat de PC-ul conectat:

![Allow USB debugging](images/device_allow_usb_debugging.jpg)

Confirmati, apoi verificati tipul de conexiune USB, de obicei in notificari:

![USB connection type](images/device_usb_connection_type_access.jpg)

La o conexiune noua, modul este adesea "Charging". Schimbati-l in "Transfer files" / "File transfer".

![Select USB connection type](images/device_usb_connection_type_select.jpg)

Daca conexiunea este corecta, apare o notificare de la sistem:

![Device ready](images/device_ready.jpg)

Puteti verifica prezenta dispozitivului USB in Windows. Rulati comanda o data inainte de conectare si o data dupa. Telefonul apare de obicei ca USB Composite Device.

```powershell
Get-PnpDevice -Class USB
```

```text
Status     Class           FriendlyName                                          InstanceId
------     -----           ------------                                          ----------
OK         USB             USB Composite Device                                  USB\VID_22B8...
OK         USB             USB Root Hub (USB 3.0)                                USB\ROOT_HUB...
OK         USB             Intel(R) USB 3.0 eXtensible Host Controller - 1.0     PCI\VEN_8086...
```

Cu `platform-tools` in `PATH`, `adb` arata telefonul:

```text
PS C:\Users\MYUSER> adb devices
List of devices attached
ZY224F8Q2G      device
```

Daca starea este `unauthorized`, pe telefon apare un nou dialog de confirmare.

```text
* daemon not running; starting now at tcp:5037
* daemon started successfully
List of devices attached
ZY224F8Q2G      unauthorized
```

### Cateva comenzi adb

Lista pachetelor instalate:

```powershell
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

Logul de sistem:

```powershell
adb logcat
```

```text
--------- beginning of system
12-07 23:47:59.505   638   843 I SFPerfTracer:      triggers: (rate: 0:6) (8441 sw vsyncs) (0 skipped)
12-07 23:48:01.124  2777  2777 I chatty  : uid=1000 system_server expire 11 lines
```

Captura de ecran:

```powershell
adb shell screencap -p /sdcard/screen.jpg
adb pull /sdcard/screen.jpg
```

Inregistrarea ecranului se opreste automat dupa 3 minute sau cu Ctrl-C:

```powershell
adb shell screenrecord /sdcard/screen.mp4
adb pull /sdcard/screen.mp4
```

Proprietatile dispozitivului:

```powershell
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

Modificarea unei setari:

```powershell
adb shell settings put system screen_off_timeout 60000
```

Alte comenzi:

```powershell
adb shell ps
adb shell input tap 500 500
adb shell dumpsys battery
adb shell ifconfig wlan0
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

### Conectarea unui dispozitiv USB la o masina virtuala

Daca instrumentele de dezvoltare sunt instalate intr-o masina virtuala (de exemplu VirtualBox), emulatorul de dispozitiv de obicei nu poate rula in guest. Dezvoltarea se face pe un telefon real. Ca telefonul sa fie vizibil in sistemul de operare guest, atasati-l din meniul hipervizorului. In majoritatea situatiilor este nevoie si de instrumentele client ale masinii virtuale (de exemplu VirtualBox Guest Additions).

![Add USB device to the VM](images/add_device_to_vm.jpg)

Dupa atasare, `adb devices` in guest trebuie sa arate telefonul.

# Alte instrumente utile

## git

https://git-scm.com/downloads/win

![Git download](images/git_download.jpg)

In timpul instalarii exista un pas important: ce anume se adauga in `PATH`. Varianta recomandata, de obicei selectata automat, face comanda `git` disponibila din orice terminal. Distributia mai aduce si unelte de tip Unix (`grep`, `find` si altele). A treia optiune le pune si pe ele in `PATH`, dar inlocuieste cateva comenzi Windows, neesentiale.

![Git PATH selection](images/git_path_selection.jpg)

Git foloseste OpenSSH ca sa vorbeasca cu repository-urile prin SSH. Distributia de Git pentru Windows include un OpenSSH. Windows 10 si 11 au si ele unul. Verificati-l cu:

```powershell
Get-Command ssh.exe
```

```text
CommandType     Name        Version    Source
-----------     ----        -------    ------
Application     ssh.exe     9.5.2.1    C:\Windows\System32\OpenSSH\ssh.exe
```

Installerul poate folosi OpenSSH-ul deja prezent in Windows.

![Git SSH selection](images/git_ssh_selection.jpg)

Pentru acces prin HTTPS, Git verifica certificatele serverelor. Lantul porneste de la un certificat ROOT. Aceste certificate pot veni din fisierul distribuit cu Git sau din magazia de certificate a Windows. A doua varianta este necesara cand exista un ROOT local, nepublic, emis de institutie si distribuit pe calculatoarele de serviciu.

Alegeti a doua varianta daca repository-ul este intr-un spatiu privat al carui certificat se bazeaza pe un ROOT non-public. Altfel, oricare varianta functioneaza.

![Git certificate selection](images/git_ssh_certificate_selection.jpg)

Urmatorul ecran stabileste cum sunt tratate finalurile de rand in fisierele text. Intr-un fisier text, finalul de rand este marcat diferit in Windows si in Unix. Pentru dezvoltarea pe Windows, alegeti prima optiune.

![Git line endings](images/git_ssh_line_endings_selection.jpg)

Pachetul face disponibil `git.exe` in Windows Terminal, Command Prompt si celelalte console. Poate instala si "Git Bash", o consola de tip Unix. Se recomanda prima optiune. A doua optiune nu instaleaza Git Bash, iar `git` ramane disponibil doar din consola Windows.

![Git terminal selection](images/git_ssh_terminal_selection.jpg)

Urmatorul ecran stabileste comportamentul implicit al comenzii `git pull`. `git pull` aduce ultimele modificari de pe un repository distant si le integreaza in ramura curenta. Combina `git fetch` si `git merge`.

- Fast-forward or merge: daca ramura locala nu are modificari proprii, Git face fast-forward. Daca exista modificari, le uneste cu cele de pe server si creeaza un commit de fuziune. Fuziunea poate esua cand aceleasi fisiere au fost modificate si local, si pe server. Conflictele se rezolva manual.
- Rebase: Git aplica modificarile de pe server peste cele locale si rescrie istoricul, fara commit de fuziune.
- Only ever fast-forward: Git actualizeaza ramura locala doar daca fast-forward este posibil. Altfel refuza pull-ul.

Se recomanda prima optiune, cea selectata implicit.

![Git pull behavior](images/git_default_behavior.jpg)

Accesul la repository-urile distante este autentificat. Git Credential Manager retine local credentialele serverelor. Daca alegeti None, numele de utilizator, parola sau tokenul trebuie introduse la fiecare `pull`, `fetch` sau `push`.

![Git credential helper](images/git_credential_helper.jpg)

Urmatorul ecran poate ramane asa cum este. Unele proiecte create pe Unix contin symlinkuri. Optiunea "Enable symbolic links" le poate crea, dar Windows cere permisiuni speciale, pe care s-ar putea sa nu le aveti.

![Git extra options](images/git_extra_options.jpg)

## Windows Terminal

Windows Terminal este o consola mai buna decat Command Prompt (`cmd.exe`).

Este instalat odata cu sistemul pe anumite versiuni de Windows 10 (22H2) si pe Windows 11. Daca lipseste, se instaleaza din Microsoft Store. Daca Store nu este disponibil, folositi variantele de mai jos.

### Descarcarea directa din repository

https://github.com/microsoft/terminal/releases

Release-urile stabile au linkuri in categoria Assets. Pentru un pachet instalabil, alegeti fisierul al carui nume se termina in `.msixbundle`.

![Windows Terminal release](images/windows_termina_release.jpg)

Fisierul se lanseaza direct dupa descarcare.

### Alte variante

Alte variante, inclusiv instalarea cu Chocolatey:

https://woshub.com/install-windows-terminal/

## Scrcpy

Scrcpy este un utilitar open-source care afiseaza ecranul unui telefon pe PC, prin conexiunea USB debugging deja deschisa pentru dezvoltare. Cu un telefon fizic puteti lucra in conditii similare cu un emulator, inclusiv atunci cand emulatorul nu poate rula intr-o masina virtuala.

https://scrcpy.org/

Veti obtine o arhiva zip. Dezarhivati-o intr-un director oarecare. Puteti porni `scrcpy` din acel director, puteti adauga directorul in `PATH`, sau puteti pune o scurtatura pe desktop.

Dupa ce `adb devices` arata telefonul ca `device`:

```powershell
scrcpy
```

`scrcpy --help` afiseaza toate optiunile.

`scrcpy --max-size 1024` reduce dimensiunea ferestrei.

`scrcpy --bit-rate 2M` reduce latimea de banda video.

`scrcpy --record file.mp4` porneste inregistrarea ecranului.

`scrcpy --stay-awake` mentine ecranul telefonului pornit.

`scrcpy --crop 1080:1920:0:0` afiseaza doar o portiune din ecran.

![scrcpy on Windows](images/scrcpy_running_on_windows.jpg)
