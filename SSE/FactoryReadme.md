# Factory klase SSE plugin-a

Ova dokumentacija opisuje tri Factory klase korištene u SSE pluginu za WordPress: `RealEventFactory`, `TestEventFactory` i `SystemEventFactory`.  
Klase služe za dohvaćanje i kreiranje eventa koji se šalju preko SSE streama.  

Sve klase se nalaze u namespace-u:  

```php
OrderNotifier\SSE\Factory
```

i koriste se unutar `OrderNotifier\SSE\SseCore` klase.

---

## Životni ciklus eventa

- `RealEventFactory` generira **stvarni event iz buffer-a** i obično zatvara stream nakon isporuke (one-shot).  
- `TestEventFactory` i `SystemEventFactory` generiraju evente koji **ne zatvaraju stream**, već služe za testiranje ili održavanje veze.  
- `SseCore` je odgovoran za odabir odgovarajuće *Factory* klase i emitiranje eventa klijentu.  

---

## 1. RealEventFactory

### Opis:*

Dohvaća stvarne evente iz JSON buffer datoteke, provjerava autorizaciju korisnika i cookie-je, te priprema event za slanje SSE streamom.

## Metode:*

### `public static fetchNext(): ?DataEvent`

- Dohvati sljedeći neobrađeni event kao instancu `DataEvent`.
- Provjerava cookie i markira event kao procesuiran ako je već potvrđen.
- Vraća `null` ako nema dostupnih eventa.

### `private static getNextMessage(): ?array`

- Dohvati idući neobrađeni event iz buffer-a.
- Provjerava ulogu i autorizaciju korisnika.
- Dodaje timestamp ako ne postoji.
- Interna metoda, ne koristi se izvan klase.

### Tip eventa:*

- `DataEvent | null`
- Payload sadrži: `uid`, `timestamp`, `event_type`, `order_id`, `reload`, `payload` (title, message, type, position, timeout, icon)

## Primjer korištenja:*

```php
$event = RealEventFactory::fetchNext();
if ($event instanceof DataEvent) {
    $stream->sendEvent($event);
}
```

## Napomene:*

- Provjerava cookie-jevima da event nije već procesuiran.
- Koristi `StorageHelper` i `UserHelper` za dohvat buffer-a i korisničkog konteksta.

---

## 2. TestEventFactory

Stvara testne evente koji se koriste za provjeru SSE streama i prikaza notifikacija na frontend-u. Eventi su nasumični i ne zatvaraju stream.

## Metode**

- `public static create(): DataEvent`

  - Generira testni event s nasumičnim `order_id` i imenom.
  - Kreira payload s defaultnim vrijednostima za tip, poziciju, timeout i ikonu.
  - Vraća instancu `DataEvent`.

## Tip eventa**

- `DataEvent`
- Payload sadrži: `timestamp`, `event_type` = 'message', `order_id`, `reload` = false, `payload` (title, message, type, position, timeout, icon)

## Primjer korištenja**

```php
$testEvent = TestEventFactory::create();
$stream->sendEvent($testEvent);
```

## Napomene**

- Eventi imaju generirani UID.
- Služe samo za testiranje frontend prikaza i ping logiku.

---

## 3. SystemEventFactory

Stvara sistemske evente kao što su `ping` i `heartbeat` za održavanje veze i praćenje aktivnosti streama.

### Metode***

- `public static createPing(): DataEvent`
  Kreira ping event s trenutnim timestampom.

- `public static createHeartbeat(): DataEvent`
  Kreira heartbeat event.

### Tip eventa***

- `DataEvent`
- Payload sadrži: `timestamp`, `event_type` = 'system', `type` = 'ping' ili 'heartbeat'

### Primjer korištenja***

```php
$pingEvent = SystemEventFactory::createPing();
$stream->sendEvent($pingEvent);
```

## Napomene***

- Koristi se za održavanje veze i provjeru aktivnog streama.
- Nema korisničkog payloada osim osnovnih sistemskih podataka.

---

## Showcase primjer: kombinacija Factory klasa

```php
while (true) {
    // Stvarni event
    $event = RealEventFactory::fetchNext();
    if ($event) {
        $stream->sendEvent($event);
        break; // zatvori stream nakon stvarnog eventa
    }

    // Testni event za razvoj
    if ($debugMode) {
        $stream->sendEvent(TestEventFactory::create());
    }

    // Ping za održavanje veze
    $stream->sendEvent(SystemEventFactory::createPing());

    sleep(10); // pauza prije iduće iteracije
}
```

---

## Proširivost

Arhitektura omogućuje dodavanje novih *Factory* klasa bez izmjena `SseCore`.  
Primjeri mogućih proširenja:  

- `WebhookEventFactory` — generira evente iz vanjskih API poziva.
- `AdminAlertFactory` — šalje kritične sistemske poruke samo administratorima.

---

## Zaključak:

Factory klase čine SSE arhitekturu modularnom, čistu i jednostavnu za proširenje. Svaka klasa ima jasnu odgovornost: stvarni eventi, testni eventi ili sistemski eventi. Dodavanjem novih *Factory* klasa sustav ostaje fleksibilan i održiv.
