## Perspektiva proizvoda
Softversko rješenje za evidenciju ocjena studenata trebalo bi se integrirati s drugim sustavima kako bi se osigurala cjelovitost podataka i ujedno olakšalo nastavnicima upravljanje kolegijem. Prvo je potrebno integrirati softversko rješenja sa sustavom za upis studenata na kolegij kako bi se automatski preuzeli podaci o studentima. Zatim je potrebno integrirati softversko rješenje sa sustavom za upravljanje korisnicima kako bi se osiguralo da samo nastavnici imaju pristup. S time će se osigurati privatnost i sigurnost podataka. Zatim je potrebno integrirati softversko rješenje sa sustavom za upravljanje bodovnim skalama kako bi se omogućilo lako ažuriranje bodovnih skala u slučaju promjena u modelu praćenja, te još integrirati sa sustavom za upravljanje ispita kako bi se omogućilo automatsko generiranje popisa studenata koji su ostvarili pravo na potpis. Ove integracije će osigurati bolje upravljanje kolegijem te olakšati procese praćenja i evidencije ocjena studenata. Softversko rješenje zamjena je za postojeći sustav koji se koristi za praćenje i ocjenjivanje studenata na kolegiju Programsko Inženjerstvo. Trenutno se koristi tablični kalkulator, ali zbog nedostataka i problema, nastavnici žele preći na posebno namijenjen softver. Stoga, softversko rješenje će biti neovisno i potpuno samostalno i neće predstavljati dio većeg sustava. Neki od vanjskih sustava koji bi se koristili:
* sustav za upravljanje bazom podataka (npr. MySQL, PostgreSQL)
* Operacijski sustav (npr. Windows, Linux)
* Softver za razvoj i testiranje (npr. Visual Studio, Eclipse)


## Funkcije proizvoda
Korisnici novog softverskog rješenja očekuju sljedeće mogućnosti:
* Registracija korisnika s različitim razinama pristupa (npr. nastavnici, asistenti, studenti)
* Prijava korisnika
* Unos bodova
* Mogućnost definiranja bodovne skale
* Ispis konačne ocjene (Prijedlog konačne ocjene)
* Pregled i pretraživanje sadržaja
* Dijeljenje sadržaja

## Karakteristike korisnika
Identificiraju se različite grupe korisnike. To su: 
1. Nastavnici i profesori
   - koriste softver za kreiranje i pregled materijala za nastavu, unos i pregledavanje ocjena kao i za samu komunikaciju sa studentima.
2. Studenti 
   - koriste softver za pristup materijalima za nastavu, pregledavanje ocjena te komunikaciju sa profesorima.
3. Administrativno osoblje
   - koristi softver za upravljanje podacima o studentima




## Ograničenja
Problemska domena koja može ograničiti razvoj samog softverskog rješenja:
1. Sigurnost aplikacije
   - Iz razloga što softversko rješenje upravlja osjetljivim i povjerljivim podacima studenata, potrebno je osigurati  da se podaci zaštite od neovlaštenog pristupa
2. Zahtjev za pouzdanošću
   - Softversko rješenje mora biti pouzdano i stabilno kako bi se osigurala točnost i cjelovitost podataka o ocjenama studenata.
3. Prilagodba drugim sustavima
   - Kako naše rješenje treba biti integrirano s drugim sustavima kao što su upis, sustav za upravljanje korisnicima, sustav za upravljanje bodovima, potrebno je osigurati kompatibilnost s potencijalno zastarjelim sustavima
4. Hardverska ograničenja
    - U obzir treba uzeti da se razvija i za manje uređaje poput tableta te se pojavljuju ograničenja poput baterije, memorije i slično. Potrebno je osigurati rješenje optimalno za rad na takvim uređajima.

## Pretpostavke i ovisnost
* U slučaju promjene zakona u ovom softveru trebalo bi prilagoditi funkcionalnosti ili dodati nove zahtjeve kako bi se uskladilo sa zakonom.
* Ako se korisničke potrebe promijene tijekom razvoja softvera, moguće je da će biti potrebno izmijeniti zahtjeve kako bi se osiguralo da softver zadovoljava nove zahtjeve korisnika.
* Ako se pojavi nova verzija API-ja na kojem ovaj softver ovisi, moguće je da će biti potrebno izvršiti promjene kako bi se održala funkcionalnost softvera.

## Ostalo
Smatram bitnima performanse sustava jer potrebno je osigurati da softversko rješenje bude sposobno obrađivati veliku količinu podataka.



