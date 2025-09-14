# order-notifier.php

## Opis

Ulazna skripta za WordPress plugin **Order Notifier**.  
Zadužena je za inicijalizaciju plugina, provjeru kompatibilnosti s WooCommerceom, registraciju hookova za aktivaciju, deaktivaciju i uninstall te pokretanje glavnog plugin core objekta.

## Ključne funkcije

### `do_is_woocommerce_active()`

Provjerava je li WooCommerce aktivan na web stranici.

### `order_notifier_woocommerce_missing_notice()`

Prikazuje administrativnu obavijest ako WooCommerce nije aktivan.

### `order_notifier_wc_missing_message()`

Vraća poruku o nedostatku WooCommercea.

### `activate_order_notifier()`

Hook za aktivaciju plugina; provjerava WooCommerce, aktivira `Lifecycle` i zapisuje log.

### `deactivate_order_notifier()`

Hook za deaktivaciju plugina; poziva `Lifecycle::deactivate()` i zapisuje log.

### `uninstall_order_notifier()`

Hook za deinstalaciju; poziva `Lifecycle::uninstall()`.

### `run_order_notifier_lazy()`

Pokreće glavni `PluginCore` ako je WooCommerce aktivan.

## Povezanost s drugim klasama

### Koristi

- `PluginCore` – glavni objekt plugina.  
- `Lifecycle` – funkcionalnost aktivacije, deaktivacije, deinstalacije i nadogradnje.  
- `Debug` – zapisivanje logova.  
- `Autoloader` – automatsko učitavanje klasa.  
- `i18n\Locale` – učitavanje tekstualnih domena za internacionalizaciju.

### Koristi nju

- WordPress hookovi: `register_activation_hook`, `register_deactivation_hook`, `register_uninstall_hook`, `plugins_loaded`, `admin_init`.

## Kontekst korištenja

Servisna / Core ulazna skripta plugina; inicijalizira sve ostale komponente plugina i povezuje ih s WordPress ekosistemom.
