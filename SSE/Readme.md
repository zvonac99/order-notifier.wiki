# SseCore Class Documentation

## Overview

`SseCore` je centralna klasa za upravljanje SSE (Server-Sent Events) streamom unutar WordPress/WooCommerce okruženja.  
Omogućuje registraciju REST endpointa, provjeru korisničkih prava, dohvat konfiguracije i emitiranje stvarnih, testnih i sistemskih događaja kroz `SelfEmittingEventStream`.

---

## Architecture & Namespacing

Sustav je podijeljen na **vanjsku biblioteku** i **naš kôd proširenja**:

- **Vanjska biblioteka**  
  Sve klase unutar namespace-a `EliasHaeussler\SSE\...` pripadaju biblioteci [eliashaeusler/sse](https://github.com/eliashaeussler/sse).  
  - Primjer: `EliasHaeussler\SSE\Event\Event`, `EliasHaeussler\SSE\Stream\SelfEmittingEventStream`, `EliasHaeussler\SSE\Exception\...`.

- **Naš kôd** (plugin-specific)  
  Smješten unutar namespace-a `OrderNotifier\SSE\...`.  

---

## Klase

### 🔹 `SseCore`

Glavna klasa koja pokreće i upravlja SSE streamom.

- Inicijalizira konfiguraciju streama.  
- Kontrolira životni vijek veze (`stream_lifetime`).  
- Periodički šalje **ping** događaje radi održavanja veze.  
- Poziva Factory klase kako bi dohvatila ili generirala događaje.  
- Zatvara stream kada je događaj isporučen ili kada istekne vrijeme.  

---

### 🔹 `DataEvent`

Vlastita implementacija događaja, kompatibilna s `EliasHaeussler\SSE\Event\Event`.

- Omogućuje stvaranje događaja s proizvoljnim imenom i payloadom.  
- Podržava i **sistemske događaje** poput `ping`, `heartbeat`…  
- Svi događaji se serijaliziraju u JSON i šalju prema klijentu.  

📄 Detaljna dokumentacija: [DataEvent.md](./DataEvent.md)

---

### 🔹 `Factory` klase

#### `RealEventFactory`

- Dohvaća **stvarne događaje** iz sustava (npr. nove narudžbe).  
- Kada pronađe događaj, vraća instancu `DataEvent`.  
- Nakon slanja stvarnog događaja, stream se zatvara (one-shot).  

#### `TestEventFactory`

- Generira **testne događaje** (npr. za razvoj i dijagnostiku).  
- Omogućuje testiranje SSE mehanizma bez stvarnih podataka.  
- Radi samo ako je u konfiguraciji omogućena opcija `enable_test_events`.  

#### `SystemEventFactory`

- Generira **sistemske događaje** poput `ping` i `heartbeat`.  
- Pomaže održati vezu aktivnom između servera i klijenta.  
- Koristi statičke metode za jednostavno kreiranje događaja.  

📄 Detaljna dokumentacija: [FACTORY_CLASSES.md](./Factory/FACTORY_CLASSES.md)

---
> Ovakva podjela jasno odvaja originalnu biblioteku od prilagodbi specifičnih za naš plugin.

## Primjer korištenja

### Inicijalizacija SSE streama

```php
use OrderNotifier\SSE\SseCore;

$config = [
    'stream_lifetime'   => 30,
    'check_interval_us' => 200000,
    'enable_test_events'=> true,
    'enable_ping'       => true,
    'stream_ping'       => 10,
];

$server = new SseCore($config);
$server->start();
```

---

## Constants

| Konstante                     | Vrijednost  | Opis |
|-------------------------------|-------------|------|
| `TEST_STREAM`                 | 45          | Interval (sekunde) između generiranja testnih poruka. |
| `DEFAULT_STREAM_LIFETIME`     | 300         | Default trajanje streama (sekunde). |
| `DEFAULT_CHECK_INTERVAL_MS`   | 2000        | Default interval provjere novih događaja (milisekunde). |
| `DEFAULT_ENABLE_STREAM_PING`  | false       | Default opcija za uključivanje ping događaja. |
| `DEFAULT_STREAM_PING`         | 15          | Default interval za ping događaje (sekunde). |
| `FALLBACK_STREAM_PING`        | 90          | Default interval za fallback ping događaje (sekunde). |
| `DEFAULT_ENABLE_TEST_EVENTS`  | false       | Default opcija za uključivanje testnih događaja. |

---

## Public Methods

### `__construct()`

Inicijalizira klasu i logira poruku da je SSE klasa učitana.

---

### `register_rest_routes(): void`

Registrira REST endpoint za SSE stream prema definiranom namespace-u i ruti.  
Poziva `register_stream_and_exit` kao callback i `check_sse_permission` za provjeru ovlasti korisnika.

---

### `check_sse_permission(WP_REST_Request $request): bool|WP_Error`

Provjerava ovlasti korisnika.

- Dozvoljava pristup samo korisnicima s pravima `manage_woocommerce`.  
- Vraća `true` ako korisnik ima prava, ili `WP_Error` ako nije ovlašten.

---

### `register_stream_and_exit(): void`

REST callback koji:

1. Pokreće SSE stream (`start_stream`)  
2. Odmah završava izvršavanje (`exit`)  
   > Ne vraća `WP_REST_Response` jer SSE koristi direktan output.

---

## Private Methods

### `get_config(): array`

Dohvaća konfiguraciju streama iz WordPress opcija i priprema je za korištenje.  
Konvertira interval provjere u mikrosekunde za `usleep`.  
Vraća polje s postavkama:

- `stream_lifetime` – trajanje streama
- `check_interval_us` – interval provjere (µs)
- `enable_ping` – uključiti ping
- `stream_ping` – interval ping događaja (s)
- `enable_test_events` – uključiti test događaje

---

### `start_stream(): void`

Pokreće SSE stream koristeći `SelfEmittingEventStream`.  
Sadrži glavnu petlju koja:

1. Provjerava trajanje streama i zatvara ga nakon isteka.  
2. Dohvaća stvarne događaje iz `RealEventFactory` i šalje ih kroz stream.  
3. Ako je omogućeno, generira testne događaje putem `TestEventFactory`.  
4. Ako je omogućeno, šalje ping događaje putem `SystemEventFactory`.  
5. Pauzira petlju prema `check_interval_us`.

> Napomena: Stream se zatvara odmah nakon emitiranja stvarnog događaja (one-shot). Testni događaji ne zatvaraju stream.

#### start_stream(): void (dodatak – fallback i brzi ping)

Petlja uključuje brzi i fallback ping kako bi se spriječilo prerano zatvaranje SSE streama na hosting okruženjima koja ograničavaju dugotrajne konekcije:

### Brzi pingovi

- Nakon starta streama, šalju se 3 brza ping događaja u razmaku od 1 sekunde.
- Nisu konfigurabilni, služe kao zaštitna mjera da stream odmah postane aktivan.
- Nakon 3 brza pinga prelazi se na standardni ping interval (stream_ping ili fallback)
- Ako je opcija enable_ping uključena, šalju se ping događaji prema definiranom stream_ping intervalu.
- Ako je opcija enable_ping isključena, šalje se fallback ping svakih 90 sekundi (FALLBACK_STREAM_PING) kako bi se veza održala aktivnom.
- Logira se poruka "Poslan fallback keep-alive ping" kada se koristi fallback, što olakšava debug.

### Vizualno u petlji

```php
$startTime = time();
$lastPingTime = $startTime;
$quickPingsSent = 0;          // <-- novi brojač burst pinga
$quickPingInterval = 1;       // 1 sekunda između početnih pingova

while (true) {
	// ---
	if ($quickPingsSent < 3) {
		// Pošalji prvih 3 pinga odmah u 1s razmaku
		if ((time() - $lastPingTime) >= $quickPingInterval) {
			$stream->sendEvent($pingevent);
			$lastPingTime = time();
			$quickPingsSent++;
			Debug::log("Poslan brzi ping ({$quickPingsSent}/3)");
		}
	} elseif ($config['enable_ping'] && (time() - $lastPingTime) >= $config['stream_ping']) {
		$stream->sendEvent($pingevent);
		$lastPingTime = time();
		Debug::log("Poslan ping prema intervalu iz konfiguracije: {$config['stream_ping']}");
	} elseif (!$config['enable_ping'] && (time() - $lastPingTime) >= self::FALLBACK_STREAM_PING) {
		$stream->sendEvent($pingevent);
		$lastPingTime = time();
		Debug::log("Poslan fallback keep-alive ping");
	} 
 	//---
}
```

## Cilj

- Osigurati minimalnu aktivnost streama bez opterećivanja servera.
- Spriječiti da hosting zatvori SSE vezu zbog "neaktivnosti".
- Omogućiti stabilan rad plugin-a na low-cost hostingima.

---

## Event Handling

| Event Type  | Factory Class        | Opis                                               |
|-------------|----------------------|----------------------------------------------------|
| `RealEvent` | `RealEventFactory`   | Dohvaća stvarne događaje koji se šalju klijentima. |
| `TestEvent` | `TestEventFactory`   | Generira testne poruke za provjeru SSE mehanizma. |
| `Ping`      | `SystemEventFactory` | Slanje periodičnog ping događaja za održavanje veze aktivnom. |

---

## Notes

- Klasa je kompatibilna s WordPress REST API i WooCommerce okruženjem.  
- Konfiguracijske opcije se mogu mijenjati kroz `StorageHelper::is_option_enabled` i `StorageHelper::get_option`.  
- Za debug i praćenje streama koristi se `Debug::log`.  
- `SseCore` zajedno s Factory klasama čini **apstrakcijski sloj** nad vanjskom SSE bibliotekom, osiguravajući jednostavnu integraciju s WordPressom.

---

Ova dokumentacija može se koristiti kao referenca za buduće izmjene i za demonstraciju AI podrške pri kreiranju SSE sustava.
