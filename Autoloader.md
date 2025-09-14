# Autoloader

Namespace: OrderNotifier
Korišteni helperi: Debug

## Opis

Klasa Autoloader implementira PSR-4 kompatibilni autoloader za učitavanje PHP klasa.
Omogućuje automatsko učitavanje klasa prema namespace-u i strukturi direktorija, eliminirajući potrebu za ručnim require_once.

Posebno je korisna za veće projekte ili WordPress plugine gdje se želi modularnost i ponovna upotreba koda.
Dodatno, na Linux sustavima provjerava točnost velikih i malih slova u imenima direktorija i datoteka, čime se sprječavaju problemi s case-sensitive file sistemima.

### Funkcionalnosti

### addNamespace

- **public function addNamespace(string $namespace, string $baseDir): void**

Dodaje mapiranje namespace-a na fizički direktorij.

- $namespace – Korijenski namespace (npr. OrderNotifier\Admin\)
- $baseDir – Putanja do direktorija gdje se nalaze PHP datoteke.
Ovo omogućuje modularno strukturiranje koda i lako proširivanje plugina.

### register

- **public function register(): void**

Registrira autoloader koristeći spl_autoload_register.

- Automatski učitava sve klase registrirane putem addNamespace.
- Zabilježava broj učitanih klasa pomoću Debug::log() nakon što WordPress učita plugine (plugins_loaded hook).

### loadClass (privatno)

- **private function loadClass(string $class): void**

Interna metoda koja traži i učitava PHP datoteke prema definiranom namespace-u i direktorijima.

- Provodi provjeru postojanja datoteke.
- Na Linux sustavima provjerava podudaranje velikih/malih slova i logira upozorenje ako postoji neslaganje.

### isCaseSensitiveMatch (privatno)

- **private function isCaseSensitiveMatch(string $path): bool**

Provjerava podudara li se putanja s stvarnim datotečnim sustavom po slovima.

- Na Windows sustavima preskače provjeru radi performansi.
- Sprječava potencijalne probleme s case-sensitive file systemima.

### logLoadedClasses

- **public function logLoadedClasses(): void**

Ispisuje u debug log ukupan broj učitanih klasa.
Koristi se interaktivno nakon što se registriraju svi plugini.

## Prednosti i upotreba

- Modularnost: Svaki plugin ili projekt može registrirati vlastite namespace-e i direktorije.
- Ponovna upotreba: Autoloader je neovisna komponenta i može se koristiti u drugim projektima.
- Debug: Na Linux sustavima upozorava na neusklađenost velikih i malih slova u putanjama.
- Integracija s WordPress-om: Registrira se unutar plugins_loaded hooka za logiranje, ali klase se mogu učitavati odmah pri prvom pozivu.

### Primjer korištenja

```php
$loader = new \OrderNotifier\Autoloader();
$loader->addNamespace('OrderNotifier\\', __DIR__ . '/classes');
$loader->register();
```

Time se omogućuje automatsko učitavanje svih klasa iz direktorija classes bez potrebe za ručnim require_once.
