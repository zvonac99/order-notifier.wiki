# HooksLoader

Namespace: `OrderNotifier`  
Korišteni helperi: `Debug`, `Constants`, `StorageHelper`

## Opis

Klasa `HooksLoader` služi za upravljanje registracijom WordPress hookova (akcija i filtera) s posebnim naglaskom na:

- Jedinstvenu registraciju hookova (sprječavanje višestrukog izvršavanja)
- Pohranu stanja registriranih hookova u WordPress opciju radi persistencije između zahtjeva
- Resetiranje i čišćenje hookova iz memorije i baze

## Svojstva

| Svojstvo | Tip | Opis |
|----------|-----|------|
| `protected $actions` | array | Polje za pohranu svih dodanih akcija |
| `protected $filters` | array | Polje za pohranu svih dodanih filtera |
| `protected $executed` | array | Polje za pohranu svih izvršenih akcija i filtera |

## Konstruktor

Inicijalizira prazna polja $actions i $filters.
Učitava prethodno izvršene hookove iz transienta pomoću StorageHelper.

## Metode

`already_executed`

Provjerava je li hook s danim ID-em već registriran.
Parametar $separate_transient omogućuje provjeru zasebnog transienta.

`mark_executed`

Označava hook kao izvršen i sprema stanje u bazu (transient).
Ako je $separate_transient true, koristi se zaseban transient za taj hook.

`add_action_once / add_filter_once`

Registrira akciju ili filter samo jednom koristeći jedinstveni identifikator.
Ako $id nije zadan, generira se automatski iz hooka, komponente i callback-a.

### Podržani callback oblici

- String ('metoda')
- Array ([$objekt, 'metoda'] ili ['Klasa', 'metoda'])
- Closure (anonimna funkcija)

`generate_hook_id`

Generira jedinstveni ID za hook na temelju hooka, komponente i callback-a.

`add_action / add_filter`

Dodaje novu akciju ili filter u internu evidenciju.
Stvarna registracija u WordPressu se vrši pozivom metode run().

`run`

Registrira sve dodane akcije i filtere u WordPress (add_action / add_filter).

`load_hooks_from_class`

Učitava hookove iz klase ili instance klase koja implementira metodu get_hooks().
Hookovi mogu biti tipa action ili filter.

Primjer strukture hooka:

```php
return [
    'hook_a_settings' => [
        'hook'     => 'admin_menu',
        'callback' => 'add_settings_page',
        'type'     => 'action',
        'priority' => 10,
        'args'     => 1,
    ],
];
```

`delete_transient_hook`

Briše jedan ili više hookova iz transienta, omogućujući ponovno izvršavanje hookova.
Ako $id nije proslijeđen, briše se zajednički transient svih hookova.

`reset_hooks`

Resetira sve trenutno spremljene hookove ($actions, $filters, $executed) i briše transient u WP bazi.

`save_executed_hooks`

Spremi trenutno označene hookove u transient (batch update).

## Napomene

Klasa koristi Debug::log() za zapisivanje svih važnih koraka registracije hookova.
Svi hookovi pohranjeni u transient traju 2 sata (2 * HOUR_IN_SECONDS).
Omogućuje fleksibilno upravljanje hookovima i sprječava duplicirane registracije u složenim plugin scenarijima.

## Povezanost s drugim klasama

### Koristi

- OrderNotifier\Utils\Debug – zapisivanje poruka i upozorenja.
- OrderNotifier\Helpers\StorageHelper – pohrana i dohvat transient podataka.
- OrderNotifier\Utils\Constants – definicija imena transienta.

### Koristi ju unutar funkcije

- WordPress hookovi (akcije i filteri) za registraciju i izvršavanje.

### Kontekst korištenja

Core / helper klasa plugina.

- Centralizira registraciju hookova s naglaskom na jedinstvenost i persistenciju.
- Omogućuje sigurno dodavanje akcija i filtera u pluginu, sprječavajući višestruko izvršavanje.
- Pogodno za lazy loading, Heartbeat i druge WordPress asinkrone mehanizme.
