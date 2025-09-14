# ScreenHelper

Namespace: `OrderNotifier\Helpers`  
Korišteni helperi: `Debug`, `StorageHelper`, `Constants`

## Opis

Klasa `ScreenHelper` olakšava rad s WordPress **screen ID-evima** u admin sučelju.  
Omogućuje:

- hvatanje trenutnog screen ID-a putem hooka `current_screen`
- spremanje screen ID-a u **WooCommerce sesiju** i **transient** za kasniju upotrebu
- provjeru trenutnog screen-a (npr. lista narudžbi, WooCommerce dashboard, WP dashboard)

Svi screen ID-evi se mogu keširati statički unutar klase, što smanjuje višestruke pozive prema sesiji ili transientu.

---

## Svojstva

- `protected static ?string $screen_id`  
  Statičko spremište za trenutno dohvaćeni screen ID.

---

## Metode

### capture_screen

- Hvata trenutni screen ID i sprema ga u sesiju i transient.
- Spremljeni screen ID se logira preko Debug::log().
- Ako screen ID nije poznat, logira se upozorenje.

### get_screen_id

- Dohvaća trenutni screen ID.
- Ako nije prethodno spremljen, pokušava ga dohvatiti iz sesije ili transienta.
- Ako nije moguće dekodirati screen ID, vraća null i logira upozorenje.

### get_screen_code_from_session

- Interna metoda koja dohvaća screen code iz WooCommerce sesije.

### get_screen_code_from_transient

- Interna metoda koja dohvaća screen code iz transienta.
- Ako transient ne postoji, pokušava fallback na sesiju i ponovno postavlja transient.

### Provjere screen-a

- is_order_page_screen(): bool
Provjerava jesmo li na WooCommerce listi narudžbi.

- is_woocommerce_dashboard(): bool
Provjerava jesmo li na WooCommerce dashboardu.

- is_wp_dashboard(): bool
Provjerava jesmo li na WordPress početnom dashboardu.

## Napomena

- ScreenHelper koristi statičko keširanje za smanjenje višestrukih dohvaćanja screen ID-a.
- Screen kodovi se mapiraju preko Constants::SCREEN_CODES i Constants::SCREEN_CODES_REVERSE.
- Svi ključevi za sesiju i transient se definiraju u Constants::SESSION_SCREEN_ID.
- Omogućuje jednostavne provjere trenutnog admin sučelja i integraciju sa WooCommerce hookovima.
