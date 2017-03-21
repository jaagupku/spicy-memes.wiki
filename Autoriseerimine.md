## 2.9 Ainult meldinutele kättesaadav funktsionaalsus ja sisu

Autoriseeritud kasutajatad saavad lisada meeme ning kommentaare. Autoriseerimata kasutajatel puudub link meemi lisamiseks, ning kui ta kirjutab `/index.php/meme/add`, siis suunatakse ta `/index.php/login`. Meemi vaatamise lehel autoriseerimata kasutajal puudub võimalus kommentaari lisada.

Ainult meldinud kasutajad saavad lisada kommentaare, ning üles/alla hääletada.

## 1.8 Meldimise (i.k. log in) järel näidatakse lehte, millele kasutaja soovis minna (st. millele viidati)

Näide: [http://spicymemes.cs.ut.ee/index.php/meme/add](http://spicymemes.cs.ut.ee/index.php/meme/add), suunab logimata kasutaja logimis lehele, ja pärast logimist tagasi meemi lisamis lehele.

[Link1](https://github.com/jaagupku/spicy-memes/blob/etapp-2/application/controllers/Users.php#L108)

Ja kontrolleris, iga vaate laadimise juures on [Link2](https://github.com/jaagupku/spicy-memes/blob/etapp-2/application/controllers/Meme.php#L57)

## 2.3 Autentimine (Facebook)
