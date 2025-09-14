# Debug

## Opis

Klasa **Debug** omogućuje napredno logiranje unutar WordPress/WooCommerce plugina **Order Notifier**.  
Podržava zapisivanje poruka s dodatnim informacijama o mjestu poziva (naziv klase i funkcije), rotaciju logova kad postanu preveliki, automatsko brisanje starih arhiviranih logova te pregled i brisanje log datoteka.

**Primjeri korištenja:**

```php
// Standardno logiranje (dubina 3)
OrderNotifier\Utils\Debug::log('Nova narudžba', ['order_id' => 123]);

// Logiranje s dubljim stackom (npr. wrapper funkcija)
OrderNotifier\Utils\Debug::log('Duboko u call stacku', null, 4);

```

## Ključne metode

### log($message, $variable = null, $depth = 3)

Glavna metoda za logiranje poruke.

- `$message` – tekstualna poruka ili bilo koji tip podataka (array, objekt itd.).
- `$variable` – dodatna varijabla koja se prikazuje u logu.
- `$depth` – dubina backtrace za odabir mjesta poziva (default 3).

Automatski poziva `prepare_log_message()` i `write_log()`.

### get_log_file_path(): string

Vraća punu putanju glavne log datoteke.

### get_log_dir(): string

Vraća direktorij u kojem se nalaze sve log datoteke.

### get_archived_log_file_names(): array

Vraća popis naziva svih arhiviranih (rotiranih) log datoteka.

### get_log_contents(): string

Vraća sadržaj trenutnog loga.

### clear_log(): bool

Briše trenutnu log datoteku. Vraća `true` ako je uspješno obrisano.

### delete_all_logs(): void

Briše glavni log i sve arhivirane log datoteke, korisno prilikom deinstalacije plugina.

## Privatne metode

- `format_variable($variable)` – pretvara varijablu u string za logiranje.
- `prepare_log_message($message, $depth = 3)` – dodaje vremensku oznaku i podatke o klasi/funkciji poziva.
- `get_backtrace($depth = 3)` – dohvaća određeni sloj iz backtrace niza.
- `ensure_log_directory_exists()` – osigurava postojanje direktorija za log.
- `write_log($log_message)` – zapisuje poruku u log datoteku, rotira log ako je prevelik.
- `rotate_log($log_file)` – rotira trenutnu log datoteku u arhivu s timestampom.
- `cleanup_old_rotated_logs()` – briše stare arhivirane logove preko maksimalnog broja.

## Povezanost s drugim klasama

**Koristi:**  
Nema vanjskih ovisnosti osim WordPress funkcija (`wp_upload_dir`, `current_time`, `trailingslashit`).

**Koristi nju:**  
Korištena je u gotovo svim dijelovima plugina za logiranje raznih stanja.
