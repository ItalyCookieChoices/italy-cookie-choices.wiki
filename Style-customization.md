## Template predefiniti

Attualmente ci sono tre template predefiniti:
* Default
* Center with big buttons
* Center with small buttons

## Template custom

Dalla versione 2.2.0 è possibile inserire il proprio CSS personalizzato nell'apposita textarea e selezionando la voce nella select box di scelta del template.

## Classi personalizzate

Sempre dalla 2.2.0 è possibile inserire le proprie classi personalizzate nel caso in cui per esempio si voglia sfruttare il proprio css per dare un po' di stile al banner, per esempio se si usa Bootstrap si può usare le classi per i bottoni btn btn-xxxxx inserendoli nell'apposito input.

## Come procedere alla personalizzazione

Parti dal CSS che vuoi modificare (quindi seleziona uno dei 3 template predefiniti), copi il CSS generato dal sorgente della pagina (CTRL + U per vedere il sorgente) e lo incolli nella textarea apposita del plugin,fai le modifiche che ti servono quindi nella select box (menù a tendina) selezioni custom CSS e salvi le impostazioni.

PS: Se riesci ad inserirlo minificato nella text box sarebbe l'ideale, qui uno strumento per minificare il css http://cssminifier.com/

### Standard CSS for top bar:
```
#cookieChoiceInfo{background-color: #fff;color: #000;left:0;margin:0;padding:4px;position:fixed;text-align:center;top:0;width:100%;z-index:9999;}.italybtn{margin-left:10px;}
```

### Standard CSS for top bar with big buttons

```
#cookieChoiceInfo{background-color: #fff;color: #000;left:0;margin:0;padding:4px;position:fixed;text-align:left;top:0;width:100%;z-index:9999;}.contentStyle{max-width:980px;margin-right:auto;margin-left:auto;padding:15px;}.italybtn{color:#000;padding:7px 12px;font-size:18px;line-height:18px;text-decoration:none;text-transform:uppercase;margin:10px 20px 2px 0;letter-spacing: 0.125em;display:inline-block;font-weight:normal;text-align:center;  vertical-align:middle;cursor:pointer;border:1px solid #000;background:rgba(255, 255, 255, 0.03);}.consentText{display:block}
```

### Standard CSS for top bar with small buttons

```
#cookieChoiceInfo{background-color: #fff;color: #000;left:0;margin:0;padding:4px;position:fixed;text-align:left;top:0;width:100%;z-index:9999;}.contentStyle{max-width:980px;margin-right:auto;margin-left:auto;padding:15px;}.italybtn{color:#000;padding:3px 7px;font-size:14px;line-height:14px;text-decoration:none;text-transform:uppercase;margin:10px 20px 2px 0;letter-spacing: 0.115em;display:inline-block;font-weight:normal;text-align:center;  vertical-align:middle;cursor:pointer;border:1px solid #000;background:rgba(255, 255, 255, 0.03);}.consentText{display:block}
```