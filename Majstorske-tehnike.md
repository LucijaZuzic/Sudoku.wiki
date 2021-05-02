# [X-krilo (engl. *X-Wing*)](https://www.sudokuoftheday.com/techniques/x-wings/ "X-Wings")


X-krilo se sastoji od dva retka i dva stupca koji čine zatvoreni lanac ćelija, na način da prvo redak povezuje dvije ćelije, a onda stupac iduće dvije i tako naizmjenično dok se zadnja ćelija ponovno ne poveže s početnom. Sve te ćelije moraju sadržavati istu moguću vrijednost koja ih povezuje, a uz nju mogu sadržavati samo još jednu mogućnost da bi u lancu definiranje vrijednosti jedne ćelije jednoznačno odredilo i vrijednosti ostalih ćelija .

Ako promatramo tamno zelene ćelije, koji god stupac zauzimao broj 6 u gornjem redu, suprotni stupac će sadržavati broj 6 u donjem redu.

Čak i ako ne znamo je li 6 u lijevom ili desnom stupcu u gornjem i donjem redu, sigurno je da će oba stupca biti zauzeta brojem 6, kao i oba reda, pa možemo ukloniti sve mogućnosti za broj 6 iz ostalih ćelija tih stupaca i redova.

Možemo ukloniti mogućnost 6 iz desnog stupca, pa u jednoj od ćelija tog stupca ostaje 8 kao jedina znamenka koja je moguća. 

Često ćemo uočiti ovakav lanac, ali neće uvijek biti mogućnosti koje se mogu ukloniti.

![xwing](images/xwing.png)

# [Sabljarka (engl. *Swordfish*)](https://www.sudokuoftheday.com/techniques/swordfish/ "Swordfish")

Sabljarka se sastoji od tri retka i tri stupca koji čine zatvoreni lanac ćelija, na način da prvo redak povezuje dvije ćelije, a onda stupac iduće dvije i tako naizmjenično dok se zadnja ćelija ponovno ne poveže s početnom. Sve te ćelije moraju sadržavati istu moguću vrijednost koja ih povezuje, a uz nju mogu sadržavati samo još jednu mogućnost da bi u lancu definiranje vrijednosti jedne ćelije jednoznačno odredilo i vrijednosti ostalih ćelija .

Na slici su retci označeni svjetlo zelenom, a stupci tamno zelenom bojom, te sadržavaju moguću vrijednost 4 u ćelijama gdje se sijeku. 

Čak i ako ne znamo u kojem je stupcu unutar svakog od redova broj 4, pa možemo ukloniti sve mogućnosti za broj 4 iz ostalih ćelija tih stupaca i redova.

Možemo ukloniti mogućnost 4 iz tih ostalih ćelija stupaca i redova, pa uklanjamo 4 iz ćelije (2, 4) i ostaju nam mogućnosti 1 i 2.

![swordfish](images/swordfish.png)

Moguće je naći i zatvoreni lanac koji se sastoji od 4 retka i 4 stupca, koji se ponekad naziva Meduza (engl. *Jellyfish*), ali obično ćemo prije primjene te tehnike usojeti rješiti zagonetku nekom jednostavnijom tehnikom.

```java
// Tražimo zatvorene lance ćelija
// cells - skup ćelija koje su već u zatvorenom skupu, beginCell - početna ćelija u zatvorenom lancu, direction - tražimo li nove ćelije unaprijed (0) ili unatrag (1)
// rowOrCols - jesmo li moguću ćeliju koju želimo dodati u zatvoreni lanac našli u istom redu (0) ili u istom stupcu (1) u kojem je zadnja već dodana ćelija
// beginVal - zadana vrijednost koja se nalazi kao mogućnost u svim ćelijama zatvorenog lanca i povezuje ih
public int closedChain(Stack<Integer> cells, int beginCell, int direction, int rowOrcols, int beginVal) {
    // Ako smo prošli polovicu zatvorenog lanca, mijenjamo smjer i vraćamo se unatrag
    if (cells.size() == chainLength) {
        direction = 0;
    }
    // Ako smo prošli cjelovitu duljinu lanca, provjeravamo je li lanac zatvoren
    if (cells.size() == chainLength * 2) {
        // Lanac je zatvoren ako smo završili u istom redu ili stupcu gdje smo počeli
        if (cells.peek() / cols != beginCell / cols && cells.peek() % cols != beginCell % cols) {
            return 0;
        }
        // Provjeravamo u kojim redovima i stupacima je rasprostranjen zatvoreni lanac
        Set<Integer> usedRows = new HashSet<Integer>();
        Set<Integer> usedCols = new HashSet<Integer>();
        int numRemoved = 0;
        for (int cell = 0; cell < rows * cols; cell++) {
            if (cells.contains(cell)) {
                usedRows.add(cell / cols);
                usedCols.add(cell % cols);
            }
        }
        for (int cell = 0; cell < rows * cols; cell++) {
            // Ako ćelija koja nije dio zatvorenog lanca, a nalazi se u retku ili stupcu koji je dio zatvorenog lanca, sadrži vrijednost koja povezuje zatvoreni lanac, uklanjamo tu mogućnost
            if (cells.contains(cell) || (!usedRows.contains(cell / cols) && !usedCols.contains(cell % cols)) || possibilities[cell][beginVal] == 0) {
                continue;
            }						
            // Isti uočeni zatvoreni skup boduje se samo jednom, iako rezultira uklanjanjem više mogućnosti
            if (numRemoved == 0) {
                String lineSolvInstr = "";
                // Zatvoreni lanac koji sadrži dva reda i dva stupca naziva se X-krilo
                if (chainLength == 2) {
                    lineSolvInstr += "X-krilo vrijednosti " + String.valueOf(beginVal + 1) + " u ćelijama";
                }
                // Zatvoreni lanac koji sadrži tri reda i tri stupca naziva se sabljarka
                if (chainLength == 3) {
                    lineSolvInstr += "Sabljarka vrijednosti " + String.valueOf(beginVal + 1) + " u ćelijama";
                }
                // Zatvoreni lanac koji sadrži četiri reda (ili više) i četiri stupca (ili više) naziva se meduza
                if (chainLength == 4) {
                    lineSolvInstr += "Meduza vrijednosti " + String.valueOf(beginVal + 1) + " u ćelijama";
                }
                // Dodavanje ćelija zatvorenog lanca u upute za rješavanje
                int sizeOfSet = 0;
                for (int cellInSet = 0; cellInSet < rows * cols; cellInSet++) {
                    if (cells.contains(cellInSet)) {
                        if (sizeOfSet > 0 && sizeOfSet != cells.size() - 1) {
                            lineSolvInstr += ",";
                        }
                        if (sizeOfSet == cells.size() - 1) {
                            lineSolvInstr += " i";
                        }
                        lineSolvInstr += " (" + String.valueOf(cellInSet / cols + 1) + ", " + String.valueOf(cellInSet % cols + 1) + ")";
                        sizeOfSet++;
                    }
                }
                // Ako smo već registrirali ovaj isti zatvoreni skup, ne bodujemo ga dvaput
                if (!solvingInstructions.contains(lineSolvInstr)) {
                    if (chainLength == 2) {
                        if (xwg == 0) {
                            // Kada prvi put nađemo X-krilo, trošak je 2800
                            difficultyScore += 2800;
                            xwg = 1;
                        } else {
                            // Kada idući put nađemo X-krilo, trošak je 1600
                            difficultyScore += 1600;
                        } 
                    } else {
                        if (sf4 == 0) {
                            // Kada prvi put nađemo sabljarku, trošak je 8000
                            difficultyScore += 8000;
                            sf4 = 1;
                        } else {
                            // Kada idući put nađemo sabljarku, trošak je 6000
                            difficultyScore += 6000;
                        } 
                    }	
                    // Dodajemo novi red u tekst uputa
                    solvingInstructions += lineSolvInstr + ".\n";
                } else {
                    return 0;
                }
            }	
            numRemoved++;
            possibilities[cell][beginVal] = 0;
            // Ukloni mogućnosti prema odnosima veće-manje
            setMaxPossibility(cell);
            // Ukloni mogućnosti prema odnosima manje-veće
            setMinPossibility(cell);	
            // Dodajemo novi red za uklanjanje mogućnosti u tekst uputa
            solvingInstructions += "Uklanjam mogućnost " + String.valueOf(beginVal + 1) + " iz ćelije (" + String.valueOf(cell / cols + 1) + ", " + String.valueOf(cell % cols + 1) + ").\n" ;
            // Ako nismo postavili sve ćelije, pozivamo sekvencu metoda za rješavanje, ako ona uspije sve rješiti, prekidamo rješavanje
            if (sequence() == 1) {
                return 1;
            }
        }
        return 0;
    }
    // Ako skup ćelija u zatvorenom lancu nije prazan
    if (cells.size() > 0) {
        // Ako tražimo ćeliju u istom redu kao početna
        if (rowOrcols == 0) {
            if (direction == 0) {
                // Pretražujemo prethodne ćelije u istom redu, imaju manju oznaku stupca
                for (int col = 0; col < cells.peek() % cols; col++){ 
                    int numCell = cells.peek() / cols * cols + col;
                    startNextIterationOfClosedChains(cells, beginCell, direction, rowOrcols, beginVal, numCell);
                }
            } else {
                // Pretražujemo naredne ćelije u istom redu, imaju veću oznaku stupca
                for (int col = cells.peek() % cols + 1; col < cols; col++){ 
                    int numCell = cells.peek() / cols * cols + col;
                    startNextIterationOfClosedChains(cells, beginCell, direction, rowOrcols, beginVal, numCell);
                }
            }
        }
        // Ako tražimo ćeliju u istom stupcu kao početna
        if (rowOrcols == 1) {
            if (direction == 0) {
                // Pretražujemo prethodne ćelije u istom stupcu, imaju manju oznaku reda
                for (int row = 0; row < cells.peek() / cols; row++){ 
                    int numCell = row * cols + cells.peek() % cols;
                    startNextIterationOfClosedChains(cells, beginCell, direction, rowOrcols, beginVal, numCell);
                }
            } else {
                // Pretražujemo naredne ćelije u istom stupcu, imaju veću oznaku reda
                for (int row = cells.peek() / cols + 1; row < rows; row++){ 
                    int numCell = row * cols + cells.peek() % cols;
                    startNextIterationOfClosedChains(cells, beginCell, direction, rowOrcols, beginVal, numCell);
                }
            }
        }
    } else {
        // Ako je skup ćelija u zatvoren lancu prazan, provjeravamo može li bilo koja ćelija u mreži biti početna ćelija zatvorenog lanca povezanog zadanom vrijednošću 
        for (int row = 0; row < rows; row++){ 
            for (int col = 0; col < cols; col++) {
                int numCell = row * cols + col;
                startNextIterationOfClosedChains(cells, beginCell, direction, rowOrcols, beginVal, numCell);
            } 
        }
    }
    return 0;
}
```
# [Forsiranje ulančavanjem (engl. *Forcing Chains*)](https://www.sudokuoftheday.com/techniques/forcing-chains "Forcing Chains")

Forsiranje ulančavanjem funkcionira slično kao pogađanje, ali razlika je u tome što ne definiramo vrijednost jedne ćelije nego gledamo koje su moguće vrijednosti drugih ćelija ovisno o našem izboru. Ako neovisno o izboru vrijednosti u jednoj ćeliji neka druga ćelija uvijek mora imati istu vrijednost, kažemo da prva ćelija forsira tu vrijednost u drugoj ćeliji. Ova tehnika zahtjeva mnogo pisanja i brisanja na papiru, kao i pogađanje, te su lanci ponekad dugački i izgubimo se u postupku, ali na računalu je lako implementirati ovu tehniku na način sličan pogađanju. 

Napomena: Primjer koji je ilustriran na poveznici u naslovu je netočan, pa ga nismo tu prepisali, ali još uvijek može poslužiti za ilustraciju.

```java
// Pokušavamo forsirati vrijednosti ulančavanjem (praćenjem posljedica svakog izbora kroz mrežu)
public int forcingChains() {
    // Prije nego krenemo proučavati ishod ako odaberemo bilo koju od mogućnosti, moramo zapisati trenutno stanje zbog povratka untrag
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
            // U polju pamtimo ishode za sve ćelije ako za neku od ćelija odaberemo određenu mogućnost
            int [] forcedValues = new int[rows * cols];
            // Pratimo koliko puta smo uspjeli odrediti vrijednost neke ćelije
            int possibilityNum = 0;
            for (int val = 0; val < rows; val++) {
                // Za svaku od mogućnosti u ćeliji proučavamo ishod ako ju odaberemo
                if (possibilities[row * cols + col][val] == 1 && temporary[row * cols + col] == 0) {
                    temporary[row * cols + col] = val + 1;
                    // Čistimo mogućnosti prepostavljene ćelije
                    for (int clearVal = 0; clearVal < cols; clearVal++) {
                        possibilities[row * cols + col][clearVal] = 0;
                    }
                    possibilities[row * cols + col][val] = 1;
                    unset--;
                    // Pokušavamo rješiti zagonetku uz novu pretpostavku
                    sequence();
                    // Nakon rješavanja s pretpostavkom, vraćamo prethodno stanje
                    for (int rowRestore = 0; rowRestore < rows; rowRestore++){
                        for (int colRestore = 0; colRestore < cols; colRestore++) {
                            if (possibilityNum == 0) {
                                // Ako smo pomoću pretpostavke po prvi put dobili vrijednost u nekoj ćeliji, zapisujemo ju
                                forcedValues[rowRestore * cols + colRestore] = temporary[rowRestore * cols + colRestore];
                            } else { 
                                // Ako smo pomoću pretpostavk idući put dobili vrijednost u nekoj ćeliji, zapisujemo ju ako je ista kao prehodna, a zamjenjujemo s 0 ako se razlikuju
                                if (forcedValues[rowRestore * cols + colRestore] != temporary[rowRestore * cols + colRestore]) {
                                    forcedValues[rowRestore * cols + colRestore] = 0;
                                }
                            }
                            temporary[rowRestore * cols + colRestore] = backupTemporary[rowRestore * cols + colRestore];
                            for (int valRestore = 0; valRestore < cols; valRestore++) {
                                possibilities[rowRestore * cols + colRestore][valRestore] = backupPossibilities[rowRestore * cols + colRestore][valRestore];
                            }
                        }
                    }
                    difficultyScore = backupDifficultyScore;
                    solvingInstructions = backupSolvingInstructions;
                    unset = backupUnset;
                    possibilityNum++;
                }
            }
            // Prelazimo polje gdje pamtimo zajednike ishode pretpostavki za određenu ćeliju
            for (int rowForce = 0; rowForce < rows; rowForce++){
                for (int colForce = 0; colForce < cols; colForce++) {
                    // Ako za bilo koju vrijednost početne ćelije neka druga ćelija ima uvijek istu vrijednost, kažemo da početna ćelija forsira njezinu vrijednost
                    if (forcedValues[rowForce * rows + colForce] != 0 && temporary[rowForce * rows + colForce] == 0) {
                        String lineSolvInstr = "Ćelija (" + String.valueOf(row + 1) + ", " + String.valueOf(col + 1) + ") forsira vrijednost ";
                        // Ako smo već forsirali neku vrijednost pomoću ove iste ćelije, ne bodujemo to dvaput
                        if (!solvingInstructions.contains(lineSolvInstr)) {
                            if (fct == 0) {
                                // Kada prvi put koristimo forsiranje ulančavanjem, trošak je 4200
                                difficultyScore += 4200;
                                fct = 1;
                            } else {
                                // Kada idući put koristimo forsiranje ulančavanjem, trošak je 2100
                                difficultyScore += 2100;
                            }
                        }
                        lineSolvInstr += String.valueOf(forcedValues[rowForce * rows + colForce]) + " u ćeliji (" + String.valueOf(rowForce + 1) + ", " + String.valueOf(colForce + 1) + ").\n";
                        // Dodajemo novi red u tekst uputa
                        solvingInstructions += lineSolvInstr;
                        // Ako se prikazuje rješavanje korak po korak otvaramo novi prozor s uputama
                        if (showSteps == true) {
                            instructionArea.setText(solvingInstructions);
                            print();
                            InformationBox.infoBox("Ćelija (" + String.valueOf(row + 1) + ", " + String.valueOf(col + 1) + ") forsira vrijednost " + String.valueOf(forcedValues[rowForce * rows + colForce]) + " u ćeliji (" + String.valueOf(rowForce + 1) + ", " + String.valueOf(colForce + 1) + ").", "Rješavač");
                        }
                        for (int val = 0; val < cols; val++) {
                            possibilities[rowForce * rows + colForce][val] = 0;
                        }
                        possibilities[rowForce * rows + colForce][forcedValues[rowForce * rows + colForce] - 1] = 1;
                        temporary[rowForce * cols + colForce] = forcedValues[rowForce * rows + colForce];
                        unset--;
                        fixPencilmarks();
                        // Ako smo postavili sve ćelije, prekidamo rješavanje
                        if (unset == 0) {
                            return 1;
                        } 
                        if (sequence() == 1) {
                            return 1;
                        }
                    }
                }
            }
        }
    }
    return 0;
}
```