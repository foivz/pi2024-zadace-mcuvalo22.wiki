# Specifikacija softverskih zahtjeva za sustav upravljanja gradskim prijevozom putnika


## 1. Uvod

### 1.1. Svrha

Ovaj dokument predstavlja specifikaciju softverskih zahtjeva za sustav upravljanja gradskim prijevozom putnika na području grada Varaždina. Specifikacija zahtjeva izrađena je na temelju korisničkih zahtjeva dostavljenih od strane predstavnika poduzeća Gradski autobusi Varaždin. Ovaj dokument namijenjen je razvojnom timu odgovornom za stvaranje softverskog rješenja te predstavnicima poduzeća Gradski autobusi Varaždin. Ovaj dokument ima i svrhu ugovora između naručitelja (predstavnici poduzeća Gradski autobusi Varaždin) i izvođača (razvojnog tima).

Sama struktura dokumenta se temelji na predlošku definiranom u dokumentu IEEE 830-1998
_Recommended Practice for Software Requirements Specifications._

### 1.2. Opseg

Gradski autobusi Varaždin pružaju nezamjenjivu uslugu svakodnevno povezujući grad i njegovo okruženje. Veliki
broj putnika se oslanja na gradski prijevoz kako bi na vrijeme stigli na posao, školu, liječniku,
te kako bi obavili različite obveze u gradu. U skladu s tim, planiramo razviti potpuno novo softversko rješenje, pod nazivom GPVŽ, koje će podići standard usluge koju pruža naručitelj (Gradski autobusi Varaždin).

**Modernizacija vozila:**
GPVŽ će modernizirati postojeći sustav nadogradnjom vozila. Na sva vrata vozila postavit će se senzori te će putnici i zaposlenici putem aplikacije moći pratiti točan broj putnika u svakom vozilu, posljednju stanicu na kojoj je vozilo bilo, te očekivano vrijeme dolaska na njihovu stanicu. Dodatno, vrijeme ukrcavanja bit će ubrzano korištenjem uređaja na ulazu u vozilo za brzo očitavanje i odobravanje karata.

**Modernizacija stanica:**
Putnici će imati mogućnost samostalne kupnje karata na kioscima, uz prikaz najbrže linije, mogućih presjedanja i najbliže stanice za željeno odredište. Na samim stanicama bit će vidljivo vrijeme dolaska sljedećeg vozila i informacije o liniji. Na svakoj stanici će se dodati ekran koji prikazuje jasan vozni red za sve linije koje prolaze tom stanicom.

**Automatizacija procesa:**
Umjesto ručnog definiranja vozila, stanica, autobusnih linija i voznog reda, novi softver omogućit će zaposlenicima jednostavno definiranje svih elemenata, te pregled svih informacija unutar aplikacije. Zaposlenici će definirane vozne redove putem softverskog rješenja jednostavno moći isprintati.

Ovaj sveobuhvatan pristup modernizaciji poduzeća Gradski autobusi Varaždin donijet će poboljšanja koja će biti od koristi svim korisnicima usluge, čineći gradski prijevoz ugodnijim i učinkovitijim za sve.

### 1.3. Definicije, akronimi i skraćenice

* **GPVŽ (Gradski prijevoz Varaždin)** - Softversko rješenje za modernizaciju usluge Gradskih autobusa Varaždin.
* **Senzori** - Uređaji koji detektiraju ili mjere fizičke svojstva i signale te ih pretvaraju u čitljive podatke. U kontekstu GPVŽ-a, senzori će se koristiti za praćenje broja putnika u vozilima.
* **Autobusna linija** - Ruta kojom autobus redovito putuje s određenim brojem stanica.
* **Kiosci** - Samoposlužni terminali koji omogućuju korisnicima obavljanje transakcija. U kontekstu GPVŽ-a, kiosci će omogućiti putnicima samostalnu kupnju karata.
* **Vozni red** - Raspored vremena dolaska i odlaska vozila na određenim stanicama.

### 1.4. Reference

1. “830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998.
[Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841
2. Dokument _Korisnički zahtjevi za Sustav upravljanja gradskim prijevozom putnika_
3. "Zakon o prijevozu u cestovnom prometu", 2022. [Online]. Available: https://www.zakon.hr/z/245/Zakon-o-prijevozu-u-cestovnom-prometu

### 1.5. Struktura dokumenta

U **poglavlju 2** Evaluation Manager stavljamo u kontekst i opisujemo interakciju s korisnicima ali i drugim
sustavima, softverskim rješenjima, hardverom, i komunikacijskim tehnologijama. Zatim, na sažet način
opisujemo osnovne funkcije koje će Evaluation Manager izvršavati, karakteristike korisnika koji će koristiti
softver, te ograničenja koja mogu utjecati na sam razvoj softverskog rješenja.

U **poglavlju 3** definiramo funkcionalne zahtjeve za Evaluation Manager na onoj razini detalja koja je
dovoljna dizajnerima i programerima da započnu sa osmišljavanjem i implementacijom rješenja, te
testerima da osmisle testne slučajeve.

U **poglavlju 4** definiramo nefunkcionalne zahtjeve za Evaluation Manager koje dizajneri i programeri
trebaju uzeti u obzir prilikom osmišljavanja arhitekture, odabira implementacijskih tehnologija i pristupa.

U **poglavlju 5** vizualiziramo način interakcije korisnika s Evaluation Manager-om na način da skiciramo
grafičko korisničko sučelje.


## 2. Općeniti opis

### 2.1. Perspektiva proizvoda

### 2.2. Funkcije proizvoda

### 2.3. Karakteristike korisnika

### 2.4. Ograničenja

### 2.5. Pretpostavke i ovisnosti

### 2.6. Ostalo


## 3. Funkcionalni zahtjevi

Identifikator | Jedinstveni identifikator zahtjeva.
-- | --
Zahtjev | Opis zahtjeva u obliku „Sustav će   omogućiti <funkcionalnost> <objekt> uz <ograničenja>“.   Stil pisanja treba biti ujednačen. Prilikom formulacije vodite se prihvaćenim   smjernicama za definiranje zahtjeva, kao npr. onima navedenim u INCOSE   Smjernicama za pisanje zahtjeva.
Obrazloženje | Obrazloženje zašto zahtjev   postoji/zašto je potreban.
Način   provjere | Kriterij provjere ili testni scenarij   koji će omogućiti utvrđivanje je li zahtjev ispunjen ili nije.
Prioritet   [1-5] | Prioritet zahtjeva (1 – najveći   prioritet, 5 najmanji prioritet)
Izvor/Porijeklo | Naziv dokumenta kojim je zahtjev   propisan ili dionika koji je podnio zahtjev.

### 3.1. Dinamika realizacije zahtjeva


## 4. Nefunkcionalni zahtjevi

### 4.1. Izgled softvera

### 4.2. Upotrebljivost softvera

### 4.3. Performanse softvera

### 4.4. Izvođenje softvera i okruženje

### 4.5. Sigurnost i privatnost

### 4.6. Ostalo

## 5. Skice zaslona