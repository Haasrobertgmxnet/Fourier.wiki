# Fourier

## Beschreibung

Schnelle Fouriertransformation nach dem Algorithmus von Cooley und Tukey. Der Algorithmus ist beispielsweise in dem Buch von Hüttenhofer, Lesch und Peyerimhoff (1.) zu finden. Im wesentlichen wurden die Codeabschnitte von dort benutzt.

Das Projekt ist einfaches Übungsprojekt, um C++11/14 und Multithreading zu üben. Für die C++-Programmierung wurden die Bücher von R. Grimm (2.) und U. Breymann (3.) herangezogen. Z.T. wurde Code aus diesen Büchern benutzt.

Einschränkungen: 
1. Der Build läuft mit dem MS Visual C++-Compiler, aber möglicherweise nur dort. Im Quellcode wurden Templates innerhalb der Hauptklasse verwendet. Das handhaben die verschiedenen Compiler unterschiedlich. Eventuell funktioniert es auch mit Clang.
2. Das implementierte Multithreading funktioniert, jedoch wirkt sich das Management der Threads und der Arbeitspakete deutlich auf die Laufzeit aus. Mit anderen Worten: Die Single-Thread-Variante ist schneller.

Das Problem de Paketierung von Berechnungsaufgaben in einem binären Baum wurde hier jedoch (nicht zum ersten Mal) in C++11/14 gelöst und das Code-Skelett kann ggf. für komplexere Berechnungen mit Multithreading in binären Bäumen angepasst werden.

## Literatur

1. Hüttenhofer, Lesch, Peyerimhoff: Mathematik in Anwendung mit C++. Quelle & Meyer, 1994.
2. R. Grimm: C++ 11 für Programmierer. O'Reilly, 2014
3. U. Breymann: Der C++-Programmierer. Hanser, 2015