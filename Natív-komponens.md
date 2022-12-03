# Dokumentáció

## Buildelési folyamat

Ha valaki nem ismerné a cmakkel való buildelés folyamatát, itt talál róla információt: [Build.md](https://github.com/BME-Crysys-HITMan/ShoppingLikeFiles-NativeComponent/blob/main/docs/Build.md).

## Struktúra

Az alkalmazásnak négy fő komponense van. A cmake generál a main fájlból egy exe fájlt, amit aztán paraméterek segítségével meg lehet hívni, hogy a különböző funkciókat elérjük.
Használata: CAFF_Processor /path/to/file [options]
options:
- --validate  Validálja a fájlt. 1-et ír ki ha a fájl valid.
- --getThumbnail Generál egy képet a `CAFF` fájlból és a generált fálj nevét adja vissza. A sorozat így kezdődik: WidthHeightPixelData

### CAFF Processor

Ez az osztály a fő komponens.

Feldolgoz egy `CAFF` fájlt, ami a filerendszerbe van mentve.

### CIFF Processor

Ez az osztály felelős a `CAFF` fájlban található `CIFF`-ek felfolgozásáért.

### CAFF validation

Minden szükséges logikát tartalmaz egy `CAFF` fájl validálásához.

### CIFF validation

Minden szükséges logikát tartalmaz egy `CIFF` blokk validálásához.

## Testing

Statikus analízishez sonarCloudot használtunk, amit a CI csővezetékbe csatoltunk be.

### AFL

Az AFL teszteléshez létrehoztunk egy segéd fájlt, ami megkönyítette a tesztelélst: [`afl/TestHarness.cc`](https://github.com/BME-Crysys-HITMan/ShoppingLikeFiles-NativeComponent/blob/main/afl/TestHarness.cpp)

Ahogy a képen is látható elsőre elég sok hiba szerepelt az alkalmazásunkban.

![AFL_first](https://user-images.githubusercontent.com/59024572/205460179-dfcff4c4-c1d9-48fa-9cbc-ab1ad281cdbd.png)

A hibák javítása után az AFL ismételt(5.) futtatása után már nem talált hibát.

![AFL_last](https://user-images.githubusercontent.com/59024572/205460194-4a272d49-9805-4416-a208-884e975ce7a1.png)

Az AFL által generált hibaesetek megtalálhatók az [`alf/error_cases`](https://github.com/BME-Crysys-HITMan/ShoppingLikeFiles-NativeComponent/tree/main/afl/error_cases) mappában

### Unit testing

A Unit teszteléshez a Google Gtest unit testing framework-ét használtuk.

Minden teszt megtalálható a [`test`](https://github.com/BME-Crysys-HITMan/ShoppingLikeFiles-NativeComponent/tree/main/test) mappában.

Ezek a tesztek a CI csővezetkéen is futtatásra kerülnek, de akár egyesével is lehet őket futtatni.