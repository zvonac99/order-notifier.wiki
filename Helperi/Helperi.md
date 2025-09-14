# Order Notifier – Helper Classes

Ovaj dokument sadrži pregled **helper klasa** korištenih u Order Notifier pluginu.  
Helper klase olakšavaju rad s korisnicima, sesijama, transijentima, ekranima i WooCommerce narudžbama.

---

## 1. UserHelper

Namespace: `OrderNotifier\Helpers`  

Pruža metode za dohvat **konteksta korisnika**:

- Dohvat trenutno prijavljenog korisnika (`get_current_user_context`)  
- Dohvat po korisničkom imenu (`get_user_context_by_username`) ili ID-u (`get_user_context_by_id`)  
- Određivanje uloge i autorizacije korisnika  
- Brisanje spremljenog konteksta (`clear_user_context`)  

### Primjer upotrebe

```php
$user_context = UserHelper::get_current_user_context();
if ($user_context['authorized']) {
    // korisnik je ovlašten
}
```

## 2. StorageHelper

Namespace: OrderNotifier\Helpers

Helper za rad s user meta, plugin opcijama, kolačićima, sessionima, transijentima i JSON bufferom.

Ključne funkcionalnosti:

- set_user_meta, get_user_meta, delete_user_meta – rad s korisničkim meta podacima
- get_option, set_option, is_option_enabled – rad s opcijama plugina
- set_cookie, get_cookie, delete_cookie – rad s kolačićima
- set_session, get_session, delete_session – zamjena za session (WC sesija ili kolačići)
- set_transient, get_transient, delete_transient – rad s WordPress transijentima
- get_json_buffer, set_json_buffer, reset_json_buffer – rad s JSON buffer datotekama

Napomena:
JSON buffer se koristi za pohranu SSE događaja i omogućuje praćenje obrađenih eventa po korisničkim ulogama.

## 3. ScreenHelper

Namespace: OrderNotifier\Helpers

Helper za rad s WordPress screen ID-om u admin sučelju:

- capture_screen($screen) – hvata trenutni screen ID i sprema u session i transient
- get_screen_id() – dohvat trenutnog screen ID-a
- Provjere ekrana:
- is_order_page_screen() – lista narudžbi
- is_woocommerce_dashboard() – WooCommerce dashboard
- is_wp_dashboard() – WordPress početni dashboard

Napomena:
Screen ID se sprema i cacheira radi optimizacije i kompatibilnosti s WooCommerce hookovima.

## 4. OrdersHelper

Namespace: OrderNotifier\Helpers

Helper za rad s WooCommerce narudžbama:

- query_orders($args) – dohvat narudžbi
- build_date_filter($after, $before) – pomoć za filtriranje po datumu
- get_active_order_count($statuses) – broj aktivnih narudžbi
- get_new_orders($statuses, $last_id) – nove narudžbe od zadnjeg ID-a
- get_minimal_order_data($order, $with_status) – minimalni podaci narudžbe
- get_full_order_data($order) – detaljni podaci narudžbe
- get_last_order_id($statuses, $after_date) – ID zadnje narudžbe
- get_first_order_id($after_date) – ID prve narudžbe od zadanog datuma

## Napomena

Sve metode koriste WooCommerce funkcije wc_get_orders() i WC_Order. Logiranje se radi preko Debug::log().

Zaključak

Ove četiri helper klase čine osnovu za:

- upravljanje korisničkim kontekstom
- spremanje i dohvat podataka (meta, opcije, kolačići, sessioni, transijenti)
- rad s admin ekranima i WooCommerce narudžbama
Kombinirane, omogućuju jednostavno i konzistentno upravljanje svim aspektima plugina Order Notifier.
