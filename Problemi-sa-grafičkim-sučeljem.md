# [JScrollPane (vertikalni i horizontalni scroll bar) se ne prikazuje na komponenti JTextArea bez layout managera](https://coderanch.com/t/619987/java/Scroll-Pane-showing-textArea-JFrame)

Razlog problema: Kada se ne koristi layout niti layout manager za JFrame ```frame.setLayout(null)```, JPanel u pozadini nema definirane dimenzije. Bez layout managera se ne može se postići da veličina elementa djeteta (JTextArea) dinamički promjeni dimenziju roditelja (JPanel). Na roditelju izrađujemo JScrollPane, a porast dimenzija iznad definiranih maksimalnih granica je nužan uvjet za prikaz vertikalnog i horizontalnog scroll bar elementa. 

Prva ideja bila nam je stvarati novi okvir osim početnog koji ima layout manager:

```java
Container contentPane = frame.getContentPane ();
contentPane.setLayout (new BorderLayout ());
```

To funkcionira, ali ako istovremeno otvorimo više zagonetki, što jest dozvoljeno, za svaku uz glavni okvir radimo novi okvir za JTextArea za upute za rješavanje i za JTextArea za prikaz grešaka, pa se teško snaći i prepoznati koje upute i greške pripadaju kojoj zagoentki. 

Rješenje: Umjesto da dodamo JTextArea kao dijete osnovnog JFrame elementa, moramo napraviti novi JPanel kojem ćemo dodati JTextArea kao komponentu dijete. Novi element JPanel može imati vlastiti layout manager, neovisno o osnovnom JFrame elementu, koji nema layout manager. Na tom novom JPanelu stvaramo JScrollPane, a ne na JPanel elementu koji je na početku definiran zajedno s JFrame elementom. Odredimo maksimalnu visinu i širinu za JScrollPane. Tada će se stvoriti vertikalni ili horizontalni scroll bar element ukoliko dimenzije elementa djeteta (JTextArea) premaše tu granicu jer se pomoću layout managera povećaju i dimenzije elementa roditelja (novi JPanel) koji određuje dimenzije za JScrollPane. Onda na osnovni JFrame dodajemo novi JPanel kao komponentu dijete, čime je i JTextArea prikazan u osnovnom okviru. 

Kod našeg rješenja: 
```java
JPanel errorPanel = new JPanel();
errorPanel.add(errorArea, BorderLayout.CENTER);
JScrollPane errorScroll = new JScrollPane(errorPanel, JScrollPane.VERTICAL_SCROLLBAR_AS_NEEDED, JScrollPane.HORIZONTAL_SCROLLBAR_AS_NEEDED); errorScroll.setBounds(x, y, w, Math.max(digitEnd, buttonEnd) - 2 * space);
frame.add(errorScroll);
x += w + space;
w = (int) (550 * widthScaling);
errorPanel.setVisible(true);  
errorPanel.setBackground(Color.WHITE);
errorScroll.setVisible(true);  
instructionArea = new JTextArea(0, 0);
instructionArea.setFont(new Font("Arial", Font.PLAIN, fontsize));
instructionArea.setEditable (false);
JPanel instructionPanel = new JPanel();
instructionPanel.add(instructionArea, BorderLayout.CENTER);
JScrollPane instructionScroll = new JScrollPane(instructionPanel, 
JScrollPane.VERTICAL_SCROLLBAR_AS_NEEDED, 
JScrollPane.HORIZONTAL_SCROLLBAR_AS_NEEDED);
instructionScroll.setBounds(x, y, w, Math.max(digitEnd, buttonEnd) - 2 * space);
frame.add(instructionScroll);
instructionPanel.setVisible(true);  
instructionPanel.setBackground(Color.WHITE);
instructionScroll.setVisible(true);  
frame.setLayout(null);  
```
# [Dio teksta JButton elementa stilizirati drugačije (**podebljano** i *ukošeno*, novi red) od ostatka teksta istog elementa](https://docs.oracle.com/javase/tutorial/uiswing/components/html.html)

Rješenje: Od Java SE 9 nadalje, možemo dodati HTML oznake u tekst elementata, što dozvoljava veliku slobodu stila.
Primjer našeg koda koji ispisuje sve moguće vrijednosti u ćeliji, dodaje novi red nakon 3 mogućnosti, te odabranu znamenaku prikazuje **podebljano** i *ukošeno*.
```java
String text = "<html><font color = yellow>";
int numberOptions = 0;
for (int val = 0; val < cols; val++) {
	if (options[numCell][val] == 1) {
		numberOptions++;
		if (val == selectedDigit - 1) {
			text += "<row><b><i>";
		}
		text += String.valueOf(val + 1);
		if (val == selectedDigit - 1) {
			text += "</row></b></i>";
		}
		if (numberOptions % 3 == 0) {
			text += "<br />";
		} else {
			text += " ";
		}
	}
}
if (numberOptions != 0) {
	text = text.substring(0, text.length() - 1) + "</font></html>";
} else {
	text = "";
}
```
# Promjena fonta teksta

Promjena veličine: ```field[numCell].setFont(new Font("Arial", Font.PLAIN, numberFontsize));```

**Podebljano** i *ukošeno*: ```field[row * cols + col].setFont(field[row * cols + col].getFont().deriveFont(Font.BOLD | Font.ITALIC));```

Ukloniti efekt **podebljano** i *ukošeno*: ```field[row * cols + col].setFont(field[row * cols + col].getFont().deriveFont(~Font.BOLD | ~Font.ITALIC));```

# Skaliranje za različite veličine ekrana

```java
Dimension screenSize = Toolkit.getDefaultToolkit().getScreenSize();
double baselineWidth = 1920;
double baselineHeight = 1080;
double width = screenSize.getWidth();
double height = screenSize.getHeight();
double widthScaling = width / baselineWidth;
double heightScaling = height / baselineHeight;
int space = (int) (15 * widthScaling);
int x = space;
int y = space;
int w = (int) (60 * widthScaling);
int h = (int) (60 * heightScaling);
int numberFontsize = (int) (24 * heightScaling);
int fontsize = (int) (16 * heightScaling);
// Primjer za jedan gumb
field[numCell].setBounds(x, y, w, h);
```

# [JOptionPane.showConfirmDialog ne podržava promjenu teksta opcija na hrvatski](https://stackoverflow.com/questions/32062761/change-button-text-in-joptionpane-showconfirmdialog)

Problem: Opcije Yes i No umjesto Da i Ne

Rješenje: ```JOptionPane.showOptionDialog``` može se podesiti da pruža iste funkcionalnosti i izgled kao ```JOptionPane.showConfirmDialog``` ako odaberemo ```JOptionPane.YES_NO_OPTION, JOptionPane.QUESTION_MESSAGE``` u parametrima stvaranja dijaloga, ali podržava i promjenu teksta opcija na bilo koju vrijednost, pa tako i na hrvatski tekst. 

Novi kod:
```java
dialogResult = JOptionPane.showOptionDialog (newFrame, "Želite li da se uključi pisanje bilješki?","Uključi bilješke",
				JOptionPane.YES_NO_OPTION,
				JOptionPane.QUESTION_MESSAGE,
				null,     //do not use a custom Icon
				optionsForDialog,  //the titles of buttons
				optionsForDialog[0]); //default button title
if(dialogResult == JOptionPane.YES_OPTION){
	mode = 1;
} else {
	mode = 0;
}
```

Stari kod:
```java
dialogResult = JOptionPane.showConfirmDialog (newFrame, "Želite li da se ukljuèi pisanje bilješki?","Ukljuèi bilješke",0);
if(dialogResult == JOptionPane.YES_OPTION){
	mode = 1;
} else {
	mode = 0;
}
```

# Postavljanje višestrukih granica gumbi za oznaku dijagonale i granice kutije 

Prazna granica emptyBorder stvara granicu određene debljine u boji pozadine da bismo pustili prazan prostor za simbol veće-manje na pozadinskoj slici gumba.

MatteBorder je granica određene debljine i definirane boje te je ispunjena u potpunosti. boxLimits predstavlja granicu kutija u bijeloj boji, a diagonalBorder granicu u magenta boji koja pobliže označava dijagonale. 

CompundBorder služi za kombiniranje više vrsta granica, jedne unutar drugih. Granica basicBorder kombinira boxLimits i emptyBorder, a na kraju tu granicu ponovno ugnježđujemo i spajamo s diagonalBorder ako je ćelija na dijagonali i ako je prikaz dijagonale uključen.

```java
MatteBorder boxLimits = BorderFactory.createMatteBorder(topBorder, leftBorder, bottomBorder, rightBorder, Color.WHITE);
Border emptyBorder = BorderFactory.createEmptyBorder(7 - topBorder, 7 - leftBorder, 7 - bottomBorder, 7 - rightBorder);
CompoundBorder basicBorder = new CompoundBorder(boxLimits, emptyBorder);
MatteBorder diagonalBorder = BorderFactory.createMatteBorder(3, 3, 3, 3, Color.MAGENTA);
if (!diagonalOn) {
	field[centerCell].setBorder(basicBorder);
} else {
	if (row == col || row + col + 1 == cols) {
		field[centerCell].setBorder(new CompoundBorder(basicBorder, diagonalBorder));
	} else {
		field[centerCell].setBorder(basicBorder);
	}
}
```

# Postavljanje kompleksnih granica gumbi za simbol veće-manje
Problem: Tekst se na granici može prikazati samo gore i dolje, a ne lijevo i desno, jer vertikalni tekst nije podržan na granici, pa ne bismo uvijek mogli simbol veće-manje prikazati tekstom. Druge vrste granica ne prikazuju odnos ćelija dovoljno jasno. 

Rješenje: Umjesto granica, koristiti pozadinsku sliku. Paziti da se tekst centrira vertikalno i horizontalno, jer će inače biti pored slike, a ne preko nje. Pripaziti da se slika i skalira prilikom stvaranja, da bi pokrila cjelokupnu pozadinu gumba. Stvorili smo 16 slika pozadine za svaku od dvije moguće vrijednosti na svakoj od četiri stranice (simbol ili bez simbola). Postupak se ponavlja za svaku boju pozadine. 

```java
String path = "src/images/" + colorButton + "/arrow" + String.valueOf(leftBorderRelationship) + String.valueOf(rightBorderRelationship) + String.valueOf(topBorderRelationship) + String.valueOf(bottomBorderRelationship) + ".png";
ImageIcon imageIcon = new ImageIcon(new ImageIcon(path).getImage().getScaledInstance(field[centerCell].getWidth(), field[centerCell].getHeight(), Image.SCALE_DEFAULT));
field[centerCell].setIcon(imageIcon);
field[centerCell].setDisabledIcon(imageIcon);
field[centerCell].setHorizontalTextPosition(JButton.CENTER);
field[centerCell].setVerticalTextPosition(JButton.CENTER);
```

# Dodavanje elementa ButtonGroup koji sadrži elemente JRadioButton
```java
JRadioButton beginner = new JRadioButton("Početnička (avg. 4000, 3600-4500)");
beginner.setFont(new Font("Arial", Font.PLAIN, fontsize));
beginner.setBounds(x + w + 2 * h + space, y, widthDifficulty, h);
beginner.addActionListener(new ActionListener(){  
public void actionPerformed(ActionEvent e) {  
		try {
			if (checkBoxes()) {
				mini.setText("3600");
				maksi.setText("4500");
			}
		} catch (Exception e1) {

		}
	}  
});
frame.add(beginner);
y += h / 2 + space;
JRadioButton easy = new JRadioButton("Lagano (avg. 4900, 4300-5500)");
easy.setFont(new Font("Arial", Font.PLAIN, fontsize));
easy.setBounds(x + w + 2 * h + space, y, widthDifficulty, h);
easy.addActionListener(new ActionListener(){  
	public void actionPerformed(ActionEvent e) {  
			try {
				if (checkBoxes()) {
					mini.setText("4300");
					maksi.setText("5500");
				}
			} catch (Exception e1) {

			}
		}  
	});
frame.add(easy);
y += h / 2 + space;
JRadioButton medium = new JRadioButton("Srednje (avg. 6000, 5300-6900)");
medium.setFont(new Font("Arial", Font.PLAIN, fontsize));
medium.setBounds(x + w + 2 * h + space, y, widthDifficulty, h);
medium.addActionListener(new ActionListener(){  
	public void actionPerformed(ActionEvent e) {  
			try {
				if (checkBoxes()) {
					mini.setText("5300");
					maksi.setText("6900");
				}
			} catch (Exception e1) {

			}
		}  
	});
frame.add(medium);
y += h / 2 + space;
JRadioButton tricky = new JRadioButton("Zahtjevno (avg. 7600, 6500-9300)");
tricky.setFont(new Font("Arial", Font.PLAIN, fontsize));
tricky.setBounds(x + w + 2 * h + space, y, widthDifficulty, h);
tricky.addActionListener(new ActionListener(){  
	public void actionPerformed(ActionEvent e) {  
			try {
				if (checkBoxes()) {
					mini.setText("6500");
					maksi.setText("9300");
				}
			} catch (Exception e1) {

			}
		}  
	});
frame.add(tricky);
y += h / 2 + space;
JRadioButton fiendish = new JRadioButton("Izazovno (avg. 10000, 8300-14000)");
fiendish.setFont(new Font("Arial", Font.PLAIN, fontsize));
fiendish.setBounds(x + w + 2 * h + space, y, widthDifficulty, h);
fiendish.addActionListener(new ActionListener(){  
	public void actionPerformed(ActionEvent e) {  
			try {
				if (checkBoxes()) {
					mini.setText("8300");
					maksi.setText("14000");
				}
			} catch (Exception e1) {

			}
		}  
	});
frame.add(fiendish);
y += h / 2 + space;
JRadioButton diabolical = new JRadioButton("Pakleno (avg. 18000, 11000-25000)");
diabolical.setFont(new Font("Arial", Font.PLAIN, fontsize));
diabolical.setBounds(x + w + 2 * h + space, y, widthDifficulty, h);
diabolical.addActionListener(new ActionListener(){  
	public void actionPerformed(ActionEvent e) {  
			try {
				if (checkBoxes()) {
					mini.setText("11000");
					maksi.setText("25000");
				}
			} catch (Exception e1) {

			}
		}  
	});
frame.add(diabolical);
ButtonGroup group = new ButtonGroup();
group.add(beginner);
group.add(easy);
group.add(medium);
group.add(tricky);
group.add(fiendish);
group.add(diabolical);
```

# [Promjena pozadine JTextField gdje je onemogućen unos](https://stackoverflow.com/questions/26255534/how-to-change-the-non-editable-foreground-for-jtextfield)

UIManager ima popis zadanih vrijednosti koje se mogu mjenjati.

```java
UIManager.put("TextField.inactiveBackground", new ColorUIResource(Color.WHITE));
```

# [Reagiranje na promjenu teksta u JTextField](https://stackoverflow.com/questions/3953208/value-change-listener-to-jtextfield)

Moramo slušati promjene na dokumentu, a ne stisak na područje, jer je moguće da radimo copy paste.

```java
row.getDocument().addDocumentListener(new DocumentListener() {
		public void changedUpdate(DocumentEvent e) {
		SwingUtilities.invokeLater(matchRowsAndCols);
		}
		public void removeUpdate(DocumentEvent e) {
		SwingUtilities.invokeLater(matchRowsAndCols);
		}
		public void insertUpdate(DocumentEvent e) {
		SwingUtilities.invokeLater(matchRowsAndCols);
		}
		Runnable matchRowsAndCols = new Runnable() {public void run() {
		if (Integer.parseInt(row.getText()) < 4) {
			InformationBox.infoBox("Najmanji broj redova u zagonetki je 4.", "Stvaranje zagonetke");
			row.setText("4");
			col.setText("4");
			xLimVal.setText("2");
			yLimVal.setText("2");
			return;
		}
		col.setText(row.getText());
		if (Integer.parseInt(row.getText()) % Integer.parseInt(xLimVal.getText()) != 0) {
			InformationBox.infoBox("Broj redaka mreže mora biti djeljiv brojem redaka kutije.", "Stvaranje zagonetke");
			int xLimitNew = 1;
			for (int xLimitPossible = 2; xLimitPossible <= Integer.parseInt(row.getText()); xLimitPossible++) {
				double differenceCurrent = Math.abs(Math.sqrt(Integer.parseInt(row.getText())) - xLimitNew);
				double differenceNew = Math.abs(Math.sqrt(Integer.parseInt(row.getText())) - xLimitPossible);
				if (Integer.parseInt(row.getText()) % xLimitPossible == 0 && differenceCurrent > differenceNew) {
					xLimitNew = xLimitPossible;
				}
			}
			xLimVal.setText(String.valueOf(xLimitNew));
			return;
		}
		yLimVal.setText(String.valueOf(Integer.parseInt(row.getText()) / Integer.parseInt(xLimVal.getText())));
		}};
});
```

# [Iznimka 'Attempt to mutate notification'](https://stackoverflow.com/questions/15206586/getting-attempt-to-mutate-notification-exception")

Problem je što pokušavamo izmjeniti polje za tekst dok još traje prethodna izmjena i ono je zaključano (engl. *lock*). 
Rješenje je odgoditi izvršavanje. 

```java
private void highlight() {

    Runnable doHighlight = new Runnable() {
        @Override
        public void run() {
            // your highlight code
        }
    };       
    SwingUtilities.invokeLater(doHighlight);
}
```