# Dokumentacija: `SettingsSanitizerTrait`

Trait **`SettingsSanitizerTrait`** koristi se u okviru administracijskih klasa kako bi se osigurala **dosljedna i sigurna sanitizacija podataka unesenih u postavke plugina**.  
Implementiran je tako da se integrira s WordPress Settings API-jem, a sve metode su unutarnjeg (internal) karaktera — krajnji korisnik plugina ne koristi ih izravno.

## Svrha

Glavna uloga traita je centralizirati logiku sanitizacije, tako da klase poput [`SettingsPage`](./SettingsPage.md) mogu jednostavno registrirati polja i prepustiti provjeru i validaciju unosa ovom traitu. Time se postiže:

- **jedinstvena pravila** za sve tipove polja (tekst, checkbox, select, brojčana polja s rasponom, polja s multiplikatorom),
- **sigurnost** kroz korištenje WordPress funkcija za sanitizaciju (`sanitize_text_field`),
- **fleksibilnost** jer se lako mogu dodavati nova polja bez dupliciranja logike,
- **čitljivost koda** – klasa zadužena za prikaz i registraciju postavki (`SettingsPage`) ostaje čista i fokusirana na prikaz, dok trait brine o podacima.

## Ključne funkcionalnosti

- **Sanitizacija cijelog seta postavki**  
  Metoda `sanitize_settings()` prolazi kroz sve definirane postavke i poziva sanitizaciju pojedinačnih polja.

- **Sanitizacija pojedinačnih polja**  
  Metoda `sanitize_field()` prepoznaje tip polja (`text`, `number`, `checkbox`, `select`, `multiselect`) i primjenjuje odgovarajuća pravila.

- **Podrška za default vrijednosti**  
  Ako vrijednost nije postavljena, trait automatski koristi `default` iz definicije polja ili fallback vrijednost.

- **Brojčana validacija**  
  Omogućuje definiciju minimalnih i maksimalnih vrijednosti (`min`, `max`) te dodatno podržava multiplikator za pretvorbu (npr. sekunde → milisekunde).

## Povezanost s drugim klasama

- Najvažnija poveznica je s [`SettingsPage`](./SettingsPage.md), gdje se trait koristi unutar metode `sanitize()` prilikom registracije postavki.  
- Time je kompletna logika provjere i sigurnog spremanja podataka izdvojena iz same stranice postavki i može se jednostavno proširivati.

## Modularnost i upotreba izvan Order Notifier plugina

Iako je primarno zamišljen za rad s klasom SettingsPage, trait se može koristiti i u bilo kojoj drugoj klasi koja upravlja postavkama.

### Primjer integracije u drugi plugin

```php
class MyPluginSettings {
    use SettingsSanitizerTrait;

    public function sanitize($input) {
        $fields = $this->get_settings_fields(); // vlastita definicija
        return $this->sanitize_settings($input, $fields);
    }
}
```

### Dodavanje novih tipova polja

Ako plugin zahtijeva npr. colorpicker, dovoljno je:

- Dodati case u sanitize_field() (ili override-ati metodu u klasi).
- Osigurati prikaz u render_field() unutar vaše klase postavki.

## Napomena

Ovaj trait je zamišljen kao **unutarnji mehanizam** i iako je tehnički moguće koristiti ga i u drugim kontekstima, njegova primarna namjena je rad unutar **administracijskih klasa plugina OrderNotifier**.  
Za detaljne primjere korištenja i konkretna polja pogledati dokumentaciju: [`SettingsPage.md`](./SettingsPage.md).
