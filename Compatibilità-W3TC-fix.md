Occorre però fare alcune modifiche. Non so se sarà possibile automatizzarle:

**.htaccess**

Aggiungere 
```
RewriteCond %{HTTP_COOKIE} displayCookieConsent [NC]
```

```
# BEGIN W3TC Page Cache core
<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteBase /
    RewriteCond %{HTTP_COOKIE} w3tc_preview [NC]
    RewriteRule .* - [E=W3TC_PREVIEW:_preview]
    RewriteCond %{REQUEST_METHOD} !=POST
    RewriteCond %{QUERY_STRING} =""
    RewriteCond %{HTTP_COOKIE} displayCookieConsent [NC]
    RewriteCond %{HTTP_COOKIE} !(comment_author|wp\-postpass|w3tc_logged_out|wordpress_logged_in) [NC]
    RewriteCond "%{DOCUMENT_ROOT}/wp-content/cache/page_enhanced/%{HTTP_HOST}/%{REQUEST_URI}/_index%{ENV:W3TC_PREVIEW}.html" -f
    RewriteRule .* "/wp-content/cache/page_enhanced/%{HTTP_HOST}/%{REQUEST_URI}/_index%{ENV:W3TC_PREVIEW}.html" [L]
</IfModule>
# END W3TC Page Cache core
```

**advanced-cache.php**

aggiungere
```
if ( !isset( $_COOKIE['displayCookieConsent'] ) ){
    return;
}
```

```
<?php
if ( !isset( $_COOKIE['displayCookieConsent'] ) ){
    return;
}
/**
 * W3 Total Cache advanced cache module
 */
if (!defined('ABSPATH')) {
    die();
}
.......
```


Per WP SUper Cache

se si utilizza 
**Utilizza PHP per servire i file in cache.**
aggiungere in advanced-cache.php (in principio)

```
if ( !isset( $_COOKIE['displayCookieConsent'] ) ){
    return;
}
```
**Verificare ugualmente che non vi sia lo snippet di WPSuperCache nel file .htaccess**

Se si utilizza
**Utilizza mod_rewrite per servire i file in cache. (Raccomandato)**

aggiungere nell'.htaccess
prima della riga
```
RewriteCond %{HTTP:Cookie} !^.*(comment_author_|wordpress_logged_in|wp-postpass_).*$
```
la riga
```
RewriteCond %{HTTP:Cookie} displayCookieConsent [NC]
```


I plugin possono modificare il file htaccess, dunque o lo si controlla ad ogni azione sui plugin effettuata nell'admin Wordpress o si rendono non modificabile automaticamente.


Inoltre,
entrambi i plugin automodificano il file advanced-cache.php
eliminando il codice inserito

P.S.:
vi fornisco anche anche un'altra possibilita (alternativa alla modifica in advancedd-cache.php)
nel wp-config.php
**sostituire la riga
```
define('WP_CACHE', true);
```
**con**
```
if ( !isset( $_COOKIE['displayCookieConsent'] ) ){
    /** Disable Cache */
    define('WP_CACHE', false); // Added by ItalyCookieChoices
} else {
    /** Enable W3 Total Cache */
    define('WP_CACHE', true); // Added by W3 Total Cache
}
```

More info https://github.com/ItalyCookieChoices/italy-cookie-choices/pull/52