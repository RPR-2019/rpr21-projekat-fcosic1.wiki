# Tema projekta: Baza podataka naučnih radova

1. Koje su to funkcionalnosti koje aplikacija treba implementirati?
2. Pod naučnim radom, da li se podrazumijeva knjiga koja ima autora, ime naučnog rada, datum nastanka, tekst?
3. Da li još neke informacije treba da sadrži naučni rad?
4. Da li administatorski korisnici unose naučni rad u aplikaciju (tj. bazu podataka) i vrše mijenjanje teksta, imena autora i naučnog rada?
5. Treba li vaša aplikacija imati login za korisnike i administratore? 
5.1. Ako treba imati login, da li korisnici imaju pravo da mijenjaju svoju lozinku? 
5.2 Prilikom registracije, ako se koristi username, da li treba nuditi alternativne opcije ako je željeno ime zauzeto ? 
5.3 Da li password treba imati neke restrikcije ?
6. Da li je potrebno napraviti registraciju korisnika, ili ćemo imati fiksan broj korisnika koji su ručno uneseni u bazu podataka?
7. Da li su funkcionalnosti koje treba da obavlja aplikacija dodavanje, prepravljanje, čitanje i brisanje iz naunog rada baze podataka?
8. Da li je potrebno implementirati funkcionalnost za pretragu naučnih radova?
9. Da li treba imati opciju za razvrstavanje naučnih radova?
10. Da li imate posebne zahtjeve o izgledu aplikacije?
11. Da li treba imati "Help button" i šta korisnik treba da vidi u njemu?
## Prošlogodišnji odgovori na pitanja intervjua:

1. Osim funkcionalnosti koje su navedene u sljedećim pitanjima i odgovorima, možete dodati i mogućnost preuzimanja naučnog rada u pdf formatu.
2. Da.
3. Naučni rad, osim navedenog, treba da ima svoj tip ( seminarski, maturski rad itd.) i oblast kojoj pripada (matematika, fizika, medicina itd.)
4. Administratorski korisnici mogu unositi naučni rad, ali možda nema smisla mijenjati detalje naučnog rada, poput teksta, imena autora i sl.
5. Aplikacija treba imati odvojeni login za korisnike i administratore. 
5.1. Korisnici imaju pravo mijenjati lozinku. 
5.2. Treba omogućiti alternativni username ukoliko je željeni zauzet. 
5.3. Password treba da sadrži najmanje jedno veliko slovo, jedan broj i jedan znak, a dužina mora biti minimalno 8 karaktera.
6. Potrebno je napraviti registraciju korisnika.
7. Aplikacija treba da dodaje, briše i čita naučne radove. Prepravljanje dodanih naučnih radova možda nema smisla.
8. Potrebno je implementirati funkcionalnost za pretragu naučnih radova. Pretragu možete vršiti po tipu naučnih radova ili oblasti kojoj pripadaju.
9. Na početnoj stranici vaše aplikacije možete razvrstati naučne radove, tako da se prikaže po jedan najpopularniji iz neke oblasti.
10. Izgled aplikacije odredite po svojoj želji.
11. Možete dodati i help button u kojem će pisati kako korisnik može preuzeti neki od naučnih radova, pretražiti ih i pregledati.
