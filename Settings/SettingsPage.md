# SettingsPage

Namespace: `OrderNotifier\Admin`  
Korišteni helperi: `Debug`, `StorageHelper`, `Constants`  
Trait: `SettingsSanitizerTrait`

## Opis

Klasa `SettingsPage` upravlja registracijom, spremanjem i prikazom svih postavki Order Notifier plugina kroz WordPress/WooCommerce Settings API.  
Osigurava prikaz administratorske stranice s postavkama, validaciju i sanitizaciju unosa, te definiranje svih dostupnih polja.

---

## Metode

### `add_settings_page`

Dodaje stranicu postavki u **WooCommerce submenu**.  
Vidljiva je korisnicima s pravom `manage_woocommerce`.

Interno poziva `render_settings_page()`.

---

### `render_settings_page`

Generira HTML sadržaj stranice postavki.  
Prikazuje formular s registriranim poljima i gumbom za spremanje.

Ako je aktiviran **debug mod**, prikazuje i link na debug log stranicu.

---

### `get_option`

```php
public static function get_option($key, $default = null)
```

Dohvaća vrijednost određene opcije iz baze (wp_options).
Ako vrijednost ne postoji, vraća zadani $default.

### `get_default_settings`

Postavlja početne vrijednosti svih postavki na temelju definiranih polja.
Ako postavke već postoje, spaja nove defaulte s postojećima (bez prepisivanja korisničkih vrijednosti).

### `get_settings_fields`

Definira sva dostupna polja postavki plugina.
Polja uključuju:

- scope – gdje se prikazuju notifikacije (orders_only, everywhere)
- statuses – statusi narudžbi za praćenje
- custom_message – prilagođena poruka za Toastr
- reload_table – automatsko osvježavanje tablice narudžbi
- allowed_roles – uloge koje smiju primati notifikacije
- enable_ping + ping_interval – održavanje veze ping porukama
- enable_test_events – test poruke za provjeru rada
- default_notification_* – tip, pozicija, ikona, timeout, maksimalni broj notifikacija

Vraća polja kroz filter hook ON_PLUGIN_SETTINGS_HOOK, što omogućuje proširivanje od strane drugih dodataka.

### `register_settings`

Registrira sve postavke preko WordPress Settings API.
Definira:

- group – ON_PLUGIN_SETTINGS_group
- option name – ON_PLUGIN_SETTINGS
- sanitize callback – sanitize()
Dodaje sekciju i registrira svako pojedino polje s odgovarajućim rendererom.

### `render_field`

Generira HTML input za pojedino polje postavki na temelju tipa:

- number – <input type="number">
- text – <input type="text">
- textarea – <textarea>
- select – <select>
- multiselect – <select multiple> s podrškom za select2
- checkbox – custom switch s opisom
Podržava tooltip i prikaz opisa ispod polja.

### `sanitize`

Sanitizira i validira sve vrijednosti koristeći metode iz SettingsSanitizerTrait.

### `render_value_for_field`

Interna pomoćna metoda za pripremu vrijednosti prije prikaza u formi.
Ako polje ima multiplier, vrijednost se podijeli (npr. sekunde ↔ milisekunde).

## Napomena

- Klasa koristi SettingsSanitizerTrait za centraliziranu validaciju (tekst, brojevi, default vrijednosti, multiplier).
- Svi debug događaji bilježe se kroz Debug::log().
- Hook ON_PLUGIN_SETTINGS_HOOK omogućuje drugim developerima da dodaju svoja polja.
- Postavke se spremaju u bazi pod ključem ON_PLUGIN_SETTINGS.

## Modularnost i ponovna upotreba

Iako je SettingsPage izrađena za Order Notifier, arhitektura je dovoljno generička da se može koristiti i u drugim pluginovima.

Kako prilagoditi za drugi plugin

### Zamijeniti konstante

- Constants::ON_PLUGIN_SETTINGS → vlastiti ključ u bazi (myplugin_settings).
- Constants::SETTINGS_PAGE_SLUG → slug vaše stranice.
- Constants::ON_TEXT_DOMAIN → vaš tekstualni domen.

### Definirati vlastita polja u get_settings_fields()

> Tipovi polja podržani “out of the box”:
text, textarea, number, checkbox, select, multiselect

### Dodatni argumenti

> default, tooltip, desc, min, max, multiplier

Ako trebate novi tip (npr. colorpicker), proširite metodu render_field().

### Sanitizacija i validacija

Automatski se obrađuju putem SettingsSanitizerTrait.

Ako uvodite novi tip, nadopunite sanitize_field() unutar traita ili override-ajte u klasi.

### Ekstenzije izvana

Pomoću hooka ON_PLUGIN_SETTINGS_HOOK drugi developeri mogu dinamički dodati svoja polja:

```php
add_filter( 'myplugin_settings_fields', function( $fields ) {
    $fields['custom_option'] = [
        'label'   => __( 'Custom option', 'myplugin' ),
        'type'    => 'text',
        'default' => 'Hello world',
    ];
    return $fields;
});
```

### Zašto ovako?

- DRY pristup: isti kôd za registraciju i sanitizaciju može se koristiti u više pluginova.
- Jednostavnost: dodavanje novih polja svodi se na uređivanje jedne metode (get_settings_fields).
- Fleksibilnost: lako se proširuje renderiranje i sanitizacija za custom tipove.
