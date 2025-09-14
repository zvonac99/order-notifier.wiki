# Lifecycle

## Opis

Klasa **Lifecycle** upravlja životnim ciklusom plugina **Order Notifier**.  
Rukuje aktivacijom, deaktivacijom, deinstalacijom i nadogradnjom plugina, uključujući postavljanje osnovnih opcija, čišćenje podataka i migraciju verzija.

## Ključne metode

### `activate(): void`

Aktivacija plugina.

- Postavlja osnovne opcije i inicijalne podatke (`ON_PLUGIN_ACTIVATED`, `ON_PLUGIN_INSTALLED`, `ON_PLUGIN_VERSION`).  
- Postavlja defaultne postavke preko `SettingsPage::get_default_settings()`.  
- Logira aktivaciju plugina putem `Debug::log()`.

### `deactivate(): void`

Deaktivacija plugina.

- Briše privremenu opciju `ON_PLUGIN_ACTIVATED`.  
- Logira deaktivaciju plugina putem `Debug::log()`.

### `uninstall(): void`

Deinstalacija plugina.

- Briše sve opcije koje je plugin kreirao (`ON_PLUGIN_ACTIVATED`, `ON_PLUGIN_INSTALLED`, `ON_PLUGIN_VERSION`, `ON_PLUGIN_SETTINGS`).  
- Briše meta podatke za administratore i shop managere (`delete_meta_for_roles`).  
- Briše sessione i transiente preko `StorageHelper`.  
- Briše sve logove preko `Debug::delete_all_logs()`.

### `maybe_upgrade(): void`

Provjerava verziju plugina i izvršava migracije ako je potrebno.

- Ako trenutna verzija (`ON_PLUGIN_VERSION`) nije jednaka `ORDER_NOTIFIER_VERSION`, ažurira opciju i logira nadogradnju.

### `delete_meta_for_roles(string $meta_key, array $roles): void` *(private)*

Briše meta podatke za sve korisnike s određenim ulogama.

- `$meta_key` – meta ključ koji treba obrisati.  
- `$roles` – popis uloga (npr. `['administrator', 'shop_manager']`).  
- Koristi `get_users()` i `delete_user_meta()`.

---

## Povezanost s drugim klasama

### Koristi

- `OrderNotifier\Utils\Debug` – zapisivanje logova.  
- `OrderNotifier\Admin\SettingsPage` – dohvaćanje defaultnih postavki plugina.  
- `OrderNotifier\Helpers\StorageHelper` – brisanje sessiona i transient podataka.  
- `OrderNotifier\Utils\Constants` – pristup konstantama plugina.  

### Koristi nju

- WordPress funkcije: `update_option`, `delete_option`, `get_option`, `get_users`, `delete_user_meta`.

## Kontekst korištenja

Core / servisna klasa plugina.  
Upravlja životnim ciklusom plugina, uključujući aktivaciju, deaktivaciju, deinstalaciju i nadogradnju.
