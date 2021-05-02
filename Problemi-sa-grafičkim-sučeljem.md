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