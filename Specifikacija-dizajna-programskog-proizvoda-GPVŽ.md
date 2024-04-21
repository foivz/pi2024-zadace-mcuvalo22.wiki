# 2. Opis slučajeva korištenja

![Dijagram slučajeva korištenja](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/05a16671d827c4dda446caad0d3d095f0780daf9/Documentation/Dijagram%20slu%C4%8Dajeva%20kori%C5%A1tenja.png)
*1. Dijagram slučajeva korištenja*

U prikazanom dijagramu nalaze se svi prioritetni funkcionalni zahtjevi: 

* **FZ-1** - Sustav će omogućiti registraciju u sustav.
* **FZ-2** - Sustav će omogućiti prijavu u sustav.
* **FZ-3** - Sustav će omogućiti definiranje vozila, autobusnih stanica, autobusnih linija i voznog reda.
* **FZ-6** - Sustav će omogućiti kupnju i ispis vozne karte na samoposlužnom kiosku.
* **FZ-9** - Sustav će generirati strukturirani ispis za unesena vozila, autobusne stanice, autobusne linije i vozne redove.
* **FZ-10** - Sustav će komunicirati s uređajima za odobravanje karata postavljenim unutar vozila.

Prijava u sustav (FZ-2) uključuje Registracija u sustav (FZ-1) te između imamo <<include>> vezu, što znači da korisnik mora biti registriran da bi se prijavio u sustav. Definiranje vožnji, autobusnih linija i voznog reda (FZ-3) je uključen u Prijavu u sustav (FZ-2), što znači da samo prijavljeni korisnik može manipulirati ovim podacima. Generiranje strukturiranog ispisa za unesena vozila, autobusne stanice, autobusne linije i vozne redove (FZ-9) je uključen u Definiranje vožnji, autobusnih linija i voznog reda (FZ-3) što znači da sustav koristi podatke definirane kroz FZ-3 za generiranje izvještaja.

## 2.1. Specifikacija slučaja korištenja - Definiranje vozila, autobusnih stanica, autobusnih linija i voznog reda (FZ-3)

### 2.1.1. Detaljna specifikacija - Definiranje vozila, autobusnih stanica, autobusnih linija i voznog reda (FZ-3)

Naziv | Opis
------|--------- 
Naziv | Definiranje vozila, autobusnih stanica, autobusnih linija i voznog reda
Kratki opis | Zaposlenici trebaju moći unijeti, ažurirati i izbrisati podatke o vozilima, lokacijama autobusnih stanica, rutama autobusnih linija i voznim redovima za optimalno funkcioniranje javnog prijevoza.
Sudionici | Zaposlenik (korisnik aplikacije)
Okidači | Zaposlenik treba ažurirati ili dodati nove informacije o vozilima, stanicama, linijama ili voznim redovima.
Preduvjet | Zaposlenik je prijavljen u aplikaciju
Stanje sustava nakon uspješnog izvršenja | Informacije o vozilima, stanicama, linijama i voznim redovima uspješno su ažurirane u aplikaciji
Iznimke | Greške u unosu podataka, tehničke poteškoće s aplikacijom
Stanje sustava nakon pojave iznimke | Aplikacija prikazuje poruku o grešci i nudi mogućnosti za ispravak.
Standardni proces | (1) Zaposlenik se prijavljuje u aplikaciju <br/> (2) Zaposlenik odabire opciju za definiranje vozila, stanica, linija ili voznih redova <br/> (3) Zaposlenik unosi ili ažurira informacije <br/> (4) Zaposlenik potvrđuje unesene promjene <br/> (5) Aplikacija sprema promjene i ažurira bazu podataka
Alternativni procesi | (1-5) Kao i standardni proces

### 2.1.2. Skice ekrana uključenih u - Definiranje vozila, autobusnih stanica, autobusnih linija i voznog reda (FZ-3)

### 2.1.3. Dijagram slijeda - Definiranje vozila, autobusnih stanica, autobusnih linija i voznog reda (FZ-3)

![Dijagram slijeda UC1](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/287601b1c85aee454ab8885cd3619cd2788d349a/Documentation/Dijagram%20slijeda%20UC1.png)
*3. Dijagram slijeda Definiranje vozila, autobusnih stanica, autobusnih linija i voznog reda*

Na slici je prikazan sekvencijski dijagram koji opisuje interakciju između “Zaposlenika”, “Obrasca za manipulaciju podacima” i “BazePodataka”.

U ovom konkretnom slučaju korištenja, “FormaUnosa” predstavlja sučelje između sustava i “Zaposlenika”, te joj dodjeljujemo stereotip granice. “Unositelj” možemo promatrati kao kontrolni element koji upravlja tijekom interakcije i koordinacijom drugih objekata uključenih u slučaj korištenja, pa mu dodjeljujemo stereotip kontrole (engl. control). “SmještajnaJedinica” dobiva stereotip entiteta (engl. entity) jer ćemo u ovom spremištu podataka unositi nove smještajne jedinice.

Interakcija započinje tako što “Zaposlenik” u “FormaUnosa” unosi nove podatke o smještajnoj jedinici. “Unositelj” preuzima unesene podatke i provjerava njihovu ispravnost. Ako je unos neispravan, “FormaUnosa” će prikazati poruku o neispravnosti podataka. Inače, “Unositelj” će stvoriti nove smještajne jedinice na osnovu preuzetih podataka i pohraniti u spremište podataka “SmještajnaJedinica”.

### 2.1.4. Dijagram aktivnosti - Definiranje vozila, autobusnih stanica, autobusnih linija i voznog reda (FZ-3)

![Dijagram aktivnosti UC1](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/ff54b66e2538ef040545be00068e28ff55a9fc9d/Documentation/Dijagram%20aktivnosti%20UC1.png)
*3. Dijagram aktivnosti - Definiranje vozila, autobusnih stanica, autobusnih linija i voznog reda*

### 2.1.5. Dijagram klasa - Definiranje vozila, autobusnih stanica, autobusnih linija i voznog reda (FZ-3)

## 2.2. Specifikacija slučaja korištenja <naziv UC2>

### 2.2.1. Detaljna specifikacija UC1

Naziv | Opis
------|--------- 
Naziv | Sustav će generirati strukturirani ispis za unesena vozila, autobusne stanice, autobusne linije i vozne redove
Kratki opis | Zaposlenici trebaju moći koristi aplikaciju za generiranje strukturiranog ispisa informacija o unesenim vozilima, autobusnim stanicama, autobusnim linijama i voznim redovima
Sudionici | Zaposlenik (korisnik aplikacije)
Okidači | Zaposlenik treba pregledati ili ispisati informacije o vozilima, stanicama, linijama ili voznim redovima.
Preduvjet | Zaposlenik je prijavljen u aplikaciju i postoje unesene informacije o vozilima, stanicama, linijama ili voznim redovima.
Stanje sustava nakon uspješnog izvršenja | Aplikacija prikazuje poruku o grešci i nudi mogućnosti za ispravak.
Iznimke | Greške u generiranju ispisa, tehničke poteškoće s aplikacijom
Stanje sustava nakon pojave iznimke | Aplikacija prikazuje poruku o grešci i nudi mogućnosti za ispravak.
Standardni proces | (1) Zaposlenik se prijavljuje u aplikaciju <br/> (2) Zaposlenik odabire opciju za generiranje ispisa <br/> (3) Aplikacija prikuplja potrebne informacije iz baze podataka <br/> (4) Aplikacija generira strukturirani ispis informacija <br/> (5) Aplikacija prikazuje generirani ispis zaposleniku <br/> (6) Zaposlenik pregledava ispis i potvrđuje točnost informacija <br/> (7) Aplikacija sprema potvrdu zaposlenika i ažurira status ispisa
Alternativni procesi | (1-2) Kao i standardni proces <br/> (3’) Ako aplikacija ne može prikupiti potrebne informacije, prikazuje poruku o grešci i nudi zaposleniku mogućnost ponovnog pokretanja procesa <br/> (4’) Ako generiranje ispisa ne uspije, aplikacija prikazuje poruku o grešci i nudi zaposleniku mogućnost ponovnog pokretanja procesa <br/>  (5) Kao i standardni proces <br/> (6’) Ako zaposlenik identificira pogreške u ispisu, može inicirati proces ispravka podataka <br/> (7) Kao i standardni proces

### 2.2.2. Skice ekrana uključenih u UC1

### 2.2.3. Dijagram slijeda UC1

### 2.2.4. Dijagram aktivnosti UC1

### 2.2.5. Dijagram klasa UC1

## 2.3. Kompletan dijagram klasa

## 2.4. Kompletan model podataka (ERA dijagram)
