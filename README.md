# Karton i Paleta

Samodzielne narzędzie offline HTML + JavaScript, inspirowane układem PPWR.

## Uruchomienie

Otwórz `index.html` w nowoczesnej przeglądarce. Nie wymaga instalacji, serwera ani połączenia z Internetem.

## Zakres

1. **Master Case** - dobiera układ displayów w kartonie, podaje wymiary zewnętrzne i wewnętrzne, masę brutto oraz warianty porównawcze; pokazuje rzut 2D warstwy kartonu.
2. **Paleta i wizualizacja 2D** - wykorzystuje wynik Master Case, porównuje orientację podstawy, liczy pojemność, liczbę palet, ostatnią paletę i limity masy/wysokości; pokazuje rzut z góry oraz przekrój boczny.
3. **Przekaż do Packing List** - tworzy plik JSON z pozycją, liczbą sztuk w kartonie, masami oraz podziałem kartonów na palety.

Projekt jest automatycznie zapisywany w `localStorage` przeglądarki. Można go przenieść przez przyciski **Eksportuj projekt** i **Importuj projekt**.

## Przekazanie do Packing List

W kroku 1 uzupełnij pole **Sztuk w displayu**, oblicz karton i palety, a następnie w kroku 3 pobierz plik **JSON do Packing List**. W aplikacji Packing List użyj przycisku **Wczytaj z Generatora Karton i Paleta** w zakładce **Dokument**. Import utworzy pozycję, kartony i palety wraz z przypisaniem kartonów.
