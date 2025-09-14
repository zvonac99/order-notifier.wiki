# Order Notifier – Service Classes

Ovaj dokument sadrži pregled **servisnih klasa** korištenih u Order Notifier pluginu.  
Servisne klase olakšavaju inicijalizaciju plugina, praćenje narudžbi i upravljanje SSE događajima.

---

## 1. PluginBootstrapper

Namespace: `OrderNotifier\Service`  

Servisna klasa koja **inicijalizira okruženje plugina i provjerava nove narudžbe**:

- `prepare_environment()` – provjera novih narudžbi, usporedba sa zadnjom viđenom narudžbom korisnika, pokretanje eventa  
- `process_new_order($user_id, $order_id, $old_order_id)` – pohrana novog order_id u user meta  
- `get_order_id_from_user_meta($user_id, $key)` – dohvat narudžbe iz user meta  
- `get_last_seen_order_id($user_id)` – dohvat zadnjeg viđenog order_id-a  

Napomena: Kombinira `UserHelper`, `OrdersHelper` i `StorageHelper` za deterministički rad s narudžbama i korisničkim kontekstom.

---

## 2. OrderEventService

Namespace: `OrderNotifier\Service`  

Servisna klasa za **upravljanje SSE događajima vezanim uz WooCommerce narudžbe**:

- `dispatch_new_order_event($order_id, $meta_keys)` – priprema i pohrana eventa za novu narudžbu  
- `dispatch_welcome_order_event($order_id)` – event za prvu narudžbu korisnika  
- `dispatch_multiple_orders_event($new_orders_count)` – event za više novih narudžbi  
- `store_order_event($event_meta, $payload)` – spremanje eventa u JSON buffer, provjera duplikata  
- `prepare_payload($params)` – standardizacija payloada eventa  
- `cleanup_old_order_events()` – čisti sve stare evente narudžbi, ostavlja samo najnoviji  
- Privatne metode: `get_or_initialize_buffer()`, `prepare_event()`, `find_existing_event()`  
- `get_status_order($order_id)` – placeholder za obradu promjene statusa narudžbe  

Napomena: Sve metode integriraju `OrdersHelper`, `ScreenHelper` i `StorageHelper`. JSON buffer se koristi za pohranu i slanje SSE događaja korisnicima.

---

## Zaključak

Ove dvije servisne klase omogućuju:

- inicijalizaciju i pripremu okruženja plugina  
- praćenje novih i prethodnih narudžbi korisnika  
- slanje i pohranu SSE događaja s event payloadom  
- upravljanje prikazom notifikacija u realnom vremenu  

Kombinirane s helper klasama, čine jezgru funkcionalnosti Order Notifier plugina.
