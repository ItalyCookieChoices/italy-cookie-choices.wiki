# Filtri disponibili per modificare il comportamento del plugin

## Modificare l'output

Per modificare l'output del plugin puoi usare il gancio `icc_output_html` in questo modo

```
add_filter( 'icc_output_html', 'modifica_output' );

function modifica_output( $output ){
    // Codice per modificare l'output del plugin
    echo $output;

}
```

## Modificare l'array con tutti gli embed trovati (disponibile dalla versione 2.3.5)

Per modificare l'array con tutti gli script di terze parti trovate nella pagina puoi usare il gancio `icc_js_array` in questo modo:

```
add_filter( 'icc_js_array', 'modifica_array' );

function modifica_array( $array ){
    // Codice per modificare l'array del plugin
    $array[] = 'aggiungo uno script personalizzato'; 

}
```