#WIZJA

__Techniki obiektowe i komponentowe  
Temat projektu: Aspektowy debugger  
Autorzy: Wojciech Czarny, Łukasz Szymański__  

Projekt zostanie wykonany w technologiach Java i AspectJ.  
Efektem końcowym będzie biblioteka, która dodana do innego projektu będzie ułatwianie programiście debugowanie programu.

## Funkcje biblioteki

Biblioteka będzie umożliwiać zatrzymywanie działania programu, w który zostanie wpleciona, w zdefiniowanych wcześniej przez użytkownika miejscach. Konfigurację działania biblioteki umożliwiać będzie prosty interfejs graficzny (GUI).

## Opis działania

Programista będzie miał możliwość dodania breakpointów dynamicznie (za pomocą GUI), podczas działania programu.

Dynamiczne breakpointy oparte będą o wcześniej zdefiniowane punkty cięć w AspectJ, które będzie można włączać lub wyłączać z poziomu GUI.

Gdy program zatrzyma działanie na jednym z breakpointów możliwe będzie wypisanie stanu zmiennych powiązanych z obecnym punktem cięcia, a także zmiana stanu.

W przypadku pracy z oprogramowaniem bez kodu źródłowego (zewnętrzne jary) możliwe będzie przeglądanie struktury klas obecnej w classpath, a także ich pól i metod przy użyciu refleksji.

GUI będzie wyświetlało użytkownikowi zhierarchizowaną listę pakietów klas, metod, które będzie można wybrać i ustawić na nich breakpoint. Będzie też możliwe ustawienie exclude breakpointu (zatrzymywanie programu przy każdym pointcut z wyjątkiem tych uwzględnionych przez użytkownika), jak również zmiana stanu parametrów metod przed ich wywołaniem.
