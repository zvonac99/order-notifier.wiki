# DataEvent

`DataEvent` je vlastita implementacija događaja za **Server-Sent Events (SSE)** sustav, kompatibilna s bibliotekom [`eliashaeussler/sse`](https://github.com/eliashaeussler/sse).  
Ova klasa implementira `Event` interface i služi za kreiranje i emitiranje događaja prema klijentu.

## Namjena

- Omogućuje jednostavno stvaranje SSE događaja s proizvoljnim imenom i podacima.
- Podržava i **sistemske događaje** (npr. `system-ping`, `system-heartbeat`) koji se koriste za održavanje veze.

## Lokacija

### Namespace

```php
OrderNotifier\SSE

### Datoteka
src/SSE/DataEvent.php

Korištenje
1. Kreiranje običnog događaja

use OrderNotifier\SSE\DataEvent;

// Kreiranje događaja sa imenom "noviUnos" i payloadom
$event = new DataEvent('noviUnos', [
    'id'      => 123,
    'poruka'  => 'Novi zapis',
]);

// Slanje događaja kroz SSE stream
$stream->sendEvent($event);

2. Kreiranje sistemskog događaja

use OrderNotifier\SSE\DataEvent;

// Kreiranje sistemskog "ping" događaja
$pingEvent = DataEvent::createSystem('ping');

// Rezultat: event sa payloadom
// [
//   'event_type' => 'system',
//   'type'       => 'ping'
// ]

Metode
__construct(string $name, array $data = [])

Konstruktor.

$name → ime događaja (koristi se kao tip eventa na klijentskoj strani).
$data → asocijativni niz podataka (payload) koji će biti JSON enkodiran.

getName(): string
Vraća ime događaja.

getData(): array
Vraća podatke događaja (payload) u obliku asocijativnog niza.

jsonSerialize(): mixed
Implementacija JsonSerializable.
Vraća podatke koji će biti enkodirani u JSON prilikom emitiranja događaja.

static createSystem(string $subtype, array $payload = []): self
Kreira sistemski događaj s prefiksom system-.

$subtype → podtip sistemskog događaja (ping, heartbeat, keepalive …).
$payload → dodatni podaci (opcionalno).

Dodaje automatski:
[
  'event_type' => 'system',
  'type'       => $subtype
]
```

### Primjena u projektu

Koristi se zajedno s SseCore i Factory klasama.
DataEvent je primarni način za definiranje događaja koji se šalju prema klijentu.
Za razliku od originalnih događaja iz eliashaeussler/sse, ova klasa omogućuje veću fleksibilnost u strukturi podataka i podršku za sistemske evente.
