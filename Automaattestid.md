## Automaattestid
### Testitavad funktsionaalsused:  
* meemide kerimine
* meemide vaatamine
* meemide kommenteerimine
* meemide üles-alla hääletamine
* meemide lisamine
* meemide reportimine
* kommentaaride üles-alla hääletamine
* kommentaaride eemaldamine
* sisse logimine
* välja logimine
* registreerimine
* keele vahetamine
* otsing

### Mõningad tehtud testid, kasutades FireFox Selenium IDE 2.9.1.1
Tulemus:  
  
[![FireFox Selenium IDE automaattest](http://i.imgur.com/ebCxmHo.png)](http://i.imgur.com/ebCxmHo.png)
  
Kõik skripti käivitamiseks vajaminev asub selles zip-failis: [FireFox Selenium IDE automaattest](https://www.dropbox.com/s/75y6rey3ao9puie/FireFox%20Selenium%20IDE%20automaattest.7z?dl=0)  
Testide avamiseks ja käivitamiseks tuleb:  
* Laadida alla ülaltoodud zip fail ning see lahti pakkida - tekib kaust nimega "FireFox Selenium IDE automaattest".
* Laadida alla FireFox plugin Selenium IDE 2.9.1.1 ning see FireFoxis käivitada.
* Seejärel tuleks allalaetud pluginas avada lahtipakitud kaustas olev fail nimega "test" : File -> Open Test Suite -> test (lahtipakitud kaustas asuv skript).  
* Base URL väljale peab kirjutama: "https://spicymemes.cs.ut.ee/"
* Nüüd tuleks avanenud testid käivitada, sättides kiiruseks umbes pool (fast ja slow vahepeal, muidu võib juhtuda, et liigse kiiruse peal ei jõua teatud asjad ära laadida või mõned muud anomaaliad).  
  
Kui kõik läks hästi, siis peaksid kõik testid läbi minema.

### Testid, mis kasutavad Javat ja WebDriverit
Tulemus:

[![Selenium WebDriver tulemused](http://i.imgur.com/mu4Syoe.png)](http://i.imgur.com/mu4Syoe.png)

Skripti käivitamiseks on vaja Java JRE-d või JDK-d. Navigeerige kausta `/test` ja käivitage käsk `gradlew clean test` (Töötab ainult Windowsil). [Test kaust repos](https://github.com/jaagupku/spicy-memes/tree/etapp-6/test/src/test/java)