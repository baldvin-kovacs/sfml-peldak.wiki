# Installálás

## Installálás Windows-ra

### Installáld a legújabb Visual Studio code-ot!

[code.visualstudio.com](http://code.visualstudio.com)

### Installáld az SFML könyvtárat!

Töltsd le és tömörítsd ki az SFML legújabb Visual Studio-s binárisát!

Klikkelj az [SMFL Download oldalának](https://www.sfml-dev.org/download.php) "Latest stable version" gombjára!
Nézd meg, hogy melyik Visual Studio verzióval
lett fordítva -- neked is arra a verzióra lesz majd szükséged. Az alábbi három fontos számot kell
tudnod: hányas verzió (a példában épp 15, neked lehet, hogy más), melyik évből, és hány bites.

![versions](images/version.png)

Tömörítsd ki valahová. Az alábbi képen a `C:\prg\SFML`-be van kitömörítve, de teheted máshova is
(különösen, ha nincs jogod a rendszerkönyvtárakat írni, vagy esetleg több SFML változatot is
akarsz a gépeden tartani).

![sfml-extract](images/sfml-extract.png)

Keresd ki, hogy végül hová is kerültek a DLL-ek:

![location-of-dlls](images/location-of-dlls.png)

### Módosítsd a környezeti változókat!

Ehhez a windows menü keresőjében kezdd el
gépelni, hogy "environment", majd katt az "Edit the system environment variables"
nevű programra:

![run-edit-the-system-environment](images/run-edit-the-system-environment.png)

És igen, és tényleg akarjuk, katt megint:

![really-edit](images/really-edit.png)

Két dolgot kell itt csinálnod, az egyik a `PATH` módosítása, a másik egy új `SFML_PATH`
létrehozása.

#### Add hozzá az SFML DLL-jeinek a könytárát a `PATH`-hoz!

Válaszd kia `Path` változót. Ha rendszergazdaként mindenkinek installálod a gépen, akkor alul,
ha sima userként csak magadnak, akkor alul, majd katt a megfelelő Edit gombra:

![env-edit-user-or-admin](images/env-edit-user-or-admin.png)

Add hozzá a listához a könyvtárat, amiben az SFML DLL-jei vannak.

![add-bin-path](images/add-bin-path.png)

Ha nem először installálod a gépen, akkor nézd meg hogy a másik dobozkában milyen `PATH` van.
A `PATH` egy speciális változó, a két dobozkában levő listákat a gép összefűzi, előbb a
rendszerszintű értékeket, majd a user-szintű értékeket veszi figyelembe. Azaz ha userként
csináltad, de már rendszerszinten van egy SFML "bin" könyvtár megadva, akkor előbb abban
keres majd a program. Ez akkor fontos, ha több SFML változat is van a gépeden.

Az eredményt úgy tudod leellenőrizni, hogy indítasz egy új Powershell-t a Windows
menüből (az "új" azért fontos, mert induláskor olvassa be a környezeti változókat),
és kiadod a `$env:path.split(";")` parancsot:

![verify-path](images/verify-path.png)

#### Hozz létre egy `SFML_PATH`nevű környezeti változót!

Hozd elő az "Environment variables" ablakot, ahol az előbb az "Edit" gombot használtad a `PATH`-hoz!

Az `SFML_PATH` értékét a mi példánkban `C:\prg\SFML\SFML-2.5.1`-re kell állítani, azaz arra a könyvtárra,
amin belül az SFML `include`, `bin` és `lib` könyvtárai vannak.

Ha nincs még `SFML_PATH` változó, akkor hozz létre egyet:

![new-environment-variable](images/new-environment-variable.png)

...a megfelelő értékkel:

![sfml-path](images/sfml-path.png)

A `PATH` változó esetén láttuk, hogy a user és a rendszer szintű értékek egymáshoz adódnak,
és a rendszer szintű értékek lesznek nagyobb prioritásúak. Ez a `PATH` változó egy
speciális viselkedése. Más változók eseték, mint például az általunk készített `SFML_PATH`,
a user szintű érték, ha van, akkor felülírja a rendszer szintű értéket.

Ha rendszergazdaként minden usernek megadtad az `SFML_PATH` értékét (azaz az alsó dobozkát
használtad), akkor ellenőrizd le, hogy a felső dobozkában milyen érték van, és korrigáld, ha
kell. (A korrekció lehet az, hogy felülről kitörlöd, hiszen alul már úgyis megadtad.)

#### Opcionális: indítsd újra a gépet.

A programok általában az indulásukkor eltárolják a környezeti változók értékét, ezért a
módosítások csak akkor lépnek érvényben, ha az adott program újraindul. Néha nem könnyű tudni,
hogy mikor indult egy program, mert előfordul, hogy fut a háttérben, csak nincsenek ablakai,
és amikor az ember azt hiszi, hogy indított belőle egy újat, akkor csak a háttérben futó
program egy új ablakot nyitott, de még a régi környezeti változókkal.

A legegyszerűbb, ha a környezeti változók módosítása után újraindítod a gépet, de nem
kötelező, ha oda tudsz figyelni arra, hogy minden olyan program újra legyen indítva, amelyiknek
szüksége van az új értékekre.

### Installáld a Visual Studio Code-ot!

A [Visual Studio older downloads oldalán](https://visualstudio.microsoft.com/vs/older-downloads/)
nyisd ki a megfelelő évet, és katt a hozzá tartozó Download gombra. Ez elvárja, hogy be legyél
jelentkezve egy Microsoft-os accounttal, talán még valamilyen developer-ként is regisztrálni kell.
Vigyázz, a regisztrációs procedúra alatt és után könnyen átdob a legfirssebbre. Mindig kezdd
újra az "older-downloads"-nál, a megfelelő évet kinyitva, annak a Download gombjával.

Az ad egy listát, ahol a "Build tools"-ból kell a legfrissebbet kikeresned, és letöltened:
![verzió választás](images/verziovalasztas.png)

Az installerben katt a "Modify" gombra,

![visual-c++-installer-modify](images/c++-modify.png)

Ha a "Visual C++ build tools" nincs bekattintva, akkor kattintsd be, és utána katt a "Modify"
gombra. Ha be van, akkor becsukhatod az ablakot, akkor nem kell a "Modify".

![visual-c++-installer-build-tools](images/c++-build-tools.png)

Fontos: ha a Visual Studio elindult az installálás végén, akkor lépj ki belőle. Nem fogod tudni
simán a menüből indítani, a következő pont mutatja hogy hogyan kell indítani!

### A Visual Studio Code indítása (mindig így kell, nem lehet csak simán a Windows menüből)

A Windows menüjében kezdd el gépelni, hogy `x64`, majd katt az "x64 Native Tools Command
Prompt for VS 2017" menüre:

![x64-native-tools](images/x64-native-tools.png)

A megjelenő parancsablakban add ki a `code` parancsot:

![code](images/code.png)

### Installáld a C++ extension-t a Microsoft-tól:

![install-c++-extension](images/install-c++-extension.png)

Fog kérni egy reload-ot, de segít, lehet csak kattintani és újraindítja magát.

### Állítsd be a Visual Studio Code-ban az include path-t, hogy megtalálja az SFML-es include-okat!

Kattints a File/Preferences/Settings menüre, a keresésbe írd be, hogy `include`, válaszd ki a "C/C++"-t az
Extensions-ből, majd kattints az "Edit in settings.json" linkre az "Include Path"-nál. Előfordulhat, hogy
ahol az alábbi ábrán "User" van, ott neked több mindent is mutat. Azzal azt tudod kiválasztani, hogy
a saját user-ed beállításait állítsa (és akkor minden programodhoz működni fog), vagy csak a "Workspace",
vagy éppen csak az adott könyvtár beállításait írd felül. Javaslom, hogy a "User"-t válaszd.

![add-include-path](images/add-include-path.png)

Add meg az include path-t, majd Ctrl-S-sel (vagy a File/Save menüvel) mentsd el a fájlt. Az include
path ugyanaz, mint a DLL-ek könyvtára volt, csak nem `/bin`-re, hanem `/include`-ra végződik. Vigyázz,
itt a `\`-eket duplán kell írni, az ábra szerint, azaz például `C:\\prg\\SFML\\SFML-2.5.1\\include`:

![include-path-value](images/include-path-value.png)

Ha elmentetted, akkor becsukhatod mindkét nyitott tabot.

### Opcionális: állítsd be a Google coding style-t

Ez ízlés kérdése, viszont amit beállítottál, aszerint érdemes a programjaidat formáznod, mert egyébként
örökké csak harcolsz a beépített formattálóval. A File/Preferences/Settings-ben teheted meg, az alábbi
ábra szerint. Állítsd be az értéket Google-re:

![coding-style](images/coding-style.png)

### Próbáld ki!

Kövesd a lépéseket a [HelloSFML](HelloSFML) oldalon. Sok sikert!
