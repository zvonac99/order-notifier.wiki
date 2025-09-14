# OrderEventService

Namespace: `OrderNotifier\Service`  

Servisna klasa za **upravljanje SSE događajima vezanim uz WooCommerce narudžbe**.  
Odgovorna je za pripremu, pohranu i slanje notifikacija korisniku putem SSE sustava.

---

## Glavne metode

### dispatch_new_order_event

- Priprema i sprema SSE događaj za novu narudžbu u JSON buffer.
- Ako je korisnik na stranici narudžbi i opcija `reload_table` je aktivirana → reload logika se primjenjuje.
- Meta podaci i payload eventa spremaju se u buffer.
- Logira događaj preko `Debug::log()`.

---

### dispatch_welcome_order_event

- Specijalizirani event za **prvu narudžbu korisnika**.
- Payload uključuje naslov “Dobrodošli” i ime kupca.
- Sprema event u JSON buffer.

---

### dispatch_multiple_orders_event

- Event za **više novih narudžbi**.
- Payload sadrži broj novih narudžbi i poruku za pregled liste.
- Sprema event u JSON buffer.

---

### store_order_event

- Sprema jedan SSE događaj u centralni JSON buffer.
- Provjerava postoje li duplikati (po `uid`).
- Ako event sadrži `order_id`, pokreće `cleanup_old_order_events()`.

---

### prepare_payload

- Priprema standardizirani payload za SSE event.
- Podržava polja:
  - `title` – naslov poruke  
  - `message` – tekst poruke  
  - `type` – tip notifikacije (`info`, `success`, `warning`, `error`)  
  - `position` – pozicija (`top-right`, `bottom-left`, …)  
  - `timeout` – trajanje notifikacije  
  - `icon` – ikona notifikacije  
- Default vrijednosti dohvaća iz opcija plugina (`StorageHelper::get_options`).

---

### cleanup_old_order_events

- Čisti sve prethodne evente narudžbi iz buffer-a, ostavljajući samo zadnji po `timestamp`.
- Sprema ažurirani buffer natrag u storage.

---

### get_or_initialize_buffer

- Dohvaća ili inicijalizira JSON buffer za SSE evente.
- Vraća array sa strukturom:

```php
['events' => []]
```

### prepare_event

- Priprema kompletan event sa uid, meta podacima i payload-om.
- Generira jedinstveni uid za provjeru duplikata.
- Dodaje is_processed flag.

### find_existing_event

- Provjerava postoji li event s istim uid u bufferu.
- Vraća pronađeni event ili null.

### get_status_order

Placeholder metoda za obradu promjene statusa narudžbe.

- Logira promjenu preko Debug::log().

## Napomene

- Koristi OrdersHelper za dohvat minimalnih podataka narudžbe.
- Koristi ScreenHelper za provjeru trenutnog admin screen-a.
- Koristi StorageHelper za pohranu JSON buffer-a i opcija plugina.
- Svaki event ima payload i meta podatke, što omogućuje fleksibilnu SSE notifikaciju.
- Događaji se logiraju detaljno radi debugiranja.
