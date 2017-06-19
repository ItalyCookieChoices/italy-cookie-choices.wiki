Allo stato attuale esiste la possibilità direttamente modificando il codice di Google Analytics di evitare il passaggio dati con qualsiasi altro strumento di remarketing e con qualsiasi tipo di demografica, qui di seguito lo snippet:

```
<script>
  (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
  (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
  m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
  })(window,document,'script','//www.google-analytics.com/analytics.js','ga');

  ga('create', 'UA-XXXXXXX-X',  {'siteSpeedSampleRate': 100, 'anonymizeIp': true, 'storage': 'none', 'clientId': window.localStorage.getItem('ga_clientId')});
  ga(function(tracker) {
    window.localStorage.setItem('ga_clientId', tracker.get('clientId'));
  });
  ga('send', 'pageview');

</script>
```

Qui il link con maggiori dettagli sul codice http://seoblog.giorgiotave.it/cookie-law-google-analytics/5192

## Discussione sul forum sulla configurazione per analytics

https://wordpress.org/support/topic/blocking-google-analytics-2/

## Configurazione base con google analytics universal

Il codice è stato copiato dal sorgente della pagina ed inserito nella apposita text area, se per qualche ragione il codice presente nel sorgente non combacia con quello usato per il blocco allora il blocco non funzionerà.

![](http://www.overclokk.net/italy-cookie-choices/configurazione-base-universal-analytics.jpg)