# [Sudoku](https://en.wikipedia.org/wiki/Sudoku)

## Cilj

Cilj projekta je izrada sustava za rješavanje i generiranje sudoku zagonetki raznih vrsta.


## Opis

Rješavatelj zagonetke nadopunjuje dijelomično zadanu mrežu na način da svaki redak i stupac kvadratne mreže dimenzija x * x sadrži svaki od brojeva od 1 do x točno jednom. Ovo pravilo jednako je pravilu latinskog kvadrata (ponekad zvan i čarobni kvadrat), no sudoku uvodi i dodatna ograničenja u odnosu na njega.

Uz retke i stupce, postoje i kutije ili regije, odnosno iscrtani razgraničeni oblici unutar mreže (obično su označeni podebljanim rubom ćelija ili različitom bojom pozadine ćelija) koji također sadrže x ćelija i u kojima se svaki od brojeva od 1 do x mora pojavljivati točno jednom. Konvencija je da te kutije budu manji kvadrati koji se ne preklapaju i čija visina i širina odgovaraju korijenu visine i širine cjelokupne mreže. Zbog ovog ograničenja, sudoku zagonetke su najčešće dimenzija 9 * 9 s kutijama dimenzija 3 * 3, ali s vremenom su kreativniji engimatičari stvorili pregršt zagonetki s pravokutnim kutijama (poput sudoku zagonetke dimenzija 6 * 6 s kutijama dimenzija 2 * 3), kutijama nepravilnih rubova ili sa više slojeva kutija koje se preklapaju. 

U nekim varijantama zagonetki postavljaju se i dodatna ograničenja poput onog da vrijednost u jednoj ćeliji mora biti manja od vrijednosti u susjednoj ćeliji, ili pak veća od vrijednosti u susjednoj ćeliji, a u nekim sudoku zagonetkama uvodi se pravilo da se brojevi ne smiju ponavljati unutar niti jedne od dijagonala cjelokupne mreže.
 
Prilikom zadavanja sudoku zagonetki, moramo biti posebno pažljivi da ne postavimo zagonetku koja ima više od jednog točnog rješenja prema prethodno postavljenim pravilima. Ovo se lako može dogoditi kada u mreži postoji premalen broj unaprijed zadanih ćelija. Posao provjere mogućih rješenja uvelike nam olakšavaju računalni alati, jer je svaka sudoku zagonetka kombinatorni problem. Tako je otkriven najmanji mogući broj zadanih ćelija, 17. U nekim slučajevima možemo si priuštiti i isprobavanje rješenja metodom grube sile (brute force), kada moramo samo jednom pronaći rješenje zagonetke za koju znamo da ima jednoznačno rješenje.

***
Glavni izvor nadahnuća bio nam je [Sudoku of the Day](https://www.sudokuoftheday.com/, "Sudoku of the Day - Daily puzzles, tips and tricks").

