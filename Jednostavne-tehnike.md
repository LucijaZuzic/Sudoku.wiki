Ove dvije jednostavne tehnike omogućavaju da rješimo većinu zagonetki, a ujedno su jedinke koje eksplicitno definiraju vrijednosti u ćelijama, dok ostale tehnike samo eliminiraju mogućnosti. 

# [Jedina pozicija (Single Position)](https://www.sudokuoftheday.com/techniques/single-position "Single Position")

U promatranu zelenu ćeliju (4, 8) može se upisati vrijednost 7 jer smo ju pomoću crveno označenih već poznatih vrijednosti 7 u drugim ćelijama eliminirali iz svih narančastih neispunjenih ćelija u istom retku (retku 4) kao i iz žutih neispunjenih ćelija koje se nalaze u drugim retcima. 

![sp](images/singleposition7.png)

```java
public int singlePosition() {

		for (int val = 1; val <= rows; val++) {
			int[] usedRows = new int[rows];
			int[] usedCols = new int[cols];
			int[] usedBoxes = new int[rows * cols];
		    for (int i = 0; i < rows; i++){
		    	for (int j = 0; j < cols; j++) {
		    		usedRows[i] = 0;
		    		usedCols[j] = 0;
		    		usedBoxes[i] = 0;
			    }
		    }
		    for (int i = 0; i < rows; i++){
		    	for (int j = 0; j < cols; j++) {
		    		if (temporary[i * cols + j] == val) {
			    		usedRows[i]++;
			    		usedCols[j]++;
			    		usedBoxes[boxNumber[i * cols + j]]++;
		    		}
			    }
		    }
		    for (int i = 0; i < rows; i++){ 
		    	if (usedRows[i] == 1) {
		    		continue;
		    	}
		    	int possible = 0;
		    	int x = 0;
		    	for (int j = 0; j < cols; j++) {
		    		int b = boxNumber[i * cols + j];
		    		if (usedRows[i] == 0 && usedCols[j] == 0 && usedBoxes[b] == 0 && possibilities[i * cols + j][val - 1] != 0 && temporary[i * cols + j] == 0) {
		    			possible++;
		    			x = j;
		    		}
			    }
		    	if (possible == 1) {
		    		difficultyScore += 100 * 1;
		    		changed++;
		    		unset--;
			    	for (int k = 0; k < cols; k++) {
			    		possibilities[i * cols + x][k] = 0;
				    }
			    	possibilities[i * cols + x][val - 1] = 1;
			    	usedRows[i] = 1;
			    	usedCols[x] = 1;
			    	int b = boxNumber[i * cols + x];
			    	usedBoxes[b] = 1;
	    			solvingInstructions += "For row " + String.valueOf(i + 1) + ", number " + String.valueOf(val) + " is only possible in cell (" + String.valueOf(i + 1) + ", " + String.valueOf(x + 1) + ").\n";
		    		if (showSteps == true) {
		    		    instructionArea.setText(solvingInstructions);
    		    		print();
    	    			InformationBox.infoBox("For row " + String.valueOf(i + 1) + ", number " + String.valueOf(val) + " is only possible in cell (" + String.valueOf(i + 1) + ", " + String.valueOf(x + 1) + ").", "Solver");
		    		}
			    	temporary[i * cols + x] = val;
    		    	field[i * cols + x].setForeground(Color.BLACK);
		    		field[i * cols + x].setText(String.valueOf(val));
		    		fixPencilmarks();
		    		if (unset == 0) {
		    			difficulty.setText(String.valueOf(difficultyScore) + " Postoji jedinstveno rješenje");
		    			return 1;
		    		}
					if (sequence() == 1) {
		    			difficulty.setText(String.valueOf(difficultyScore) + " Postoji jedinstveno rješenje");
		    			return 1;
					}
		    	} 
		    }
		    for (int i = 0; i < cols; i++){ 
		    	if (usedCols[i] == 1) {
		    		continue;
		    	}
		    	int possible = 0;
		    	int x = 0;
		    	for (int j = 0; j < rows; j++) {
		    		int b = boxNumber[j * cols + i];
		    		if (usedRows[j] == 0 && usedCols[i] == 0 && usedBoxes[b] == 0 && possibilities[j * cols + i][val - 1] != 0 && temporary[j * cols + i] == 0) {
		    			possible++;
		    			x = j;
		    		}
			    }
		    	if (possible == 1) {
		    		difficultyScore += 100 * 1;
		    		changed++;
		    		unset--;
			    	for (int k = 0; k < cols; k++) {
			    		possibilities[x * cols + i][k] = 0;
				    }
			    	possibilities[x * cols + i][val - 1] = 1;
			    	usedRows[x] = 1;
			    	usedCols[i] = 1;
			    	int b = boxNumber[x * cols + i];
			    	usedBoxes[b] = 1;
	    			solvingInstructions += "For column " + String.valueOf(i + 1) + ", number " + String.valueOf(val) + " is only possible in cell (" + String.valueOf(x + 1) + ", " + String.valueOf(i + 1) + ").\n";
	    			temporary[x * cols + i] = val;
    		    	field[x * cols + i].setForeground(Color.BLACK);
		    		field[x * cols + i].setText(String.valueOf(val));
			    	fixPencilmarks();
		    		
		    		if (unset == 0) {
		    			difficulty.setText(String.valueOf(difficultyScore) + " Postoji jedinstveno rješenje");
		    			return 1;
		    		}
					if (sequence() == 1) {
		    			difficulty.setText(String.valueOf(difficultyScore) + " Postoji jedinstveno rješenje");
		    			return 1;
					}
		    	} 
		    }
		    for (int i = 0; i < cols; i++){ 
		    	if (usedBoxes[i] == 1) {
		    		continue;
		    	}
		    	int possible = 0;
		    	int x = 0;
		    	for (int j = 0; j < rows * cols; j++) {
		    		int b = boxNumber[j];
		    		if (b != i) {
		    			continue;
		    		}
		    		if (usedRows[j / cols] == 0 && usedCols[j % cols] == 0 && usedBoxes[b] == 0 && possibilities[j][val - 1] != 0 && temporary[j] == 0) {
		    			possible++;
		    			x = j;
		    		}
			    }
		    	if (possible == 1) {
		    		difficultyScore += 100 * 1;
		    		changed++;
		    		unset--;
			    	for (int k = 0; k < cols; k++) {
			    		possibilities[x][k] = 0;
				    }
			    	possibilities[x][val - 1] = 1;
			    	usedRows[x / cols] = 1;
			    	usedCols[x % cols] = 1;
			    	usedBoxes[boxNumber[x]] = 1;
	    			solvingInstructions += "For box " + String.valueOf(boxNumber[x] + 1) + ", number " + String.valueOf(val) + " is only possible in cell (" + String.valueOf(x / cols + 1) + ", " + String.valueOf(x % cols + 1) + ").\n";
	    			temporary[x] = val;
    		    	field[x].setForeground(Color.BLACK);
		    		field[x].setText(String.valueOf(val));
			    	fixPencilmarks();

		    		if (unset == 0) {
		    			difficulty.setText(String.valueOf(difficultyScore) + " Postoji jedinstveno rješenje");
		    			return 1;
		    		}
		    	} 
		    }
		}
		return 0;
	}
```
# [Jedina znamenka (Single Candidate)](https://www.sudokuoftheday.com/techniques/single-position "Single Candidate")

Nakon što smo upisali sve dozvoljene mogućnosti u sve ćelije mreže, možemo uočiti da se u svjetlo zelene ćelije na slici može upisati samo jedna vrijednost jer su sve ostale vrijednosti već upisane drugdje u isti redak, stupac ili kutiju.

![sc](images/singlecandidate1.png)

```java
public int singleCandidate() {
		// Upisujemo konačne vrijednosti u ćelije koje imaju samo jednu mogućnost
	    for (int row = 0; row < rows; row++){
	    	for (int col = 0; col < cols; col++) {
	    		// Ako je već upisana konačna vrijednost, preskačemo ćeliju
	    		if (temporary[row * cols + col] == 0) {
	    			int possibility = 0;
			    	for (int val = 0; val < cols; val++) {
			    		possibility += possibilities[row * cols + col][val];
				    }
			    	// Ako je preostala samo jedna mogućnost za ćeliju, možemo ju upisati
			    	if (possibility == 1) {
			    		// Ova metoda rješavanja ima trošak 100
			    		difficultyScore += 100;
			    		unset--;
				    	for (int val = 0; val < cols; val++) {
				    		if (possibilities[row * cols + col][val] == 1) {		
				    			// Dodajemo novi red u tekst uputa
				    			solvingInstructions += "Broj " + String.valueOf(val + 1) + " je jedina moguća vrijednost ćelije (" + String.valueOf(row + 1) + ", " + String.valueOf(col + 1) + ").\n";
				    			// Ako se prikazuje rješavanje korak po korak otvaramo novi prozor s uputama
				    			if (showSteps == true) {
		    		    		    instructionArea.setText(solvingInstructions);
			    		    		print();
			    	    			InformationBox.infoBox("Broj " + String.valueOf(val + 1) + " je jedina moguća vrijednost ćelije (" + String.valueOf(row + 1) + ", " + String.valueOf(col + 1) + ")", "Rješavač");
		    		    		}
			    		    	temporary[row * cols + col] = val + 1;
		    		    		field[row * cols + col].setText(String.valueOf(val + 1));
		    		    		// Ažuriramo moguće vrijednosti ostalih ćelija
		    		    		fixPencilmarks();
		    		    		break;
				    		}
					    }
				    	// Ako smo postavili sve ćelije, prekidamo rješavanje
			    		if (unset == 0) {
			    			return 1;
			    		}
			    		// Ako nismo postavili sve ćelije, pozivamo sekvencu metoda za rješavanje, ako ona uspije sve rješiti, prekidamo rješavanje
						if (sequence() == 1) {
			    			return 1;
						}
			    	}
	    		}
	    	}
	    }
	    return 0;
	}
}
```