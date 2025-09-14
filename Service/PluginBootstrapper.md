# PluginBootstrapper

Namespace: `OrderNotifier\Service`  

Glavna servisna klasa za **inicijalizaciju plugina i obradu novih narudžbi**.  
Odgovorna je za pripremu okruženja i slanje odgovarajućih obavijesti kad stignu nove narudžbe.

---

## Glavne metode

### prepare_environment

- Provjerava nove WooCommerce narudžbe i šalje obavijesti putem `OrderEventService`.
- Dohvaća kontekst trenutnog korisnika i prethodno spremljeni `last_seen_order_id`.
- Ako nema prethodne narudžbe, šalje **welcome order event**.
- Ako ima nove narudžbe, šalje:
  - `dispatch_new_order_event` za jednu novu narudžbu  
  - `dispatch_multiple_orders_event` za više novih narudžbi

**Logika:**

```text
Meta_order_id = zadnja spremljena narudžba iz user meta
Current_order_id = ID zadnje narudžbe iz WooCommerce
Ako meta_order_id === null → nova narudžba, šalje welcome event
Ako meta_order_id !== current_order_id → nove narudžbe, šalje odgovarajući event
Ako meta_order_id === current_order_id → ništa se ne šalje
```

### process_new_order

- Sprema novi ID narudžbe u user meta (last_seen_order_id).
- Logira razliku između stare i nove narudžbe ako postoji.

### get_order_id_from_user_meta

- Dohvaća vrijednost narudžbe iz user meta zapisa.
- Vraća niz podataka ili null.

### get_last_seen_order_id

- Dohvaća zadnji viđeni order_id iz user meta.
- Vraća int ili null ako zapis ne postoji.

## Napomene

- Koristi UserHelper za dohvat korisničkog konteksta.
- Koristi StorageHelper za pohranu/retrieval meta podataka.
- Koristi OrdersHelper za dohvat novih narudžbi.
- Generira događaje putem OrderEventService.
- Detaljno logira sve korake preko Debug::log().
