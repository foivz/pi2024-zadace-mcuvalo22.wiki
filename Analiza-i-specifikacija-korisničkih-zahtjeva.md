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
* **NFC** - eng. Near Field Communication odnosno u prijevodu bežična tehnologija prijenosa podataka na male udaljenosti. Koristi se za prijenos podataka između dva uređaja. Podaci mogu biti fotografije, video zapisi, dokumenti ili čak plaćanje usluga i proizvoda. 
* **DBMS** - Sustav za upravljanje bazama podataka (DBMS) softverski je paket dizajniran za definiranje, manipuliranje, preuzimanje i upravljanje podacima u bazi podataka. DBMS općenito manipulira samim podacima, formatom podataka, nazivima polja, strukturom zapisa i datotečnom strukturom. Također definira pravila za vrednovanje i manipuliranje ovim podacima.
* **TCP/IP** - TCP/IP omogućuje komunikaciju preko raznih međusobno povezanih mreža i danas je najrasprostranjeniji protokol na lokalnim mrežama a također se na njemu zasniva i globalna mreža Internet.
* **GPS** - kratica za Global Positioning System. To je mreža satelita koja kontinuirano odašilje kodirane informacije, s pomoću kojih je omogućeno precizno određivanje položaja na Zemlji.

### 1.4. Reference

1. “830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998.
[Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841
2. Dokument _Korisnički zahtjevi za Sustav upravljanja gradskim prijevozom putnika_
3. "Zakon o prijevozu u cestovnom prometu", 2022. [Online]. Available: https://www.zakon.hr/z/245/Zakon-o-prijevozu-u-cestovnom-prometu
4. "GPS za početnike, priredili Miljenko LAPAINE, Miroslava LAPAINE, Dražen TUTIĆ" , [Online]. Available: https://www.kartografija.hr/old_hkd/obrazovanje/prirucnici/gpspoc/gpspoc.htm
5. "Wikipedia", [Online]. Available: https://hr.wikipedia.org/wiki/Glavna_stranica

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
Zahtjev | Sustav će omogućiti registraciju i prijavu u sustav za korisnike s ulogama _putnik_ i _zaposlenik_.
Obrazloženje | Ograničavanje pristupa sustavu na ovlaštene korisnike je ključno za sigurnost i integritet podataka. Ova funkcionalnost omogućuje korisnicima da se registriraju i prijave u sustav, čime se osigurava da samo ovlašteni korisnici mogu pristupiti određenim funkcionalnostima sustava.
Način provjere | Upis ispravnih korisničkih podataka treba rezultirati uspješnom autentifikacijom i omogućiti korisniku daljnji rad u sustavu. U slučaju neispravnih korisničkih podataka autentifikacija treba biti neuspješna i neće biti moguć rad u sustavu.
Prioritet [1-5] | 1
Izvor/Porijeklo | Dokument "Korisnički zahtjevi za Sustav upravljanja gradskim prijevozom putnika"

2 | FZ-2
-- | --
Zahtjev | Sustav će omogućiti definiranje vozila, autobusnih stanica, autobusnih linija i voznog reda za korisnike s ulogom _zaposlenik_.
Obrazloženje | Za učinkovito logistikom potrebno je omogućiti zaposlenicima definiranje vozila, stanica, linija i voznog reda unutar sustava. Ova funkcionalnost omogućuje zaposlenicima da unesu i ažuriraju navedene podatke, te za iste dobiju potvrdu o unošenju i mogućnost pregleda.
Način provjere | Ručno uneseno vozilo, stanica, autobusna linija i vozni red trebaju biti trajno zapisani i vidljivi unutar sustava.
Prioritet [1-5] | 1
Izvor/Porijeklo | Dokument "Korisnički zahtjevi za Sustav upravljanja gradskim prijevozom putnika"

3 | FZ-3
-- | --
Zahtjev | Sustav će ispisati linije u dolasku i vremena čekanja istih na svakoj stanici.
Obrazloženje | Putnici na stanici putem info ekrana trebaju biti informirani o linijama koje dolaze i vremenima čekanja za svaku od navedenih linija. 
Način provjere | Linije u dolasku i vremena dolaska moraju biti točni i vidljivi na svim stanicama. Provjerit će se točnost prikazanih informacija na info ekranima.
Prioritet [1-5] | 2
Izvor/Porijeklo | Dokument "Korisnički zahtjevi za Sustav upravljanja gradskim prijevozom putnika"

4 | FZ-4
-- | --
Zahtjev | Sustav će prikazati vozni red na stanici za sve linije koje staju na tu stanicu
Obrazloženje | Putnici na stanici putem info ekrana trebaju biti informirani o linijama koje prolaze tom stanicom i voznim redom istih kako bi mogli planirati svoje putovanje.
Način provjere | Linije definirane za tu stanicu i vozni red definiran za te linije moraju biti točni i vidljivi na info ekranu. Provjerit će se točnost prikazanih informacija na info ekranima.
Prioritet [1-5] | 2
Izvor/Porijeklo | Dokument "Korisnički zahtjevi za Sustav upravljanja gradskim prijevozom putnika"

5 | FZ-5
-- | --
Zahtjev | Sustav će omogućiti kupnju i ispis vozne karte na samoposlužnom kiosku za sve korisnike
Obrazloženje | Kako bi se olakšala kupnja karata i smanjila kašnjenja (vozači više ne prodaju karte), potrebno je omogućiti putnicima da samostalno kupuju karte na kioscima bez potrebe za interakcijom s osobljem. Za korištenje kioska nije potrebna autentifikacija. Korisnik može odabrati vrstu željene karte te putem POS uređaja istu platiti i primiti otisnutu kartu.
Način provjere | Kupnja karte na kiosku treba rezultirati ispisom karte. U slučaju neuspješne transakcije, korisnik treba biti obaviješten o grešci.
Prioritet [1-5] | 1
Izvor/Porijeklo | Dokument "Korisnički zahtjevi za Sustav upravljanja gradskim prijevozom putnika"

6 | FZ-6
-- | --
Zahtjev | Sustav će uputiti putnika najbržom linijom do odredišta, prikazati moguća presjedanja i najbliže stanice za željeno odredište.
Obrazloženje | Unosom željene lokacije putem samoposlužnog kioska u sustav putnik je informiran o najbržem putu do odredišta odgovarajućom autobusnom linijom, mogućim presjedanjima i najbližim stanicama kako bi uspješno stigao do željenog odredišta.
Način provjere | Informacije o najbržem putu do odredišta, mogućim presjedanjima i najbližim stanicama moraju biti točne i vidljive. Provjerit će se točnost prikazanih informacija na samoposlužnim kioscima.
Prioritet [1-5] | 2
Izvor/Porijeklo | Dokument "Korisnički zahtjevi za Sustav upravljanja gradskim prijevozom putnika"

7 | FZ-7
-- | --
Zahtjev | Sustav će prikazati trenutnu lokaciju svakog autobusa za korisnike s ulogom _putnik_ i _zaposlenik_.
Obrazloženje | Ova funkcionalnost omogućuje korisnicima da vide gdje se svaki autobus trenutno nalazi kako bi mogli pratiti stanje u prometu i eventualne zastoje na liniji kojom vozilo prometuje.
Način provjere | Trenutna lokacija svakog autobusa treba biti točna i vidljiva unutar sustava. Provjerit će se točnost prikazanih informacija o lokaciji autobusa.
Prioritet [1-5] | 3
Izvor/Porijeklo | Dokument "Korisnički zahtjevi za Sustav upravljanja gradskim prijevozom putnika"

8 | FZ-8
-- | --
Zahtjev | Sustav će generirati strukturirani ispis za unesena vozila, autobusne stanice, autobusne linije i vozne redove za korisnike s ulogom _zaposlenik_.
Obrazloženje | Za učinkovito upravljanje sustavom zaposlenik za potrebe sasanka ima fizičku kopiju zapisa iz sustava o dostupnim vozilima, definiranim stanicama, autobusnim linijama i voznim redovima.
Način provjere | Strukturirani ispis za unesena vozila, autobusne stanice, autobusne linije i vozne redove treba biti točan i vidljiv unutar sustava. Provjerit će se točnost generiranog ispisa.
Prioritet [1-5] | 3
Izvor/Porijeklo | Dokument "Korisnički zahtjevi za Sustav upravljanja gradskim prijevozom putnika"

9 | FZ-9
-- | --
Zahtjev | Sustav će komunicirati s uređajima za odobravanje karata postavljenim unutar vozila.
Obrazloženje | Za validaciju karata potrebno je omogućiti komunikaciju sustava s uređajima za odobravanje karata postavljenim unutar vozila. 
Način provjere | Provjerit će se može li sustav uspješno komunicirati s uređajima za odobravanje karata.
Prioritet [1-5] | 1
Izvor/Porijeklo | Dokument "Korisnički zahtjevi za Sustav upravljanja gradskim prijevozom putnika"

10 | FZ-10
-- | --
Zahtjev | Sustav će u svakom trenutku prikazati točan broj putnika u svakom vozilu za korisnike s ulogama  _zaposlenik_ i _putnik_.
Obrazloženje | Za praćenje kapaciteta vozila potrebno je znati točan broj putnika u svakom vozilu. Ova funkcionalnost omogućuje zaposlenicima da vide koliko putnika se trenutno nalazi u svakom vozilu te im daje mogućnost vođenja statistike kako bi unaprijedili svoje usluge povećanjem kapaciteta na određenim linijama. Za korisnike uloge _putnik_ ova funkcionalnost daje mogućnost pregleda dostupnog kapaciteta vozila te mogućnost izbjegavanja eventualnih gužvi,
Način provjere | Točan broj putnika u svakom vozilu treba biti vidljiv unutar sustava. Provjerit će se točnost prikazanih informacija o broju putnika.
Prioritet [1-5] | 3
Izvor/Porijeklo | Dokument "Korisnički zahtjevi za Sustav upravljanja gradskim prijevozom putnika"

### 3.1. Dinamika realizacije zahtjeva

U inicijalnoj verziji softvera bit će realizirani samo zahtjevi sa najvećim prioritetom. To uključuje:

* **FZ-1** - Sustav će omogućiti registraciju i prijavu u sustav za korisnike s ulogama _putnik_ i _zaposlenik_.
* **FZ-2** - Sustav će omogućiti definiranje vozila, autobusnih stanica, autobusnih linija i voznog reda za korisnike s ulogom _zaposlenik_.
* **FZ-5** - Sustav će omogućiti kupnju i ispis vozne karte na samoposlužnom kiosku za sve korisnike.
* **FZ-9** - Sustav će komunicirati s uređajima za odobravanje karata postavljenim unutar vozila.
* **FZ-10** - Sustav će u svakom trenutku prikazati točan broj putnika u svakom vozilu za korisnike s ulogama  _zaposlenik_ i _putnik_.

U budućim verzijama softvera bit će realizirani ostali zahtjevi:

* **FZ-3** - Sustav će ispisati linije u dolasku i vremena čekanja istih na svakoj stanici.
* **FZ-4** - Sustav će prikazati vozni red na stanici za sve linije koje staju na tu stanicu
* **FZ-6** - Sustav će uputiti putnika najbržom linijom do odredišta, prikazati moguća presjedanja i najbliže stanice za željeno odredište.
* **FZ-7** - Sustav će prikazati trenutnu lokaciju svakog autobusa za korisnike s ulogom _putnik_ i _zaposlenik_.
* **FZ-8** - Sustav će generirati strukturirani ispis za unesena vozila, autobusne stanice, autobusne linije i vozne redove za korisnike s ulogom _zaposlenik_.

## 4. Nefunkcionalni zahtjevi

### 4.1. Izgled softvera

Softver će biti dizajniran s naglaskom na modernost i jednostavnost, pružajući intuitivno korisničko iskustvo koje je lako razumljivo i pristupačno svim korisnicima. Estetika će biti suvremena i čista, s minimalističkim pristupom koji omogućuje brzo i učinkovito kretanje kroz sustav, dizajn će biti univerzalan i privlačan za sve korisnike.

### 4.2. Upotrebljivost softvera

Softver je dizajniran s naglaskom na intuitivnost, omogućujući korisnicima da lako razumiju i koriste različite funkcionalnosti bez potrebe za opsežnim treningom ili uputama. Sučelje je pristupačno i jednostavno za korištenje, s jasno označenim gumbima, ikonama i izbornicima.

### 4.3. Performanse softvera

Softver je optimiziran za brzo i učinkovito izvršavanje zadataka, smanjujući vrijeme čekanja i povećavajući produktivnost korisnika.
Softver je pouzdan i konzistentan u svojim performansama, pružajući korisnicima pouzdane informacije i usluge bez prekida ili pogrešaka.

### 4.5. Sigurnost i privatnost

Sve informacije pohranjene u sustavu su sigurno zaštićene. Sustav slijedi odredbe GDPR-a. Sustav koristi napredne sigurnosne protokole za zaštitu podataka od neovlaštenog pristupa, izmjene ili brisanja. Sustav je dizajniran s poštovanjem privatnosti korisnika. Svi osobni podaci korisnika se prikupljaju, pohranjuju i koriste u skladu s relevantnim zakonima o zaštiti podataka. Korisnici imaju pravo na pristup svojim podacima, kao i na njihovo ispravljanje ili brisanje. 

## 5. Skice zaslona

### 5.1. Skica početnog zaslona

![Početni zaslon](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/master/Documentation/Frame%204.png)

### 5.2. Skica zaslona za registraciju

![Registracija](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/master/Documentation/Frame%206.png)

### 5.3. Skica zaslona za prijavu

![Prijava](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/master/Documentation/Frame%205.png)

### 5.4. Skica početnog zaslona uloge _zaposlenik_

![Zaposlenik](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/master/Documentation/Frame%207.png)

### 5.5. Skica zaslona za upravljanje vozilima

![Vozila](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/master/Documentation/Frame%208.png)

### 5.6. Skica zaslona za upravljanje stanicama

![Stanice](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/master/Documentation/Frame%209.png)

### 5.7. Skica zaslona za upravljanje autobusnim linijama

![Linije](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/master/Documentation/Frame%2010.png)

### 5.8. Skica zaslona za upravljanje voznim redovima

![Vozni red](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/master/Documentation/Frame%2011.png)

### 5.9. Skica zaslona za prikaz linija u dolasku na info-zaslonima

![Dolasci](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/master/Documentation/Frame%2012.png)

### 5.10. Skica zaslona za prikaz voznog reda na info-zaslonima

![Vozni red](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/master/Documentation/Frame%2013.png)

### 5.11. Skica zaslona za kupnju karata

![Kupnja karata](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/master/Documentation/Frame%2014.png)

### 5.12. Skica zaslona za praćenje vozila

![Praćenje vozila](https://github.com/foivz/pi2024-zadace-mcuvalo22/blob/master/Documentation/Frame%2015.png)








