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

![Vozila](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/master/Documentation/Frame%208.png) <br/>
*2. Skica zaslona za upravljanje vozilima*

![Stanice](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/master/Documentation/Frame%209.png) <br/>
*3. Skica zaslona za upravljanje stanicama*

![Linije](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/master/Documentation/Frame%2010.png) <br/>
*4. Skica zaslona za upravljanje autobusnim linijama*

![Vozni red](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/master/Documentation/Frame%2011.png) <br/>
*5. Skica zaslona za upravljanje voznim redovima*

### 2.1.3. Dijagram slijeda - Definiranje vozila, autobusnih stanica, autobusnih linija i voznog reda (FZ-3)

![Dijagram slijeda UC1](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/287601b1c85aee454ab8885cd3619cd2788d349a/Documentation/Dijagram%20slijeda%20UC1.png)
*6. Dijagram slijeda Definiranje vozila, autobusnih stanica, autobusnih linija i voznog reda*

Na slici je prikazan sekvencijski dijagram koji opisuje interakciju između *_Zaposlenika_*, *_Obrasca za manipulaciju podacima_*, *_Sustava_* i *_BazePodataka_*.

*_Zaposlenik_* predstavlja korisnika sustava, u ovom slučaju zaposlenika koji koristi aplikaciju. Zaposlenik je taj koji pokreće interakciju s obrascem za manipulaciju podacima. Zaposlenik je označen stereotipom “actor” jer inicira i sudjeluje u slučaju korištenja.

*_Obrazac za manipulaciju podacima_* predstavlja sučelje između Zaposlenika i Sustava. Služi kao sredstvo za unos i ažuriranje podataka. Ovaj entitet označen je stereotipom “boundary” jer predstavlja granicu između korisnika (Zaposlenika) i sustava.

*_Sustav_* predstavlja sam sustav koji obrađuje podatke koje Zaposlenik unosi putem *_Obrasca za manipulaciju podacima_*. Sustav provjerava ispravnost podataka, a zatim ih sprema u bazu podataka. Sustav je označen stereotipom “control” jer upravlja tijekom interakcije i koordinira druge objekte uključene u slučaj korištenja.

*_BazaPodataka_* predstavlja spremište podataka gdje se pohranjuju svi podaci. *_BazaPodataka_* je označena stereotipom “entity” jer predstavlja podatkovni resurs u slučaju korištenja.

### 2.1.4. Dijagram aktivnosti - Definiranje vozila, autobusnih stanica, autobusnih linija i voznog reda (FZ-3)

![Dijagram aktivnosti UC1](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/ff54b66e2538ef040545be00068e28ff55a9fc9d/Documentation/Dijagram%20aktivnosti%20UC1.png)
*7. Dijagram aktivnosti - Definiranje vozila, autobusnih stanica, autobusnih linija i voznog reda*

U ovom dijagramu aktivnosti, korisnik započinje proces otvaranjem izbornika aplikacije. Nakon toga, korisnik odabire opciju za manipulaciju podataka, što ga vodi do forme za unos podataka. Unos podataka je ključna aktivnost u ovom procesu. Nakon unosa, korisnik šalje formu s unesenim podacima.

Sustav preuzima formu s unesenim podacima i provjerava ispravnost unesenih podataka. Ako podaci nisu ispravni, korisniku se prikazuje poruka o grešci, a ako su podaci ispravni, unose se u sustav i označavaju se kao ispravni.

Na kraju procesa, sustav šalje poruku korisniku o uspješnosti ili neuspješnosti unosa. Ova poruka služi kao povratna informacija korisniku o rezultatu njegovih akcija unutar aplikacije.

### 2.1.5. Dijagram klasa - Definiranje vozila, autobusnih stanica, autobusnih linija i voznog reda (FZ-3)

![Dijagram klasa UC1](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/2e0fc5018c3aa0fca1e0744e6e7e47eddc9b01c5/Documentation/Dijagram%20klasa%20UC1.png)
*8. Dijagram klasa - Definiranje vozila, autobusnih stanica, autobusnih linija i voznog reda*

Zaposlenik predstavlja korisnika sustava, u ovom slučaju zaposlenika koji koristi aplikaciju. Ima atribute kao što su ime, prezime, korisničko ime, lozinka i id zaposlenika. Također sadrži metode za ažuriranje podataka o autobusu, stanicama i vozačima.

Obrazac za manipulaciju podacima predstavlja sučelje između korisnika i sustava. Sadrži atribute koji se odnose na broj obrazaca, datum i vreme, id zaposlenika te boolean atribut za ispis podataka. Metoda unutar ove klase omogućava prikaz podataka o autobusu, liniji stanica te vozačima.

Sustav predstavlja sam sustav koji obrađuje podatke koje Zaposlenik unosi putem Obrasca za manipulaciju podacima. Iako nema atributa, ima metode poput ‘PretraziBP()’, ‘UveziBP()’, i ‘korime_sifra()’ koje omogućavaju interakciju sa bazom podataka.

BazaPodataka predstavlja spremište podataka. Uključuje dodatne informacije specifične za bazu podataka poput bus-a, linija itd. Postoji veza između svih triju klasa koje omogućavaju prenos informacija između njih. Ova klasa predstavlja podatkovni resurs u slučaju korištenja.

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
Standardni proces | (1) Zaposlenik odabire opciju za generiranje ispisa <br/> (2) Aplikacija prikuplja potrebne informacije iz baze podataka <br/> (3) Aplikacija generira strukturirani ispis informacija <br/> (4) Aplikacija prikazuje generirani ispis zaposleniku <br/> (5) Zaposlenik pregledava ispis i potvrđuje točnost informacija <br/> (6) Aplikacija sprema potvrdu zaposlenika i ažurira status ispisa
Alternativni procesi | (1) Kao i standardni proces <br/> (2’) Ako aplikacija ne može prikupiti potrebne informacije, prikazuje poruku o grešci i nudi zaposleniku mogućnost ponovnog pokretanja procesa <br/>   (3-4) Kao i standardni proces <br/> (5’) Ako zaposlenik identificira pogreške u ispisu, može inicirati proces ispravka podataka <br/> (6) Kao i standardni proces

### 2.2.2. Skice ekrana uključenih u - Sustav će generirati strukturirani ispis za unesena vozila, autobusne stanice, autobusne linije i vozne redove

![skica ispis](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/40da5e8c112552e704b446847ac89c79f23f9474/Documentation/Frame%2013.png)
*9. Primjer strukturiranog ispisa za Vozni red i odabranu liniju*


### 2.2.3. Dijagram slijeda - Sustav će generirati strukturirani ispis za unesena vozila, autobusne stanice, autobusne linije i vozne redove

![Dijagram slijeda UC2](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/40da5e8c112552e704b446847ac89c79f23f9474/Documentation/Dijagram%20slijeda%20UC2.png)
*10. Dijagram slijeda - Sustav će generirati strukturirani ispis za unesena vozila, autobusne stanice, autobusne linije i vozne redove*

Na slici je prikazan sekvencijski dijagram koji opisuje interakciju između *_Zaposlenika_*, *_Potprograma za prikaz i ispis podataka_*, *_Sustava_* i *_BazePodataka_*.

*_Zaposlenik_* predstavlja korisnika sustava, u ovom slučaju zaposlenika koji koristi aplikaciju. Zaposlenik je taj koji pokreće interakciju s potprogramom za prikaz i ispis podataka. Zaposlenik je označen stereotipom “actor” jer inicira i sudjeluje u slučaju korištenja.

*_Potprogram za prikaz i ispis podataka_* predstavlja sučelje između Zaposlenika i Sustava. Služi kao sredstvo za slanje zahtjeva i prikazivanje podataka. Ovaj entitet označen je stereotipom “boundary” jer predstavlja granicu između korisnika (Zaposlenika) i sustava.

*_Sustav_* predstavlja sam sustav koji obrađuje podatke koje Zaposlenik unosi putem *_Potprograma za prikaz i ispis podataka_*. Sustav provjerava ispravnost primljenih podataka, a zatim ih šalje potprogramu koji ih prikazuje korisniku. Sustav je označen stereotipom “control” jer upravlja tijekom interakcije i koordinira druge objekte uključene u slučaj korištenja.

*_BazaPodataka_* predstavlja spremište podataka gdje su pohranjeni svi podaci. *_BazaPodataka_* je označena stereotipom “entity” jer predstavlja podatkovni resurs u slučaju korištenja.


### 2.2.4. Dijagram aktivnosti - Sustav će generirati strukturirani ispis za unesena vozila, autobusne stanice, autobusne linije i vozne redove

![Dijagram aktivnosti UC2](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/23c442489c40ef871e95ba80f50170a2fc5829f2/Documentation/Dijagram%20aktivnosti%20UC2.png)
*11. Dijagram aktivnosti - Sustav će generirati strukturirani ispis za unesena vozila, autobusne stanice, autobusne linije i vozne redove*

Dijagram aktivnosti prikazuje korisnika koji pristupa potprogramu i odabire podatke za ispis. Sustav povlači tražene podatke iz baze i prikazuje ih korisniku. Sustav provjerava jesu li podaci ispravni. Ako nisu, korisniku se omogućuje ispravak podataka putem otvorene forme. Ako jesu, datoteka se sprema za ispis. 

### 2.2.5. Dijagram klasa - Sustav će generirati strukturirani ispis za unesena vozila, autobusne stanice, autobusne linije i vozne redove

![Dijagram klasa UC2](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/6f1e0b2386ab0bc41f8d93fce034ec9e923bd314/Documentation/Dijagram%20klasas%20UC2.png)
*12. Dijagram klasa - Sustav će generirati strukturirani ispis za unesena vozila, autobusne stanice, autobusne linije i vozne redove*

Zaposlenik predstavlja korisnika sustava, u ovom slučaju zaposlenika koji koristi aplikaciju. Ima atribute kao što su ime, prezime, korisničko ime, lozinka i id zaposlenika. Također sadrži metode za ispis podataka o autobusu, liniji, stanici i voznim redovima.

Potprogram za prikaz i ispis podataka predstavlja sučelje između korisnika i sustava. Sadrži atribute koji se odnose na broj obrazaca, datum i vrijeme, id zaposlenika. Metoda unutar ove klase omogućava ispis podataka o autobusu, liniji, stanici i voznim redovima.

BazaPodataka predstavlja spremište podataka gdje se pohranjuju svi podaci. Iako nema atributa, postoji veza između svih triju klasa koje omogućavaju prenos informacija između njih. Ova klasa predstavlja podatkovni resurs u slučaju korištenja.

Sustav predstavlja sam sustav koji obrađuje podatke koje Zaposlenik zatraži iz baze podataka, priprema ih za ispis te ukoliko zaposlenik uoči grešku u ispisanim podacima ima mogućnost da iste ispravi te ih sustav ponovno sprema u bazu.

## 2.3. Kompletan dijagram klasa
![Dijagram klasa](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/aeed8c004caa6e360f7e22ca4f8b52c54b106948/Documentation/DijagramKlasa.png)
*13. Ukupni dijagram klasa*

Kompletan dijagram klasa sastoji se od ukupno 5 klasa: Zaposlenik, Potprogram za prikaz i ispis podataka, BazaPodataka, Sustav, BazaPodataka i Obrazac za manipulaciju podacima.

Sustav može slati i čitati podatke iz baze podataka, kao i iz potprograma za prikaz i ispis podataka i obrasca za manipulaciju podacima.

## 2.4. Kompletan model podataka (ERA dijagram)

![Era model](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/bc1bcc2cc7ebcfd6421bc72cfa6a08be560c2421/Documentation/Era%20model.png) <br/>
*14. Kompletan model podataka*

Na ERA modelu prikazane su četiri entiteta: “Zaposlenik”, “Obrazac za manipulaciju podacima”, “Potprogram za prikaz i ispis podataka” i “BazaPodataka”.


