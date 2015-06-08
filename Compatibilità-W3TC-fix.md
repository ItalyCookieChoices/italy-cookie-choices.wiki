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
