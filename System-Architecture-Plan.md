# A rendszer architektúrája

## A rendszer struktúrája

A rendszert három fő részre bontottuk: WebServer (webclient), BackEnd és CIFF/CAFF GeneratR.

Meetingek és beszélgetések eredményeképpen meghatároztuk, hogy az alkalmazást konténerizáltan szeretnénk kiadni, ezért az adattárak is a projekt részét képezik, bár nem terveztünk külön fejleszteni, de mivel azonos privát kapcsolat köti össze az alkalmazás további részével, így nem tekintjük külső forrásnak.

**WebServer:** Ez a rész felelős a felhasználói felület megjelenítéséért. Itt tudnak a felhasználók bejelentkezni, a könyvtárban keresni, letölteni, feltölteni és megjegyzést tenni. Kritikus logikát nem valósít meg, csak továbbítja a BackEnd alkalmazásnak.

**BackEnd:** Ez fogja össze a rendszer által nyújtott szolgáltatásokat. Ebben a modulban valósul meg az üzleti logika nagy része, ahogyan az 1. ábrán is látható. A modul három fő komponensből épül fel. Az „**AA Comp**” felelős a felhasználók bejelentkeztetéséért és a kérések autorizálásáért. A „**CAFF manager component**” felel a CAFF-okon végzett CRUD műveletekért, továbbá ez a komponens menedzseli a kommenteket is. a „**User manager component**” fele a felhasználói adatok biztonságáért és bizalmasságáért. Ez a modul felelős a felhasználói adatok CRUD műveleteiért is.

**CIFF/CAFF generatR:** Ez az alkalmazás natív komponense. Itt valósul meg a CAFF fájlok feldolgozása. Ez a modul felelős továbbá előnézetet generálni egy megadott CAFF-hoz.

![image](https://user-images.githubusercontent.com/59024572/196628929-5d8d743c-81f8-47ca-b105-6b8b52602185.png)

## A rendszer viselkedése
A rendszer legfőbb viselkedései:

![image](https://user-images.githubusercontent.com/59024572/196629105-96c448a4-c894-4721-bedf-575fac764aa6.png)

![image](https://user-images.githubusercontent.com/59024572/196629154-a5f2bc83-d6f1-4a5d-b638-18bfbcd23680.png)

# Követelmények

A rendszer egy online áruház, amiben egyedi formátumú animált képeket lehet böngészni. A szoftver a CAFF (CrySyS Animated File Format) formátumot támogatja. A teljes rendszer tartalmaz egy HTTP(S) protokollon elérhető távoli szolgáltatást, valamint az ahhoz tartozó webes klienst.

## Funkcionális követelmények

Mivel a rendszernek többféle felhasználója is lesz (nem bejelentkezett felhasználó, bejelentkezett felhasználó, adminisztrátor), sokféle felhasználási szcenárióra kell felkészíteni. A legfontosabb felhasználási szcenáriókat a 1. ábra foglalja össze.

- A nem bejelentkezett felasználó számára lehetővé kell tenni a regisztrációt, belépést és a CAFF fájlok keresését.
- A bejelentkezett felhasználóknak tudniuk kell CAFF fájlokat letölteni, feltölteni, keresni és megjegyzést fűzni hozzájuk.
- Az adminisztrátor képes CAFF fájlok törlésére, illetve a CAFF fájlokhoz tartozó adatok módosítására, továbbá a regisztrált felhasználók törlésére.

![use_case_diagramm](https://user-images.githubusercontent.com/59024572/196627214-fbd1a07a-1f25-486e-96a2-b4431aa41759.png)

## Biztonsági követelmények és célok

A rendszer működtetéséhez szükség lesz az egyes felhasználók autentikációs adatainak tárolására, valamint az általuk feltöltött CAFF fájlok és a hozzájuk fűzött megjegyzések perzisztens adattárolóba helyezésére. A tárolt adatok között kapcsolatokat is kell létesíteni, a felhasználókat össze kell kötni az általuk feltöltött CAFF fájllal és az általuk írt megjegyzésekkel is.

Az online áruház rendszerének szoftverbiztonsági követelményeit a következő kategóriákban határozzuk meg.

- Bizalmasság
    - A felhasználók személyes adatait csak ők maguk, illetve az adminisztrátorok ismerhetik meg. Az adminisztrátorok számára biztosítani kell a megismerhetőséget, hogy meg lehessen határozni, ki milyen adatot módosított vagy törölt.

- Integritás
   
    - Csak a bejelentkezett felhasználók és adminisztrátorok tehetnek megjegyzéseket a CAFF fájlokhoz.
    - Csak a bejelentkezett felhasználók és adminisztrátorok tölthetnek fel CAFF fájlt.
    - Csak a bejelentkezett felhasználók és adminisztrátorok tölthetnek le CAFF fájlt.
    - Csak az adminisztrátorok törölhetnek CAFF fájlokat.
    - Csak az adminisztrátorok törölhetnek megjegyzéseket.
    - Csak az adminisztrátorok törölhetnek felhasználókat.

- Elérhetőség
    - A felület csak a karbantartási időszakokon kívül érhető el.

- Autentikáció
    - A felhasználók csak bejelentkezés után tehetnek megjegyzéseket CAFF fájlokhoz.
    - A felhasználók csak bejelentkezés után tölthetnek fel CAFF fájlokat.
    - A felhasználók csak bejelentkezés után tölthetnek le CAFF fájlokat.

- Autorizáció
    - A megjegyzés CAFF fájlhoz fűzése szerepkörhöz kötött tevékenység.
    - A CAFF fájl feltöltése szerepkörhöz kötött tevékenység.
    - A CAFF fájl letöltése szerepkörhöz kötött tevékenység.
    - A CAFF fájl törlése szerepkörhöz kötött tevékenység.
    - Egy felhasználó törlése szerepkörhöz kötött tevékenység.

- Auditálás
    - A felhasználók tevékenységét naplózni kell.

A követelmények ismeretében meghatározhatjuk a megvalósítandó biztonsági célokat: a biztonságos adattárolást, a naplózást, a szerepkör alapú hozzáférésvédelmet, illetve a felhasználói fiókok menedzsmentjét.

![threat](https://user-images.githubusercontent.com/26201759/196775913-7fe82551-b5ac-4a40-89c4-dc3b38b4750c.png)

# Threat assessment

## Assetek megállapítása

A Threat, Risk, Vulnerability Analysis során háromfajta assetet különböztetünk meg:

- emberi assetek (felhasználók és adminok),

- logikai assetek (adatok és információk tárolása, feldolgozása),

- fizikai assetek (hardver elemek).

Jelen esetben az emberi assetek az egyes felhasználótípusok, akik interakcióba lépnek a rendszerrel. Az alkalmazás kidolgozása folytán háromféle emberi assetet állapítottunk meg: egy admin jogút, egy általános jogút és egy nem bejelentkezett felhasználót.  

A nem bejelentkezett felhasználóknak lehetőségük van regisztrálni, bejelentkezni és megtekinteni az oldal publikus anyagait. Az általános felhasználó rendelkezik hozzáféréssel a saját profiljának adataihoz, az alkalmazás publikusan elérhető anyagaihoz, és lehetősége van CAFF fájlok fel- és letöltésére, valamint hozzászólások rögzítésére. Végül az admin felhasználónak lehetősége van fájlok törlésére, adatok módosítására és regisztrált felhasználók törlésére. Az egyes felhasználók elkülönített szerepkörökkel rendelkeznek; hogy ezek a szerepkörök szeparáltan maradjanak, egy hozzáférésvédelmi komponensre lesz szükség.

A logikai assetek az egyes felhasználók use-caseiből adódó információk. Ide tartoznak az egyes felhasználók személyes adatai és az egyes CAFF és CIFF fájlokat reprezentáló adatok.

![image](https://user-images.githubusercontent.com/59024572/196624229-1d654e99-f676-4a48-80b4-ae6bf12567f0.png)

A rendszer üzemeltetéséhez szükség lesz fizikai assetekre is. Mivel az alkalmazásnak támogatnia kell több felhasználó távoli hozzáférését, szükség lesz szerverekre, amiken a szoftvereket futtatjuk, valamint a távoli hozzáférést biztosító eszközökre is. A feladat során készíteni fogunk egy webalkalmazást, amire a hallgató böngészőn keresztül fog tudni csatlakozni, ehhez szükség lesz egy webszerver elkészítésére.

## Támadó modell

A veszélyforrások azonosításához a STRIDE keretrendszert alkalmaztuk:
- Megszemélyesítés (Spoofing)
    - A támadók az egyes felhasználók kommunikációját lehallgathatják, és megszerezhetik bejelentkezési adataikat.
    - A támadók kódrészletet küldhetnek fel, bejelentkezési adatként.

 - Hamisítás (Tampering)
    - A támadó HTML-kódba ágyazott javascript szkriptet adhat meg olyan front end elemekbe, ahol szöveges adatot kérünk meg a felhasználótól.

 - Tevékenységek letagadása (Repudation)
    - A támadó kitöröl nagyobb mennyiségű szükséges adatot, vagy véletlenszerű adatokat törölnek, ezáltal adatvesztést okoznak.

- Információszivárgás (Information disclosure)
    - A támadó konzol- vagy hibaüzenetet ér el az alkalmazásból, ezzel olyan privát információkhoz juthat, amik kárt okoznak a felhasználókban, vagy segítségére válhat az alkalmazásban hagyott rések kiaknázásában.

 - Szolgáltatás-megtagadás (Denial Of Service)
    - A támadó eláraszthatja az alkalmazásunkat szimultán kérések sokaságával, aminek eredményeképpen a szerverünk túlterhelt lesz, és nem lesz képes válaszolni a tényleges kérésekre.

- Jogosultsági szint emelése
    - Egy design flaw kiaknázásával a támadó növeli a jogosultsági szintjét, ezáltal olyan metódusokkal tud hozzáférni, amiket nem alkalmazhatna. Pl. bejelentkezett felhasználó adminjogosultságot szerez.

## Szükséges biztonsági követelmények

A korábbi abuse-case-ek figyelembevétele után a következő biztonsági követelményeket állapítottuk meg. (Fontos figyelembe venni, hogy az előző szekcióban felvetett problémákra egyértelmű megoldást nem minden esetben lehet találni, az alkalmazás elkészítésekor arra törekszünk, hogy egy közeli megoldást találjunk.)

Az egyes felhasználók azonosítása érdekében szükség lesz egy autentikációs komponensre, aminek segítségével az egyes felhasználók és szerepköreik beazonosíthatóak lesznek. Mivel a csatorna, amin keresztül áramlanak az adatok a böngésző és a webszerver között, nem biztonságos, fel kell készülni arra az esetre, hogy a támadó lehallgatja azt. Ezért az egyes felhasználók jelszavainak titkosítása szükséges.

Az egyes feladatkörök szeparálhatósága érdekében szükség lesz egy autorizációs komponensre, aminek segítségével az egyes mechanizmusok csak adott szerepkörű felhasználóknak lesznek elérhetők.

Egy biztonságos hozzáállásnak mondható az, hogy ahol lehetséges, a felhasználó által megadott adatokat esetleges veszélyforrásnak tekintsük. Egy jó példa abuse-case erre a keresőmezők általános mechanizmusának biztonságosabbá tétele. Amikor valamilyen szöveges kifejezésre szűrűnk az oldalon, akkor gyakran, ha nincs találat az általunk megadott szövegre, akkor az oldal kiírja a megadott keresőszavakat, hogy ellenőrizhessük, hogy azokat jól írtuk-e. Amennyiben egy HTML script tagbe vagy egy iframe-be ágyazott kódot adott meg a támadó ebben a mezőben, akkor az adott szkript futtatásra kerül. Erre egy bevett szokás az adatok validálása, mielőtt rendeltetésszerűen alkalmaznánk azokat.  

Az alkalmazás rendelkezni fog logger komponenssel, ezáltal ellenőrizhetjük a nem tervezett, ismeretlen eredetű módosításokat a rendszeren.

A DDoS elleni támadásokkal szembeni védekezésre egy jó kezdet, ha lekorlátozzuk az adott cookie-val rendelkező felhasználó kéréseinek számát egy alacsonyabb számra, amin felül a kérés eldobásra kerül. Ennek megvalósításának megsegítésére a modernebb webszervercsomagok rendelkeznek könyvtárakkal.

A jogosultsági szint növelésének kivédése és az adatszivárgások elkerülése figyelmet és biztonságos tervezést igényel, hogy a felhasználó ne találjon kiaknázható hibákat. Ez azt igényli, hogy indokolatlanul ne szolgáltassunk elhagyható adatot a komponensek közül, és ne engedjük meg, hogy a hiba- és konzolüzenetek visszajussanak nyers formában a felhasználóhoz.

# Tesztelési terv

Az alkalmazás tesztelésének célja, hogy még a fejlesztés közben megállapítsuk és megtaláljuk az alkalmazásunknak azon hibáit, melyek valamilyen sérülékenységet eredményeznek. Ezen felül az alkalmazás tesztelésével tudjuk biztositani, hogy minden ténykedés a követelmények között megfogalmazott módon működik. Az alkalmazásunkat mind statikus, mind dinamikus eszközökkel is tesztelni fogjuk.

## Statikus analízis

Az alkalmazásunk kódbázisán a fejlesztés során code review-t fogunk alkalmazni, manuális és automatizált módon. Ezeknek a módszereknek célja, hogy már a fejlesztés közben kiszúrjuk a hibákat és biztonsági kockázatokat okozó kódrészeket.

 - **Manuális code review:** Mielőtt a githubon egy pull request lezárásra kerülne, minden csapattagnak végig kell nézni a pull request-et, és ha mindenki mindent rendeben talált a változtatásokban, akkor kerülhet a pull request lezárásra.

 - **Automatikus code review:** Automatikus analízis toolként a **Sonar**-t fogjuk használni. Az ilyen tesztelési módszernek a célja, hogy kódolás közben meg tudjuk találni és megoldani az esetleges bugokat és biztonsági problémákat okozó kódrészleteket.

## Dinamikus analízis

Dinamikus analízis elvégzésének a célja, hogy a már működőképes komponenseket futtatás közben teszteljük, meggyőződjünk helyes működésükről.  

A különböző komponensesek tesztelése:
 - **Natív komponens:** A C++ nyelven íródott feldolgozó komponensünkön a fuzzing technikát fogjuk alkalmazni, az afl eszköz segítségével. Ezen tesztelés célja, hogy minél több random inputtal tudjuk a komponenst tesztelni, ezáltal kiszűrve az esetleges hibákat. Ebben a komponensben előforduló legfőbb hibák memóriahasználattal kapcsolatosak, hiszen ha valamilyen memóriával kapcsolatos sérülékenység keletkezik az alkalmazásunkban, azt a támadók könnyedén kihasználhatják, ezért ezen hibák kiszűrése a legfontosabb.
 - **Szerver oldali komponens:** A szerveroldali komponens helyes működését unit tesztekkel és integrációs tesztekkel fogjuk ellenőrizni. A unit és integrációs teszteknek a fő célja, hogy ellenőrizzük, hogy a funkcionális és biztonsági követelményeknek megfelel-e a szerveroldali komponensünk.
 - **Web kliens:** A webes kliens működését unit tesztekkel fogjuk ellenőrizni. A unit teszteknek a fő célja, hogy ellenőrizzük, hogy a funkcionális és biztonsági követelményeknek megfelel-e a webes kliensünk.

Az előbb említett tesztmódszereken felül a már működő alkalmazásunkat manuális tesztelésnek fogjuk alávetni, különösen figyelve arra, hogy a biztonsági követelmények és célok részben megfogalmazott kikötéseknek az alkalmazás megfeleljen.