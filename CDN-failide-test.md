[Viide koodi]()

Algul laetakse `jquery.min.js` ajax.googleapis.com CDN-ist. Järgmine rida kontrollib, kas see laaditi alla, kui mitte siis kasutatakse oma serveris asuvat `jquery.min.js` skripti.

    <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.12.4/jquery.min.js"></script>
    <script>window.jQuery || document.write('<script src="/assets/js/jquery.min.js">\x3C/script>')</script>