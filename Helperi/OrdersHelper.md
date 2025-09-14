# OrdersHelper

Namespace: `OrderNotifier\Helpers`  
Korišteni helperi: `Debug`

## Opis

`OrdersHelper` je pomoćna klasa za rad s **WooCommerce narudžbama**.  
Omogućuje:

- dohvat narudžbi po različitim kriterijima
- filtriranje po datumu i statusu
- jednostavan pristup minimalnim i detaljnim podacima o narudžbama
- brojanje aktivnih narudžbi

Sve metode su **statičke**, što omogućuje jednostavan poziv iz bilo kojeg mjesta plugina.

---

## Metode

### query_orders

- Glavna metoda za dohvat narudžbi.
- Argumenti se prosljeđuju direktno funkciji wc_get_orders().
- Ako limit nije postavljen, dohvaća sve narudžbe (-1).
- Logira argumente preko Debug::log().

### build_date_filter

- Pomoćna metoda za izgradnju date_created filtera za wc_get_orders().
- Vrati format za WooCommerce:
    - >$after za početni datum
    - <$before za završni datum
    - $after...$before za raspon datuma

### get_active_order_count

- Broji sve aktivne narudžbe sa zadanim statusima.
- Vraća broj narudžbi.

### get_new_orders

- Vraća narudžbe novije od $last_id sa zadanim statusima.
- Zadani statusi: processing i completed.
- Limit po defaultu: 10 narudžbi.

### get_minimal_order_data

- Dohvati minimalne podatke narudžbe:
    - order_id
    - billing_name
- Opcionalno: status
- Ako $order nije validan, vraća null.

### get_full_order_data

Vraća detaljan prikaz narudžbe:

- id
- date
- status
- billing_name
- total
Ako $order nije validan, vraća null.

### get_last_order_id

- Dohvati posljednju narudžbu po datumu sa zadanim statusima.
- Opcionalno filtriranje po datumu (after_date).
- Vraća ID narudžbe ili 0 ako ne postoji.

### get_first_order_id

- Dohvati prvu narudžbu od zadanog datuma nadalje.
- Ako $after_date nije postavljen, dohvaća sve narudžbe.
- Vraća ID narudžbe ili 0 ako ne postoji.

## Napomena

- Sve metode koriste WooCommerce funkcije wc_get_orders() i WC_Order.
- Minimalni i puni podaci o narudžbama olakšavaju integraciju sa plugin funkcionalnostima, npr. notifikacijama.
- Debug::log() se koristi za praćenje i ispravljanje problema pri dohvaćanju narudžbi.
