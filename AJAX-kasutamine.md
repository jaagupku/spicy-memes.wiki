### 2.4 AJAX kasutamine

Kasutame XML ja XSLT kombinatsiooni, sest me uuendame lehe alamosa. Kui kasutaja jõuab lehe alumisse ossa, kutsutakse AJAXiga serverist uued meemid, ning lisatakse alla juurde. Viide [kontrollerisse](https://github.com/jaagupku/spicy-memes/blob/etapp-2/application/controllers/Main.php#L26-L47), viide [javascript](https://github.com/jaagupku/spicy-memes/blob/etapp-2/assets/js/main.js#L23-L43) faili, vaate [fail](https://github.com/jaagupku/spicy-memes/blob/etapp-2/application/views/pages/meme_xml.php) ja xslt [fail](https://github.com/jaagupku/spicy-memes/blob/etapp-2/assets/xlst/meme.xsl).

### 1.5 Leheosade hilisem laadimine

Lehte alla poole kerides laetakse uusi meeme ülal kirjeldatud AJAXiga. [viide koodi](https://github.com/jaagupku/spicy-memes/blob/etapp-2/assets/js/main.js#L5-L15)

    function yHandler() {
    	var body =document.getElementById('memebody');
    	var contentHeight = body.offsetHeight;
        var y = window.pageYOffset + window.innerHeight;
        if(y + 400 >= contentHeight){
            window.onscroll = null;
            if ($('.meme').length < 50) {
                loadMore();
            }
        }
    }

    window.onscroll = yHandler;
