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
Kratki opis | Proces u kojem se manipulira podacima o vozilima, lokacijama autobusnih stanica, rutama autobusnih linija i voznim redovima za optimalno funkcioniranje javnog prijevoza.
Sudionici | Zaposlenici, Putnici
Okidači | Potreba za organizacijom ili reorganizacijom mreže javnog prijevoza.
Preduvjet | Postojanje flote vozila i infrastrukture za podršku operacijama javnog prijevoza.
Stanje sustava nakon uspješnog izvršenja | Vozila su definirana; Autobusne stanice su locirane i opremljene; Autobusne linije su planirane; Vozni redovi su postavljeni i dostupni putnicima.
Iznimke | Nepredviđeni događaji koji mogu utjecati na planiranu rutu ili vožnju poput vremenskih uvjeta ili nesreća.
Stanje sustava nakon pojave iznimke | NRevizija i prilagodba planova ruta, voznih redova ili operacija vozila kako bi se odgovorilo na iznimke.
Standardni proces | (1) Analiza potreba za transportom <br/> (2) Odabir vozila prema specifikacijama <br/> (3) Identifikacija lokacija autobusnih stanica <br/> (4) Planiranje ruta autobusnih linija <br/> (5) Izrada voznih redova <br/> (6) Komunikacija informacija putnicima <br/>
Alternativni procesi | Prilagodbe u slučaju promjena u uvjetima prometa, dostupnosti vozila ili drugim nepredviđenim okolnostima.

### 2.1.2. Skice ekrana uključenih u - Definiranje vozila, autobusnih stanica, autobusnih linija i voznog reda (FZ-3)

### 2.1.3. Dijagram slijeda - Definiranje vozila, autobusnih stanica, autobusnih linija i voznog reda (FZ-3)

### 2.1.4. Dijagram aktivnosti - Definiranje vozila, autobusnih stanica, autobusnih linija i voznog reda (FZ-3)

### 2.1.5. Dijagram klasa - Definiranje vozila, autobusnih stanica, autobusnih linija i voznog reda (FZ-3)

## 2.2. Specifikacija slučaja korištenja <naziv UC2>

### 2.2.1. Detaljna specifikacija UC1

### 2.2.2. Skice ekrana uključenih u UC1

### 2.2.3. Dijagram slijeda UC1

### 2.2.4. Dijagram aktivnosti UC1

### 2.2.5. Dijagram klasa UC1

## 2.3. Kompletan dijagram klasa

## 2.4. Kompletan model podataka (ERA dijagram)
