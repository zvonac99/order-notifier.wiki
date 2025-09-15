# Order Notifier – Settings Classes

Ovaj dokument pruža sažeti pregled **administracijskih klasa** unutar Order Notifier plugina.  
Klase omogućuju konfiguraciju plugina, prikaz i upravljanje debug logovima te sigurnu sanitizaciju postavki.

---

## 1. SettingsPage

Namespace: `OrderNotifier\Admin`  
Trait: `SettingsSanitizerTrait`  
Korišteni helperi: `Debug`, `StorageHelper`, `Constants`

**Opis:**  
Upravlja registracijom, spremanjem i prikazom postavki plugina kroz WordPress/WooCommerce Settings API.  
Omogućuje administratorsku stranicu s poljima, validacijom i sanitizacijom unosa.

**Ključne funkcionalnosti:**

- Dodavanje stranice postavki u WooCommerce submenu (`add_settings_page`)
- Generiranje HTML sadržaja stranice (`render_settings_page`)
- Dohvat i postavljanje opcija (`get_option`, `get_default_settings`)
- Definiranje polja postavki (`get_settings_fields`)  
  - uključuje scope, statuses, custom_message, reload_table, allowed_roles, enable_ping, default_notification_*, itd.
- Registracija postavki putem WordPress Settings API (`register_settings`)
- Generiranje input polja na temelju tipa (`render_field`)
- Sanitizacija unosa (`sanitize`), podrška za multiplier i default vrijednosti

**Napomena:**  
Koristi `SettingsSanitizerTrait` za centraliziranu validaciju i sanitizaciju. Debug događaji se logiraju preko `Debug::log()`. Hook `ON_PLUGIN_SETTINGS_HOOK` omogućuje proširenje polja od strane drugih dodataka.

---

## 2. SettingsSanitizerTrait

Namespace: `OrderNotifier\Admin`  

**Opis:**  
Trait za centraliziranu sanitizaciju i validaciju unosa u postavke plugina.  
Koristi se unutar administracijskih klasa, prvenstveno `SettingsPage`.

**Ključne funkcionalnosti:**

- Sanitizacija kompletnog seta postavki (`sanitize_settings()`)
- Sanitizacija pojedinačnih polja prema tipu (`sanitize_field()`)  
  - tekst, broj, checkbox, select, multiselect
- Podrška za default vrijednosti i fallback
- Brojčana validacija s minimalnim/maksimalnim vrijednostima i opcionalnim multiplikatorom
- Centralizacija logike za sigurnu pohranu podataka i čitljivost koda

**Povezanost:**  
Primarno korišten u `SettingsPage` unutar metode `sanitize()`. Omogućuje proširenje i dodavanje novih polja bez dupliciranja logike.

---

## 3. DebugPage

Namespace: `OrderNotifier\Admin`  
Korišteni helperi: `Debug`

**Opis:**  
Administratorska klasa za prikaz i upravljanje *debug logovima*.  
Omogućuje pregled trenutnog loga, rad s arhiviranim logovima i osnovno održavanje preko WordPress admin sučelja.

**Ključne funkcionalnosti:**

- Dodavanje podstranice u WooCommerce admin meni
- Prikaz trenutnog loga i mogućnost osvježavanja ili brisanja putem AJAX-a
- Upravljanje arhiviranim logovima (učitavanje i brisanje)
- Integracija s AJAX metodama:  
  - `ajax_get_current_log()`  
  - `ajax_delete_current_log()`  
  - `ajax_load_archived_log()`  
  - `ajax_delete_archived_log()`

**Napomena:**  
Stranica *Debug Log* pojavljuje se samo ako je konstanta `ORDER_NOTIFIER_DEBUG` omogućena.  
Na taj način, sučelje za logove ostaje dostupno isključivo u razvojnom / dijagnostičkom načinu rada.

**Povezanost:**  
Koristi `Debug` helper za sve operacije nad logovima. Struktura i način integracije u admin sučelje slični `SettingsPage`.

---

## Zaključak

Ove tri administracijske jedinice omogućuju:

- Upravljanje konfiguracijom plugina (`SettingsPage`)
- Sigurnu sanitizaciju i validaciju podataka (`SettingsSanitizerTrait`)
- Transparentan uvid i rad s debug logovima (`DebugPage`)

Kombinirane, omogućuju jednostavno, sigurno i konzistentno administriranje Order Notifier plugina.
