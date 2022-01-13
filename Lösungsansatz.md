Game of Life basiert auf einem zweidimensionalen zellulären Automaten. Dabei ist das „Spielfeld“ in Zeilen und Spalten unterteilt. Jedes Quadrat in diesem Gitter stellt eine Zelle dar. Eine Zelle kann zwei Zustände annehmen: tot oder lebendig. Jede Zelle hat auf dem Spielfeld genau acht Nachbarn. Diese beeinflussen den Zustand der Zelle in der darauffolgenden Generation. 
Um die Problemstellung zu lösen, musste ich mich erstmal mit den Regeln von Game of Life vertraut machen. Es gibt vier Grundregeln, welche die Entwicklung der Zelle definieren.

Diese lauten wie folgt:
1. Tote Zellen mit drei lebenden Nachbarn werden neu geboren.
2. Eine Zelle stirbt an Einsamkeit, wenn sie weniger als zwei lebende Nachbarn hat.
3. Eine lebende Zelle mit zwei oder drei lebenden Nachbarn, bleibt in der Folgegeneration am Leben.
4. Eine Zelle mit mehr als drei lebenden Nachbarn stirbt an Überbevölkerung.

Um mit Game of Life beginnen zu können, brauchte ich zuerst die grundlegenden Elemente. Um die Zellen möglichst simpel abbilden zu können, entschied ich mich dafür, dies mit einem char zu versuchen. Auch die Hoffnung, dass eine Bitmanipulation eine bessere Performance hervorrief als ganzzahligen Rechenoperationen, spielte in diese Entscheidung mit rein. Dabei nutze ich das erste der 8 Bits um den Status der Zelle abzubilden. Das zweite Bit nutze ich, um den Folgestatus der Zelle zu setzen. Das Spielfeld ergab sich dann aus einem zweidimensionalen Array der Zellen. 

Um den Status einer Zelle in der nachfolgenden Generation ermitteln zu können, mussten zuerst die Nachbarn der Zelle gezählt, und deren Status überprüft, werden. Um die Nachbarn zu zählen, ging ich von der Zelle aus jeweils einen Schritt in x- und y-Richtung, um die Koordinaten der dort liegenden Zellen zu ermitteln. Nachdem die Koordinaten einer Zelle ermittelt wurden, ging es in die Prüfung des Zustandes dieser Zelle über. In meiner ersten Version wurde in der Prüfmethode gecheckt, ob die Zelle sich innerhalb des Spielfeldes befand. Des Weiteren wurde der Zustand der Zelle überprüft und dementsprechend ein Wert zurückgegeben. Diese Routine wurde Zelle für Zelle durchgeführt.

Bei dieser ersten Routine fielen unglaublich viele Stack-Operationen an. Der Grund dafür war, dass jeder Nachbar einzeln überprüft wurde und die Grenzen des Arrays betrachten werden mussten. Ich erkannte ein gewisses Potenzial zur Verbesserung dieses Vorgangs. Daher überlegte ich mir eine optimierte Routine.

In der verbesserten Version der Routine fiel die Grenzüberprüfung gänzlich weg. Dadurch konnte der Zustand der Zellen bequem berechnet werden, ohne achtmal zwischen den Funktionen springen zu müssen. Das künstliche Wegfallen der Grenzen erreichte ich durch die Erweiterung des Arrays. Durch die zusätzlichen Spalten und Zeilen wurde ein „toter Rand“ geschaffen. Somit befinden sich alle Nachbarn sicher innerhalb des Spielfelds.

Im abschließenden Schritt wurde der Folgezustand der Zelle an zweiter Stelle des chars vermerkt und mithilfe von einer Bitshift-Operation übernommen.
