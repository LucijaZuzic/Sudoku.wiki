# [Tehnike rješavanja](https://www.sudokuoftheday.com/techniques/ "Sudoku Techniques - Sudoku of the Day")

## Motivacija

Relativno je lagano, uz današnju računalnu moć, isprobati sve moguće vrijednosti za sva polja zagoetke. Međutim, ljudi ne rješavaju probleme na taj način, te je da bismo educirali korisnika potrebno naći algoritam koji će raditi zaključke o mogućim vrijednostima polja na isti način kao i čovjek. 

Drugi problem, osim rješavanja zagonetke, postavlja se i kada ocjenjujemo težinu. Entuzijasti enigmatike primjetili su da ustaljena praksa brojenja praznih polja od kojih svako povećava složenosti za istu fiksnu vrijednost ne odražava činjenicu da neka polja zahtjevaju mnogo više zaključivanja i vremena da bismo ih ispunili. 

Ukoliko implemenitramo algoritam koji rješava zagonetku logičkim tehnikama, a ne pogađanjem, istovremeno rješavamo i problem bodovanja složenosti, jer svakoj tehnici možemo dodjeliti različitu težinu. Neke tehnike ne upisuju izravno vrijednosti u ćelije, već samo eliminiraju mogućnosti, pa neke od ćelija traže primjenu većeg broja tehnika prije nego ih ispunimo. Na ovaj način zagonetke s istim brojem praznina ne moraju imati istu težinu niti svaka praznina nosi isti broj bodova za složenost.

Da bi složenost bila što manja, odnosno da bi se zagonetka rješila što jednostavnijim tehnikama, prvo se primjenjuju jednostavnije tehnike, a tek ako one ne daju rješenje prelazi se na složenije. Ako pomoću složenije tehnike pronađemo neko rješenje ili eliminiramo neku mogućnost, ponovno se vraćamo na najjednostavnije tehnike jer one sada možda imaju mogućnost naći neko novo rješenje.

```java
// Sekvenca kojom se primjenjuju tehnike, prema složenosti (trošku)
public int sequence() {
    // Ako rješavanje predugo traje, prekidamo postupak
    if (System.currentTimeMillis() - startSolving >= 10000) {
            return 0;
    }
    // Pokrećemo traženje jedine poziciju unutar reda, stupca, kutije ili rastuće ili padajuće dijagonale
    if (singlePosition() == 1 || unset == 0) {
        return 1;
    }
    // Pokrećemo traženje jedino kandidata u ćeliji
    if (singleCandidate() == 1 || unset == 0) {
        return 1;
    }
    // Pokrećemo traženje linija kandidata (redova ili stupaca) u kutiji
    if (candidateLines() == 1 || unset == 0) {
        return 1;
    }
    // Pokrećemo traženje dvostrukih parova u kutijama
    widthLimit = true;
    if (multipleLines() == 1 || unset == 0) {
        return 1;
    }
    // Pokrećemo traženje više linija kandidata (redova ili stupaca) u kutijama
    widthLimit = false;
    if (multipleLines() == 1 || unset == 0) {
        return 1;
    }
    // Pokrećemo traženje ogoljenog para, skrivenog para, ogoljene rojke i skrivene trojke, tim redom
    for (int depth = 2; depth < maxDepth; depth++) {
        depthLimit = depth;
        if (nakedSet() == 1 || unset == 0) {
            return 1;
        }
        if (hiddenSet() == 1 || unset == 0) {
            return 1;
        }
    }
    Stack<Integer> cell = new Stack<Integer>();
    // Pokrećemo traženje X-krila
    chainLength = 2;
    for (int val = 0; val < cols; val++) {
        if (closedChain(cell, -1, 1, 1, val) == 1 || unset == 0) {
            return 1;
        }
        if (closedChain(cell, -1, 1, 0, val) == 1 || unset == 0) {
            return 1;
        }
    }
    // Pokrećemo forsiranje ulančavanjem
    if (forcingChains() == 1 || unset == 0) {
        return 1;
    }
    // Pokrećemo traženje ogoljene četvorke
    depthLimit = maxDepth;
    if (nakedSet() == 1 || unset == 0) {
        return 1;
    }
    // Pokrećemo traženje skrivene četvorke
    depthLimit = cols;
    if (nakedSet() == 1 || unset == 0) {
        return 1;
    }
    // Pokrećemo traženje ogoljenog skupa većeg od 4
    depthLimit = maxDepth;
    if (hiddenSet() == 1 || unset == 0) {
        return 1;
    }
    // Pokrećemo traženje skrivenog skupa većeg od 4
    depthLimit = cols;
    if (hiddenSet() == 1 || unset == 0) {
        return 1;
    }
    // Pokrećemo traženje sabljarke
    chainLength = 3;
    for (int val = 0; val < cols; val++) {
        if (closedChain(cell, -1, 1, 1, val) == 1 || unset == 0) {
            return 1;
        }
        if (closedChain(cell, -1, 1, 0, val) == 1 || unset == 0) {
            return 1;
        }
    }
    // Pokrećemo traženje meduze
    chainLength = 4;
    for (int val = 0; val < cols; val++) {
        if (closedChain(cell, -1, 1, 1, val) == 1 || unset == 0) {
            return 1;
        }
        if (closedChain(cell, -1, 1, 0, val) == 1 || unset == 0) {
            return 1;
        }
    }
    // Ako niti jedna druga metoda nije rješila zagonetku, pogađamo
    if (guessing() == 1 || unset == 0) {
        return 1;
    }
    return 0;
}
```

## Tehnike rješavanja i složenost

| Tehnika | Kod | Trošak za prvo korištenje | Daljni trošak po korištenju |
|---|---|---|---| 
Jedina znamenka (engl. *Single Candidate*) | sct | 100 | 100 |
Jedina pozicija (engl. *Single Position*) | spt | 100 | 100 |
Linija kandidata (engl. *Candidate lines*) | clt |350 | 200 |
Dvostruki par (engl. *Double pairs*) | dpt | 500 | 250|
Više linija (engl. *Multiple lines*) | mlt | 700 | 400 |
Ogoljeni par (engl. *Naked Pair*) | dj2 | 750 | 500 |
Skriveni par (engl. *Hidden Pair*) |us2 |1500 | 1200 |	
Ogoljena trojka (engl. *Naked Triple*) | dj3 | 2000 | 1400 |
Skrivena trojka (engl. *Hidden Triple*)	| us3 | 2400 | 1600 | 
X krilo (engl. *X-Wings*) | xwg | 2800 | 1600 |
Forsiranje ulančavanjem (engl. *Forcing Chains*) | fct | 4200 | 2100 |
Ogoljena četvorka (engl. *Naked Quad*) | dj4 | 5000 | 4000 |
Skrivena četvorka (engl. *Hidden Quad*)	| us4 | 7000 | 5000 |
Sabljarka (engl. *Swordfish*) |	sf4 | 8000 | 6000 |
Ogoljeni skup >4 | / | 5000 | 4000 |
Skriveni skup >4 | / | 7000 | 5000 |

Napomena 1: Dovstruki par i više linija implementirani su u jednoj funkciji, ali s različitom širiom skupa ćelija koji je obuhvaćen. Isto vrijedi za sve ogoljene skupove koji imaju zajedničku funkciju s različitom dubinom rekurzije, a tako je i za skrivene skupove. Skriveni skupovi i ogoljeni skupovi su zbog razumljivosti koda odvojeni u funkcije za skupove u redu, stupcu ili kutiji.

Napomena 2: Ogoljenim i skrivenim kupovima većim od 4 nisu dodjeljeni kodovi i troškovi na izvoru koji smo koristili, ali mi smo im odlučili dodjeliti težinu koju imaju ogoljene odnosno skrivene četvorke i brojimo njihova pojavljivanja zajedno sa  ogoljenim odnosno skrivenim četvorkama prilikom određivanja prvog korištenja. Ovo je moguće jer jedan algoritam traži sve ogoljene, a drugi sve skrivene skupove, bez obzira na njihovu veličinu. Naša aplikacija podržava promjenu veličine zagonetke, pa raste mogućnost za pojavu većih ogoljenih i skrivenih skupova i nekako smo ih morali uključiti da održimo rješivost. 

## [Jednostavne (engl. *Easy*) tehnike](https://github.com/LucijaZuzic/Sudoku/wiki/Jednostavne-tehnike)

Jedino ove tehnike otkrivaju točnu vrijednost u ćeliji, ostale samo eliminiraju mogućnosti. Većina zagonetki može se riješiti primjenom samo ove dvije tehnike.

Jedina znamenka (engl. *Single Candidate*) i Jedina pozicija (engl. *Single Position*) 

## [Srednje složene (engl. *Medium*) tehnike](https://github.com/LucijaZuzic/Sudoku/wiki/Srednje-složene-tehnike)

Linija kandidata (engl. *Candidate Lines*), Dvostruki par (engl. *Double Pairs*) i Više linija (engl. *Multiple Lines*)

## [Napredne (engl. *Advanced*) tehnike](https://github.com/LucijaZuzic/Sudoku/wiki/Napredne-tehnike)

Ogoljeni par (engl. *Naked Pair*), Ogoljena trojka (engl. *Naked Triple*) i Ogoljena četvorka (engl. *Naked Quad*)

Skriveni par (engl. *Hidden Pair*), Skrivena trojka (engl. *Hidden Triple*) i Skrivena četvorka (engl. *Hidden Quad*)

## [Majstorske (engl. *Master*) tehnike](https://github.com/LucijaZuzic/Sudoku/wiki/Majstorske-tehnike)

X-krilo (engl. *X-Wings*), Sabljarka (engl. *Swordfish*), Forsiranje ulančavanjem (engl. *Forcing Chains*)

## Tehnike pogađanja

Tehnike pogađanja ljudima oduzimaju mnogo vremena, iako su za računalo jednostavne. Korisne su da bismo vrlo brzo na računalu prošli sve mogućnosti, ali ljudi koji rješavaju zagonetku vrlo rijetko za njima posežu. Postoje dvije tehnike pogađanja, čisto pogađanje i nishio. Nishio se odnosi na tehniku gdje pokušamo postaviti jednu vrijednost od više mogućih u ćeliju i nastavljamo rješavanje prije navedenim tehnikama sve dok ne dođemo do kršenja pravila. Onda izbrišemo sve što smo napisali nakon što smo uveli pretpostavku te rekonstruiramo mogućnosti koje su vrijedile za sva polja prije pogađanja, uz iznimku polja u kojem smo pogađali jer tamo eliminiramo onu mogućnost koja nas je dovela do kršenja pravila. Čisto pogađanje ne uključuje ovaj korak vraćanja unatrag te rekontrukcije i eliminacije mogućnosti, već samo brišemo netočna polja.


```java
// Pokušavamo naći varijantu rješenja pogađanjem
public int guessing() {
    // Prije nego krenemo pogađati vrijednost u nekoj ćeliji, moramo zapisati trenutno stanje zbog povratka untrag
    int[] backupTemporary = new int[rows * cols];
    int[][] backupPossibilities = new int[rows * cols][cols];
    int backupUnset = unset;
    int backupDifficultyScore = difficultyScore;
    String backupSolvingInstructions = solvingInstructions;
    for (int row = 0; row < rows; row++){
        for (int col = 0; col < cols; col++) {
            backupTemporary[row * cols + col] =  temporary[row * cols + col];
            for (int val = 0; val < cols; val++) {
                backupPossibilities[row * cols + col][val] = possibilities[row * cols + col][val];
            }
        }
    }
    for (int row = 0; row < rows; row++){
        for (int col = 0; col < cols; col++) {
            for (int val = 0; val < rows; val++) {
                if (possibilities[row * cols + col][val] == 1 && temporary[row * cols + col] == 0) {
                    // Dodajemo liniju u tekst uputa za rješavanje
                    solvingInstructions += "Počinjem pogađati.\n";
                    solvingInstructions += "Pokušavam " + String.valueOf(val + 1) + " u ćeliji (" + String.valueOf(row + 1) + ", " + String.valueOf(col + 1) + ").\n";
                    backupSolvingInstructions += "Počinjem pogađati.\n";
                    backupSolvingInstructions += "Pokušavam " + String.valueOf(val + 1) + " u ćeliji (" + String.valueOf(row + 1) + ", " + String.valueOf(col + 1) + ").\n";
                    temporary[row * cols + col] = val + 1;
                    // Čistimo mogućnosti pogođene ćelije
                    for (int clearVal = 0; clearVal < cols; clearVal++) {
                        possibilities[row * cols + col][clearVal] = 0;
                    }
                    possibilities[row * cols + col][val] = 1;
                    unset--;
                    if (sequence() == 1) {
                        // Ako je zagonetka u potpunosti rješena nakon dodavanja pogođene vrijednosti, našli smo jedno moguće rješenje i prekidamo rješavanje
                        return 1;
                    } else {
                        // Ako nije moguće riješiti zagonetku nakon dodavanja pogođene vrijednosti, vraćamo prethodno stanje
                        for (int rowRestore = 0; rowRestore < rows; rowRestore++){
                            for (int colRestore = 0; colRestore < cols; colRestore++) {
                                temporary[rowRestore * cols + colRestore] = backupTemporary[rowRestore * cols + colRestore];
                                for (int valRestore = 0; valRestore < cols; valRestore++) {
                                    possibilities[rowRestore * cols + colRestore][valRestore] = backupPossibilities[rowRestore * cols + colRestore][valRestore];
                                }
                            }
                        }
                        difficultyScore = backupDifficultyScore;
                        backupSolvingInstructions += "Povlačim " + String.valueOf(val + 1) + " u ćeliji (" + String.valueOf(row + 1) + ", " + String.valueOf(col + 1) + ").\n";
                        solvingInstructions = backupSolvingInstructions;
                        unset = backupUnset;
                        possibilities[row * cols + col][val] = 0;
                        return 0;
                    } 
                }
            }
        }
    }
    if (unset > 0) {
        // Ako niti nakon pogađanja nije moguće rješiti zagonetku, vraćamo prethodno stanje i javljamo da zagonetku nije moguće rješiti 
        for (int rowRestore = 0; rowRestore < rows; rowRestore++){
            for (int colRestore = 0; colRestore < cols; colRestore++) {
                temporary[rowRestore * cols + colRestore] = backupTemporary[rowRestore * cols + colRestore];
                for (int valRestore = 0; valRestore < cols; valRestore++) {
                    possibilities[rowRestore * cols + colRestore][valRestore] = backupPossibilities[rowRestore * cols + colRestore][valRestore];
                }
            }
        }
        difficultyScore = backupDifficultyScore;
        solvingInstructions = backupSolvingInstructions;
        unset = backupUnset;
        return 0;
    } else {
        // Ako je pogađanjem nađena jedna varijanta rješenja, javljamo da ona postoji 
        return 1;
    }
}
```
