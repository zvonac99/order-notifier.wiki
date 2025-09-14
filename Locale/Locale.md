# Locale

Namespace: `OrderNotifier\i18n`  
Korišteni helperi: WordPress funkcija `load_plugin_textdomain`

## Opis

Klasa **Locale** služi za učitavanje tekstualne domene plugina **Order Notifier** i omogućuje internacionalizaciju (i18n).  
Omogućava prevođenje plugina na različite jezike putem `.mo` i `.po` datoteka smještenih u direktoriju `languages`.  
Koristi se u inicijalizaciji plugina kako bi sve tekstualne poruke bile spremne za prijevod.

---

## Metode

### `load_plugin_textdomain(): void`

Učitava tekstualnu domenu plugina za prijevod.

- Poziva WordPress funkciju `load_plugin_textdomain()` s domenom `'order-notifier'`.  
- Tekstualne datoteke se očekuju u direktoriju `languages` unutar plugina.  
- Ne vraća vrijednost.

Parametri: Nema

Vraća: void

---

## Napomena

- Klasa se koristi kao servisna / helper klasa plugina.  
- Inicijalizira internacionalizaciju i omogućuje prevođenje svih tekstualnih poruka plugina.  
- Neovisna je o ostalim klasama plugina, osim što se koristi u glavnoj ulaznoj skripti plugina (`order-notifier.php`).

