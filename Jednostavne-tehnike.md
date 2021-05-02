Ove dvije jednostavne tehnike omogućavaju da rješimo većinu zagonetki, a ujedno su jedinke koje eksplicitno definiraju vrijednosti u ćelijama, dok ostale tehnike samo eliminiraju mogućnosti. 

# [Jedina pozicija (engl. *Single Position*)](https://www.sudokuoftheday.com/techniques/single-position/ "Single Position")

Promatramo redak, stupac, ćeliju ili dijagonalu i provjeravamo postoji li samo jedno mjesto na koje bi se moglo postaviti određenu vrijednost.

U promatranu zelenu ćeliju (4, 8) može se upisati vrijednost 7 jer smo ju pomoću crveno označenih već poznatih vrijednosti 7 u drugim ćelijama eliminirali iz svih narančastih neispunjenih ćelija u istom retku (retku 4) kao i iz žutih neispunjenih ćelija koje se nalaze u drugim retcima. 

![sp](images/singleposition7.png)

```java
// Provjeravamo je li neka ćelija jedina moguća pozicija za određenu vrijednost u redu, stupcu ili dijagonali
public int singlePosition() {
	for (int val = 1; val <= rows; val++) {
		// Pratimo rede u kojima je iskorištena određena vrijednost
		int[] usedRows = new int[rows];
		// Pratimo stupce u kojima je iskorištena određena vrijednost
		int[] usedCols = new int[cols];
		// Pratimo kutije u kojima je iskorištena određena vrijednost
		int[] usedBoxes = new int[rows * cols];
		// Pratimo je li iskorištena određena vrijednost u rastućoj dijagonali
		boolean usedFirstDiagonal = false;
		// Pratimo je li iskorištena određena vrijednost u padajućoj dijagonali
		boolean usedSecondDiagonal = false;
		for (int row = 0; row < rows; row++){
			for (int col = 0; col < cols; col++) {
				usedRows[row] = 0;
				usedCols[col] = 0;
				usedBoxes[row] = 0;
			}
		}
		// Ažuriramo redove, stupce, kutije i dijagonale u kojima je iskorištena neka vrijednost
		for (int row = 0; row < rows; row++){
			for (int col = 0; col < cols; col++) {
				if (temporary[row * cols + col] == val) {
					usedRows[row]++;
					usedCols[col]++;
					usedBoxes[boxNumber[row * cols + col]]++;
					if (row == col && diagonalOn) {
						usedFirstDiagonal = true;
					}
					if (row == cols - 1 - col && diagonalOn) {
						usedSecondDiagonal = true;
					}
				}
			}
		}
		// Postavljamo vrijednost u određeni redak
		for (int row = 0; row < rows; row++){ 
			// Ako je vrijednost već postavljena u redak, nastavljamo dalje
			if (usedRows[row] == 1) {
				continue;
			}
			int possible = 0;
			int colToClear = 0;
			// Pratimo stupce u koje je moguće postaviti vrijednost unutar reda
			for (int col = 0; col < cols; col++) {
				if (row == col && diagonalOn && usedFirstDiagonal) {
					continue;
				}
				if (row == cols - 1 - col && diagonalOn && usedSecondDiagonal) {
					continue;
				}
				int box = boxNumber[row * cols + col];
				if (usedRows[row] == 0 && usedCols[col] == 0 && usedBoxes[box] == 0 && possibilities[row * cols + col][val - 1] != 0 && temporary[row * cols + col] == 0) {
					possible++;
					colToClear = col;
				}
			}
			// Ako je vrijednost unutar reda moguće postaviti samo na jednu poziciju, možemo postaviti vrijednost
			if (possible == 1) {
				// Korištenje jedine moguće vrijednosti u redu ima trošak 100
				difficultyScore += 100;
				unset--;
				// Čistimo mogućnosti postavljene ćelije
				for (int valPossible = 0; valPossible < cols; valPossible++) {
					possibilities[row * cols + colToClear][valPossible] = 0;
				}
				possibilities[row * cols + colToClear][val - 1] = 1;
				// Ažuriramo redove, stupce, kutije i dijagonale u kojima je iskorištena neka vrijednost
				usedRows[row] = 1;
				usedCols[colToClear] = 1;
				int b = boxNumber[row * cols + colToClear];
				usedBoxes[b] = 1;
				if (row == colToClear && diagonalOn) {
					usedFirstDiagonal = true;
				}
				if (row == cols - 1 - colToClear && diagonalOn) {
					usedSecondDiagonal = true;
				}	
				// Dodajemo novi red u tekst uputa
				solvingInstructions += "Za red " + String.valueOf(row + 1) + ", broj " + String.valueOf(val) + " je jedino moguć u ćeliji (" + String.valueOf(row + 1) + ", " + String.valueOf(colToClear + 1) + ").\n";
				// Ako se prikazuje rješavanje korak po korak otvaramo novi prozor s uputama
				if (showSteps == true) {
					instructionArea.setText(solvingInstructions);
					print();
					InformationBox.infoBox("Za red " + String.valueOf(row + 1) + ", broj " + String.valueOf(val) + " je jedino moguć u ćeliji (" + String.valueOf(row + 1) + ", " + String.valueOf(colToClear + 1) + ").", "Rješavač");
				}
				temporary[row * cols + colToClear] = val;
				field[row * cols + colToClear].setText(String.valueOf(val));
				// Ažuriramo moguće vrijednosti ostalih ćelija
				fixPencilmarks();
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
		// Postavljamo vrijednost u određeni stupac
		for (int col = 0; col < cols; col++){ 
			// Ako je vrijednost već postavljena u stupac, nastavljamo dalje
			if (usedCols[col] == 1) {
				continue;
			}
			int possible = 0;
			int rowToClear = 0;
			// Pratimo redove u koje je moguće postaviti vrijednost unutar stupca
			for (int row = 0; row < rows; row++) {
				if (row == col && diagonalOn && usedFirstDiagonal) {
					continue;
				}
				if (row == cols - 1 - col && diagonalOn && usedSecondDiagonal) {
					continue;
				}
				int box = boxNumber[row * cols + col];
				if (usedRows[row] == 0 && usedCols[col] == 0 && usedBoxes[box] == 0 && possibilities[row * cols + col][val - 1] != 0 && temporary[row * cols + col] == 0) {
					possible++;
					rowToClear = row;
				}
			}
			// Ako je vrijednost unutar stupca moguće postaviti samo na jednu poziciju, možemo postaviti vrijednost
			if (possible == 1) {
				// Korištenje jedine moguće vrijednosti u stupcu ima trošak 100
				difficultyScore += 100;
				unset--;
				// Čistimo mogućnosti postavljene ćelije
				for (int valPossible = 0; valPossible < cols; valPossible++) {
					possibilities[rowToClear * cols + col][valPossible] = 0;
				}
				possibilities[rowToClear * cols + col][val - 1] = 1;
				// Ažuriramo redove, stupce, kutije i dijagonale u kojima je iskorištena neka vrijednost
				usedRows[rowToClear] = 1;
				usedCols[col] = 1;
				int boxToClear = boxNumber[rowToClear * cols + col];
				usedBoxes[boxToClear] = 1;
				if (rowToClear == col && diagonalOn) {
					usedFirstDiagonal = true;
				}
				if (rowToClear == cols - 1 - col && diagonalOn) {
					usedSecondDiagonal = true;
				}
				// Dodajemo novi red u tekst uputa
				solvingInstructions += "Za stupac " + String.valueOf(col + 1) + ", broj " + String.valueOf(val) + " je jedino moguć u ćeliji (" + String.valueOf(rowToClear + 1) + ", " + String.valueOf(col + 1) + ").\n";
				// Ako se prikazuje rješavanje korak po korak otvaramo novi prozor s uputama
				if (showSteps == true) {
					instructionArea.setText(solvingInstructions);
					print();
					InformationBox.infoBox("Za stupac " + String.valueOf(col + 1) + ", broj " + String.valueOf(val) + " je jedino moguć u ćeliji (" + String.valueOf(rowToClear + 1) + ", " + String.valueOf(col + 1) + ").", "Rješavač");
				}
				temporary[rowToClear * cols + col] = val;
				field[rowToClear * cols + col].setText(String.valueOf(val));
				// Ažuriramo moguće vrijednosti ostalih ćelija
				fixPencilmarks();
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
		// Postavljamo vrijednost u određenu kutiju
		for (int box = 0; box < cols; box++){ 
			// Ako je vrijednost već postavljena u kutiju, nastavljamo dalje
			if (usedBoxes[box] == 1) {
				continue;
			}
			int possible = 0;
			int cellToClear = 0;
			// Pratimo ćelije u koje je moguće postaviti vrijednost unutar kutije
			for (int numCell = 0; numCell < rows * cols; numCell++) {
				if (numCell / cols == numCell % cols && diagonalOn && usedFirstDiagonal) {
					continue;
				}
				if (numCell / cols == cols - 1 - numCell % cols && diagonalOn && usedSecondDiagonal) {
					continue;
				}
				int newBox = boxNumber[numCell];
				if (newBox != box) {
					continue;
				}
				if (usedRows[numCell / cols] == 0 && usedCols[numCell % cols] == 0 && usedBoxes[newBox] == 0 && possibilities[numCell][val - 1] != 0 && temporary[numCell] == 0) {
					possible++;
					cellToClear = numCell;
				}
			}
			// Ako je vrijednost unutar kutije moguće postaviti samo na jednu poziciju, možemo postaviti vrijednost
			if (possible == 1) {
				// Korištenje jedine moguće vrijednosti u kutiji ima trošak 100
				difficultyScore += 100;
				unset--;
				// Čistimo mogućnosti postavljene ćelije
				for (int valPossible = 0; valPossible < cols; valPossible++) {
					possibilities[cellToClear][valPossible] = 0;
				}
				possibilities[cellToClear][val - 1] = 1;
				// Ažuriramo redove, stupce, kutije i dijagonale u kojima je iskorištena neka vrijednost
				usedRows[cellToClear / cols] = 1;
				usedCols[cellToClear % cols] = 1;
				if (cellToClear / cols == cellToClear % cols && diagonalOn) {
					usedFirstDiagonal = true;
				}
				if (cellToClear / cols == cols - 1 - cellToClear % cols && diagonalOn) {
					usedSecondDiagonal = true;
				}
				usedBoxes[boxNumber[cellToClear]] = 1;
				// Dodajemo novi red u tekst uputa
				solvingInstructions += "Za kutiju " + String.valueOf(boxNumber[cellToClear] + 1) + ", broj " + String.valueOf(val) + " je jedino moguć u ćeliji (" + String.valueOf(cellToClear / cols + 1) + ", " + String.valueOf(cellToClear % cols + 1) + ").\n";
				// Ako se prikazuje rješavanje korak po korak otvaramo novi prozor s uputama
				if (showSteps == true) {
					instructionArea.setText(solvingInstructions);
					print();
					InformationBox.infoBox("Za kutiju " + String.valueOf(boxNumber[cellToClear] + 1) + ", broj " + String.valueOf(val) + " je jedino moguć u ćeliji (" + String.valueOf(cellToClear / cols + 1) + ", " + String.valueOf(cellToClear % cols + 1) + ").", "Rješavač");
				}
				temporary[cellToClear] = val;
				field[cellToClear].setText(String.valueOf(val));
				// Ažuriramo moguće vrijednosti ostalih ćelija
				fixPencilmarks();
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
		// Provjeravamo koristimo li pravilo dijagonala
		if (diagonalOn) {
			// Postavljamo vrijednost u rastuću dijagonalu
			// Ako je vrijednost već postavljena u rastuću dijagonalu, nastavljamo dalje
			if (!usedFirstDiagonal) {
				int possible = 0;
				int cellToClear = 0;
				// Pratimo ćelije u koje je moguće postaviti vrijednost unutar rastuće dijagonale
				for (int diagonally = 0; diagonally < cols; diagonally++) {
					int numCell = diagonally * cols + diagonally;
					if (numCell / cols == numCell % cols && diagonalOn && usedFirstDiagonal) {
						continue;
					}
					if (numCell / cols == cols - 1 - numCell % cols && diagonalOn && usedSecondDiagonal) {
						continue;
					}
					int newBox = boxNumber[numCell];
					if (usedRows[numCell / cols] == 0 && usedCols[numCell % cols] == 0 && usedBoxes[newBox] == 0 && possibilities[numCell][val - 1] != 0 && temporary[numCell] == 0) {
						possible++;
						cellToClear = numCell;
					}
				}
				// Ako je vrijednost unutar rastuće dijagonale moguće postaviti samo na jednu poziciju, možemo postaviti vrijednost
				if (possible == 1) {
					// Korištenje jedine moguće vrijednosti u rastućoj dijagonali ima trošak 100
					difficultyScore += 100;
					unset--;
					// Čistimo mogućnosti postavljene ćelije
					for (int valPossible = 0; valPossible < cols; valPossible++) {
						possibilities[cellToClear][valPossible] = 0;
					}
					possibilities[cellToClear][val - 1] = 1;
					// Ažuriramo redove, stupce, kutije i dijagonale u kojima je iskorištena neka vrijednost
					usedRows[cellToClear / cols] = 1;
					usedCols[cellToClear % cols] = 1;
					if (cellToClear / cols == cellToClear % cols && diagonalOn) {
						usedFirstDiagonal = true;
					}
					if (cellToClear / cols == cols - 1 - cellToClear % cols && diagonalOn) {
						usedSecondDiagonal = true;
					}
					usedBoxes[boxNumber[cellToClear]] = 1;
					// Dodajemo novi red u tekst uputa
					solvingInstructions += "Za rastuću dijagonalu broj " + String.valueOf(val) + " je jedino moguć u ćeliji (" + String.valueOf(cellToClear / cols + 1) + ", " + String.valueOf(cellToClear % cols + 1) + ").\n";
					// Ako se prikazuje rješavanje korak po korak otvaramo novi prozor s uputama
					if (showSteps == true) {
						instructionArea.setText(solvingInstructions);
						print();
						InformationBox.infoBox("Za rastuću dijagonalu broj " + String.valueOf(val) + " je jedino moguć u ćeliji (" + String.valueOf(cellToClear / cols + 1) + ", " + String.valueOf(cellToClear % cols + 1) + ").", "Rješavač");
					}
					temporary[cellToClear] = val;
					field[cellToClear].setText(String.valueOf(val));
					// Ažuriramo moguće vrijednosti ostalih ćelija
					fixPencilmarks();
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
			// Postavljamo vrijednost u padajuću dijagonalu
			// Ako je vrijednost već postavljena u padajuću dijagonalu, nastavljamo dalje
			if (!usedSecondDiagonal) {
				int possible = 0;
				int cellToClear = 0;
				// Pratimo ćelije u koje je moguće postaviti vrijednost unutar padajuće dijagonale
				for (int diagonally = 0; diagonally < cols; diagonally++) {
					int numCell = diagonally * cols + cols - 1 - diagonally;
					if (numCell / cols == numCell % cols && diagonalOn && usedFirstDiagonal) {
						continue;
					}
					if (numCell / cols == cols - 1 - numCell % cols && diagonalOn && usedSecondDiagonal) {
						continue;
					}
					int newBox = boxNumber[numCell];
					if (usedRows[numCell / cols] == 0 && usedCols[numCell % cols] == 0 && usedBoxes[newBox] == 0 && possibilities[numCell][val - 1] != 0 && temporary[numCell] == 0) {
						possible++;
						cellToClear = numCell;
					}
				}
				// Ako je vrijednost unutar padajuće dijagonale moguće postaviti samo na jednu poziciju, možemo postaviti vrijednost
				if (possible == 1) {
					// Korištenje jedine moguće vrijednosti u padajućoj dijagonali ima trošak 100
					difficultyScore += 100;
					unset--;
					// Čistimo mogućnosti postavljene ćelije
					for (int valPossible = 0; valPossible < cols; valPossible++) {
						possibilities[cellToClear][valPossible] = 0;
					}
					possibilities[cellToClear][val - 1] = 1;
					// Ažuriramo redove, stupce, kutije i dijagonale u kojima je iskorištena neka vrijednost
					usedRows[cellToClear / cols] = 1;
					usedCols[cellToClear % cols] = 1;
					if (cellToClear / cols == cellToClear % cols && diagonalOn) {
						usedFirstDiagonal = true;
					}
					if (cellToClear / cols == cols - 1 - cellToClear % cols && diagonalOn) {
						usedSecondDiagonal = true;
					}
					usedBoxes[boxNumber[cellToClear]] = 1;
					// Dodajemo novi red u tekst uputa
					solvingInstructions += "Za padajuću dijagonalu broj " + String.valueOf(val) + " je jedino moguć u ćeliji (" + String.valueOf(cellToClear / cols + 1) + ", " + String.valueOf(cellToClear % cols + 1) + ").\n";
					// Ako se prikazuje rješavanje korak po korak otvaramo novi prozor s uputama
					if (showSteps == true) {
						instructionArea.setText(solvingInstructions);
						print();
						InformationBox.infoBox("Za padajuću dijagonalu broj " + String.valueOf(val) + " je jedino moguć u ćeliji (" + String.valueOf(cellToClear / cols + 1) + ", " + String.valueOf(cellToClear % cols + 1) + ").", "Rješavač");
					}
					temporary[cellToClear] = val;
					field[cellToClear].setText(String.valueOf(val));
					// Ažuriramo moguće vrijednosti ostalih ćelija
					fixPencilmarks();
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
```
# [Jedina znamenka (engl. *Single Candidate*)](https://www.sudokuoftheday.com/techniques/single-candidate/ "Single Candidate")

Provjeravamo postoji li u mreži ćeliju u kojoj postoji samo jedna dozvoljena mogućnost.

Nakon što smo upisali sve dozvoljene mogućnosti u sve ćelije mreže, možemo uočiti da se u svjetlo zelene ćelije na slici može upisati samo jedna vrijednost jer su sve ostale vrijednosti već upisane drugdje u isti redak, stupac ili kutiju.

![sc](images/singlecandidate1.png)

```java
// Tražimo ćelije koje imaju samo jednu moguću vrijednost (kandidata) 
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
					// Koristenje jedinog kandidata u ćeliji ima trošak 100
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
```