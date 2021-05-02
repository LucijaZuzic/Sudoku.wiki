Glavna klasa:
```java
boolean timerStopped = false; // Ako završimo rješavanje, ovo se pretvara u true
long startTime;
long elapsedTime;
JLabel timeLabel;

// ostatak koda

public void changeTime () {
	elapsedTime = (System.currentTimeMillis() - startTime) / 1000;
        String padded = String.format("%02d:%02d:%02d", elapsedTime / 3600, (elapsedTime % 3600) / 60, (elapsedTime % 3600) % 60);
        timeLabel.setText("Proteklo vrijeme: " + padded);
}

// ostatak koda
	
startTime = System.currentTimeMillis();
elapsedTime = 0L;
ScoreTask scoreTask = new ScoreTask();
scoreTask.setSudoku(this);
new Timer().scheduleAtFixedRate(scoreTask, 0, 1000);
```
Pomoćna klasa:

```java
import java.util.TimerTask;
public class ScoreTask extends TimerTask {
	SolveSudoku solveSudoku;
	public void setSudoku(SolveSudoku newSolveSudoku) {
		solveSudoku = newSolveSudoku;
	}
	@Override
	public void run() {
		// TODO Auto-generated method stub

		if (solveSudoku.timerStopped) {
			return;
		}
                solveSudoku.changeTime();
	}
}
```