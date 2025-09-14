# PluginAssets

Namespace: `OrderNotifier`  
Korišteni helperi: `ScreenHelper`, `Debug`, `Constants`

## Opis

Klasa `PluginAssets` upravlja registracijom i učitavanjem JavaScript i CSS datoteka za Order Notifier plugin.  
Također omogućuje emitiranje podataka prema JavaScriptu, uključujući konfiguraciju REST endpointa i nonce vrijednosti, nužnih za sigurnu komunikaciju.

---

## Metode

### `enqueue_notifier_script_assets`

Glavna metoda za učitavanje skripti i stilova plugina.
Provodi provjeru konteksta (admin) i postavki plugina (scope) kako bi odlučila hoće li se učitati skripte za notifikacije.

- Scope 'everywhere': učitava skripte svugdje
- Scope 'orders_only': učitava skripte samo na WooCommerce stranicama narudžbi
- Interno poziva:
- enque_settings_assets()
- enqueue_order_scripts()
- enqueue_order_styles()

### `enque_settings_assets`

Učitava uvijek potrebne skripte i stilove za postavke plugina ili debug stranice.
Dodaje inline skriptu za inicijalizaciju select2 komponenti.

Interno poziva:

- enqueue_settings_scripts()
- enqueue_settings_styles()

### `enqueue_settings_scripts`

Registrira i učitava JavaScript datoteke za postavke plugina, uključujući:

- order-notifier-settings.js
- Lokalni select2.js
Također koristi wp_localize_script za slanje ajaxUrl i nonce vrijednosti prema JavaScriptu.

### `enqueue_settings_styles`

Registrira i učitava CSS datoteke za postavke plugina:

- order-notifier-settings.css
- select2.css

### `output_config_inline`

Ispisuje inline JavaScript s konfiguracijskim podacima za REST endpoint i nonce.
Postavlja ih u globalThis.OrderNotifierData, što osigurava dostupnost podataka prije učitavanja ESM modula.

### `enqueue_order_scripts`

Učitava sve potrebne JavaScript skripte za notifikacije:

- Klasični JS (notifier.js)
ESM moduli:
- OrderNotifierConfig.js
- BroadcastChannelHandler.js
- storage-utils.js
Glavni modul custom.js koji koristi prethodne module kao dependency

### `enqueue_order_styles`

Registrira i učitava CSS datoteke za prikaz notifikacija i oznaka:

- notifier.css
- order-notifier.css

## NAPOMENA

- Inline konfiguracija (output_config_inline) koristi globalThis zbog kompatibilnosti s type="module" skriptama u WordPress 6.5+.
- Metoda enqueue_notifier_script_assets provjerava scope plugina (everywhere ili orders_only) prije učitavanja skripti i stilova.
- Sve metode koriste Debug::log() za zapisivanje važnih koraka učitavanja.
