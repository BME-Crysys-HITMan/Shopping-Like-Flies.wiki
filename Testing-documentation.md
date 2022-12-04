# Natív komponens tesztelése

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

# Manuális tesztek

A manuális tesztek célja hogy az elkészült alkalmazásunkat futtatva a működő rendszer helyes működését ellenőrizük.

## Menük tesztelése

Ezen tesztek célja, hogy az oldalon lévő menük illetve linkek helyes működéséről megbizonyosodjunk, megfelelően működnek-e és az elvárt helyre navigálják-e a felhasználót, megfelelő funkciókat hozzák-e elő a menük.

## Navigációs fejléc menü elemeinek a tesztelés

**Teszt terv:** A teszt során az alkalmazás tetején található különböző gombokra való kattintás utáni helyes működést vizsgáljuk.

**Teszt végrehajtás:** A navigációs sávon a menü elemek mindegyikére klikkelünk ezzel átnavigálva az adott funkció oldalára.

| Teszt | Elvárt eredmény | Eredmény | Siker/Hiba |
| ---- | ----- | ----------- | --- | 
| Caff menü elem | A felhasználó átkerül a caff-ok listájára | A felhasználó átkerült a caff-ok listájára | :heavy_check_mark: |
| Admin menü elem| Admin felhasználó átkerül az admin felületre | Az admin felhasználó átkerült az admin felületre | :heavy_check_mark: |

## Lenyitható menü elemeinek a tesztelés

**Teszt terv:** A teszt során az alkalmazás tetejének jobb oldalán található lenyitható menüben található különböző gombokra való kattintás utáni helyes működést vizsgáljuk.

**Teszt végrehajtás:** A lenyíló menü elemek mindegyikére klikkelünk ezzel tesztelve az adott menü elem funkcionalitását.

| Teszt | Elvárt eredmény | Eredmény | Siker/Hiba |
| ---- | ----- | ----------- | --- | 
| Login gomb | A felhasználónak megjelenik a login gombra kattintva a bejelentkezési ablak | A felhasználó számára megjelent a bejelentkezési ablak | :heavy_check_mark: |
| Register gomb | A felhasználónak megjelenik a register gombra kattintva a regisztrációs ablak | A felhasználó számára megjelent a regisztrációs ablak | :heavy_check_mark: |
| Edit profile gomb | A felhasználó az edit profile gombra kattintva átkerül a profile oldalra | A felhasználó átkerült a profil oldalra | :heavy_check_mark: |
| Logout gomb | A felhasználó a logout gombra kattintva kijelentkeztetésre kerül az alkalmazásból | A felhasználó kijelentkeztetésre került az alkalmazásból | :heavy_check_mark: |

## Caff lista tesztelése

**Teszt terv:** Az alkalmazás fő elemét a caff-ok böngészését fogjuk tesztelni. A tesztelés során az erről a felületről elérhető funkciókat kell kiprobálni.

**Teszt végrehajtás:** Az oldalon funkciót nyújtó komponensek mindegyikére kattintunk és ellenőrizzük a helyes működést.

| Teszt | Elvárt eredmény | Eredmény | Siker/Hiba |
| ---- | ----- | ----------- | --- | 
| Lista megjelenik | A felhasználón számára megjelennek a rendszerben elérhető caffok előnézetei | A felhasználó számára megjelentek a caffok előnézetei | :heavy_check_mark: |
| Caff elemre kattintás| A listában egy elemre kattintva az adott caff részletes nézetére kerül a felhasználó | A felhasználó átkerült a caff részletes nézetére | :heavy_check_mark: |
| Szűrés gomb | A szűrés ikonnal ellátott gombra kattintva megjelenik a szűrés dialógus ablak | A felhasználó számára megjelent a dialógus ablak | :heavy_check_mark: |
| Feltöltés gomb | A + ikonnal ellátott gombra kattintva megjelenik a fájl feltöltés dialógus ablak | A felhasználó számára megjelent a dialógus ablak | :heavy_check_mark: |

## Caff feltöltés tesztelése

**Teszt terv:** A dialógust megnyitva a fájl feltöltés gombot, majd a feltöltés helyes működését ellenőrizzük.

**Teszt végrehajtás:** A fájl csatolás gombra kattintva csatolunk egy fájlt majd az upload gombot megnyomva ellenőrizzük a rendszerbe való feltöltést.

| Teszt | Elvárt eredmény | Eredmény | Siker/Hiba |
| ---- | ----- | ----------- | --- | 
| Fájl csatolás | A csatolás gombot megnyomva előkerül a file explorer és innét tudunk csatolni egy fájl aminek a neve megjelenik a dialógusban  | A file explorer megjelent és a fájl csatolásra is került | :heavy_check_mark: |
| Helyes Fájl feltöltés | Helyes fájl esetén a fájl feltöltésre kerül  | A választott fájl feltöltésre került | :x: |
| Helytelen Fájl feltöltés | Helytelen fájl esetén a fájl nem kerül feltöltésre | A választott fájl nem került feltöltésre | :x: |

## Caff lista szűrése(keresés) tesztelése

Teszt terv: A dialógust megnyítva a szűrő opciókat megadva, majd a szűrőket alkalmazva ellenőrizzük hogy a caffok listája szűrésre került-e.

Teszt végrehajtás: 

| Teszt | Elvárt eredmény | Eredmény | Siker/Hiba |
| ---- | ----- | ----------- | --- | 
| Szűrő opiciók megadása | A bemeneteken meglehet adni a szűrési paramétereket (Tags, Caption, Creator)  | Az elvárt paramétereket lehet beállítani | :heavy_check_mark: |
| Szűrő alkalmazása | A szűrőt alkalmazva a caff lsita szűrésre kerül | A caff lista a paramétereknek megfelelően szűrésre került | :heavy_check_mark: |
| Korábbi szűrő betöltése | A dialógust megnyitva a bemeneti mezőkbe betöltésre kerülnek a korábbi paraméterek | A korábbi paramétereknek betöltésre kerültek | :heavy_check_mark: |

## Caff részletes oldal tesztelése

Teszt terv: A caff részletes oldalán ellenőrizzük hogy a helyes adatok jelennek-e meg, illetve az innét elérhető funkciók helyesen müködnek-e.

Teszt végrehajtás:

| Teszt | Elvárt eredmény | Eredmény | Siker/Hiba |
| ---- | ----- | ----------- | --- | 
| Nézet megjelenés | A felületen megjelennek a választott caff adatai előnézete és a hozzátartozó kommentek | A felületen megjelentek a választott caff adatai és a hozzátartozó kommentek | :heavy_check_mark: |
| Komment hozzáadás | Bejelentkezett felhasználó tud kommentelni az adott caff-hoz | A felhasználó sikeresen tudott kommentelni | :heavy_check_mark: |
| Vásárlás | Felhasználó caff-ot vásárol és letöltésre kerül a megvásárolt caff | A felhasználó megvásárolta a caff-ot és letöltésre került a caff fájl | :heavy_check_mark: |

## Profile oldal tesztelése

Teszt terv: A profiloldalon elérhető jelszó váltás és profil adatok szerkesztése funkciókat vetjük manuális tesztelés alá.

Teszt végrehajtás: A felületen megváltoztatjuk a profil adatunkat és ellenőrizzük hogy mentés után érvényre jutnak-e a változtatások, illetve megpróbáljuk lecserélni profilunk jelszavát.

| Teszt | Elvárt eredmény | Eredmény | Siker/Hiba |
| ---- | ----- | ----------- | --- | 
| Profil adatok módosítása | A felületen megjelenek a felhasználónk adatai és ezek módosíthatóak. Mentés esetén a szerkeszthető mezők(Username,FirstName,LastName) változása érvényre jutnak. | A változtatott értékek mentésre kerültek | :heavy_check_mark: |
| Jelszó módosítása | A felületen beírva a régi jelszavunkat és megadva egy megfelelő új jelszót a felhasználónk jelszava változtatásra kerül | A felhasználónk jelszava megváltozott a megadott jelszóra | :heavy_check_mark: |

## Admin felület tesztelése

Teszt terv: Az admin felület ellenőrizzük hogy az admináltal elérhető funkciók közül mind helyesen működik-e. A funkciókat biztosító gombokra kattintunk és megnézzük az eredményt.

Teszt végrehajtás: A felületen található gombokra kattintunk, ha az adott funkció egy dialógust hozz elő ott módosítjuk az adatokat és ellenőrizzük az eredményt.

| Teszt | Elvárt eredmény | Eredmény | Siker/Hiba |
| ---- | ----- | ----------- | --- | 
| Admin felület megjelenés | A felületen megjelenik a felhasználók listája és egy másik tab-on keresztül elérhető a caffok listája | A felületen megjelent a felhasználók listája és elérhető a caffok listája | :heavy_check_mark: |
| Felhasználó törlése | Az adott felhasználónál a tölrés gombra kattintva a rendszerből törlésre kerül az adott felhasználó | A gombot megnyomva törlésre került a választott felhasználó | :heavy_check_mark: |
| Admin jog beállítása | Az adott felhasználónál az admin jog beállítása gombra kattintva az adott felhasználó admin jogot kap | A gombot megnyomva admin jogot kapott a választott felhasználó | :heavy_check_mark: |
| Caff törlése | Adott caffnál a tölrés gombra kattintva a rendszerből törlésre kerül a fájl | A gombot megnyomva törlésre került a választott caff | :x: |
| Caff szerkesztése | A szerkesztés gombra kattintva az adott caff-t szerkesztő dialógus jelenik. A dialógusban a mentésre kattintva a változtatások érvényre jutnak | A dialógus megjelent a választott caff adataival és mentés után a változtatások mentésre kerültek | :x: |

## Kliens unit tesztelése

Teszt terv: Az alkalmazás kliensét az angular keretrendszerébe épített unittest eszközök segítségével teszteltük.

![Kliens-unit-teszt](https://user-images.githubusercontent.com/59024572/205519060-71e6f75d-c832-4cfa-badd-3c21360dd6cd.png)

## Domain Services tesztelése

A Domain Serviceshez készültek Unit tesztek és integration tesztek is.
Statikus teszteléshez SonarCloudot használtunk.