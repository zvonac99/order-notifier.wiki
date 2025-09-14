# Proces i razvoj

Plugin je razvijan kroz iterativnu suradnju s umjetnom inteligencijom (ChatGPT). Proces razvoja je slijedio nekoliko faza, kroz koje sam učio, testirao i prilagođavao rješenja dok plugin nije postao funkcionalan alat u backendu WooCommerce trgovine.

---

## Proces razvoja

Razvoj plugina odvijao se kroz iterativnu suradnju s umjetnom inteligencijom (ChatGPT). Proces je u osnovi imao nekoliko faza:

1. **Definiranje zahtjeva**  
   Na početku sam formulirao osnovne funkcionalnosti koje bi plugin trebao pružati. Pritom nisam pisao tehničke specifikacije u klasičnom smislu, već sam opisivao problem i željeni ishod na prirodnom jeziku.

2. **Generiranje koda uz pomoć AI-a**  
   Na temelju mojih opisa, AI je generirao kodne primjere, objašnjavao ih i predlagao rješenja. Uloga AI-a bila je u potpunosti tehnička – pisanje koda, predlaganje arhitekture i davanje smjernica za integraciju s WordPress/WooCommerce sustavom.

3. **Testiranje i prilagodba**  
   Kod sam testirao u lokalnom WordPress/WooCommerce okruženju (XAMPP). Vrlo često je bilo potrebno izvršiti prilagodbe jer inicijalna rješenja nisu uvijek odmah radila ispravno. Povratne informacije prenosio sam natrag AI-u i tražio ispravke.

4. **Iteracije**  
   Cijeli proces bio je iterativan – nakon testiranja slijedile su dodatne dorade, optimizacije i nadogradnje. Tako se plugin postupno razvijao od osnovne ideje prema funkcionalnom rješenju.

5. **Moja uloga**  
   Iako nisam pisao kod ručno, moja uloga bila je ključna u vođenju razvoja: postavljanje ciljeva, prepoznavanje grešaka, razumijevanje logike koda i donošenje odluka o tome koja rješenja zadržati. Predznanje iz Excela, Visual Basica i dugogodišnji rad s CMS-ovima pomoglo mi je da mogu pratiti i razumjeti predložene koncepte.

---

### Prvi koraci

Od samog početka plugin je bio zamišljen da radi isključivo u **backend području** WordPressa, s ciljem da administratoru ili voditelju trgovine prikaže obavijest o novoj narudžbi. Fokus nije bio na kupcima i frontendu, već na olakšavanju administracije u WooCommerce trgovini.

Razvoj je započeo izradom jednostavnog plugina u kojem je sav kod bio smješten unutar jedne PHP skripte. Plugin je koristio **JavaScript `fetch` metodu** za provjeru novih narudžbi i prikaz obavijesti u administratorskom sučelju.

Ova početna faza bila je važna jer je omogućila da korak po korak učim kako WordPress plugin tehnički funkcionira. Proces je uključivao:

- testiranje osnovne komunikacije između backend i JavaScript `fetch` metode
- refaktoriranje koda u klase
- dodavanje hookova i filtera
- uvođenje naprednijih mehanizama poput **Server-Sent Events (SSE)**

Važno je naglasiti da iako plugin radi samo u backendu, kroz ovaj proces sam stekao i spoznaje kako bi se sličan princip mogao primijeniti i na frontend, ako bi postojala potreba za prikazom obavijesti krajnjim korisnicima.

---

### Evolucija plugina

Kako je projekt napredovao, cilj se postupno mijenjao: iz jednostavne skripte koja je sadržavala sav kod u jednoj datoteci, plugin je prerastao u **punokrvni, modularni plugin** sastavljen od klasa.  

Svi dijelovi koda su naknadno refaktorirani kako bi se što više slijedile **dobre prakse programiranja**, uključujući principe **objektno-orijentiranog programiranja (OOP)**, čime je plugin postao pregledniji, održiviji i spreman za buduće nadogradnje.

### Struktura plugina postupno je evoluirala do arhitekture koja uključuje

- Helper sloj (rad s narudžbama, korisnicima, podacima i logovima),
- Core sloj (glavna kontrola i inicijalizacija),
- SSE sloj (Server-Sent Events servis i event factory),
- Admin sloj (stranice postavki i debug sučelje).

Takva podjela učinila je plugin preglednim, održivim i spremnim za buduće proširenje.

---

### Osnovne funkcionalnosti plugina

Plugin je razvijan prvenstveno kao eksperimentalni projekt, ali u procesu su definirane i implementirane konkretne funkcionalnosti:

- **Integracija s WooCommerce narudžbama** – administracija narudžbi kroz dodatne opcije i prilagodbe; testiranje hookova i filtera
- **Server-Sent Events (SSE)** – real-time slanje podataka s poslužitelja prema administratoru; rad s asinhronim tokovima i održavanjem stabilne veze
- **Upravljanje hookovima** – pravilna upotreba WordPress akcija i filtera radi kompatibilnosti s WooCommerceom

Iako nije komercijalno rješenje, plugin jasno demonstrira što je moguće ostvariti kroz suradnju ne-programera i AI-a.

---

### Rezultat

Danas je plugin funkcionalan i stabilan u okviru backend administracije WooCommerce trgovine. Glavna svrha – obavještavanje administratora o novim narudžbama u realnom vremenu – potpuno je ostvarena.

**Ključne značajke koje trenutno rade stabilno:**

- **Real-time obavijesti** putem SSE-a, prikazane isključivo u administratorskom sučelju
- **Pravilno upravljanje hookovima** i filtrima, što osigurava kompatibilnost s WooCommerce osnovnim funkcionalnostima
- **Jednostavna konfiguracija** u backendu za aktivaciju/deaktivaciju plugina i definiranje intervala obavijesti

**Eksperimentalne ili dodatne mogućnosti:**

- Mogućnost prikaza obavijesti na frontend strani (nije implementirano u produkcijskom obliku, ali su stečene spoznaje kako bi to funkcioniralo)
- Daljnje optimizacije SSE veze i proširenja API-ja za buduće nadogradnje

Iako plugin nije razvijan kao komercijalni proizvod, rezultat jasno pokazuje da se kroz suradnju ne-programera i umjetne inteligencije može doći do funkcionalnog i korisnog rješenja u stvarnom WordPress/WooCommerce okruženju.
