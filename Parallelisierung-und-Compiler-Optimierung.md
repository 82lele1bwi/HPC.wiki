### Parallelisierung mit OpenMP
Der Code wurde um die OpenMP Direktive `#pragma omp parallel for simd` erweitert. Diese wurde in der Funktion `naechsteGenerationFast()` vor den jeweiligen for-Schleifen zur Berechnung des Spielfelds gesetzt. Für die Parallelisierung standen 2 Kerne zur Verfügung. Nach dieser Maßnahme ergaben sich folgende Messreihen:

Messungen mit variierender Spielfeldgröße. Es wurden jeweils 1000 Generationen zur Berechnung angesetzt.

| **Spielfeldgröße:** | 100x100 | 250x250  | 500x500  | 1000x1000  |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| **Rechenzeit vor Parallelisierung:**  | 0,597402s | 3,313983s  | 12,44671s | 49,995279s |
| **Rechenzeit nach Parallelisierung:**  | 0,493723s | 3,034819s | 9,307383s | 35,184673s |

Durch die Parallelisierung mit OpenMP wurden also eine deutlich kürzere Rechenzeit gemessen. Vor allem bei einem großen Spielfeld machte sich der Unterschied bemerkbar.

Es wurde auch überprüft, ob ein Unterschied gemessen werden kann, wenn jeweils nur eine der beiden for-Schleifen parallelisiert wird. Das Ergebnis der Messung war, dass beide for-Schleifen parallelisiert werden sollten. Wenn nur eine der beiden Schleifen parallelisiert wurde, war die Rechenzeit genauso lang wie vor der Parallelisierung.

### Compiler-Optimierung mit -O3

Nach der Parallelisierung wurde zusätzlich eine Compiler-Optimierung mit -O3 vorgenommen. Die Unterschiede zwischen den Rechenzeiten **mit Optimierung und Parallelisierung** und **mit Optimierung und ohne Parallelisierung** wurden gemessen. Folgende Werte kamen dabei heraus:

| **Spielfeldgröße:** | 1000x1000 | 1000x1000  | 2500x2500  |
| ------------- | ------------- | ------------- | ------------- |
| **Generationen:** | 1000 | 500  | 500  |
| **Rechenzeit nur Optimierung:**  | 4,025391s | 8,479844s  | 24,003419s |
| **Rechenzeit Optimierung und Parallelisierung:**  | 2,319909s | 5,597098s | 15,283465s |

Die Compiler-Optimierung hat die Rechenzeiten also nochmals deutlich verbessert. 

Somit ist natürlich der Unterschied zwischen den beiden Maßnahmen zur Performancesteigerung und den ursprünglichen Messungen interessant. Wenn man beide Tabellen betrachtet fällt auf, dass bei einer Spielfeldgröße von 1000x1000 und einer Berechnung von 1000 Generationen eine massive Verbesserung der Rechenzeiten stattgefunden hat:

Spielfeldgröße: 1000x1000, Generationen: 1000

| **Rechenzeit vor Maßnahmen:** | 49,995279s |
| ------------- | ------------- |
| **Rechenzeit danach:**  | 2,319909s |
| **Differenz:**  | -47,67537s |

Die Performancesteigerung durch Parallelisierung und Compiler-Optimierung ist sehr deutlich und war daher ein voller Erfolg.