# SFML Hello World

Ahhoz, hogy az itt leírtak zökkenőmentesen menjenek,

1. a Visual Studio Code-ot és
   az SFML-t az [Installálás](Home) oldalon leírtak szerint telepíteni kell,
2. és ha Windows használsz, akkor
   -   a Visual Studio Code-ot az ott leírtak szerint,
       az "X64 Native Tools Command Prompt"-ból, a `code` paranccsal kell indítanod.
   -   az `SFML_PATH` beállítása egy fontos lépés, ha másképp telepítetted a rendszert,
       akkor arra figyelj oda, hogy az `SFML_PATH` legyen beállítva.

## Nyiss egy könyvtárat - és azzal egy Workspace-t, majd abban egy fájlt .cc kiterjesztéssel!

Noha van File/New menüpont, ne ess neki azzal. Hasznos lesz, ha van egy könyvtárad, még
egy Hello World-höz is. Használd az "Open folder" menüt. A könyvtárválasztó ablakban tudsz
új könyvtárat létrehozni, majd azt kiválasztani:

![open-folder](HelloSFML-images/open-folder.png)

Hozd létre a fájlt:

![new-file](HelloSFML-images/new-file.png)

## Másold bele a fájlba az alábbi kódot:

```c++
#include <cmath>
#include <SFML/Window.hpp>
#include <SFML/Graphics.hpp>

int main() {
    sf::RenderWindow window(sf::VideoMode(800, 600), "Parabola");
    window.clear(sf::Color::Black);

    for (int i=0; i<800; i++) {
        double v = 500 - std::pow(((i - 400.0)/400.0), 2) * 300; 
        sf::Vertex vertices[] = {
            sf::Vertex(sf::Vector2f(i, v), sf::Color::Green),
        };
        window.draw(vertices, 1, sf::PrimitiveType::Points);
    }

    window.display();
    while (window.isOpen())
    {
        // check all the window's events that were triggered since the last iteration of the loop
        sf::Event event;
        while (window.waitEvent(event))
        {
            // "close requested" event: we close the window
            if (event.type == sf::Event::Closed)
                window.close();
        }
    }

    return 0;
}
```

**Fontos:** mentsd el a fájlt mielőtt továbbmész.

## Állítsd be, hogy hogyan futtassa a programot a debuggoláshoz

**Fontos:** Válaszd ki a `hello.cc` fájlt, ha éppen most egy másik fülecske volna aktív.

Nyomd meg a Run/Open configurations... menüt,

![open-configurations](HelloSFML-images/open-configurations.png)

Válaszd a "C++ (Windows)" opciót:

![c++-windows-config](HelloSFML-images/c++-windows-config.png)

Rögtön utána ad egy újabb kérdést, ott válaszd a "cl.exe - Build and debug active file" opciót:

![cl-exe](HelloSFML-images/cl-exe.png)

Ez létrehoz egy `.vscode` könyvtárat, és abban egy `launch.json` fájlt. Ebben a fájlban tudjuk
megmondani, hogy hogyan *futtassa* a programunkat a rendszer a debuggoláskor.

Ebben a fájlban tudjuk majd később beállítani, ha például paraméterekkel szeretnénk egy programot debuggoláshoz indítani, vagy
ha mondjuk a standard inputot vagy outputot fájlból illetve fájlba szeretnénk irányítani. Most
egyszerűen csak mentsd el a default változatot.

Figyeld meg, hogy van benne egy `preLaunchTask` paraméter. Annak a nevét jegyezd meg: most ezt a
task-ot kell definiálnunk. Ebben a task-ban mondjuk majd meg, hogy hogyan kell a programunkat
fordítani.

![launch-json](HelloSFML-images/launch-json.png)

**Fontos:** a továbblépés előtt mentsd el a `launch.json`-t.

## Állítsd be, hogy hogyan fordítsa a programot a debuggoláshoz

**Fontos:** Válaszd ki a `hello.cc` fájlt, ha éppen most egy másik fülecske volna aktív. Erre
jó esélyed van az előző lépés után, amelyik a `launch.json` fájlt hagyja aktívnak. (Ha a
következő lépéseket a `hello.cc` kiválasztása nélkül kíséreled meg, akkor nem fogja felajánlani
a C++-os default-okat, és nagyon el tudsz veszni a bozótosban.)

Nyomd meg a Terminal/Configure Default Build Task opciót:

![configure-default-build-task](HelloSFML-images/configure-default-build-task.png)

A felugró input dialógusban válaszd a "C/C++: cl.exe build active file" opciót:

![task-selection](HelloSFML-images/task-selection.png)

Létrejön egy tasks.json, egy alapértelmezett tartalommal:

![default-tasks-json](HelloSFML-images/default-tasks-json.png)

Fontos, hogy a `label` paraméter értékének meg kell egyeznie azzal, ami a `launch.json`-ban a `preLaunchTask` értéke volt.
Ha nem egyezik meg, akkor kézzel megpróbálhatod átírni, bár ebben az esetben valószínű, hogy valami más sem fog
működni.

### Add meg az SFML-hez szüksége extra paramétereket.

Ezt a lépést kihagyhatod, ha a lépéseket nem a fenti példaprogramhoz, hanem egy olyan programhoz követed, amelyik nem
használja az SFML-t.

A default "args" értékek *elé* meg kell adni, hogy hol találja a fordító az include fájlokat:

```
"-I",
"${env:SFML_PATH}\\include",
```

és *a végére* pedig
hogy melyik libraryket használja a program, és hogy hol kell azokat keresni:

```
"/link",
"sfml-graphics.lib",
"sfml-window.lib",
"sfml-system.lib",
"/LIBPATH:${env:SFML_PATH}\\lib",
```

Így néz ki a vége:

![tasks-json-with-sfml](HelloSFML-images/tasks-json-with-sfml.png)

**Fontos:** a továbblépés előtt mentsd el a `tasks.json`-t.

### Kész, próbáld ki.

**Fontos:** a szerkesztőprogramban válaszd ki a `hello.cc`-t!

Ha minden stimmel, akkor a Run/Start debugging, vagy az F5 megnyomásának hatására lefordul, elindul,
és kirajzol egy parabolát:

![start-debugging](HelloSFML-images/start-debugging.png)

Ezt kell, hogy lásd:

![parabola](HelloSFML-images/parabola.png)

### Fontos apróságok

#### Futtatás előtt be kell zárnod a már futó példányt!

Vigyázz, Windows alatt fordítás előtt meg kell nézned, hogy nem fut-e már (nem felejtetted-e futva az
előző futtatáskor).

Ha csak debuggolsz, és nem egy binárist fordítva kézzel, terminálból futtatsz, akkor ezzel nem lesz
problémád, mert nem enged debuggolás közben újabb debuggolást indítani. Ilyenkor ha újra akarod
az egészet fordítani és debuggolni, néha meg kell találnod a jól elrejtőzött ablakodat, és kilőni:

![hiding](HelloSFML-images/hiding.png)

A program leállítását debuggoláskor tudod a kis debugger-kontrollerrel is csinálni, ha viszont kézzel
indítottál egy példányt terminálból, akkor elő kell keresned, és becsuknod magadnak.

A debugger kontroller itt van:

![debugger-controller](HelloSFML-images/debugger-controller.png)

Ha fordítasz külön is, és terminálban futtatsz, akkor figyelj oda nagyon, mert néha alig észrevehető
hibaüzenet jelzi, hogy nem is fordította újra. Ez nagyon gáz tud lenni, ha például egy változtatást
próbálsz éppen ki, és esetleg tévesen arra követzektetésre jutsz, hogy a változtatásod nem stimmelt
(miközben csak nem vetted észre, hogy nem fordította újra). Az alábbi ábrát úgy készítettem, hogy
futtattam a parabola programot, és megnyomtam a Terminal/Run Build Task menüt:

![build-error](HelloSFML-images/build-error.png)

#### Breakpoint-ok használata

A sorok előtt a számra kattintva tudsz breakpoint-okat létrehozni. Az alábbi ábrán láthatod, hogy
debuggoláshoz milyen fő eszközeid vannak: ahová breakpoint-ot tettél, ott meg fog állni, és megnézheted,
hogy mi éppen a lokális változók értéke. A kis debugger-kontrollerben van három különböző "tovább"
opció, fontos mindet ismerni és érteni:

- Az első egy sima "unpause", a program folytatja a futását a következő breakpoint-ig, vagy ha nincs,
  akkor örökké.
- A step-over csak egy lépést csinál, mégpedig egyszerűen végrehajt egy kifejezést, anélkül, hogy abba belemenne. Azaz ha
  egy függvényhíváson állunk éppen, akkor a step-over hatására a függvény végrehajtódik anélkül,
  hogy lépésenként belementünk volna, mi pedig a következő sorra kerülünk.
- A step-into is csak egy lépést csinál, de teljesen részletesen, beleugorva a függvényekbe is.
- A step-out folytatja az aktuális függvényt, vagy egy következő breakpoint-it, vagy amíg az
  visszatér a hívóhoz.

![debugging](HelloSFML-images/debugging.png)

#### Standard input-output kézzel

Ha olyan programot írsz, ami használ standard bemenetet, akkor mindenképp, egyébként opcionálisan, futtathatod
úgy a programodat debuggolás közben is, hogy legyen terminálja. Ehhez a `launch.json`-ban be
kell állítanod az `"externalConsole": true` opciót:

![external-console](HelloSFML-images/external-console.png)

Próbáld ki az alábbi egyszerű programmal (ehhez az sfml-es változtatások a tasks.json-ban nem is
kellenek, az alapértelmezett megfelelő):

```C++
#include <iostream>

int main() {
    int n;
    while (std::cin >> n) {
        std::cout << 2*n << std::endl;
    }
}
```

#### Standard input-output fájlból

Ha azt szeretnéd, hogy a debuggolt program a standard bemenetét fájlból vegye,
illetve azt fájlba tegye, akkor a `launch.json`-ban Unix-szerű, kacsacsőrös átirányítást
kell megadnod az "args" mezőben.

Azaz ahhoz, hogy a bemenet egy `be.txt` nevű fájlból jöjjön, az args-ba ezt add:
`"<", "be.txt"`, ahhoz pedig, hogy a kimenet egy `ki.txt` nevű fájlba menjen,
ezt: `">", "ki.txt"`.

Készíts egy `be.txt` nevű fájlt, néhány számmal:

```
2
6
9
```

és állítsd be a `launch.json`-t ilyenre:

![redirect](HelloSFML-images/redirect.png)

Az előző pontban szereplő egyszerű programot a debuggerrel futtatva ennek hatására létrejön a `ki.txt`
fájl, a számok kétszereseivel.




