# UserHelper

Namespace: `OrderNotifier\Helpers`  
Korišteni helperi: `StorageHelper`, `Debug`, `Constants`

## Opis

Klasa `UserHelper` pruža pomoćne metode za rad s korisnicima i korisničkim kontekstom unutar WordPress admin sučelja.  
Omogućuje dohvaćanje konteksta trenutno prijavljenog korisnika, po korisničkom imenu ili ID-u, te upravljanje autorizacijom prema postavkama plugina.  
Također omogućuje čišćenje spremljenog korisničkog konteksta iz transienta ili sesije.

---

## Metode

### `get_current_user_context()`

Dohvaća kontekst trenutno prijavljenog korisnika.  
Interno koristi funkciju `get_user_context()` s WP_User objektom trenutno prijavljenog korisnika.

**Vraća:**

```php
array{
    user_id: int|null,     // ID korisnika ili null ako nije prijavljen
    username: string,      // Korisničko ime ili 'guest'
    role: string,          // Primarna uloga korisnika ili 'guest'
    authorized: bool       // Je li korisnik u autoriziranim ulogama (Constants::USER_ROLES)
}
```

### `get_user_context_by_username(string $username)`

Dohvaća kontekst korisnika prema korisničkom imenu (loginu).
Interno koristi get_user_context() s WP_User objektom dohvaćenim preko korisničkog imena.

Parametri:

- $username (string) – korisničko ime (login)
Vraća: isti format kao get_current_user_context()

### `get_user_context_by_id(int $user_id)`

Dohvaća kontekst korisnika prema ID-u.
Interno koristi get_user_context() s WP_User objektom dohvaćenim preko ID-a.

Parametri:

- $user_id (int) – ID korisnika
Vraća: isti format kao get_current_user_context()

### `get_user_context(?\WP_User $user)`

Dohvaća kontekst korisnika po WP_User objektu.
Autorizacija se određuje prema dopuštenim ulogama definiranim u Constants::USER_ROLES.
Ako korisnik ne postoji ili nije prijavljen, vraća defaultne vrijednosti za 'guest'.

Parametri:

- $user (\WP_User|null) – WP_User objekt korisnika ili null
Vraća: isti format kao get_current_user_context()

### `clear_user_context()`

Čisti spremljeni kontekst korisnika iz sesije i transienta.
Koristi StorageHelper za uklanjanje relevantnih podataka i Debug::log() za zapisivanje akcije.

Vraća: void

## Napomena

- UserHelper centralizira dohvaćanje i validaciju korisničkog konteksta, uključujući autorizaciju prema pluginu.
- Defaultni kontekst za neprijavljene korisnike je 'guest'.
- Čišćenje konteksta korisnika automatski briše session screen ID i transient hooks, što se može koristiti npr. prilikom wp_logout.