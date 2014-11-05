Die Methode  `onTouchEvent(MotionEvent event)` vom `GamePlayView` empfängt so zusagen die touch events.  **ACTION_UP** Event samt X und Y Koordinaten ist von Bedeutung und wird analysiert. Daraus ergibt sich die Laufrichtung des Pacmans. 
Beispiel: Logausgabe von ACTION_UP Event.
11-05 16:03:00.113    1919-1919/com.example.pac.pacman I/ME﹕ Action: ACTION_UP Location: 254.0 x 533.0
Die Interpretation der Koordinaten des touch events ist der Methode 
`public void go(float x_touched, float y_touched)`
implementiert.

