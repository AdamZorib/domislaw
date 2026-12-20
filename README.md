# Domisław. Między szkołą a stacją

Pierwsze wydanie kroniki Domisławia w gminie Czarne, 20 grudnia 2026 r. Wersja dla GitHub Pages w serii kronik Adama Birosza. Przyjęta nazwa repozytorium to `adamzorib/domislaw`. Wszystkie ścieżki wewnętrzne są względne. Strona działa także pod innym adresem.

## Publikacja z Claude Code

Rozpakuj ZIP obok katalogu roboczego repozytorium. W Claude Code możesz użyć poniższego polecenia.

> Wgraj kronikę z folderu Domislaw-Kronika-2026-12-20 do repozytorium adamzorib/domislaw. Sprawdź remote, stan lokalnych zmian i ustawienia GitHub Pages. Jeśli repozytorium jeszcze nie istnieje, przygotuj je jako oddzielny projekt dla Domisławia. Skopiuj zawartość wydania do katalogu publikacji, tak aby index.html i opowiesc.html leżały w jego głównym poziomie. Uwzględnij katalogi assets i narzedzia oraz ukryty plik .nojekyll. Zachowaj moje wcześniejsze zmiany i ewentualny plik CNAME. Nie zmieniaj pozostałych kronik. Sprawdź różnice i uruchom python3 -B narzedzia/sprawdz.py. Po pomyślnym teście zapisz zmiany, wypchnij je na właściwą gałąź i sprawdź po wdrożeniu stronę główną, opowiesc.html, mapę, skany i odsyłacze.

Przewidywany adres po publikacji to [adamzorib.github.io/domislaw/](https://adamzorib.github.io/domislaw/). Ten pakiet powstał lokalnie. Nie wykonano publikacji.

## Jak obejrzeć wydanie

Rozpakuj cały folder i otwórz `index.html`. Strona nie potrzebuje instalowania zależności, kompilacji ani serwera. Opcjonalny podgląd po HTTP uruchomisz z katalogu wydania poleceniem `python3 -m http.server 8000`. Wejdź na [lokalną stronę](http://localhost:8000/). Łącze internetowe przyda się do odwiedzania bibliotek cyfrowych i sąsiednich kronik.

- `index.html` zawiera sześć części, 28 dat, indeks osób i nazw, wskazówki genealogiczne, siedem sygnatur archiwalnych oraz skrót w języku niemieckim. Wyszukiwanie otworzysz lupą lub skrótem Ctrl+K albo ⌘K.
- `opowiesc.html` ma prolog, 25 rozdziałów i epilog. Około 6300 słów tekstu głównego daje 30–35 minut cichej lektury w tempie 180–210 słów na minutę. Wydanie tekstowe bez nagrania. Przypisy prowadzą do odpowiednich źródeł na stronie głównej.
- `style.css`, `script.js` i katalog `assets` zawierają wygląd i funkcje strony, miejscowe kopie 31 reprodukcji oraz wycinek na okładkę, fonty i pliki licencyjne. W wielu miejscach ten sam plik obrazu służy do zbliżenia i do wyświetlenia całej strony druku.
- `Kronika.md` oraz `Zrodla.csv` są kopiami redakcyjnymi utworzonymi z głównej strony. W zestawieniu 53 pozycji są 25 wpisów w grupie niemieckiej, 25 w polskiej oraz 3 opisy archiwalne. Liczba obejmuje także różne części tej samej publikacji. CSV jest zapisany w UTF-8 z separatorem średnikowym.
- `narzedzia/eksport.py` odtwarza obie kopie po zmianach w `index.html`. `narzedzia/sprawdz.py` kontroluje m.in. pliki, kotwice, przypisy, kolejność ilustracji, spis rozdziałów i zgodność kopii. Oba skrypty korzystają ze standardowej biblioteki Pythona 3. Testy lokalne nie sprawdzają odpowiedzi zewnętrznych serwisów.

## Po zmianach redakcyjnych

Zmieniaj tekst główny w `index.html` i tekst opowieści w `opowiesc.html`. Po zmianie numeracji przypisów zachowaj zgodność liczb na obu stronach i stabilne identyfikatory źródeł. Uruchom w katalogu wydania kolejno

```bash
python3 -B narzedzia/eksport.py
python3 -B narzedzia/sprawdz.py
```

## Wskazówki do dalszej kwerendy

1. **Stacja.** Porównaj ogłoszenia z 2 IX 1897 i 6 II 1900 z rozkładem od 1 X 1899. Oddzielnie traktuj otwarcie linii w 1878, daty 1890 i 1 XII 1897 podawane dla stacji oraz przedział 1890–1918 dla ręcznie popychanych wózków. Bez planu kolejki pozostawiono na mapie cztery punkty bez domniemanej linii toru.
2. **Nazwiska.** Domslau w indeksie katastru 1772/73. Film 6039, s. 116 i film 6041, s. 31. Sprawdź oryginały przed połączeniem osób o zbliżonych nazwiskach. W spisie z 1925 r. warto zbadać różnicę między 122 a 387 mieszkańcami.
3. **Szkoła i majątek.** W indeksie są sygnatury z Piły. Znane są tytuły i daty teczek, a zawartość wymaga kwerendy. Do ustalenia pozostają nazwiska powojennych nauczycieli, pierwsze roczniki, zamknięcie szkoły oraz miejsce przechowywania kroniki szkolnej.
4. **Wojna i powojenne rodziny.** Dane o jeńcach pochodzą z opracowania gminy. Wciąż przydałyby się listy imienne, niemiecka relacja z samego Domisławia i wspomnienia polskich osadników. Pamiętnik Klementyny Dominas opisuje sąsiedztwo. Numer „Gryfa” z marca 1988, s. 24–25, podaje, dokąd przyjechała i gdzie planowała zorganizować szkołę.
5. **Powojenne fotografie.** W gazetach z 3 XII 1991, 17 IX 1996 i 1 III 2002 są materiały o kaplicy, pałacu i planowanym cmentarzu. Strona odsyła do numerów prasowych. Nie przeniesiono współczesnych fotografii z gazet do repozytorium.

Opisy druków i map są przy poszczególnych reprodukcjach i w bibliografii. Ilustracja otwierająca stronę (stacja z pociągiem) powstała z pomocą AI i jest wyobrażeniem. Dawny arkusz Ruthenberg ze zbiorów Leibniz-Institut für Länderkunde w Lipsku jest przy mapie z punktami. Schemat okolicy i numerowane punkty służą orientacji. Nie wyznaczają współczesnych granic nieruchomości.
