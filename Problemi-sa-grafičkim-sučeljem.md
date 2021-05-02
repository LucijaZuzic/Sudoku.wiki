# [JScrollPane (vertikalni i horizontalni scroll bar) se ne prikazuje na komponenti JTextArea bez layout managera](https://coderanch.com/t/619987/java/Scroll-Pane-showing-textArea-JFrame)

Razlog problema: Kada se ne koristi layout niti layout manager za JFrame ```java frame.setLayout(null)```, ne postoji JPanel koji ima definirane dimenzije. Bez definiranih dimenzija JPanela u pozadini, ne može se postići da je veličina elementa djeteta veća od roditelja, odnsono od pozadinskog JPanela, što je nužan uvjet za prikaz vertikalnog i horizontalnog scroll bar elementa. 

Rješenje: Umjesto da dodamo JTextArea kao dijete osnovnog JFrame elementa, moramo napraviti novi JPanel kojem ćemo dodati JTextArea kao komponentu dijete. Element JPanel može imati vlastiti layout manager, neovisno o JFrame elementu. Na tom JPanelu stvaramo JScrollPane, a ne na elementu JTextArea. Moramo osigurati da JTextArea ima veće dimenzije od JPanela da bi se prikazao vertikalni i horizontalni scroll bar. Onda na osnovni JFrame dodajemo JPanel kao komponentu dijete, čime je i JTextArea prikazan u osnovnom okviru. 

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