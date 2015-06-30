## Guida per sviluppatori in aggiornamento

Piano piano aggiorno questa pagina

## Cominciamo



## Filtrare l'output

Attualmente è presente un filtro sulla variabile di output `icc_output_html`

Esempio di codice

```
function mia_funzione($content){
    return $content . 'Ciao Belli';
}
add_filter( 'icc_output_html','mia_funzione' );
```

cooming soon