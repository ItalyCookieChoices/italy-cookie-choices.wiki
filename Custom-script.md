## Cosa blocca esattamente il plugin

Il plugin blocca tutti quegli snippet contenuti nei tag: `<script></script>` `<iframe></iframe>` `<embed></embed>`

## Come trovare gli script

Premendo CTRL + U sul browser si aprirà una nuova tab/pagina in cui ci sarà il codice sorgente reale della pagina, ovvero quello che il server invia al browser.
In questa pagine si deve ricercare la parte di codice che sarà da inserire nella textarea, per fare una ricerca si usa la combinazione di tasti CTRL + F, nel campo di ricerca si può inserire per esempio `<script` e vedere in quale tag è prsente lo script che installa cookie e che non viene bloccato, una volta trovato copiare l'intero snippet compreso del suo tag contenitore, es: `<script>...</script>` e inserirlo nella textarea apposita.

## Esempio di come inserire gli script da bloccare:

Cercare lo script nel codice sorgente della pagina (da browser ctrl + u) e inserire così com'e nella text area separando gli script con `<---------SEP--------->`

**Es google analitycs minificato:**
```
<script>(function(b,o,i,l,e,r){b.GoogleAnalyticsObject=l;b[l]||(b[l]=function(){(b[l].q=b[l].q||[]).push(arguments)});b[l].l=+new Date;e=o.createElement(i);r=o.getElementsByTagName(i)[0];e.src='https://www.google-analytics.com/analytics.js';r.parentNode.insertBefore(e,r)}(window,document,'script','ga'));ga('create','UA-xxxxxxx-x','auto');ga('send','pageview');</script>
```

**Es Facebook non minificato:**
```
<div id="fb-root"></div>
<script>(function(d, s, id) {
  var js, fjs = d.getElementsByTagName(s)[0];
  if (d.getElementById(id)) return;
  js = d.createElement(s); js.id = id;
  js.src = "//connect.facebook.net/it_IT/sdk.js#xfbml=1&version=v2.3&appId=150302815027430";
  fjs.parentNode.insertBefore(js, fjs);
}(document, 'script', 'facebook-jssdk'));</script>
```

**Es script esterno:**
```
<script async src="//192.168.1.10/italystrap/js.js"></script>
```

Quindi il risultato dovrebbe essere questo>

```
<script>(function(b,o,i,l,e,r){b.GoogleAnalyticsObject=l;b[l]||(b[l]=function(){(b[l].q=b[l].q||[]).push(arguments)});b[l].l=+new Date;e=o.createElement(i);r=o.getElementsByTagName(i)[0];e.src='https://www.google-analytics.com/analytics.js';r.parentNode.insertBefore(e,r)}(window,document,'script','ga'));ga('create','UA-xxxxxxx-x','auto');ga('send','pageview');</script>
<---------SEP--------->
<div id="fb-root"></div>
<script>(function(d, s, id) {
  var js, fjs = d.getElementsByTagName(s)[0];
  if (d.getElementById(id)) return;
  js = d.createElement(s); js.id = id;
  js.src = "//connect.facebook.net/it_IT/sdk.js#xfbml=1&version=v2.3&appId=150302815027430";
  fjs.parentNode.insertBefore(js, fjs);
}(document, 'script', 'facebook-jssdk'));</script>
<---------SEP--------->
<script async src="//192.168.1.10/italystrap/js.js"></script>
```