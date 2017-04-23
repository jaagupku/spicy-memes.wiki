### Näitajad

Kasutasin [https://tools.pingdom.com](https://tools.pingdom.com) /new lehel (ilma HTTPS-ita), kus on 3 pilti ja 2 videot.

| Näitaja                       | Enne                   | Pärast       |
|-------------------------------|------------------------|--------------|
| Alla laetavate elementide arv | 69                     | 18           |
| PageSpeedi indeks             | 58/72 (mobile/desktop) | 83/94        |
| Pingdom performance grade     | 80 - 82                | 96           |
| Lehe esitamiseks kulunud aeg  | 2.1s += 0.2            | 0.42s +- 0.2 |
| Lehe andme maht               | 1.25 MB                | 378.9 kB     |

### Alla laetud elemendid
[Enne](https://github.com/jaagupku/spicy-memes/blob/master/wiki/before.pdf)
[Pärast](https://github.com/jaagupku/spicy-memes/blob/master/wiki/after.pdf)

### Lahendused, mida soovitati kasutada lehe optimeerimiseks või mille kasutamist kaaluti optimeerimise käigus
* Eliminate render-blocking JavaScript and CSS in above-the-fold content
* Enable compression (Compress components with gzip)
* Leverage browser caching (Add Expires headers)
* Minify HTML
* Minify CSS (Minify JavaScript and CSS)
* Minify JavaScript (Minify JavaScript and CSS)
* Make fewer HTTP requests

### Lahendus võeti kasutusele või mitte
* Eliminate render-blocking JavaScript and CSS in above-the-fold content (Ei võetud kasutusele, kuna kohu lehe välimus sõltub bootstrapist ja selle hilisem laadimine muudaks tunduvalt lehe kujundust)
* Enable compression [link](https://github.com/jaagupku/spicy-memes/commit/97ca148d0ef9ae2adc45c719d35ae3722f036a80) (lehe admete maht 1.11 MB\* (enne 1.25MB)
* Leverage browser caching [link](https://github.com/jaagupku/spicy-memes/commit/a2ef529e7a6e5263997b0647cb173c430fe3e69d) (32 faili loeti kõvakettalt teist korda lehte laadides)
* Minify HTML [link](https://github.com/jaagupku/spicy-memes/commit/99a8f003a408c111171ce57ad0b8ccddbc8007c3) ("new" faili suurus nüüd 12.5 kB (enne 15.3 kB))
* Minify CSS [link](https://github.com/jaagupku/spicy-memes/commit/41409877baebff0a3b827354d5702d4c4ad5a203) (lehe suurus 0.8 kB väiksem**)
* Minify JavaScript [link](https://github.com/jaagupku/spicy-memes/commit/41409877baebff0a3b827354d5702d4c4ad5a203) (lehe suurus 0.8 kB väiksem**)
* Make fewer HTTP requests ([link](https://github.com/jaagupku/spicy-memes/commit/48162aa2fcb1568446e713a80d6140adb6afe5a1) ja [link](https://github.com/jaagupku/spicy-memes/commit/9fc403a8dca4bbd7369f8259c3a35b49663a60e7)), [link](https://github.com/jaagupku/spicy-memes/commit/b2e8647279f62a1e7e759b7da28cdd6066e3f600) (alla laetavate elementide arv 18 (enne 69))

\* kaasa arvatud minify HTML
\*\* nii js kui ka css on minimiseeritud