# A rendszer architektúrája 	 

## A rendszer struktúrája 

A rendszert három fő részre bontottuk, WebServer (webclient), BackEnd és CIFF/CAFF GeneratR. 

Meetingek és beszélgetések következményében meghatároztuk, hogy az alkalmazást konténerizáltan szeretnénk kiadni, ezért az adattárak is a projekt részét képezik, bár nem terveztünk külön fejleszteni, de mivel azonos privát kapcsolat köti össze az alkalmazás további részével, így nem tekintjük külső forrásnak. 

**WebServer:** Ez a rész felelős a felhasználói felület megjelenítéséért. Itt tudnak a felhasználók bejelentkezni, a könyvtárban keresni, letölteni, feltölteni és megjegyzést tenni. Kritikus logikát nem valósít meg, csak továbbítja a BackEnd alkalmazásnak. 

**BackEnd:** Ez fogja össze a rendszer által nyújtott szolgáltatásokat. Ebben a modulban valósul meg az üzleti logika nagy része, ahogyan az 1. ábrán is látható. A modul három fő komponensből épül fel. Az „**AA Comp**” felelős a felhasználók bejelentkeztetésére és a kérések autorizálására. A „**CAFF manager component**” felel a CAFF-okon végzett CRUD műveletekért, továbbá ez a komponens menedzseli a kommenteket is. a „**User manager component**” fele a felhasználói adatok biztonságáért és bizalmasságáért. Ez a modul felelős a felhasználói adatok CRUD műveleteiért is. 

**CIFF/CAFF generatR:** Ez az alkalmazás natív komponense. Itt valósul meg a CAFF fájlok feldolgozása. Ez a modul felelős továbbá generálni előnézetet egy megadott CAFF-hoz.

![image](https://user-images.githubusercontent.com/59024572/196628929-5d8d743c-81f8-47ca-b105-6b8b52602185.png)

## A rendszer viselkedése
A rendszer legfőbb viselkedései:

![image](https://user-images.githubusercontent.com/59024572/196629105-96c448a4-c894-4721-bedf-575fac764aa6.png)

![image](https://user-images.githubusercontent.com/59024572/196629154-a5f2bc83-d6f1-4a5d-b638-18bfbcd23680.png)
