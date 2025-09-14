# PluginCore

Namespace: `OrderNotifier`  
Korišteni helperi: `Debug`

## Opis

Klasa **PluginCore** predstavlja glavnu kontrolnu točku plugina **Order Notifier**.  
Odgovorna je za inicijalizaciju svih ključnih klasa plugina, registraciju WordPress hookova (admin i SSE REST endpointi) te pokretanje loadera koji izvršava hookove.  
Također upravlja lokalizacijom, assetima, stranicama postavki i debug stranicama.

## Ključne metode

### `__construct()`

Konstruktor koji:

- Registrira sve interne klase (`register_classes()`).  
- Registrira hookove koji se izvršavaju za sve korisnike (`register_hooks_for_all()`).  
- Provjerava kontekst trenutnog korisnika (`UserHelper::get_current_user_context()`) i registrira dodatne hookove samo za autorizirane korisnike (`register_hooks_from_class_once()`, `register_hooks_from_class()`).  
- Logira inicijalizaciju putem `Debug::log()`.

### `register_classes()`

Inicijalizira sve ključne klase plugina:

- `HooksLoader` – loader za WordPress hookove.  
- `SseCore` – SSE servis za push notifikacije.  
- `PluginAssets` – učitavanje JS i CSS resursa.  
- `SettingsPage` – stranica postavki u adminu.  
- `DebugPage` – debug stranica u adminu.

### `register_hooks_for_all()`

Registrira hookove koji se izvršavaju za sve korisnike:

- `rest_api_init` → SSE REST rute (`SseCore::register_rest_routes`).  
- `woocommerce_new_order` → novi događaj narudžbe (`OrderEventService::dispatch_new_order_event`).  
- `woocommerce_order_status_changed` → promjena statusa narudžbe (`OrderEventService::get_status_order`).  
- `current_screen` → prikupljanje podataka o ekranu (`ScreenHelper::capture_screen`).  
- Admin JS/CSS hookovi (`admin_footer`, `admin_enqueue_scripts`) za notifikacije.

### `register_hooks_from_class_once()`

Registrira hookove koji se trebaju izvršiti **samo jednom po korisniku ili sessionu**:

- `plugins_loaded` → učitavanje prijevoda (`Locale::load_plugin_textdomain`).  
- `admin_head` → priprema okruženja (`PluginBootstrapper::prepare_environment`).  

### `register_hooks_from_class()`

Registrira hookove koji se izvršavaju za autorizirane korisnike:

- `admin_menu` → dodavanje stranica postavki (`SettingsPage::add_settings_page`) i debug stranice (`DebugPage::add_debug_log_page`).  
- `admin_init` → registracija postavki (`SettingsPage::register_settings`).  
- AJAX hookovi za debug log (`DebugPage::ajax_get_current_log`, `ajax_delete_current_log`, `ajax_load_archived_log`, `ajax_delete_archived_log`).  
- `wp_logout` → čišćenje korisničkog konteksta (`UserHelper::clear_user_context`).  

### `run()`

Pokreće loader da izvrši sve registrirane hookove (`HooksLoader::run()`).  

- Logira pokretanje putem `Debug::log()`.

---

## Povezanost s drugim klasama

### Koristi

- `OrderNotifier\HooksLoader` – registracija i izvršavanje WordPress hookova.  
- `OrderNotifier\PluginAssets` – učitavanje admin JS/CSS i inline konfiguracija.  
- `OrderNotifier\Admin\SettingsPage` – stranica postavki.  
- `OrderNotifier\Admin\DebugPage` – debug stranica s AJAX funkcionalnostima.  
- `OrderNotifier\Helpers\ScreenHelper` – prikupljanje podataka o ekranu admina.  
- `OrderNotifier\Helpers\UserHelper` – upravljanje kontekstom korisnika.  
- `OrderNotifier\i18n\Locale` – lokalizacija plugina.  
- `OrderNotifier\SSE\SseCore` – registracija SSE REST ruta.  
- `OrderNotifier\Service\PluginBootstrapper` – inicijalne provjere okruženja.  
- `OrderNotifier\Service\OrderEventService` – obrada novih narudžbi i promjena statusa.  
- `OrderNotifier\Utils\Debug` – zapisivanje logova.

## Kontekst korištenja

Core / servisna klasa plugina.  
Centralno mjesto za inicijalizaciju plugina, registraciju svih hookova i povezivanje svih ključnih komponenti.
Koristi se za registraciju svih WP akcija i filtera na jednom mjestu
