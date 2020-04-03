# Fourier

Schnelle Fouriertransformation nach dem Algorithmus von Cooley und Tukey. Verwendete Quelle: Hüttenhofer, Lesch, Peyerimhoff: Mathematik in Anwendung mit C++. Verlag Quelle & Meyer, 1994.

Das Projekt ist einfaches Übungsprojekt, um C++11/14 und Multithreading zu üben.

Einschränkungen: 
1. Der Build läuft möglicherweise nur mit dem MS Visual C++-Compiler, evtl. noch mit Clang.
2. Das implementierte Multithreading funktioniert, jedoch wirkt sich das Management der Threads und der Arbeitspakete deutlich auf die Laufzeit aus. Mit anderen Worten: Die Single-Thread-Variante ist schneller.

Das Problem de Paketierung von Berechnungsaufgaben in einem binären Baum wurde hier jedoch (nicht zum ersten Mal) in C++11/14 gelöst und das Code-Skelett kann ggf. für komplexere Berechnungen mit Multithreading in binären Bäumen angepasst werden.