#WIZJA

__Techniki obiektowe i komponentowe  
Temat projektu: Aspektowy debugger  
Autorzy: Wojciech Czarny, Łukasz Szymański__  

Projekt zostanie wykonany w technologiach Java i AspectJ.  
Efektem końcowym będzie biblioteka, która dodana do innego projektu będzie ułatwianie programiście debugowanie programu.

## Funkcje biblioteki

Biblioteka będzie umożliwiać zatrzymywanie działania programu, w który zostanie wpleciona, w zdefiniowanych wcześniej przez użytkownika miejscach. Konfigurację działania biblioteki umożliwiać będzie prosty interfejs tekstowy (konsola).

## Opis działania

Programista będzie miał możliwość dodania breakpointów podczas pisania kodu (za pomocą odpowiedniej adnotacji), jak również dynamicznie (za pomocą konsoli), podczas działania programu.

Dynamiczne breakpointy oparte będą o wcześniej zdefiniowane punkty cięć w AspectJ, które będzie można włączać lub wyłączać z poziomu konsoli.

Gdy program zatrzyma działanie na jednym z breakpointów możliwe będzie wypisanie stanu zmiennych powiązanych z obecnym punktem cięcia, a także zmiana stanu.

W przypadku pracy z oprogramowaniem bez kodu źródłowego (zewnętrzne jary) nie będzie możliwe definiowanie breakpointów przy użyciu adnotacji. Możliwe za to będzie przeglądanie struktury klas obecnej w classpath, a także ich pól i metod przy użyciu refleksji.
