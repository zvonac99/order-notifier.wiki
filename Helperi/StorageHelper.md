# StorageHelper

Namespace: `OrderNotifier\Helpers`  
Korišteni helperi: `Debug`, `Constants`

## Opis

Klasa `StorageHelper` pruža sveobuhvatne metode za rad s korisničkim metapodacima, plugin opcijama, kolačićima, "sessionima", transijentima i JSON bufferima.  
Omogućuje centralizirano upravljanje podacima unutar plugin-a, s podrškom za WooCommerce sesije i fallback na kolačiće.  
Također sadrži funkcionalnosti za čišćenje zastarjelih podataka i upravljanje JSON bufferima za evente.

---

## Metode

### User Meta

- `set_user_meta(int $user_id, string $key, $value, bool $unique = false): void`  
  Postavlja vrijednost korisničkog meta podatka, s opcijom `unique`.

- `get_user_meta(int $user_id, string $key, $default = null)`  
  Dohvaća vrijednost korisničkog meta podatka ili vraća default ako ne postoji.

- `delete_user_meta(int $user_id, string $key): void`  
  Briše korisnički meta podatak.

- `cleanup_expired_user_meta(string $key, int $max_age_in_seconds): void`  
  Briše zastarjele korisničke meta podatke starije od zadane granice i logira akciju.

---

### Plugin Options

- `get_option(string $key, $default = null)`  
  Dohvaća pojedinačnu vrijednost iz plugin opcija.

- `get_options(array $keys): array`  
  Dohvaća više vrijednosti iz plugin opcija s default vrijednostima.

- `set_option(string $key, $value): void`  
  Postavlja vrijednost u plugin opcije.

- `is_option_enabled(string $key): bool`  
  Provjerava je li checkbox opcija omogućena (vraća boolean).

---

### Cookie

- `set_cookie(string $key, $value, int $ttl = 3600, string $path = '/'): void`  
  Postavlja kolačić s opcionalnim vremenom trajanja i putanjom.

- `get_cookie(string $key, $default = null)`  
  Dohvaća vrijednost kolačića ili vraća default.

- `delete_cookie(string $key): void`  
  Briše kolačić.

---

### JSON Cookie Bundle (`plugin_ui_state`)

- `get_cookie_bundle(string $cookie_name = 'plugin_ui_state'): array`  
  Dohvaća sve podatke iz JSON kolačića.

- `get_cookie_bundle_value(string $key, $default = null, string $cookie_name = 'plugin_ui_state')`  
  Dohvaća jednu vrijednost iz JSON kolačića.

- `set_cookie_bundle_value(string $key, $value, int $ttl = 3600, string $path = '/', string $cookie_name = 'plugin_ui_state'): void`  
  Postavlja vrijednost u JSON kolačić.

- `delete_cookie_bundle_value(string $key, string $cookie_name = 'plugin_ui_state'): void`  
  Briše pojedinačnu vrijednost iz JSON kolačića.

- `delete_cookie_bundle(string $cookie_name = 'plugin_ui_state'): void`  
  Briše cijeli JSON kolačić.

---

### Session Replacement

- `set_session(string $key, $value, ?int $ttl = null): void`  
  Postavlja vrijednost u session; koristi WooCommerce session ili kolačić kao fallback.

- `get_session(string $key, $default = null)`  
  Dohvaća vrijednost iz sessiona.

- `delete_session(string $key): void`  
  Briše session ključ.

---

### Transient

- `set_transient(string $key, $value, int $ttl = 3600): void`  
  Postavlja WordPress transient.

- `get_transient(string $key, $default = null)`  
  Dohvaća transient ili vraća default.

- `delete_transient(string $key): void`  
  Briše transient.

---

### JSON Buffer

- `get_json_path(?string $filename = null): string` *(private)*  
  Dohvaća putanju do JSON datoteke za buffer.

- `get_json_buffer(?string $filename = null): ?array`  
  Dohvaća podatke iz JSON buffer datoteke.

- `set_json_buffer(array $data, ?string $filename = null): bool`  
  Spremi podatke u JSON buffer datoteku.

- `reset_json_buffer(?string $filename = null): void`  
  Briše sadržaj JSON buffer datoteke.

- `mark_event_processed_for_role(string $event_uid, string $role, ?string $filename = null): void`  
  Označava event kao procesiran za zadanu ulogu korisnika.

- `cleanup_processed_events(?string $filename = null): void`  
  Briše obrađene događaje starije od zadanog broja dana (default: 14 dana).

---

## Napomene

- `StorageHelper` centralizira sve operacije pohrane i pristupa podacima za plugin.  
- Podržava različite slojeve pohrane: WP user meta, plugin options, kolačići, session, transients, i JSON buffer.  
- JSON buffer se koristi za spremanje SSE eventova i njihov status obrade po korisničkim ulogama.  
- Sve metode koje brišu ili mijenjaju podatke logiraju ključne akcije preko `Debug::log()`.
