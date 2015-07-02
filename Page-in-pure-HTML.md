Ci sono due modi per inserire il banner in pagine in puro HTML

## Primo metodo

Italy Cookie Choices utiliza l'omonimo plugin cookiechoices di google reperibile a questo indirizzo https://www.cookiechoices.org/ in cui trovate anche gli esempi di codice da utilizzare, la versione originale non ha le funzioni avanzate della versione presente nel plugin di WordPress

## Secondo metodo

Siccome in Italy Cookie Choices il plugin javascript di google è pesantemente modificato per integrarsi al meglio con la funzionalità php del plugin quello che consiglio è di configurare direttamente lo snippet in un WordPress anche locale e quindi copiare lo snippet generato ed incollarlo prima della chiusura di `body`.

ES:
```
    <!-- Codice Italy Cookie Choices -->
    </body>
</html>
```

Il codice generato non ha nessuna dipendenza (jQuery o altri frameworks).

Per ovvie ragioni in una pagina HTML non è possibile usufruire delle funzionalità di blocco del plugin ma solo del banner e relativa accettazione, nel caso si volessero bloccare eventuali widget di terze parti bisogna agire in modo diverso e utilizzando solamente javascript

(Seguirà una guida dedicata)