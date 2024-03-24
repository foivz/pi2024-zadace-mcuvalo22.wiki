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
GPVŽ će modernizirati postojeći sustav nadogradnjom vozila. Na sva vrata vozila postavit će se senzori i GPS te će putnici i zaposlenici putem aplikacije moći pratiti točan broj putnika u svakom vozilu, te posljednju stanicu na kojoj je vozilo bilo, te očekivano vrijeme dolaska na njihovu stanicu. Dodatno, vrijeme ukrcavanja bit će ubrzano korištenjem uređaja na ulazu u vozilo za brzo očitavanje i odobravanje karata.

**Modernizacija stanica:**
Putnici će imati mogućnost samostalne kupnje karata na kioscima, uz prikaz najbrže linije, mogućih presjedanja i najbliže stanice za željeno odredište. Na samim stanicama bit će vidljivo vrijeme dolaska sljedećeg vozila i informacije o liniji. Na svakoj stanici će se dodati ekran koji prikazuje jasan vozni red za sve linije koje prolaze tom stanicom.

**Automatizacija procesa:**
Umjesto ručnog definiranja vozila, stanica, autobusnih linija i voznog reda, novi softver omogućit će zaposlenicima jednostavno definiranje svih elemenata, te pregled svih informacija unutar aplikacije. Zaposlenici će definirane vozne redove putem softverskog rješenja jednostavno moći isprintati.

Ovaj sveobuhvatan pristup modernizaciji poduzeća Gradski autobusi Varaždin donijet će poboljšanja koja će biti od koristi svim korisnicima usluge, čineći gradski prijevoz ugodnijim i učinkovitijim za sve.

### 1.3. Definicije, akronimi i skraćenice

* **GPVŽ (Gradski prijevoz Varaždin)** - Softversko rješenje za modernizaciju usluge Gradskih autobusa Varaždin.
* **Senzori** - Uređaji koji detektiraju ili mjere fizičke svojstva i signale te ih pretvaraju u čitljive podatke. U kontekstu GPVŽ-a, senzori će se koristiti za praćenje broja putnika u vozilima.
* **Autobusna stanica** - posebno izgrađena i/ili označena prometna površina određena za zaustavljanje autobusa, koja omogućava sigurni ulazak, odnosno izlazak putnika u/iz vozila
* **Javni prijevoz** - cestovni prijevoz putnika ili tereta koji je pod istim uvjetima dostupan svim korisnicima prijevoznih usluga i koji se obavlja u komercijalne svrhe, radi ostvarenja dobiti od strane prijevoznika
* **Jedinstvena vozna karta** - vozna karta koja putniku omogućava korištenje javnog linijskog prijevoza putnika u različitim granama prometa na području Republike Hrvatske, koji obavljaju različiti prijevoznici s različitim prijevoznim sredstvima, u okviru tarifne unije ili drugih oblika integriranog prijevoza putnika
* **Linija** - relacija (kod direktnog prijevoza) ili skup relacija (kod ekspresnog i putničkog prijevoza) obavljanja prijevoza putnika u cestovnom prometu od početnog do završnog autobusnog kolodvora, putničkog terminala, odnosno autobusnog stajališta, na kojoj se prevoze putnici po registriranom i objavljenom voznom redu s jednim ili više polazaka
* **Putnik** - osoba koju prijevoznik prevozi uz naknadu javnim prijevozom ili bez naknade prijevozom za vlastite ili osobne potrebe, s vozilom kojim se obavlja neki od oblika prijevoza putnika definiranih ovim Zakonom
* **Prijevoz u cestovnom prometu** - svaki prijevoz putnika ili tereta, uključujući i vožnju praznog ili nenatovarenog vozila u vezi s tim prijevozom
* **Vozilo** - autobus ili osobno vozilo koji su namijenjeni isključivo prijevozu putnika, odnosno motorno vozilo, prikolica, poluprikolica ili skup vozila koja su namijenjena isključivo za prijevoz tereta, u smislu ovoga Zakona
* **Vozni red** -pisani akt koji najmanje sadrži: naziv prijevoznika, naziv linije na kojoj se obavlja prijevoz, vrstu linije, redoslijed autobusnih kolodvora, putničkih terminala odnosno autobusnih stajališta te njihovu udaljenost od mjesta gdje počinje linija, vrijeme dolaska i polaska s autobusnih kolodvora, putničkih terminala odnosno autobusnih stajališta, režim održavanja linije, razdoblje u kojem se održava linija te rok važenja voznog reda
* **Vozna karta** - prijevozna isprava koja se izdaje putniku u javnom linijskom prijevozu putnika, na kojoj je najmanje navedeno polazište, odredište i cijena prijevoza te naziv prijevoznika; koja može biti u papirnatom ili elektroničkom obliku, a dokaz je sklopljenog ugovora o prijevozu, sklopljene police osiguranja tijekom prijevoza te plaćene naknade za prijevoz

### 1.4. Reference

1. “830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998.
[Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841
2. Dokument _Korisnički zahtjevi za Sustav upravljanja gradskim prijevozom putnika_
3. "Zakon o prijevozu u cestovnom prometu", 2022. [Online]. Available: https://www.zakon.hr/z/245/Zakon-o-prijevozu-u-cestovnom-prometu
4. "

### 1.5. Struktura dokumenta

U **drugom poglavlju**, GPVŽ se stavlja u kontekst. Opisujemo kako će korisnici, ali i drugi sustavi, softverska rješenja, hardver i komunikacijske tehnologije interagirati s GPVŽ-om. Također, na sažet način predstavljamo osnovne funkcije koje će GPVŽ obavljati, karakteristike korisnika koji će koristiti softver, te ograničenja koja bi mogla utjecati na razvoj softverskog rješenja.

U **trećem poglavlju**, definiramo funkcionalne zahtjeve za GPVŽ. Ti zahtjevi su detaljno opisani kako bi razvojni tim mogao započeti s osmišljavanjem i implementacijom rješenja, te osmisliti testne slučajeve.

U **četvrtom poglavlju**, definiramo nefunkcionalne zahtjeve za GPVŽ. Razvojni tim treba uzeti u obzir ove zahtjeve prilikom osmišljavanja arhitekture, odabira implementacijskih tehnologija i pristupa.

U **petom poglavlju**, vizualiziramo način na koji korisnici interagiraju s GPVŽ-om. To činimo tako da skiciramo grafičko korisničko sučelje.


## 2. Općeniti opis

### 2.1. Perspektiva proizvoda

GPVŽ je integrirano softversko rješenje koje služi za organizaciju gradskog prijevoza. Iako je samostalno u svojoj funkcionalnosti, ono je duboko integrirano s različitim povezanim sustavima i tehnologijama kako bi pružilo sveobuhvatnu i kvalitetnu uslugu.

Sustav je povezan sa senzorima za brojanje putnika u autobusu, omogućujući praćenje broja putnika u stvarnom vremenu. GPVŽ je također povezan s internetom i mrežama, omogućujući komunikaciju i razmjenu podataka u stvarnom vremenu. Ova povezanost omogućuje ažuriranje informacija o voznim redovima, linijama i vozilima u stvarnom vremenu. Također je povezan sa sustavom uređaja za očitavanje i odobravanje karata (nadoplativim, višemjesečnim i godišnjim) te se komunikacija kartice i uređaja odvija uz pomoć radiosignala (NFC).

GPVŽ koristi vlastite baze podataka (DBMS) za pohranu i obradu informacija. Ove baze podataka sadrže informacije o voznim redovima, linijama, vozilima, zaposlenicima i putnicima. Sustav također koristi GPS tehnologiju za praćenje lokacije autobusa. Ova integracija omogućuje korisnicima da u stvarnom vremenu prate lokaciju vozila.

GPVŽ izravno koristi različite vrste hardvera i komunikacijskih tehnologija. Računala se koriste za pristup sustavu i izmjenu podataka. Info ekrani, koji se nalaze na svim stanicama, prikazuju informacije o voznim redovima i linijama. Svaka stanica ima samoposlužni kiosk na kojem putnik može samostalno kupiti kartu i pronaći najkraću rutu do željenog odredišta.

Komunikacijski protokoli koji se koriste uključuju TCP/IP za razmjenu podataka preko interneta. Ova standardizacija omogućuje pouzdanu i učinkovitu komunikaciju između različitih dijelova sustava.

Sučelja između GPVŽ-a i povezanih sustava jasno su definirana. To uključuje sučelje između GPVŽ-a i senzora za brojanje putnika, sučelje između GPVŽ-a i interneta i mreža za komunikaciju i razmjenu podataka, sučelje između GPVŽ-a i GPS-a za praćenje lokacije autobusa, i sučelje između GPVŽ-a i računala za pristup sustavu i izmjenu podataka.

### 2.2. Funkcije proizvoda

Budući korisnici softverskog rješenja GPVŽ-a očekuju od softvera sljedeće mogućnosti:

* Ograničavanje pristupa sustavu - registracija i prijava u sustav
* Definiranje vozila u voznom parku, autobusnih stanica, autobusnih linija i voznog reda
* Ispis linija u dolasku i vremena čekanja na svakoj stanici
* Prikaz cijelog voznog reda na stanici za sve linije koje prolaze tom stanicom
* Putnik može kupiti voznu kartu na samoposlužnom kiosku
* Putnik na samoposlužnom kiosku odabire željeno odredište i sustav ga uputi najbržom linijom, prikaže moguća presjedanja i vrijeme trajanja vožnje
* Sustav može prikazati trenutnu lokaciju svakog autobusa
* Sustav može strukturirano ispisati unesena vozila, autobusne stanice, autobusne linije i vozne redove
* Sustav može komunicirati s uređajima za odobravanje karata postavljenim unutar vozila 
* Sustav može u svakom trenutku prikazati točan broj putnika u svakom vozilu komunikacijom sa senzorima postavljenim iznad svih vrata svakog vozila

### 2.3. Karakteristike korisnika

Korisnici koji će koristiti GPVŽ se po razini prava dijele u dvije grupe - _putnik_ i _zaposlenik_. Od svakog korisnika će se tražiti registracija u sustav, te prijava kod sljedećih pristupa sustavu. Za korištenje samoposlužnih kioska na stanici neće biti potrebna prijava.

Uloga _putnik_ je uloga s nižom razinom prava, nakon pristupa sustavu dopušten je pregled autobusa koji trenutno prometuju, broj putnika u odabranom autobusu, posljednja stanica na kojoj je autobus bio, te pregled autobusnih linija i voznog reda. Budući da većinu grupe uloge _putnik_ čine penzioneri srednje-niske računalne i tehničke pismenosti aplikacija mora biti jednostavna i pristupačna.
 
Uloga _zaposlenik_ je uloga s višom razinom prava, nakon pristupa sustavu dopušteno je izmjenjivati listu vozila, listu stanica, autobusne linije i definiranje voznih redova korištenjem ranije unesenih podataka. Sve podatke mogu i pregledati. Moguć je pregled svih autobusnih linija koje trenutno prometuju i broj putnika unutar istih. Moguća je izmjena podataka na info-panelima na autobusnim stanicama. Ulogu _zaposlenik_ čini grupa srednje-visoke računalne i tehničke pismenosti.

### 2.4. Ograničenja

Prilagodba zakonskim propisima kao što su GDPR i fiskalizacija iziskuje pažljivo planiranje sigurnosti softverskog rješenja. Nadalje, optimizacija za ograničene resurse poput baterije i memorije mobilnih uređaja je bitna za učinkovito funkcioniranje. Integracija s postojećim sustavima za plaćanje i GPS praćenje zahtjeva temeljito testiranje i prilagodbu za kompatibilnost. 

Visoka razina sigurnosti je ključna, osobito u obradi osjetljivih podataka korisnika prilikom obavljanja online kupnje. Konačno, postizanje visoke pouzdanosti i stabilnosti aplikacije zahtijeva primjenu najboljih praksi u programiranju, modeliranju i testiranju softvera, s tim da naručitelj nije postavio specifična ograničenja na metodološki pristup, alate i tehnologiju izrade.

### 2.5. Pretpostavke i ovisnosti

* Pretpostavlja se da će sva vozila biti opremljena potrebnom hardverskom opremom (senzori, GPS, uređaji za očitavanje karata) koja je potrebna za funkcioniranje sustava.
* Pretpostavlja se da će sve stanice biti opremljene kioscima za samoposlužnu kupnju karata i ekranima za prikaz voznog reda.
* Pretpostavlja se da će korisnici imati pristup internetu kako bi mogli koristiti aplikaciju.
* Pretpostavlja se da će zaposlenici biti obučeni za korištenje softverskog rješenja.
Ovisnosti:

* Sustav ovisi o točnosti i pouzdanosti hardverske opreme instalirane na vozilima i stanicama.
* Sustav ovisi o točnosti i ažurnosti podataka o voznim redovima.
* Sustav ovisi o pouzdanosti internetske veze kako bi mogao pružiti ažurirane informacije korisnicima.
* Sustav ovisi o suradnji s pružateljima usluga plaćanja za procesiranje transakcija kupnje karata.
* Sustav ovisi o zakonima i propisima koji reguliraju privatnost i sigurnost podataka korisnika.

### 2.6. Ostalo

Nema potrebe za elaboracijom dodatnih aspekata.


## 3. Funkcionalni zahtjevi

1 | FZ-1
-- | --
Zahtjev | Sustav će omogućiti registraciju i prijavu u sustav za korisnike s ulogama putnik i zaposlenik.
Obrazloženje | Ograničavanje pristupa sustavu na ovlaštene korisnike je ključno za sigurnost i integritet podataka. Ova funkcionalnost omogućuje korisnicima da se registriraju i prijave u sustav, čime se osigurava da samo ovlašteni korisnici mogu pristupiti određenim funkcionalnostima sustava.
Način   provjere | Provjeriti može li se novi korisnik registrirati i prijaviti.
Prioritet   [1-5] | 1
Izvor/Porijeklo | Naziv dokumenta kojim je zahtjev   propisan ili dionika koji je podnio zahtjev.

2 | FZ-2
-- | --
Zahtjev | Sustav će omogućiti definiranje vozila, autobusnih stanica, autobusnih linija i voznog reda za korisnike s ulogom zaposlenik.
Obrazloženje | Za učinkovito upravljanje voznom parku i voznim redom potrebno je omogućiti zaposlenicima da definiraju vozila, stanice, linije i voznog reda. Ova funkcionalnost omogućuje zaposlenicima da unesu i ažuriraju podatke o vozilima, stanicama, linijama i voznim redovima.
Način provjere | Provjeriti može li se dodati novo vozilo, stanica, linija i voznog reda.
Prioritet [1-5] | 1
Izvor/Porijeklo | awfawf

3 | FZ-3
-- | --
Zahtjev | Sustav će ispisati linije u dolasku i vremena čekanja na svakoj stanici
Obrazloženje | Putnici trebaju biti informirani o linijama koje dolaze i vremenima čekanja na svakoj stanici kako bi mogli planirati svoje putovanje. Ova funkcionalnost omogućuje putnicima da vide koje linije dolaze na stanicu i koliko dugo trebaju čekati.
Način provjere | Provjeriti ispisuje li sustav točne informacije
Prioritet [1-5] | 2
Izvor/Porijeklo | awfawf

4 | FZ-4
-- | --
Zahtjev | Sustav će prikazati cijeli vozni red na stanici za sve linije koje prolaze tom stanicom
Obrazloženje | Putnici trebaju biti informirani o svim linijama koje prolaze kroz stanicu kako bi mogli planirati svoje putovanje. Ova funkcionalnost omogućuje putnicima da vide cijeli vozni red za sve linije koje prolaze kroz stanicu.
Način provjere | Provjeriti prikazuje li sustav točne informacije
Prioritet [1-5] | 2
Izvor/Porijeklo | awfawf

5 | FZ-5
-- | --
Zahtjev | Sustav će omogućiti kupnju vozne karte na samoposlužnom kiosku za sve korisnike
Obrazloženje | Kako bi se olakšala kupnja karata i smanjile gužve na blagajnama, potrebno je omogućiti putnicima da samostalno kupuju karte na kioscima bez potrebe za interakcijom s osobljem.
Način provjere | Provjeriti može li putnik kupiti kartu
Prioritet [1-5] | 1
Izvor/Porijeklo | awfawf

6 | FZ-6
-- | --
Zahtjev | Sustav će omogućiti kupnju vozne karte na samoposlužnom kiosku za sve korisnike
Obrazloženje | Kako bi se olakšala kupnja karata i smanjile gužve na blagajnama, potrebno je omogućiti putnicima da samostalno kupuju karte na kioscima bez potrebe za interakcijom s osobljem.
Način provjere | Provjeriti može li putnik kupiti kartu
Prioritet [1-5] | 1
Izvor/Porijeklo | awfawf

### 3.1. Dinamika realizacije zahtjeva


## 4. Nefunkcionalni zahtjevi

### 4.1. Izgled softvera

### 4.2. Upotrebljivost softvera

### 4.3. Performanse softvera

### 4.4. Izvođenje softvera i okruženje

### 4.5. Sigurnost i privatnost

### 4.6. Ostalo

## 5. Skice zaslona