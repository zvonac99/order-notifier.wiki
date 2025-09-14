# DebugPage

## Pregled

`DebugPage` je administratorska klasa unutar **OrderNotifier** plugina koja pruža korisničko sučelje za rad s *debug logovima*.  
Za razliku od [`SettingsPage`](SettingsPage.md), koja je zadužena za konfiguracijske opcije plugina, ova klasa služi isključivo za prikaz i upravljanje zapisima u log datotekama.

Glavna svrha klase je omogućiti developerima i administratorima jednostavan uvid u zapisane poruke, njihovu analizu te osnovno održavanje logova — bez potrebe za ručnim pristupom datotekama na serveru.

---

## Ključne funkcionalnosti

- **Dodavanje podstranice u WooCommerce admin meni**  
  Stranica *Debug Log* pojavljuje se samo ako je konstanta `ORDER_NOTIFIER_DEBUG` omogućena u glavnoj skripti plugina.  
  Na taj način, sučelje za logove ostaje dostupno isključivo u razvojnom / dijagnostičkom načinu rada.

- **Prikaz trenutnog loga**  
  - Sadržaj trenutnog loga se učitava direktno u admin sučelju.  
  - Moguće ga je osvježiti ili obrisati pomoću AJAX akcija.

- **Upravljanje arhiviranim logovima**  
  - Padajući izbornik omogućuje odabir arhiviranih log datoteka.  
  - Odabrani log se može učitati ili obrisati iz sučelja.  

- **Integracija s AJAX metodama**  
  Klasa nudi više statičkih metoda za rad s logovima preko JavaScript sučelja:  
  - `ajax_get_current_log()`  
  - `ajax_delete_current_log()`  
  - `ajax_load_archived_log()`  
  - `ajax_delete_archived_log()`

---

## Povezanost s drugim klasama

- **`Debug`**  
  Klasa `DebugPage` se u potpunosti oslanja na `Debug` helper za dohvat sadržaja logova, brisanje i rad s arhiviranima.  
  `DebugPage` samo gradi administratorsko sučelje i osigurava AJAX most između korisnika i helper metode.

- **`SettingsPage`**  
  Arhitektura i način integracije u WordPress admin sučelje vrlo su slični [`SettingsPage`](SettingsPage.md) klasi.  
  Za detaljan opis obrasca implementacije (registracija stranica, obrada `add_submenu_page`, osiguranje prava pristupa), vidi dokumentaciju `SettingsPage`.  
  U `DebugPage` ti se isti obrasci primjenjuju, samo u kontekstu logova.

---

## Kada koristiti DebugPage

`DebugPage` je namijenjen prvenstveno developerima i naprednim korisnicima:

- Tijekom razvoja plugina (za testiranje hookova, AJAX-a, SSE streamova).
- Kod dijagnostike problema u produkciji (ako je debug način privremeno uključen).
- Kada je potrebno pregledati ili obrisati logove bez FTP/SSH pristupa serveru.

---

## Zaključak

Dok `SettingsPage` pruža kontrolu nad konfiguracijom plugina, `DebugPage` osigurava transparentnost i jednostavan pristup zapisima izvršavanja.  
Obje klase koriste sličan obrazac integracije u WooCommerce admin meni, a njihova dokumentacija se nadopunjuje — detalji oko arhitekture i registracije admin stranica opisani su u [SettingsPage.md](SettingsPage.md), dok je `DebugPage.md` fokusiran na rad s logovima.
