#WIZJA

__Techniki obiektowe i komponentowe  
Temat projektu: Aspektowy debugger  
Autorzy: Wojciech Czarny, Łukasz Szymański__  

Projekt zostanie wykonany w technologiach Java i AspectJ.  
Efektem końcowym będzie biblioteka, która dodana do innego projektu będzie ułatwiała programiście debugowanie programu.

## Funkcje biblioteki

Biblioteka dodana do projektu programu będzie umożliwiać zatrzymywanie jego działania w zdefiniowanych wcześniej przez użytkownika miejscach. Konfigurację działania biblioteki umożliwiać będzie prosty interfejs graficzny (GUI).

## Opis działania

Programista będzie miał możliwość dodania breakpointów dynamicznie (za pomocą GUI), podczas działania programu.

Dynamiczne breakpointy oparte będą o wcześniej zdefiniowane punkty cięć w AspectJ, które będzie można włączać lub wyłączać z poziomu GUI.

Gdy program zatrzyma działanie na jednym z breakpointów możliwe będzie wypisanie stanu parametrów powiązanych z obecnym punktem cięcia, a także zmiana wartości parametrów o typach: String, Integer, Long, Float, Double, int, long, float, double.

GUI będzie wyświetlało użytkownikowi zhierarchizowaną listę pakietów, klas i metod, które będzie można wybrać i ustawić na nich breakpoint. Będzie też możliwe ustawienie exclude breakpointu (zatrzymywanie programu przy każdym joinpoint z wyjątkiem tych uwzględnionych przez użytkownika). Biblioteka będzie umożliwiała użytkownikowi zastosowanie 2 trybów breakpointów: include i exclude. Dostępne będą następujące możliwości przejść między joinpointami: następny breakpoint (z uwzględnieniem trybu include i exclude), step into, step over, step out. 
Dodatkowo za pomocą Load-Time-Weaving użytkownik będzie mógł definiować dodatkowe punkty cięć.