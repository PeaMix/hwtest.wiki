## 2.1. Opis slučajeva korištenja
Prije korištenja se od korisnika traži prijavljivanje u sustav (FZ-10). Dva glavna tipa korisnika na drugačiji način koriste sustav. Korisnici restorana mogu pregledavati povijest svojih narudžbi (FZ-2), izrađivati recenzije (FZ-6), te kreirati nove narudžbe ovisno o vrsti restorana - a-la-carte ili menzi. Radnici restorana imaju dodatne zadatke poput unosa novih stavki u meni (FZ-4), ažuriranja postojećih stavki (FZ-11), te praćenja i ažuriranja statusa narudžbi (FZ-12).

Korisnici restorana mogu pristupiti sustavu prijavom (FZ-10), nakon čega im je omogućen pristup funkcionalnostima pregleda povijesti narudžbi i izrade recenzija. Za izradu novih narudžbi, koriste se odvojeni slučajevi ovisno o tome da li se radi o narudžbi za a-la-cart ili menzu. Radnici restorana imaju dodatne zadatke uključujući unos novih stavki u meni, ažuriranje postojećih stavki, izradu općenitih narudžbi te praćenje i ažuriranje statusa narudžbi.

Dijagram također prikazuje ovisnosti između različitih slučajeva upotrebe. Na primjer, slučaj "Izrada recenzije" (FZ-6) ovisi o slučaju "Pregled povijesti narudžbi" (FZ-2) kako bi korisnik mogao provjeriti detalje narudžbe prije nego što napiše recenziju. Također, slučaj "Izrada izvještaja menija" (FZ-3) ovisi o slučaju "Ažuriranje stanja narudžbe" (FZ-12) kako bi imao ažurne podatke o narudžbama za generiranje izvještaja.
## 2.2. Specifikacija slučaja korištenja Izrada općenite narudžbe
### 2.2.1. Detaljna specifikacija Izrada općenite narudžbe
|**Naziv**|**Opis*|
|---------|-------|
|**Sudionici:**| Student, Radnik|
|**Okidači:**| Student pristupa stvaranju nove narudžbe|
|**Preduvjet:**| Student je prijavljen u sustav|
|**Stanje sustava nakon uspješnog izvršenja:** | Dodana je nova narudžba.|
|**Iznimke:**| 1. Student odustaje od narudžbe te je ne završi. <br> 2. Student završava narudžbu nakon što se to jelo prestalo služiti. <br> 3. Student pokuša naručiti jelo koje se prestalo služiti.|
|**Stanje sustava nakon pojave iznimke:**| Za svaku od iznimaka se trenutna narudžba briše.|
|**Standardni proces:**| (1) Student pristupa stvaranju nove općenite narudžbe <br> (2) Sustav prikazuje sučelje za stvaranje nove narudžbe sa svim dostupnim jelima <br> (3) Student unosi podatke o narudžbi <br> (4) Sustav provjerava ako se jelo još uvijek služi <br> (5) Sustav studenta traži potvrdu narudžbe te prikazuje sve unešene podatke <br> (6) Student traži izvršetak narudžbe <br> (7) Sustav pohranjuje narudžbu u sustav <br> (8) Sustav prikazuje ekran za čekanje na odobrenje <br> (9) Sustav prikazuje opciju odbijanja ili prihvaćanja narudžbe radniku u restoranu <br> (10) Sustav prikazuje odabir izvršetka narudžbe studentu te zatvara sučelje za stvaranje nove narudžbe i otvara sučelje koje prati stanje narudžbu.|
|**Alternativni procesi:**| **A** <br> (1-4) Kao standardni proces s tim da na četvrtom koraku sustav detektira da se jelo više ne poslužava <br> (5) Na sučelju se prikaže poruka koja studenta obaviješta o tome da se jelo više ne poslužava <br> **B** <br> (x=[1-5]) Bilo kad tokom prvih pet koraka student odabire "odustani" <br> (x+1) Sustav zatvara sučelje za stvaranje nove narudžbe|

### 2.2.2. Skice ekrana uključenih u Izrada općenite narudžbe
### 2.2.3. Dijagram slijeda Izrada općenite narudžbe
U ovom procesu se događa izmjena podataka između radnika i studenta. Sučelje za novu narudžbu traži podatke od studenta, verificira ih s bazom podataka koja drži trenutno stanje svih jela, te nakon toga proslijedi zahtjev za narudžbu sučelju za radnike nakon što je student potvrdio da želi finalizirati svoju narudžbu. Radnik potvrđuje narudžbu, i onda se narudžba stvara. U alternativnom se slučaju ne izvrše zadnjih par koraka ovog procesa, ali sve ostalo je identično te nije potrebno crtati novi slijed događaja samo za te instance.
### 2.2.4. Dijagram aktivnosti Izrada općenite narudžbe
![](https://github.com/foivz/pi2024-zadace-MarkoIvic42/blob/master/Documentation/Dijagram%20aktivnosti%20Izrada%20op%C4%87enite%20narud%C5%BEbe.jpg)
Dijagram aktivnosti ima horizontalni swimlane koji je podijeljen na Studenta, Menzoramu, i Radnika. Slijed aktivnosti može završiti na nekoliko načina, ovisno o tome prođe li narudžba sve potrebne kriterije. Na tri zasebna mjesta se provjerava ako je narudžba prihvaćena. Sustav povlači informacije o dostupnim jelima i pita oba actora ako prihvaćaju danu narudžbu prije nego što je stvori.
### 2.2.5. Dijagram klasa Izrada općenite narudžbe


## 2.3. Specifikacija slučaja korištenja Izrada općenite narudžbe
### 2.3.1. Detaljna specifikacija Izrada općenite narudžbe
| **Naziv**                          | **Opis**                                                                                                                                                                                         |
|------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Sudionici:**                     | Radnik                                                                                                                                                                                   |
| **Okidači:**                       | Radnik pristupa stvaranju izvještaja menija                                                                                                                                                             |
| **Preduvjet:**                     | Radnik je prijavljen u sustav                                                                                                                                                                  |
| **Stanje sustava nakon uspješnog izvršenja:** | Stvoren je novi izvještaj menija.                                                                                                                                                                    |
| **Iznimke:**                       | 1. Radnik ne može pristupiti izradi izvještaja menija. <br> 2. Radnik unosi nevaljane podatke u izvještaj.                                                                                                                                                                                |
| **Stanje sustava nakon pojave iznimke:**    | 1. Radnik nije uspio pristupiti izradi izvještaja menija. <br> 2. Nevaljani podaci nisu pohranjeni u sustavu.                                                                                                                   |
| **Standardni proces:**             | (1) Radnik pristupa stvaranju izvještaja menija <br> (2) Sustav prikazuje sučelje za izradu izvještaja menija <br> (3) Radnik unosi podatke u izvještaj <br> (4) Sustav pohranjuje izvještaj u sustav <br> (5) Sustav zatvara sučelje za izradu izvještaja menija |
| **Alternativni procesi**           | **A** (1) Radnik nije autoriziran za pristup izradi izvještaja menija <br> (2-5) Sustav ne dopušta pristup izradi izvještaja menija <br> **B** (1-2) Kao standardni proces <br> (3') Radnik unosi nevaljane podatke u izvještaj <br> (4-5) Kao u standardnom procesu |


### 2.3.2. Skice ekrana uključenih u Izrada općenite narudžbe

### 2.3.3. Dijagram slijeda Izrada općenite narudžbe
![](https://github.com/foivz/pi2024-zadace-MarkoIvic42/blob/master/Documentation/Izrada%20op%C4%87enite%20narud%C5%BEbe%20dijagram%20slijeda.jpg)
U ovom procesu se događa izmjena podataka između radnika i studenta. Sučelje za novu narudžbu traži podatke od studenta, verificira ih s bazom podataka koja drži trenutno stanje svih jela, te nakon toga proslijedi zahtjev za narudžbu sučelju za radnike nakon što je student potvrdio da želi finalizirati svoju narudžbu. Radnik potvrđuje narudžbu, i onda se narudžba stvara. U alternativnom se slučaju ne izvrše zadnjih par koraka ovog procesa, ali sve ostalo je identično te nije potrebno crtati novi slijed događaja samo za te instance.
### 2.3.4. Dijagram aktivnosti Izrada općenite narudžbe
![](https://github.com/foivz/pi2024-zadace-MarkoIvic42/blob/master/Documentation/Dijagram%20aktivnosti%20Izrada%20op%C4%87enite%20narud%C5%BEbe.jpg)
Dijagram aktivnosti ima horizontalni swimlane koji je podijeljen na Studenta, Menzoramu, i Radnika. Slijed aktivnosti može završiti na nekoliko načina, ovisno o tome prođe li narudžba sve potrebne kriterije. Na tri zasebna mjesta se provjerava ako je narudžba prihvaćena. Sustav povlači informacije o dostupnim jelima i pita oba actora ako prihvaćaju danu narudžbu prije nego što je stvori.
### 2.3.5. Dijagram klasa Izrada općenite narudžbe