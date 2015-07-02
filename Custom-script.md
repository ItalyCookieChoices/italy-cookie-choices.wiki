## Cosa blocca esattamente il plugin

Il plugin blocca tutti quegli snippet contenuti nei tag: `<script></script>` `<iframe></iframe>` `<embed></embed>` dentro body, sono esclusi gli hook wp_header() e wp_footer() i quali dovranno essere aggiunti a mano, vedi sotto:

## Come trovare gli script da bloccare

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

## Come evitare che vengano bloccati script che non installano cookie (slider ecc)

Dalla versione 2.2.0 è possible non bloccare quegli script (o altri contenuti bloccati dal plugin) semplicemente aggiungendo il relativo snippet nell'apposita nuova textarea del pannello del plugin come indicato sopra.

Inoltre sia per esclusione custom script da blocco automatico body, sia per blocca custom script in head e footer è possibile usare una specie di esperssione regolare:
Per esempio:
`<script src="/assets/js/<---------SOMETHING--------->.js" ></script>`
oppure
`<script<---------SOMETHING--------->esempio-facebook<---------SOMETHING--------->></script>`

include tutti gli script javascript del tipo:

```
<script src="/assets/js/file1.js"></script>
<script src="/assets/js/file2.js"></script>
<script src="/assets/js/dir1.file3.js ></script>
<script src="/assets/js/dir1/subdir2/file4.js ></script>
```

Per bloccare uno snippet e non solo un file esterno la sintassi è simile a questa:

```
<script><---------SOMETHING--------->GoogleAnalyticsObject<---------SOMETHING---------></script>
```

e bloccherà questo snippet:
```
<script>(function(b,o,i,l,e,r){b.GoogleAnalyticsObject=l;b[l]||(b[l]=function(){(b[l].q=b[l].q||[]).push(arguments)});b[l].l=+new Date;e=o.createElement(i);r=o.getElementsByTagName(i)[0];e.src='https://www.google-analytics.com/analytics.js';r.parentNode.insertBefore(e,r)}(window,document,'script','ga'));ga('create','UA-xxxxxxx-x','auto');ga('send','pageview');</script>
```