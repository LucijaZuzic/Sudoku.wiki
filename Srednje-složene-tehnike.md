# [Linija kandidata (engl. *Candidate Lines*)](https://www.sudokuoftheday.com/techniques/candidate-lines/ "Candidate Lines")
Ako unutar kutije svi kandidati za određenu vrijednost leže u istom redu ili stupcu, možemo ukloniti mogućnosti za tu vrijednost iz istog reda ili stupca u drugim kutijama.

U kutiji broj 9 (dolje desno, svjetlo zelena boja) svi kandidati za broj 4 (tamno zelene ćelije), a to su  (7, 8) i (8, 8), nalaze se stupcu 8. To znači da broj 4 mora nalaziti u stupcu 8 unutar kutije 9.,

![cl1](images/cl1.png) 

To također znači da broj 4 ne može biti unutar istog stupca (stupca 8) u nekoj kutiji osim kutije 9. Možemo eliminirati moguću vrijednost 4 iz ćelija u stupcu 8 koje nisu u kutiji 9, a to su tamno zelene ćelije ćelije (3, 8) i (6, 8). 

![cl2](images/cl2.png)

Na sličan način možemo primijeniti ovo pravilo ako su svi kandidati za neku vrijednost unutar iste kutije u istom retku.

```java
//Tražimo linije kandidata u kutiji
public int candidateLines() {
    // Pretražujemo sve kutije
    for (int box = 0; box < cols; box++){
        // Za svaku vrijednost zapisujemo u kojem se redu može nalaziti unutar kutije
        int valueRow[] = new int[cols];
        // Za svaku vrijednost zapisujemo u kojem se stupcu nalazi nalaziti unutar kutije
        int valueCol[] = new int[cols];
        // Na početku se vriejdnost ne nalazi nigdje unutar kutije (oznaka -1)
        for (int val = 0; val < cols; val ++) {
            valueRow[val] = -1;
            valueCol[val] = -1;
        }
        for (int numCell = 0; numCell < rows * cols; numCell++) {
            int newBox = boxNumber[numCell];
            if (newBox != box) {
                continue;
            } 
            if (temporary[numCell] != 0) {
                continue;
            }
            for (int val = 0; val < cols; val ++) {
                if (possibilities[numCell][val] == 0) {
                    continue;
                }
                // Zapisujemo u kojem redu se nalazi prva pojava neke vrijednosti unutar kutije
                if (valueRow[val] == -1) {
                    valueRow[val] = numCell / cols;
                } else {
                    // Ako nova ponađena pojava vrijednosti unutar kutije nije u istom redu, nemamo liniju kandidata u tom redu u toj kutiji za tu vrijednost (oznaka -2)
                    if (valueRow[val] != numCell / cols) {
                        valueRow[val] = -2;
                    }
                }
                // Zapisujemo u kojem stupcu se nalazi prva pojava neke vrijednosti unutar kutije
                if (valueCol[val] == -1) {
                    valueCol[val] = numCell % cols;
                } else {
                    // Ako nova ponađena pojava vrijednosti unutar kutije nije u istom stupcu, nemamo liniju kandidata u tom stupcu u toj kutiji za tu vrijednost (oznaka -2)
                    if (valueCol[val] != numCell % cols) {
                        valueCol[val] = -2;
                    }
                }
            }
        }
        for (int val = 0; val < cols; val ++) {
            // Ako su sve pojave neke vrijednosti unutar kutije u istom redu, imamo liniju kandidata u tom redu u toj kutiji
            if (valueRow[val] != -1 && valueRow[val] != -2) {
                int numRemoved = 0;
                for (int col = 0; col < cols; col++) {
                    // Ako se vrijednost za koju imamo liniju kandidata u redu u nekoj kutiji pojavi u drugoj kutiji u tom istom redu, može možemo ukloniti tu mogućnost
                    if (possibilities[valueRow[val] * cols + col][val] == 1 && boxNumber[valueRow[val] * cols + col] != box) {
                        // Ista uočena linija kandidata boduje se samo jednom, iako rezultira uklanjanjem više mogućnosti
                        if (numRemoved == 0) {
                            String lineSolvInstr = "Kandidati za " + String.valueOf(val + 1) + " u kutiji " + String.valueOf(box + 1) + " svi u redu " + String.valueOf(valueRow[val] + 1) + ".\n";
                            // Ako smo već registrirali ovu istu liniju (red) kandidata u kutiji, ne bodujemo ju dvaput
                            if (!solvingInstructions.contains(lineSolvInstr)) {
                                if (clt == 0) {
                                    // Kada prvi put nađemo liniju kandidata, trošak je 350
                                    difficultyScore += 350;
                                    clt = 1;
                                } else {
                                    // Kada idući put nađemo liniju kandidata, trošak je 200
                                    difficultyScore += 200;
                                }		
                                // Dodajemo novi red u tekst uputa
                                solvingInstructions += lineSolvInstr;
                                // Ako se prikazuje rješavanje korak po korak otvaramo novi prozor s uputama
                                if (showSteps == true) {
                                    instructionArea.setText(solvingInstructions);
                                    print();
                                    InformationBox.infoBox(lineSolvInstr, "Rješavač");
                                }
                            }
                        }		
                        // Dodajemo novi red za uklanjanje mogućnosti u tekst uputa
                        solvingInstructions +=  "Uklanjam mogućnost " + String.valueOf(val + 1) + " iz ćelije (" + String.valueOf(valueRow[val] + 1) + ", " + String.valueOf(col + 1) + ").\n";
                        // Ako se prikazuje rješavanje korak po korak otvaramo novi prozor s uputama
                        if (showSteps == true) {
                            instructionArea.setText(solvingInstructions);
                            print();
                            InformationBox.infoBox("Uklanjam mogućnost " + String.valueOf(val + 1) + " iz ćelije (" + String.valueOf(valueRow[val] + 1) + ", " + String.valueOf(col + 1) + ").", "Rješavač");
                        }
                        possibilities[valueRow[val] * cols + col][val] = 0;
                        // Ukloni mogućnosti prema odnosima veće-manje
                        setMaxPossibility(valueRow[val] * cols + col);
                        // Ukloni mogućnosti prema odnosima manje-veće
                        setMinPossibility(valueRow[val] * cols + col);
                        // Ako nismo postavili sve ćelije, pozivamo sekvencu metoda za rješavanje, ako ona uspije sve rješiti, prekidamo rješavanje
                        if (sequence() == 1) {
                            return 1;
                        }
                        numRemoved++;
                    }
                }
            }
            // Ako su sve pojave neke vrijednosti unutar kutije u istom stupcu, imamo liniju kandidata u tom stupcu u toj kutiji
            if (valueCol[val] != -1 && valueCol[val] != -2) {
                int numRemoved = 0;
                for (int row = 0; row < rows; row++) {
                    // Ako se vrijednost za koju imamo liniju kandidata u stupcu u nekoj kutiji pojavi u drugoj kutiji u tom istom stupcu, može možemo ukloniti tu mogućnost
                    if (possibilities[row * cols + valueCol[val]][val] == 1 && boxNumber[row * cols + valueCol[val]] != box) {
                        // Ista uočena linija kandidata boduje se samo jednom, iako rezultira uklanjanjem više mogućnosti
                        if (numRemoved == 0) {
                            String lineSolvInstr = "Kandidati za " + String.valueOf(val + 1) + " u kutiji " + String.valueOf(box + 1) + " svi su u stupcu " + String.valueOf(valueCol[val] + 1) + ".\n";
                            // Ako smo već registrirali ovu istu liniju (stupac) kandidata u kutiji, ne bodujemo ju dvaput
                            if (!solvingInstructions.contains(lineSolvInstr)) {
                                if (clt == 0) {
                                    // Kada prvi put nađemo liniju kandidata, trošak je 350
                                    difficultyScore += 350;
                                    clt = 1;
                                } else {
                                    // Kada idući put nađemo liniju kandidata, trošak je 200
                                    difficultyScore += 200;
                                }		
                                // Dodajemo novi red u tekst uputa
                                solvingInstructions += lineSolvInstr;
                                // Ako se prikazuje rješavanje korak po korak otvaramo novi prozor s uputama
                                if (showSteps == true) {
                                    instructionArea.setText(solvingInstructions);
                                    print();
                                    InformationBox.infoBox(lineSolvInstr, "Rješavač");
                                }
                            }
                        }		
                        // Dodajemo novi red za uklanjanje mogućnosti u tekst uputa
                        solvingInstructions += "Uklanjam mogućnost " + String.valueOf(val + 1) + " iz ćelije (" + String.valueOf(row + 1) + ", " + String.valueOf(valueCol[val] + 1) + ").\n";
                        // Ako se prikazuje rješavanje korak po korak otvaramo novi prozor s uputama
                        if (showSteps == true) {
                            instructionArea.setText(solvingInstructions);
                            print();
                            InformationBox.infoBox("Uklanjam mogućnost " + String.valueOf(val + 1) + " iz ćelije (" + String.valueOf(row + 1) + ", " + String.valueOf(valueCol[val] + 1) + ").", "Rješavač");
                        }
                        possibilities[row * cols + valueCol[val]][val] = 0;
                        // Ukloni mogućnosti prema odnosima veće-manje
                        setMaxPossibility(row * cols + valueCol[val]);
                        // Ukloni mogućnosti prema odnosima manje-veće
                        setMinPossibility(row * cols + valueCol[val]);
                        // Ako nismo postavili sve ćelije, pozivamo sekvencu metoda za rješavanje, ako ona uspije sve rješiti, prekidamo rješavanje
                        if (sequence() == 1) {
                            return 1;
                        }
                        numRemoved++;
                    }
                }
            }
        }
    }
    return 0;
}
```



# [Dvostruki par (engl. *Double Pairs*)](https://www.sudokuoftheday.com/techniques/double-pairs/ "Double Pairs")

Ova tehnika se oslanja na uočavanje dva para kandidata za vrijednost u dvije kutije koji se nalaze u dva ista reda ili stupca, te na njihovo korištenje da bi se uklonili kandidati u ostalim kutijama. 

Ćelije (1, 4) i (1, 6) u kutiji 2 te ćelije (5, 4) i (5, 6) u kutiji 5 sadrže skup vrijednosti {2, 7} (uz druge vrijednosti) i nalaze se u dva ista stupca (stupci 4 i 6) pa se vrijednosti 2 ili 

![dp1](images/dp1.png)
![dp2](images/dp2.png)
# [Više linija (engl. *Multiple lines*)](https://www.sudokuoftheday.com/techniques/multiple-lines/ "Multiple Lines")

Ova tehnika je slična kao dvostruki parovi, ali mogu postojati više od dva reda ili stupca koji sadrže ćelije kandidate za vrijednost, te svaka kutija može imati više od dvije ćelije kandidata.

Svi kandidati za broj 5 (tamno zelena boja) u kutijama 1 i 7 (svjetlo zelena boja) nalaze se u stupcu 1 ili stupcu 2. To znači da broj 5 ne može biti unutar tih stupaca (stupca 1 ili 2) u nekoj kutiji osim kutije 1 ili kutije 7. 

![ml](images/ml.png)

Nakon uklanjanja mogućnosti, očito je da u kutiji 4 vrijednost 5 mora biti u retku 3 (žute ćelije). 

![ml1](images/ml1.png)

Možemo ukloniti mogućnosti 5 iz svih ćelija u stupcu 1 u kutiji 4 (tamno zelena boja).

![ml1](images/ml2.png)

```java
// Tražimo više linija kandidata kroz više kutija
public int multipleLines() {
    // Pamtimo može li u određenoj kutiji određena vrijednost biti u određenom redu
    Integer valueRow[][][] = new Integer[cols][cols][rows];
    // Pamtimo može li u određenoj kutiji određena vrijednost biti u određenom stupcu
    Integer valueCol[][][] = new Integer[cols][cols][cols];
    // Znakovni niz 0 i 1 koji predstavlja može li u određenoj kutiji određena vrijednost biti u određenom redu
    String valueRowString[][] = new String[cols][cols];
    // Znakovni niz 0 i 1 koji predstavlja može li u određenoj kutiji određena vrijednost biti u određenom stupcu
    String valueColString[][] = new String[cols][cols];
    // Pamtimo za svaku kutiju u koliko različitih redova se može nalaziti određena vrijednost
    Integer valueRowNum[][] = new Integer[cols][cols];
    // Pamtimo za svaku kutiju u koliko različitih stupaca se može nalaziti određena vrijednost
    Integer valueColNum[][] = new Integer[cols][cols];
    // Pamtimo koliko ćelija kandidata ima u određenoj kutiji za određenu vrijednost
    Integer valueCandidates[][] = new Integer[cols][cols];
    // Prolazimo sve kutije
    for (int numBox = 0; numBox < cols; numBox++){
        // Inicijaliziramo prije definirana polja
        for (int val = 0; val < cols; val ++) {
            valueRowString[numBox][val] = "";
            valueColString[numBox][val] = "";
            valueRowNum[numBox][val] = 0;
            valueColNum[numBox][val] = 0;
            valueCandidates[numBox][val] = 0;
            for (int col = 0; col < cols; col ++) {
                valueRow[numBox][val][col] = 0;
                valueCol[numBox][val][col] = 0;
            }
        }
        // Ažuriramo saznanja može li u određenoj kutiji određena vrijednost biti u određenom redu ili stupcu
        // Istodobno prebrojavamo koliko ćelija kandidata ima u određenoj kutiji za određenu vrijednost
        for (int numCell = 0; numCell < rows * cols; numCell++) {
            int box = boxNumber[numCell];
            if (box != numBox) {
                continue;
            } 
            for (int val = 0; val < cols; val ++) {
                if (temporary[numCell] != 0) {
                    continue;
                }
                if (possibilities[numCell][val] == 1) {
                    valueRow[box][val][numCell / cols] = 1;
                    valueCol[box][val][numCell % cols] = 1;
                    valueCandidates[box][val]++;
                }
            }
        }
    }
    // Pretvaramo informacije može li u određenoj kutiji određena vrijednost biti u određenom redu ili u određenom stupcu iz polja u znakovni niz 0 i 1
    // Istodobno za svaku kutiju prebrojavamo u koliko različitih redova ili stupaca se može nalaziti određena vrijednost
    for (int numBox = 0; numBox < cols; numBox++) {
        for (int val = 0; val < cols; val ++) {
            for (int col = 0; col < cols; col++){
                if (valueRow[numBox][val][col] == 1) {
                    valueRowString[numBox][val] += "1";
                    valueRowNum[numBox][val]++;
                } else {
                    valueRowString[numBox][val] += "0";
                }
                if (valueCol[numBox][val][col] == 1) {
                    valueColString[numBox][val] += "1";
                    valueColNum[numBox][val]++;
                } else {
                    valueColString[numBox][val] += "0";
                }
            }
        }
    }
    // Nalazimo početnu kutiju
    for (int firstBox = 0; firstBox < cols; firstBox++) {
        // Prolazimo sve vrijednosti u početnoj kutiji
        for (int val = 0; val < cols; val++){
            // Pamtimo sve kutije koje se podudaraju s početnom u redovima kandidatima za određenu vrijednost
            Set<Integer> sameRowBoxes = new HashSet<Integer>();
            // Pamtimo sve kutije koje se podudaraju s početnom u stupcima kandidatima za određenu vrijednost
            Set<Integer> sameColBoxes = new HashSet<Integer>();
            // Prolazimo sve kutije većeg broja od početne da izbjegnemo ponavljanje
            for (int matchingBox = firstBox + 1; matchingBox < cols; matchingBox ++) {
                // Kutije se moraju podudarati u redovima kandidatima za određenu vrijednost i broj kandidata u svakoj od kutija je dva za dvostruki par i veći od dva za više linija kandidata
                if (valueRowString[firstBox][val].compareTo(valueRowString[matchingBox][val]) == 0 && matchingBox != firstBox && ((widthLimit && valueCandidates[firstBox][val] == 2 && valueCandidates[matchingBox][val] == 2) || (!widthLimit && (valueCandidates[firstBox][val] > 2 || valueCandidates[matchingBox][val] > 2)))) {
                    sameRowBoxes.add(matchingBox);
                }
                // Kutije se moraju podudarati u stupcima kandidatima za određenu vrijednost i broj kandidata u svakoj od kutija je dva za dvostruki par i veći od dva za više linija kandidata
                if (valueColString[firstBox][val].compareTo(valueColString[matchingBox][val]) == 0 && matchingBox != firstBox && ((widthLimit && valueCandidates[firstBox][val] == 2 && valueCandidates[matchingBox][val] == 2) || (!widthLimit && (valueCandidates[firstBox][val] > 2 || valueCandidates[matchingBox][val] > 2)))) {
                    sameColBoxes.add(matchingBox);
                }
            }
            // Ako je broj kutija koje se podudaraju u redovima kandidatima za određenu vrijednost jednak broju redova kandidata, našli smo dvostruki par ili više linija kandidata
            if (sameRowBoxes.size() == valueRowNum[firstBox][val] - 1 && sameRowBoxes.size() > 0) {
                int numRemoved = 0;
                for (int row = 0; row < rows; row++) {
                    if (valueRow[firstBox][val][row] == 1) {
                        for (int col = 0; col < cols; col++) {
                            // Ako kutija izvan onih koje se podudaraju u redovima kandidatima za određenu vrijednost sadrži tu vrijednost u nekom od tih redova, možemo ukloniti tu mogućnost
                            if (boxNumber[row * cols + col] != firstBox && !sameRowBoxes.contains(boxNumber[row * cols + col]) && possibilities[row * cols + col][val] == 1) {
                                // Isti uočeni dvostruki par ili više linija kandidata boduje se samo jednom, iako rezultira uklanjanjem više mogućnosti
                                if (numRemoved == 0) {
                                    String lineSolvInstr = "";
                                    if (widthLimit) {
                                        // Ako smo ograničili broj kandidata u liniji, tražimo dvostruki par
                                        lineSolvInstr = "Dvostruki par u redovima";
                                    } else {
                                        // Ako je broj kandidata u liniji neograničen, tražimo više linija kandidata
                                        lineSolvInstr = "Skup redova";
                                    }
                                    // Dodajemo redove kandidate u liniju ispisa
                                    int sizeOfSet = 0;
                                    for (int rowWithValue = 0; rowWithValue < rows; rowWithValue++) {
                                        if (valueRowString[firstBox][val].charAt(rowWithValue) == '1') {
                                            if (sizeOfSet > 0 && sizeOfSet != sameRowBoxes.size()) {
                                                lineSolvInstr += ",";
                                            }
                                            if (sizeOfSet == sameRowBoxes.size()) {
                                                lineSolvInstr += " i";
                                            }
                                            lineSolvInstr += " " + String.valueOf(rowWithValue + 1);
                                            sizeOfSet++;
                                        }
                                    }
                                    // Dodajemo vrijednost koju sadrže linije kandidati u liniju ispisa
                                    lineSolvInstr += " sadrži " + String.valueOf(val + 1) + " u kutijama";
                                    // Dodajemo kutije kroz koje prolaze linije kandidati u liniju ispisa
                                    sizeOfSet = 0;
                                    for (int box = 0; box < cols; box++) {
                                        if (sameRowBoxes.contains(box) || box == firstBox) {
                                            if (sizeOfSet > 0 && sizeOfSet != sameRowBoxes.size()) {
                                                lineSolvInstr += ",";
                                            }
                                            if (sizeOfSet == sameRowBoxes.size()) {
                                                lineSolvInstr += " i";
                                            }
                                            lineSolvInstr += " " + String.valueOf(box + 1);
                                            sizeOfSet++;
                                        }
                                    }
                                    lineSolvInstr += ".\n";
                                    // Ako smo već registrirali ovaj isti dvostruki par ili više linija kandidata, ne bodujemo ih dvaput
                                    if (!solvingInstructions.contains(lineSolvInstr)) {
                                        if (widthLimit) {
                                            if (dpt == 0) {
                                                // Kada prvi put nađemo dvostruki par, trošak je 500
                                                difficultyScore += 500;
                                                dpt = 1;
                                            } else {
                                                // Kada idući put nađemo dvostruki par, trošak je 250
                                                difficultyScore += 250;
                                            }

                                        } else {
                                            if (mlt == 0) {
                                                // Kada prvi put nađemo više linija kandidata, trošak je 700
                                                difficultyScore += 700;
                                                mlt = 1;
                                            } else {
                                                // Kada idući put nađemo više linija kandidata, trošak je 400
                                                difficultyScore += 400;
                                            }
                                        }
                                        // Dodajemo novi red u tekst uputa
                                        solvingInstructions += lineSolvInstr;
                                        // Ako se prikazuje rješavanje korak po korak otvaramo novi prozor s uputama
                                        if (showSteps == true) {
                                            instructionArea.setText(solvingInstructions);
                                            print();
                                            InformationBox.infoBox(lineSolvInstr, "Rješavač");
                                        }
                                    }
                                }
                                // Dodajemo novi red za uklanjanje mogućnosti u tekst uputa
                                solvingInstructions += "Uklanjam mogućnost " + String.valueOf(val + 1) + " iz ćelije (" + String.valueOf(row + 1) + ", " + String.valueOf(col + 1) + ").\n";
                                // Ako se prikazuje rješavanje korak po korak otvaramo novi prozor s uputama
                                if (showSteps == true) {
                                    instructionArea.setText(solvingInstructions);
                                    print();
                                    InformationBox.infoBox("Uklanjam mogućnost " + String.valueOf(val + 1) + " iz ćelije (" + String.valueOf(row + 1) + ", " + String.valueOf(col + 1) + ").", "Rješavač");
                                }
                                possibilities[row * cols + col][val] = 0;
                                // Ukloni mogućnosti prema odnosima veće-manje
                                setMaxPossibility(row * cols + col);
                                // Ukloni mogućnosti prema odnosima manje-veće
                                setMinPossibility(row * cols + col);
                                numRemoved++;
                                // Ako nismo postavili sve ćelije, pozivamo sekvencu metoda za rješavanje, ako ona uspije sve rješiti, prekidamo rješavanje
                                if (sequence() == 1) {
                                    return 1;
                                }
                            }
                        }
                    }
                }
            }		    	
            // Ako je broj kutija koje se podudaraju u stupcima kandidatima za određenu vrijednost jednak broju stupaca kandidata, našli smo dvostruki par ili više linija kandidata
            if (sameColBoxes.size() == valueColNum[firstBox][val] - 1 && sameColBoxes.size() > 0) {
                int numRemoved = 0;
                for (int col = 0; col < cols; col++) {
                    if (valueCol[firstBox][val][col] == 1) {
                        for (int row = 0; row < rows; row++) {
                            // Ako kutija izvan onih koje se podudaraju u stupcima kandidatima za određenu vrijednost sadrži tu vrijednost u nekom od tih stupaca, možemo ukloniti tu mogućnost
                            if (boxNumber[row * cols + col] != firstBox && !sameColBoxes.contains(boxNumber[row * cols + col]) && possibilities[row * cols + col][val] == 1) {
                                // Isti uočeni dvostruki par ili više linija kandidata boduje se samo jednom, iako rezultira uklanjanjem više mogućnosti
                                if (numRemoved == 0) {
                                    String lineSolvInstr;
                                    if (widthLimit) {
                                        // Ako smo ograničili broj kandidata u liniji, tražimo dvostruki par
                                        lineSolvInstr = "Dvostruki par u stupcima";
                                    } else {
                                        // Ako je broj kandidata u liniji neograničen, tražimo više linija kandidata
                                        lineSolvInstr = "Skup stupaca";
                                    }
                                    // Dodajemo stupce kandidate u liniju ispisa
                                    int sizeOfSet = 0;
                                    for (int colWithValue = 0; colWithValue < rows; colWithValue++) {
                                        if (valueColString[firstBox][val].charAt(colWithValue) == '1') {
                                            if (sizeOfSet > 0 && sizeOfSet != sameColBoxes.size()) {
                                                lineSolvInstr += ",";
                                            }
                                            if (sizeOfSet == sameColBoxes.size()) {
                                                lineSolvInstr += " i";
                                            }
                                            lineSolvInstr += " " + String.valueOf(colWithValue + 1);
                                            sizeOfSet++;
                                        }
                                    }
                                    // Dodajemo vrijednost koju sadrže linije kandidati u liniju ispisa
                                    lineSolvInstr += " sadrži " + String.valueOf(val + 1) + " u kutijama";
                                    // Dodajemo kutije kroz koje prolaze linije kandidati u liniju ispisa
                                    sizeOfSet = 0;
                                    for (int box = 0; box < cols; box++) {
                                        if (sameColBoxes.contains(box) || box == firstBox) {
                                            if (sizeOfSet > 0 && sizeOfSet != sameColBoxes.size()) {
                                                lineSolvInstr += ",";
                                            }
                                            if (sizeOfSet == sameColBoxes.size()) {
                                                lineSolvInstr += " i";
                                            }
                                            lineSolvInstr += " " + String.valueOf(box + 1);
                                            sizeOfSet++;
                                        }
                                    }
                                    lineSolvInstr += ".\n";
                                    // Ako smo već registrirali ovaj isti dvostruki par ili više linija kandidata, ne bodujemo ih dvaput
                                    if (!solvingInstructions.contains(lineSolvInstr)) {
                                        if (widthLimit) {
                                            if (dpt == 0) {
                                                // Kada prvi put nađemo dvostruki par, trošak je 500
                                                difficultyScore += 500;
                                                dpt = 1;
                                            } else {
                                                // Kada idući put nađemo dvostruki par, trošak je 250
                                                difficultyScore += 250;
                                            }

                                        } else {
                                            if (mlt == 0) {
                                                // Kada prvi put nađemo više linija kandidata, trošak je 700
                                                difficultyScore += 700;
                                                mlt = 1;
                                            } else {
                                                // Kada idući put nađemo više linija kandidata, trošak je 400
                                                difficultyScore += 400;
                                            }
                                        }
                                        // Dodajemo novi red u tekst uputa
                                        solvingInstructions += lineSolvInstr;
                                        // Ako se prikazuje rješavanje korak po korak otvaramo novi prozor s uputama
                                        if (showSteps == true) {
                                            instructionArea.setText(solvingInstructions);
                                            print();
                                            InformationBox.infoBox(lineSolvInstr, "Rješavač");
                                        }
                                    }
                                }
                                // Dodajemo novi red za uklanjanje mogućnosti u tekst uputa
                                solvingInstructions += "Uklanjam mogućnost " + String.valueOf(val + 1) + " iz ćelije (" + String.valueOf(row + 1) + ", " + String.valueOf(col + 1) + ").\n";
                                // Ako se prikazuje rješavanje korak po korak otvaramo novi prozor s uputama
                                if (showSteps == true) {
                                    instructionArea.setText(solvingInstructions);
                                    print();
                                    InformationBox.infoBox("Uklanjam mogućnost " + String.valueOf(val + 1) + " iz ćelije (" + String.valueOf(row + 1) + ", " + String.valueOf(col + 1) + ").", "Rješavač");
                                }
                                possibilities[row * cols + col][val] = 0;
                                // Ukloni mogućnosti prema odnosima veće-manje
                                setMaxPossibility(row * cols + col);
                                // Ukloni mogućnosti prema odnosima manje-veće
                                setMinPossibility(row * cols + col);
                                numRemoved++;
                                // Ako nismo postavili sve ćelije, pozivamo sekvencu metoda za rješavanje, ako ona uspije sve rješiti, prekidamo rješavanje
                                if (sequence() == 1) {
                                    return 1;
                                }
                            }
                        }
                    }
                }
            }
        }
    }
    return 0;
}
```