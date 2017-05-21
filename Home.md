[![Spicy Memes logo](http://i.imgur.com/aseW37p.png)](http://spicymemes.cs.ut.ee/)

Esitatud lahendusvõtted:

# 1. Etapp

* 3.6 [[Projektiplaan]]
* 1.10 [Rakenduse koodirepositooriumi üles seadmine](https://github.com/jaagupku/spicy-memes)
* 2.10 [[Prototüüp]]

# 2. Etapp
* 1.1 [Andmete salvestamine andmebaasi](https://github.com/jaagupku/spicy-memes/wiki/Andmebaasi-lahendusv%C3%B5tted#11-andmete-salvestamine-andmebaasi)
* 1.2 [Andmebaasi andmete esitamine](https://github.com/jaagupku/spicy-memes/wiki/Andmebaasi-lahendusv%C3%B5tted#12-andmebaasi-andmete-esitamine)
* 1.3 [Agregeeritud andmete esitamine](https://github.com/jaagupku/spicy-memes/wiki/Andmebaasi-lahendusv%C3%B5tted#13-agregeeritud-andmete-esitamine)
* 1.4 Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele [viide koodi](https://github.com/jaagupku/spicy-memes/blob/etapp-2/assets/js/voting.js)
* 1.5 [Leheosade hilisem laadimine](https://github.com/jaagupku/spicy-memes/wiki/AJAX-kasutamine#15-leheosade-hilisem-laadimine)
* 1.6 Interaktiivne ehk rakendusesisene abiinfo (meemi lisamisel) [viide koodi](https://github.com/jaagupku/spicy-memes/blob/etapp-2/application/views/pages/addmeme.php#L11-L14)
* 1.8 [Meldimise (i.k. log in) järel näidatakse lehte, millele kasutaja soovis minna (st. millele viidati)](https://github.com/jaagupku/spicy-memes/wiki/Autoriseerimine#18-meldimise-ik-log-in-j%C3%A4rel-n%C3%A4idatakse-lehte-millele-kasutaja-soovis-minna-st-millele-viidati)
* 1.9 CDN failide test [viide koodi](https://github.com/jaagupku/spicy-memes/blob/etapp-2/application/views/pages/footer.php#L2-L5)
* 2.4 [[AJAX kasutamine]]
* 2.9 [[Autoriseerimine]] (st. ainult meldinutele kättesaadav funktsionaalsus ja sisu)
* 3.5 [Rakenduse ülesseadmine testkeskkonda](http://spicymemes.cs.ut.ee/)

# 3. Etapp
* 2.1 Andmete surumine [(pollimisega)](https://github.com/jaagupku/spicy-memes/blob/etapp-3/assets/js/polling.js), [kontroller](https://github.com/jaagupku/spicy-memes/blob/etapp-3/application/controllers/Main.php#L25-L42), [https://spicymemes.cs.ut.ee/new](https://spicymemes.cs.ut.ee/new), uued lisatud meemid surutakse browserisse.
* 2.2 Pangalingi kasutamine, ([viide koodi](https://github.com/jaagupku/spicy-memes/blob/etapp-3/application/views/pages/about-us.php#L32-L125)) ([https://spicymemes.cs.ut.ee/aboutus](https://spicymemes.cs.ut.ee/aboutus)) lehel saab teha annetusi.
* 2.3 [Autentimine (Facebook)](https://github.com/jaagupku/spicy-memes/wiki/Autoriseerimine#23-autentimine-facebook-kood-php-javascript)
* 2.5 Veebilehel sisu esitamine kaardil, [kood](https://github.com/jaagupku/spicy-memes/blob/etapp-3/assets/js/googlemap.js)

# 4. Etapp

* 1.7 AJAX viited (bookmarks) [profile.js](https://github.com/jaagupku/spicy-memes/blob/etapp-4/assets/js/profile.js#L22-L25), [https://spicymemes.cs.ut.ee/profile/test](https://spicymemes.cs.ut.ee/profile/test) kasutaja profiili saab tema poolt lisatud meeme sorteerida ajaxiga.
* 2.6 Võrguühenduseta kasutatav vähemalt osa funktsionaalsust, [comments.js](https://github.com/jaagupku/spicy-memes/blob/etapp-4/assets/js/comments.js), ilma võrguühenduseta salvestatakse lisatud kommentaarid local storagesse. Pärast ühenduse tagasi saamist, laetakse need üles.
* 2.7 XML-põhiste keelte kooskasutus, [meme.xsl](https://github.com/jaagupku/spicy-memes/blob/etapp-4/assets/xlst/meme_en.xsl), [meme_xml.php](https://github.com/jaagupku/spicy-memes/blob/etapp-4/application/views/pages/meme_xml.php). Millegipärast jäi see teises ja kolmandas etapis esitamata.
* 2.8 Mitmekeelne kasutajaliides - võimalus valida eesti ja inglise keele vahel

Lisaks on footerisse lisatud site-map

# 5. Etapp
* 3.2 [[Päringute arvu ja mahu piiramine]]

Funktsionaalsustest: Reportimine, admin kasutajal võimalus reporte hallata, kommentaare kustutada, kasutajaid kustutada, meemide otsimine.

# 6. Etapp
* 3.3 [[Automaattestid]]
* 3.4 [[Jõudlustestid]]

[Registreerimis/meemilisamise/logimise](http://i.imgur.com/FnOBuSw.png) valideerimis errorid parandatud. [kood](https://github.com/jaagupku/spicy-memes/commit/914207cc020c32aeae40233e2226c81c9b3b56d7)

# 7. Etapp

* Lisatud Google Analytics
* Meemide lisamiseks tuleb e-mail kinnitada
* Ja muud pisemad bug fixid ja typod.