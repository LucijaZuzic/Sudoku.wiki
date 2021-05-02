# [Ogoljeni par (engl. *Naked Pair*)](https://www.sudokuoftheday.com/techniques/naked-pairs-triples/ "Naked Pairs/Triples")

Tražimo skup ćelija koji pokriva skup vrijednosti jednako velik kao i skup ćelija te koji ne sadrži druge moguće vrijednosti izvan tog skupa. Onda iz ostalih ćelija unutar istog reda, stupca ili kutije u kojoj se nalazi skup možemo ukloniti moguće vrijednosti koje su pokrivene skupom. 

U retku 9 skup ćelija (9, 2) i (9, 7) zajedno može sadržavati jedino vrijednosti iz skupa {1, 5}, pa se taj skup vrijednosti sigurno nalazi unutar tog skupa ćelija u tom retku.

![np1](images/np1.png)

Možemo ukloniti mogućnost 1 iz ćelija (9, 1) i (9, 8).

![np2](images/np2.png)

Slično pravilo vrijedi i za stupce, ne samo za retke, te za skupove ćelija i vrijednosti veće od 2. Bitno je samo da je veličina skupa ćelija jednaka veličini skupa mogućih vrijednosti koje one zajedno pokrivaju.

# [Ogoljena trojka (engl. *Naked Triple*)](https://www.sudokuoftheday.com/techniques/naked-pairs-triples/ "Naked Pairs/Triples")
Evo primjera sa skupom vrijednosti {1, 3, 8} u ćelijama (2, 2), (4, 2) i (7, 2). Vrijednost 1 se može ukloniti iz ćelija (1, 2) i (3, 2), a vrijednost 3 se može ukloniti iz ćelije (5, 2).

![nt](images/nt.png)

# [Ogoljena četvorka (engl. *Naked Quad*)](https://www.sudokuoftheday.com/techniques/naked-pairs-triples/ "Naked Pairs/Triples")
Slično pravilo vrijedi i za kutije. U kutiji 3 skup četiri vrijednosti {1, 3, 5, 7} pokriven je ćelijama (1, 7), (1, 8), (1, 9) i (3, 9). Mogućnost 3 se može ukloniti iz ćelije (3, 8), vrijednost 5 se može ukloniti iz ćelija (2, 7) i (2, 8), a vrijednost 7 iz ćelije (3, 7).


![nq](images/nq.png)


```java
// Tražimo ogoljeni skup u retcima
// firstRow - redak u kojem se nalazi ishodišna ćelija kojoj smo tražili ćelije koje sadrže neku od istih mogućih vrijednosti kao i ona
// firstCol - stupac u kojem se nalazi ishodišna ćelija kojoj smo tražili ćelije koje sadrže neku od istih mogućih vrijednosti kao i ona
// sameRowCells - skup brojeva ćelija koje bi se mogle nalaziti u ogoljenom skupu
public int nakedSetForRow (int firstRow, int firstCol, Set<Integer> sameRowCells) {
	// Ako je skup veći od ograničene duljine, nastavljamo dalje
	if (sameRowCells.size() >= depthLimit) {
		return 0;
	}
	int firstCell = firstRow * cols + firstCol;
	// Pretražujemo sve nove ćelije u istom redu kao ishodište, ali u većim stupcima, da izbjegnemo ponavljanje
	for (int nextColInRow = firstCol + 1; nextColInRow < cols; nextColInRow++) {
		int newToSet = firstRow * cols + nextColInRow;
		if (numPossibilities[newToSet] <= 1) {
			continue;
		}
		int match = 0;
		// Pretražujemo sve ćelije koje su već u ogoljenom skupu, a one se nalaze prije ćelije koju dodajemo
		for (int previousColInRow = 0; previousColInRow < nextColInRow; previousColInRow++) {
			int alreadyInSet = firstRow * cols + previousColInRow;
			if (numPossibilities[alreadyInSet] <= 1) {
				continue;
			}
			if (alreadyInSet == firstCell || sameRowCells.contains(alreadyInSet)) {
				for (int val = 0; val < cols; val++) {
					// Provjeravamo podudara li se nova ćelija sa svakom od ćelija koje bi se mogle nalaziti u ogoljenom skupu i s ishodišnom ćelijom u barem jednoj od mogućih vrijednosti
					if (possibilities[newToSet][val] == 1 && possibilities[alreadyInSet][val] == 1 && !sameRowCells.contains(newToSet) && newToSet != firstCell) {
						match++;
						break;
					}
				}
			}
		}
		// Ako se nova ćelija podudara sa svim ćelijama u ogoljenom skupu i s ishodišnom ćelijom, možemo ju dodati u skriveni skup
		if (match == sameRowCells.size() + 1) {
			Set<Integer> sameRowCellsNextIteration = new HashSet<Integer>();
			for (int numCell = 0; numCell < rows * cols; numCell++) {
				if (sameRowCells.contains(numCell)) {
					sameRowCellsNextIteration.add(numCell);
				}
			}
			sameRowCellsNextIteration.add(newToSet);
			// Za svaku ćeliju koju dodajemo u ogoljeni skup pokrećemo rekurziju, a u postojećemo pozivu funkcije nastavljamo bez da ju dodamo
			if (nakedSetForRow(firstRow, firstCol, sameRowCellsNextIteration) == 1) {
				return 1;
			}
		}
		// Preborajavamo vrijednosti koje pokriva ogoljeni skup ćelija u obliku niza znakova 0 i 1
		int matchStringLen = 0;
		String matchString = "";
		for (int val = 0; val < cols; val++) {
			String containsVal = "0";
			for (int col = 0; col < cols; col++) {
				int alreadyInSet = firstRow * cols + col;
				if (sameRowCells.contains(alreadyInSet) || alreadyInSet == firstCell) {
					// Ako neka od ćelija u ogoljenom skupu pokriva vrijednost, dodajemo znak 1
					if (possibilities[alreadyInSet][val] == 1) {
						containsVal = "1";
						matchStringLen++;
						break;
					}
				}
			}
			matchString += containsVal;
		}
		// Ako ogoljeni skup pokriva jednako vrijednosti koliko sadrži ćelija te nije prazan skup, to je ispravan ogoljeni skup
		if (sameRowCells.size() == matchStringLen - 1 && sameRowCells.size() > 0) {
			int numRemoved = 0;
			for (int col = 0; col < cols; col++) {
				int notInSet = firstRow * cols + col;
				// Ako ćelija nije u ogoljenom skupu možda joj možemo ukloniti neku od mogućnosti
				if (!sameRowCells.contains(notInSet) && notInSet != firstCell) {
					for (int val = 0; val < cols; val++) {
						// Ako ćelija sadrži moguću vrijednost koju pokriva ogoljeni skup, možemo ukloniti tu mogućnost
						if (matchString.charAt(val) == '1' && possibilities[notInSet][val] == 1 && temporary[notInSet] == 0) {
							// Isti uočeni ogoljeni skup boduje se samo jednom, iako rezultira uklanjanjem više mogućnosti
							if (numRemoved == 0) {
								difficultySettingNaked(sameRowCells, matchString, firstRow, "redu", firstCell);
							}
							// Dodajemo novi red za uklanjanje mogućnosti u tekst uputa
							solvingInstructions += "Uklanjam mogućnost " + String.valueOf(val + 1) + " iz ćelije (" + String.valueOf(notInSet / cols + 1) + ", " + String.valueOf(notInSet % cols + 1) + ").\n";
							// Ako se prikazuje rješavanje korak po korak otvaramo novi prozor s uputama
							if (showSteps == true) {
								instructionArea.setText(solvingInstructions);
								print();
								InformationBox.infoBox("Uklanjam mogućnost " + String.valueOf(val + 1) + " iz ćelije (" + String.valueOf(notInSet / cols + 1) + ", " + String.valueOf(notInSet % cols + 1) + ").", "Rješavač");
							}
							possibilities[notInSet][val] = 0;
							// Ukloni mogućnosti prema odnosima veće-manje
							setMaxPossibility(notInSet);
							// Ukloni mogućnosti prema odnosima manje-veće
							setMinPossibility(notInSet);
							// Ako nismo postavili sve ćelije, pozivamo sekvencu metoda za rješavanje, ako ona uspije sve rješiti, prekidamo rješavanje
							if (sequence() == 1) {
								return 1;
							}
							numRemoved++;
						}
					}
				}
			}
			if (numRemoved == 0) {
				continue;
			}
		}
	}
	return 0;
}

// Analogne funkcije postoje za traženje ogoljenog skupa u stupcima i kutijama
```

# [Skriveni par (engl. *Hidden Pair*)](https://www.sudokuoftheday.com/techniques/hidden-pairs-triples/ "Hidden Pairs/Triples")	

Ova tehnika slična je kao tehnike ogoljenih skupova, ali razlika je u tome što je podskup vrijednosti koji pokrivaju u ćelije "skriven" ili "zašumljen" drugim mogućim vrijednostima, a vrijednosti koje su pokrivene skupom se ne pojavljuju drugdje u istom redu, stupcu ili kutiji gdje se nalazi skriveni skup. Nakon što nađemo skriveni skup, iz njega uklanjamo te mogućnosti koje su višak. Ovo pravilo također vrijedi za retke, stupce i kutije, te skupove od 2 ili više ćelija i vrijednosti.

Ćelije (3, 6) i (3, 9) jedine sadržavaju vrijednosti {1, 3} u retku 3 pa možemo ukloniti ostle mogućnosti iz tih ćelija, odnosno iz ćelije (3, 9) uklanjamo mogućnost 2.

![hp1](images/hp1.png)

# [Skrivena trojka (engl. *Hidden Triple*)](https://www.sudokuoftheday.com/techniques/hidden-pairs-triples/ "Hidden Pairs/Triples")	
Ćelije (5, 1), (5, 6) i (5, 8) jedine sadržavaju vrijednosti {1, 2, 6} u retku 5 pa možemo ukloniti ostale mogućnosti iz tih ćelija, odnosno iz ćelije (5, 1) uklanjamo mogućnost 5 i 8, a iz ćelije (5, 6) mogućnost 5.

![ht2](images/ht2.png)

```java
// Tražimo skriveni skup u retcima
// firstVal - ishodišna vrijednost skrivenog skupa kojoj smo tražili vrijednosti koje se nalaze kao mogućnosti u nekoj od istih ćelija kao i ona
// firstRow - redak u kojem tražimo skriveni skup
// setRowValues - skup vrijednosti koji bi mogli biti pokrivene skrivenim skupom u redu
public int hiddenSetForRow(int firstVal, int firstRow, Set<Integer> sameRowValues) {
	// Ako je skup veći od ograničene duljine, nastavljamo dalje
	if (sameRowValues.size() >= depthLimit) {
		return 0;
	}
	// Pretražujemo sve nove vrijednosti veće od ishodišne, da izbjegnemo ponavljanje
	for (int newToSet = firstVal + 1; newToSet < cols; newToSet++) {
		if (newToSet == firstVal || sameRowValues.contains(newToSet)) {
			continue;
		}
		int match = 0;
		// Pretražujemo sve vrijednosti koje su već u skrivenom skupu
		for (int alreadyInSet = 0; alreadyInSet < cols; alreadyInSet++) {
			if (alreadyInSet == firstVal || sameRowValues.contains(alreadyInSet)) {
				for (int positionInRow = 0; positionInRow < cols; positionInRow++) {
					// Provjeravamo podudara li se nova vrijednost sa svakom od vrijednosti koje bi mogle biti pokrivene skrivenim skupom i s ishodišnom vrjednošću u barem jednoj od mogućih ćelija
					if (valuePos[newToSet].charAt(positionInRow) == '1' && valuePos[alreadyInSet].charAt(positionInRow) == '1') {
						match++;
						break;
					}
				}
			}
		}
		// Ako se nova vrijednost nalazi kao mogućnosti u zajedničkoj ćeliji sa svakom od vrijednosti u skrivenom skupu i s ishodišnom vrijednošću, možemo ju dodati u skriveni skup
		if (match == sameRowValues.size() + 1) {
			Set<Integer> sameRowValuesNextIteration = new HashSet<Integer>();
			for (int val = 0; val < cols; val++) {
				if (sameRowValues.contains(val)) {
					sameRowValuesNextIteration.add(val);
				}
			}
			sameRowValuesNextIteration.add(newToSet);
			// Za svaku ćeliju koju dodajemo u skriveni skup pokrećemo rekurziju, a u postojećemo pozivu funkcije nastavljamo bez da ju dodamo
			if (hiddenSetForRow(firstVal, firstRow, sameRowValuesNextIteration) == 1) {
				return 1;
			}
		}
		// Preborajavamo ćelije koje pokrivaju vrijednosti skrivenog skupa u obliku niza znakova 0 i 1
		int matchStringLen = 0;
		String matchString = "";
		for (int col = 0; col < cols; col++) {
			String containsCell = "0";
			for (int val = 0; val < cols; val++) {
				if (val == firstVal || sameRowValues.contains(val)) {
					// Ako neka od vrijednosti u skrivenom skupu može biti u određenom stupcu unutar reda, dodajemo znak 1
					if (valuePos[val].charAt(col) == '1') {
						containsCell = "1";
						matchStringLen++;
						break;
					}
				}
			}
			matchString += containsCell;
		}
		// Ako skriveni skup pokriva jednako vrijednosti koliko sadrži ćelija te nije prazan skup, to je ispravan skriveni skup
		if (sameRowValues.size() == matchStringLen - 1 && sameRowValues.size() > 0) {
			int numRemoved = 0;
			for (int col = 0; col < cols; col++) {
				// Ako je ćelija u skrivenom skupu možda joj možemo ukloniti neku od mogućnosti
				if (matchString.charAt(col) == '1') {
						for (int val = 0; val < cols; val++) {
						// Ako ćelija sadrži moguću vrijednost koju ne pokriva skriveni skup, možemo ukloniti tu mogućnost
						if (!sameRowValues.contains(val) && val != firstVal && possibilities[firstRow * cols + col][val] == 1) {
							// Isti uočeni skriveni skup boduje se samo jednom, iako rezultira uklanjanjem više mogućnosti
							if (numRemoved == 0) {
								difficultySettingHidden(sameRowValues, matchString, matchStringLen, firstRow, "redu", firstVal);
							}		    			    		
							// Dodajemo novi red za uklanjanje mogućnosti u tekst uputa
							solvingInstructions += "Uklanjam mogućnost " + String.valueOf(val + 1) + " iz ćelije (" + String.valueOf(firstRow + 1) + ", " + String.valueOf(col + 1) + ").\n" ;
							// Ako se prikazuje rješavanje korak po korak otvaramo novi prozor s uputama
							if (showSteps == true) {
								instructionArea.setText(solvingInstructions);
								print();
								InformationBox.infoBox("Uklanjam mogućnost " + String.valueOf(val + 1) + " iz ćelije (" + String.valueOf(firstRow + 1) + ", " + String.valueOf(col + 1) + ").", "Rješavač");
							}
							possibilities[firstRow * cols + col][val] = 0;
							// Ukloni mogućnosti prema odnosima veće-manje
							setMaxPossibility(firstRow * cols + col);
							// Ukloni mogućnosti prema odnosima manje-veće
							setMinPossibility(firstRow * cols + col);
							// Ako nismo postavili sve ćelije, pozivamo sekvencu metoda za rješavanje, ako ona uspije sve rješiti, prekidamo rješavanje
							if (sequence() == 1) {
								return 1;
							}
							numRemoved++;
						} 
					}
				}
			}
			if (numRemoved == 0) {
				continue;
			}
		}
	}
	return 0;
}

// Analogne funkcije postoje za traženje skrivenog skupa u stupcima i kutijama
```