# Lista projektnih isporuka

## Algoritam za provjeru ispravnosti zadane zagonetke 

Algoritam prolazi kroz cjelokupnu mrežu i provjerava ponavljaju li se brojevi u retku, stupcu ili kutiji, što krši pravila sudoku zagonetke. Sve pronađene greške se na odgovarajući način prikazuju dizajneru zagonetke u obliku tekstualne obavijesti s detaljima svake greške, odnosno mjesto greške i pravilom koje je prekršeno, a sva polja gdje se krše pravila označavaju se i vizualno.

Provjera se vrši prilikom dizajniranja i prilikom rješavanja zagonetke.


## Algoritmi za generiranje nasumične mreže

Algoritam prolazi svaki redak u mreži od vrha do dna i pokušava postaviti na nasumični stupac unutar tog retka svaku od znamenki koje se koriste u zagonetki, redom od najmanje do najveće. Nasumični odabir ponavlja se ukoliko bi postavljanje znamenke na tu poziciju, odnosno u taj redak i stupac, uzrokovalo ponavljanje znamenki, odnosno ukoliko se znamenka već nalazi u odabranom stupcu ili kutiji koja je definirana retkom i nasumično odabranim stupcem. 

## Algoritam za nasumičnu nadopunu djelomično zadane mreže

Ovaj algoritam sličan je algoritmu za generiranje nasumične mreže, ali preskače upis u ona polja kojima je dizajner zagonetke u sučelju prethodno definirao zadanu vrijednost te ih uzima u obzir kada provjerava pravila zagonetke i kada ispunjava preostala prazna polja. Ukoliko je dizajner prilikom definiranja zadanih vrijednosti polja učinio pogrešku i prekršio pravila sudoku zagonetke o ponavljanju znamenki, algoritam neće niti pokušavati nadopuniti zagonetku te će obavijestiti dizajnera, a pri ovome postupku koristi se prije navedeni algoritam za provjeru ispravnosti zadane zagonetke. 

## Sučelje za učitavanje zagonetke

Sučelje za učitavanje zagonetke omogućuje korisniku da iz odabrane datoteke u datotečnom sustavu učita objekt koji odgovara nekoj sudoku zagonetki i izmjeni postavljene vrijednosti i oblik zagonetke ili ju pokuša riješiti. 

## Sučelje za spremanje zagonetke 

Sučelje za spremanje zagonetke omogućuje dizajneru da stvorenu zagonetku spremi u obliku datoteke da bi netko na njoj kasnije nastavio raditi ili da bi ju netko kasnije rješavao. 

Spremaju se vrijednosti u poljima sudoku zagonetke, a tamo gdje su praznine upisuje se 0. Učitanoj zagonetki kasnije će se pridružiti rješenje kada to bude potrebno. Sprema se i broj koji predstavlja boju svakog polja te služi za određivanje broja kutije da bismo mogli rekonstruirati oblik zagonetke. 

## Alat za učitavanje i spremanje zagonetki 

Ovaj alat kombinira sučelja za spremanje i učitavanje zagonetki, te daje mogućnost odabira imena datoteke i pregleda datotečnog sustava za postojećim zagonetkama. U slučaju da datoteka ne sadrži zagonetku u zadanom formatu, korisniku se javlja greška i ne učitava se zagonetka.


![openfile](images/openfile.jpg)
## Sučelje za zadavanje zagonetke

Sučelje za zadavanje zagonetke sadrži opcije za odabir znamenke koju upisujemo u mrežu, te odabir opcije za upis praznog polja. Zadnja odabrana znamenka ili prazno polje postavlja se u polje mreže koje odaberemo. Gumb koji pripada zadnjoj odabranoj znamenki ima svjetlo plavu (cyan) boju pozadine. 

Odabir znamenke vrši se klikom na odgovarajuće gumbe na ekranu ili pritiskom na tipke sa znamenkama na tipkovnici.

Polja gdje je upisana 0 prilikom dizajniranja (prazno) ispunjavaju se mogućim svim vrijednostima koja su označena žutom bojom. Polja gdje je korisnik upisao broj koji ne krši pravila označuju se bijelom bojom teksta. Polja gdje je korisnik upisao broj koji krši pravila označuju se narančastom bojom teksta. 

Polje u koje smo zadnje upisali vrijednost, te polja u istom retku i stupcu, bit će označena nijansom sive boje u pozadini, a polja koja imaju istu vrijednost kao zadnja upisana vrijednost imat će **podebljani** i *ukošeni* tekst.

Gumb "Povećaj" ima dvije zadane postavke, UKLJUČENO i ISKLJUČENO. Dok je povećanje uključeno, pritiskom na neku ćeliju u mreži ispod gumba "Povećaj" pojavi se uvećani prikaz bilješki navedene ćelije, što npr. olakšava rješavanje velikih zagonetki, gdje ponekad ne možemo dobro vidjeti sve bilješke neke ćelije. Dok je povećanje uključeno, ne može se upisivati vrijednosti u ćelije.

6 ilustriranih gumba koristimo za transformacije većeg dijela mreže ili redaka / stupaca. Oni su redom, s lijeva na desno, od gore prema dolje:

- Zamjena redaka zapisanih u polja "Broj 1" i "Broj 2"
- Zamjena stupaca zapisanih u polja "Broj 1" i "Broj 2"
- Zamjena vrijednosti; sve ćelije koje imaju vrijednost jednaku broju zapisanom u polje "Broj 1" poprimaju vrijednost broja zapisanog u polje "Broj 2" i obrnuto.
- Zakretanje mreže za 90°
- Zrcaljenje mreže vodoravno
- Zrcaljenje mreže okomito

Možemo provjeriti je li naša dizajnirana zagonetka rješiva i pročitati upute za rješavanje sve odjednom ili pratiti ih korak po korak uz stisak na gumb za nastavak.

Možemo spremiti zagonetku na kojoj radimo da ju drugi rješavaju ili da mi ili netko drugi nastavimo rad kasnije, a možemo i učitati spremljene zagonetke. 

![box2](images/box2.jpg)


## Alat za dizajn zagonetki

Alat za dizajn zagonetki koristi alat za učitavanje i spremanje zagonetki da bi dizajner mogao neometano prekidati ili nastavljati rad, a prilikom rada na zagonetki koristi se sučelje za zadavanje zagonetki koje implementira algoritme za provjeru ispravnosti zadane zagonetke i nasumičnu nadopunu djelomično generirane mreže.


## [Algoritmi za primjenu različitih tehnika rješavanja](Tehnike-rješavanja.md)

Osnovne tehnike rješavanja koje koriste ljudi oslanjaju se na promatranje mreže, a za složenije zagonetke potrebno je na neki način zabilježiti sve moguće vrijednosti za određeno polje i izvesti iz njih zaključke i generalizacije za redak, stupac ili kutije. Tehnika jedinog kandidata upisuje vrijednost u polje ako je to jedini broj koji bi mogao biti na tom mjestu bez da se prekrše pravila zagonetke, jer niti jedno polje ne smije ostati prazno. Tehnika jedine pozicije upisuje vrijednost u polje ako je to jedino polje u retku, stupcu ili kutiji gdje bi ta vrijednost mogla biti bez da se prekrše pravila zagonetke, jer se svaka vrijednost mora pojaviti u svakom retku, stupcu ili kutiji. Osim ovih tehnika, koriste se tehnike skrivenog para i skrivene trojke, i tako dalje. Skriveni par i skrivena trojka su složenije tehnike koje pomažu u eliminaciji mogućih vrijednosti za određeno polje. Tehnika vidljivog para nalaže da, ukoliko dvije ćelije u istom retku, stupcu ili kutiji sadrže dvije iste vrijednosti kao jedine mogućnosti za upisivanje, te dvije vrijednosti možemo ukloniti kao mogućnosti iz svih ostalih ćelija tog retka, stupca ili kutije jer će one obje sigurno biti iskorištene u te dvije ćelije. Tehnika vidljive trojke, na sličan način nalaže da, ukoliko tri ćelije u istom retku, stupcu ili kutiji sadrže tri iste vrijednosti kao jedine mogućnosti za upisivanje, te tri vrijednosti možemo ukloniti kao mogućnosti iz svih ostalih ćelija tog retka, stupca ili kutije jer će one obje sigurno biti iskorištene u te tri ćelije. Ovo bi se analogno moglo proširiti na sve skupove od 4 ili čak x ćelija u istom retku, stupcu ili kutiji koje sadrže istih x vrijednosti kao jedine mogućnosti za upisivanje, ali zbog uobičajenih dimenzija zagonetke od 9 * 9 nema potrebe razmišljati o većim skupovima. Tehnike skrivenog para ili skrivene trojke itd. odnose se na pronalazak x ćelija koje su jedine koje u nekom retku, stupcu ili kutiji sadrže skup nekih x vrijednosti kao mogućnosti za upisivanje, ali uz tih x vrijednosti mogu biti i različite dodatne mogućnosti. Te dodatne mogućnosti mogu se ukloniti jer će tih x ćelija sigurno biti zauzeto navedenim vrijednostima iz skupa. Postoji još mnogo tehnika osim ovih, a terminologija nije usklađena te različiti izvori navode različite tehnike, koriste različite nazive za istu tehniku, a ponekada čak i koriste isti naziv za različite tehnike.

## Algoritam za pronalazak jedinstvenog rješenja

Zagonetka nije rješiva samo ako tehnikama rješavanja koje primjenjujemo nije moguće jednoznačno odrediti vrijednost svake ćelije. Tehnike se u ovom algoritmu primjenjuju redom od jednostavnijih prema složenijima, te se napreduje na iduću tehniku kada nije bilo moguće odrediti vrijednost niti jednog dodatnog polja prilikom prethodnog prolaska cijelom mrežom uz primjenu jednostavnije tehnike. Svaki puta kada korisnik ukloni ili doda vrijednost u neko polje u mreži, rješivost se mijenja. Ako su preostala neka prazna polja kojima nismo odredili vrijednost nakon što smo isprobali sve raspoložive tehnike rješavanja, možemo proglasiti zagonetku nerješivom. Pogađanjem, odnosno nasumičnim odabirom jedne od dozvoljenih vrijednosti za određeno polje, dobivamo varijantu rješenja koja nije konačno niti jedino moguće rješenje.

## Alat za dizajn rješive zagonetke

Alat za dizajn rješive zagonetke proširuje alat za dizajn zagonetki dodatkom mogućnosti slanja zahtjeva za provjerom postoji li jedinstveno rješenje zagonetke pomoću algoritma za pronalazak jedinstvenog rješenja. Ako ne postoji jedinstveno rješenje, dizajnera se obavještava o tome i prikazuju se sve moguće vrijednosti za svaku od ćelija da bi se moglo prilagoditi zagonetku. Ako postoji jedinstveno rješenje, bit će prikazano. U oba slučaja su prikazne i detaljne upute kojim tehnikama se došlo do mogućih vrijednosti u ćelijama.

## Algoritam za ocjenu težine zagonetke 

Različite tehnike za rješavanje sudoku zagonetki nemaju istu razinu složenosti. Neke od tehnika su trivijalne i pokušat će ih primijeniti, bez da unaprijed zna za njih, svatko tko prvi put ugleda sudoku zagonetku. Takve tehnike nose manje bodova težine nego neke složenije tehnike koje se mora naučiti iz tuđih savjeta ili sam otkriti kroz veće iskustvo rješavanja. Također vrijedi da je lakše primijeniti složenije tehnike nakon što smo se prvi put susreli s njima i svladali ih, jer nam postaju rutinske. Zbog toga naredne primjene složene tehnike, nakon njihove prve pojave u određenoj zagonetki, nose manje bodova težine. 

Ovakav način razmišljanja razvio se prvi put na forumima entuzijasta sudoku zagonetki, ali otada su ga primijenili mnogi popularni softverski rješavači sudoku zagonetki u svom kodu, naravno svaki uz neke svoje izmjene.

## Algoritam za uklanjanje i ponovno dodavanje polja

Kada se polje uklanja, to se čini u cilju dizajna teže zagonetke s više praznina. Veća je mogućnost da će zagonetka biti rješiva ako se uvijek uklanjaju polja u paru, ali tako da se zadrži rotacijska simetričnost, odnosno da se ukloni polje i njegov parnjak tako da zamijenimo retke i stupce. Jedina iznimka je središnje polje u mreži neparnih dimenzija, jer se nalazi u retku i stupcu koji su označeni istim brojem i rotacijski je simetrično sa samim sobom, pa se u tom slučaju uklanja samo jedno polje. Lokacija s koje smo uklonili vrijednost, kao i vrijednost koja je tamo bila upisana, upisuju se na vrhove dvaju stogova. Prilikom ponovnog dodavanja vrijednosti čita se i potom uklanja zapise s vrha stoga. Ovo je poželjno činiti ako zagonetka ima više od jednog mogućeg rješenja ili je složenija nego što smo namjeravali.

## Alat za dizajn zagonetki zadane težine

Alat za dizajn zagonetki zadane težine dodaje alatu za dizajn rješivih zagonetki mogućnosti uklanjanja nasumičnih polja i dodaje procjenu težine u provjeru rješivosti. Ukoliko postoji jedinstveno rješenje dizajner će biti obaviješten o težini koju je prilikom rješavanja algoritam dodijelio zagonetki uz pomoć drugih algoritama koji su navedeni u ostatku teksta. Ukoliko korisnik odabere da se generira nasumična zagonetka, mora zadati težinu zagonetke u odgovarajućem rasponu, odnosno zadati minimalnu i maksimalnu težinu. Ukoliko korisnik sam ručno uklanja polja i ispunjava polja da bi stvorio zagonetku, bit će mu prikazana težina zagonetke koju je stvorio nakon svake promjene. Postoji i mogućnost da uklonimo ili dodamo nasumične dvije vrijednosti polja iz zagonetke, na način da se uvijek uklanja par vrijednosti tako da zagonetka zadrži rotacijsku simetričnost, a da se uvijek vraćaju vrijednosti u zadnji izbrisani par polja. Uklanjaju se rotacijski simetrična polja jer je dokazano da je tako veća mogućnost za stvaranje rješive zagonetke. Ukoliko u mreži neparnih dimenzija uklonimo srednje polje, ono je samo sebi rotacijski simetrično, pa uklanjamo samo jedno polje.


## Sučelje za definiranje granica blokova 

Korisnik, nakon odabira dimenzija mreže, dobiva sučelje koje sadrži navedenu mrežu podijeljenu na pravilne kutije, ali bez upisanih vrijednosti. Na raspolaganju ima odabir između više boja pa naizmjeničnim bojanjem pozadine ćelija odredi kutije u mreži. Trenutačno je korisniku na raspolaganju sedam boja pozadine, odnosno nijansi crne i sive, svaka sa pripadajućim gumbom. Ukoliko korisnik odredi premaleni ili preveliki broj kutija ili u nekoj kutiji ima premalo ili previše znamenki, bit će mu onemogućen nastavak dizajniranja zagonetke dok ne ispravi grešku. Novi prozor će se pojaviti i upozoriti ga na to. 

Možemo i uključiti i isključiti uvjet jedinstvene dijagonale, koja će biti označena magenta bojom obruba.

Gumbi "Dodaj odnos >" i "Ukloni odnos >" koriste se za dodavanje odnosa veće-manje između 2 susjedne ćelije. Zahvaljujući algoritmima provjere, korisnik će biti obaviješten ukoliko za neke ćelije postavi odnos koji narušava ispravnost zagonetke.
Možmo dodavati i uklanjati uvjet veće-manje između bilo koje dvije susjedne ćelije, ali pri tome moramo paziti da je zagonetka koju smo stvorili još uvijek rješiva i da uvjeti nisu kontradiktorni. Uvjet je zabilježen strelicom na obrubu ćelije. Prvo se odabire veća, a onda manja ćelija. Odabir ili uklanjanje uvjeta veće-manje se prekida odabirom nekog drugog načina rada ili ponovnim pritiskom na gumb kojim smo se prebacili u taj način rada.

Gumb "Klasične kutije" služi za zamjenu iz običnog sudokua u Toroidalni sudoku i obratno. Pravila rješavanja Toroidalnog sudokua jednaka su klasičnome, no kod Toroidalnog sudokua kutije se mogu nastavljati sa jednog rubnog dijela na drugi te ovaj gumb služi za modifikaciju parametara kako bi ostali algoritmi (npr. algoritam za provjeru pripadnosti bloku) ispravno funkcionirali i u ovakvim slučajevima.

Gumbi "Dodaj kutiju sume" i "Ukloni kutiju sume" namijenjeni su za dodavanje ili uklanjanje kutija čija suma mora odgovarati broju zadanom u polju "Suma kutije: ". Ovo je još jedna restrikcija unutar sudoku zagonetke, gdje rješavatelj mora imati na umu da zbroj svih ćelija koje spadaju pod jednu kutiju sume mora odgovarati vrijednosti koja je u kutiji zadana. Sudoku zagonetka koja sadrži ovakve kutije sume još se naziva i Killer sudoku. Kutije sa sumom označene su dodatnim bijelim obrubom i brojem koji označava sumu kutije koji se pojavljuje samo u prvoj ćeliji kutije, odnosno u ćeliji kutije koja ima najmanji broj reda te najmanji broj stupca ako je više ćelija iste kutije sa sumom u istom redu.

![box1](images/box1.jpg)


## Algoritam za provjeru pripadnosti bloku

Svaki put kada korisnik promijeni boju neke ćelije, odnosno njenu pripadnost bloku, pokreće se algoritam koji se širi mrežom na sve susjedne ćelije koje su iste boje u smjeru gore, dolje, lijevo ili desno. Kada se širenje zaustavi, algoritam je saznao veličinu kutije te provjerava ima li kutija više ili manje ćelija nego što ima mogućih različitih znamenki u zagonetki. Ako je tome slučaj, zagonetka nije ispravno zadana i upozorava se korisnika na grešku. 

## Alat za dizajn različitih oblika zagonetki

Navedeni alat omogućuje dizajneru odabir dimenzija kvadratne mreže u kojoj želi dizajnirati zagonetku, te definiranje granica manjih kutija unutar osnovne mreže, koje mogu biti i nepravilne. Sučelje za definiranje granica blokova, koje dizajner koristi, implementira algoritam za provjeru pripadnosti bloku da spriječi netočno definiranje zagonetke s blokovima koji nisu ispravne veličine. 


## Sučelje za rješavanje zagonetke

Sučelje za rješavanje zagonetke sadrži mrežu u koju korisnik može upisivati svoje konačno rješenje ili više vrijednosti koje bi se mogle pojaviti u određenom polju. Korisnik odabire znamenku koju želi upisati, te odabire način rada, odnosno je li rješenje konačno ili samo pretpostavka. Gumb koji pripada zadnjoj odabranoj znamenki ima svjetlo plavu (cyan) boju pozadine. Polje u koje smo zadnje upisali vrijednost ili pretpostavku, te polja u istom retku i stupcu, bit će označena nijansom sive boje u pozadini, a polja koja imaju istu vrijednost kao zadnja odabrana vrijednost imat će **podebljani** i *ukošeni* tekst.
 
Ukoliko korisnik pokušava dodati znamenku kao pretpostavku, a ona već postoji kao pretpostavka ili konačno rješenje u tom polju, pretpostavka ili konačno rješenje će se ukloniti. Konačno rješenje može se ukloniti i dodavanjem drugih pretpostavki u isto polje, a u tom slučaju konačno se rješenje pretvara u jednu od pretpostavki. Pretpostavke su označene žutom bojom teksta. 

Korisnik tijekom rješavanja u svakom trenutku vidi težinu zagonetke koju rješava, vrijeme koje je proteklo od početka rješavanja, broj grešaka koje je učinio i broj polja za koja je zatražio pomoć. Greške su označene narančastom bojom teksta.

Korisnik može i zatražiti pomoć u obliku otkrivanja jednog nasumičnog dodatnog polja ili dodatnog polja koje korisnik označi. Polje za koje tražimo pomoć mora biti jedno od polja u koje korisnik još nije upisao svoje konačno rješenje i koje nije zadano u početnoj zagonetki. Ovo je moguće samo prilikom rješavanja zagonetke, a ne prilikom zadavanja. 

Korisnik može pomoću gumba "Idući korak" zatražiti da mu se otkrije idući korak, odnosno pomoć u obliku otkrivanja uputa za rješavanje sve dok se ne zapiše konačna vrijednost u prvo polje gdje je to moguće. To polje za koje se prvo uspije otkriti konačna vrijednost onda se zapisuje na isti način kao da smo za njega zatražili pomoć u obliku otkrivanja vrijednosti, a ostala polja čije pretpostavke su se mijenjale u postupku rješavanja se vraćaju u stanje koje odgovara stanju mreže prije zatražene pomoći, uz uklanjanje mogućnosti koje je eliminiralo polje koje smo otkrili. 

Pomoću gumba "Rješenje polja" može se odabrati polje za koje želimo saznati postupak i korake korake, odnosno dobiti pomoć u obliku otkrivanja uputa za rješavanje sve dok se ne zapiše konačna vrijednost u odabrano polje. Odabrano polje se nakon postupka rješavanja zapisuje na isti način kao da smo za njega zatražili pomoć u obliku otkrivanja vrijednosti, a ostala polja čije pretpostavke ili konačne vrijednosti su se mijenjale u postupku rješavanja se vraćaju u stanje koje odgovara stanju mreže prije zatražene pomoći, uz uklanjanje mogućnosti koje je eliminiralo polje koje smo otkrili. 

Polja za koja je iskorišena pomoć imat će plavu pozadinu, a svjetlo plavi (cyan) tekst. Polja koja su zadana u početnoj zagonetki također imaju svjetlo plavi (cyan) tekst. 

Korisnik tijekom rješavanja u svakom trenutku može uključiti ili isključiti automatsko ažuriranje pretpostavki u poljima bez konačnog rješenja prema poljima koja imaju zadanu vrijednost, koja su otkrivena traženjem pomoći te u koja je unesena konačna vrijednost.

Moduli rada mijenjaju se pomoću gumba koji uključuje ili isključuje bilješke, gumba za povećanje, gumba koji uključuje označavanje polja za koje tražimo pomoć te gumba za označavanje polja za koje tražimo otkrivanje uputa za rješavanje. Svaki od modula ostaje aktivan dok ne uključimo drugi modul. 

Gumb "Povećaj" ima dvije zadane postavke, UKLJUČENO i ISKLJUČENO. Dok je povećanje uključeno, pritiskom na neku ćeliju u mreži ispod gumba "Povećaj" pojavi se uvećani prikaz bilješki navedene ćelije, što npr. olakšava rješavanje velikih zagonetki, gdje ponekad ne možemo dobro vidjeti sve bilješke neke ćelije. Dok je povećanje uključeno, ne može se tražiti pomoć niti upisivati vrijednosti ili bilješke u ćelije.

Kada se korisnik odluči na završetak igre, može zatražiti da mu se korak po korak postepeno objasni točno rješenje uz metode rješavanja te potvrdu za nastavak na idući korak, ali u tom slučaju rješenje korisnika se ne boduje. Kada se ova mogućnost odabere, više se ne može vršiti daljnje ispunjavanje zagonetke.

Korisnik može odabrati i bodovanje svog rješenja, gdje mu se otkrije njegov rezultat, njegove greške i točno rješenje uz metode rješavanja, ali rješenje je vidljivo odjednom, a ne korak po korak. Polja koja su zadana imaju svjetlo plavi (cyan) tekst, polja koja su točno riješena imaju zeleni tekst, a polja koja su neispravno riješena imaju crveni tekst. Polja koja su ostala prazna (ako imaju sadržaj sadrže samo pretpostavke) imaju magenta (ljubičasti) tekst. Kao i kod rješavanja korak po korak, više se ne može vršiti daljnje ispunjavanje zagonetke.

![box3](images/box3.jpg)

## Algoritam za provjeru ispravnosti riješene zagonetke

Ovaj algoritam sastoji se od dva dijela, jedan od kojih služi kao nit vodilja korisniku za provjeru drži li se pravila prilikom rješavanja, a drugi služi da bi se evaluiralo korisnikovo rješenje na samom kraju rješavanja.

Prvi dio algoritma provjerava je li korisnik nekim od svojih unosa u polja prekršio osnovna pravila zagonetke. Ovaj algoritam ne provjerava hoće li ga korisnikova pretpostavka u budućnosti prisiliti da počini grešku ili izbriše neka polja i krene ispočetka, već se promatraju samo ona polja koja su otkrivena u postavljenoj zagonetki ili za koja je korisnik do tog trenutka unio svoje konačno rješenje. Ova provjera vrši se svaki put kada korisnik unese ili izbriše konačno rješenje iz nekog od polja, ali ne kada korisnik doda ili ukloni broj s popisa mogućih vrijednosti za određeno polje. Prema preferencijama korisnika, prikaz rezultata ove provjere, zajedno s detaljnim informacijama o mjestu i vrsti greške, može se uključiti ili isključiti. U slučaju da je prikaz isključen, korisnik će vidjeti jedino negativne bodove koje je dobio kada prekrši pravila, a neće biti obaviješten o detaljima niti tekstom niti vizualno. Svaki put kada korisnik upiše novo konačno rješenje u neko polje, ako je uključeno upozoravanje na greške, bez obzira je li rješenje točno ili ne, mogućnosti za tu znamenku uklanjaju se iz polja u istom retku, stupcu i kutiji.

Drugi dio uspoređuje korisnikov unos u polja mreže koja su na početku bila neispunjena i točno rješenje zagonetke, nakon što korisnik pretpostavlja da je točno riješio zagonetku ili je odlučio odustati i pogledati rješenje. Ukoliko se točno rješenje i uneseno rješenje razlikuju, ta će polja biti označena drugačije nego ona polja u koja je korisnik unio točno rješenje, ali za sva će poljima biti prikazana točna vrijednost rješenja i metoda rješavanja pomoću tekstualnog okvira. 

Prilikom obje provjere, polja u koja je korisnik unio samo popis mogućih vrijednosti, a ne konačno rješenje, tretiraju se kao da su prazna. 

## Algoritam za bodovanje rješenja

Algoritam za bodovanje rješenja pokreće se ukoliko je korisnik uspješno riješio sudoku zagonetku u potpunosti točno. Korisnik će postići bolji rezultat ukoliko mu je bilo potrebno manje vremena za rješavanje, a postići će lošiji rezultat sa svakim potezom koji uzrokuje kršenje pravila u zagonetki u nekom polju gdje kršenje pravila nije bilo prisutno prije nego je povukao taj potez. 

Korisnik ima mogućnost, u zamjenu za određeni iznos kaznenih bodova, otkriti jedno ili više polja u mreži među onim poljima kojima još nije upisao svoje konačno rješenje ili je upisao pogrešno rješenje. Ta polja ne smiju biti ona koja su zadana u početnoj zagonetki. 

Ukoliko korisnik, na primjer, dvaput za redom stisne na isto polje i postavi vrijednost koja se već pojavljuje u tom retku, stupcu ili kutiji, samo jednom će dobiti kaznene bodove, ali ukoliko upiše vrijednost koja krši pravila, ukloni ju, pa ju ponovno upiše, više puta će dobiti kaznene bodove. 

Ovime se sprječava višestruko kažnjavanje nenamjernog dvostrukog upisa vrijednosti koja uzrokuje grešku, ali se višestruko kažnjava krivo razmišljanje ako korisnik dođe više puta do istog netočnog zaključka. 

## Alat za rješavanje zagonetki

Alat za rješavanje zagonetki kombinira zagonetke različitih oblika i težina koje se učitavaju i spremaju te dizajniraju da bi ih se moglo rješavati. Kada korisnik završi s rješavanjem i ako je rješenje ispravno, dodijeljeni bodovi se spremaju u bazu podataka i korisnik može pregledati svoju arhivu rezultata.

