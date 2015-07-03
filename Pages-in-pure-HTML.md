Ci sono due modi per inserire il banner in pagine in puro HTML

## Primo metodo

Italy Cookie Choices utiliza l'omonimo plugin cookiechoices di google reperibile a questo indirizzo https://www.cookiechoices.org/ in cui trovate anche gli esempi di codice da utilizzare, la versione originale non ha le funzioni avanzate della versione presente nel plugin di WordPress

## Secondo metodo

Siccome in Italy Cookie Choices il plugin javascript di google è pesantemente modificato per integrarsi al meglio con la funzionalità php del plugin quello che consiglio è di configurare direttamente Italy Cookie Choices in una installazione di WordPress anche in un ambiente locale (per esempio installato sul tuo pc usando [XAMPP](https://www.apachefriends.org/it/index.html)) e quindi copiare lo snippet generato che si trova all'interno del sorgente della pagina (da browser premere ctrl + u e cercare il codice dopo `<!-- Italy Cookie Choices -->`) quindi copiare e incollare prima della chiusura di body </body> della tua pagina HTML.

ES:
```
    <!-- Italy Cookie Choices -->< style...
    //codice
    </ noscript>
    </body>
</html>
```

Il codice generato non ha nessuna dipendenza (jQuery o altri frameworks).

Per ovvie ragioni in una pagina HTML non è possibile usufruire delle funzionalità di blocco del plugin ma solo del banner e relativa accettazione, nel caso si volessero bloccare eventuali widget di terze parti bisogna agire in modo diverso e utilizzando solamente javascript

(Seguirà una guida dedicata)