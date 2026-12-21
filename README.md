# Domisław. Między szkołą a stacją

Trzecie wydanie kroniki Domisławia w gminie Czarne, 21 grudnia 2026 r. Wersja dla GitHub Pages w serii kronik Adama Birosza. Przyjęta nazwa repozytorium to `adamzorib/domislaw`. Wszystkie ścieżki wewnętrzne są względne. Strona działa także pod innym adresem.

## Publikacja z Claude Code

Rozpakuj ZIP obok katalogu roboczego repozytorium. W Claude Code możesz użyć poniższego polecenia.

> Wgraj kronikę z folderu domislaw do repozytorium adamzorib/domislaw. Sprawdź remote, stan lokalnych zmian i ustawienia GitHub Pages. Jeśli repozytorium jeszcze nie istnieje, przygotuj je jako oddzielny projekt dla Domisławia. Skopiuj zawartość wydania do katalogu publikacji, tak aby index.html i opowiesc.html leżały w jego głównym poziomie. Uwzględnij katalogi assets i narzedzia oraz ukryty plik .nojekyll. Zachowaj moje wcześniejsze zmiany i ewentualny plik CNAME. Nie zmieniaj pozostałych kronik. Sprawdź różnice i uruchom python3 -B narzedzia/sprawdz.py. Po pomyślnym teście zapisz zmiany, wypchnij je na właściwą gałąź i sprawdź po wdrożeniu stronę główną, opowiesc.html, mapę, skany i odsyłacze.

Przewidywany adres po publikacji to [adamzorib.github.io/domislaw/](https://adamzorib.github.io/domislaw/). Ten pakiet powstał lokalnie. Nie wykonano publikacji.

## Jak obejrzeć wydanie

Rozpakuj cały folder i otwórz `index.html`. Strona nie potrzebuje instalowania zależności, kompilacji ani serwera. Opcjonalny podgląd po HTTP uruchomisz z katalogu wydania poleceniem `python3 -m http.server 8000`. Wejdź na [lokalną stronę](http://localhost:8000/). Łącze internetowe przyda się do odwiedzania bibliotek cyfrowych i sąsiednich kronik.

- `index.html` zawiera sześć części, 66 dat, indeks osób i nazw, wskazówki genealogiczne, siedem sygnatur archiwalnych oraz skrót w języku niemieckim. Wyszukiwanie otworzysz lupą lub skrótem Ctrl+K albo ⌘K.
- `opowiesc.html` ma prolog, 28 rozdziałów i epilog. Około 7300 słów tekstu głównego daje 37 min cichej lektury w tempie 200 słów na minutę. Wydanie tekstowe bez nagrania. Przypisy prowadzą do odpowiednich źródeł na stronie głównej.
- `style.css`, `script.js` i katalog `assets` zawierają wygląd i funkcje strony, miejscowe kopie 42 reprodukcji oraz wycinek na okładkę, fonty i pliki licencyjne. W wielu miejscach ten sam plik obrazu służy do zbliżenia i do wyświetlenia całej strony druku.
- `Kronika.md` oraz `Zrodla.csv` są kopiami redakcyjnymi utworzonymi z głównej strony. Liczba pozycji w zestawieniu wynosi 91. Liczba obejmuje także różne części tej samej publikacji. CSV jest zapisany w UTF-8 z separatorem średnikowym.
- `narzedzia/eksport.py` odtwarza obie kopie po zmianach w `index.html`. `narzedzia/sprawdz.py` kontroluje m.in. pliki, kotwice, przypisy, kolejność ilustracji, spis rozdziałów i zgodność kopii. Oba skrypty korzystają ze standardowej biblioteki Pythona 3. Testy lokalne nie sprawdzają odpowiedzi zewnętrznych serwisów.

## Po zmianach redakcyjnych

Zmieniaj tekst główny w `index.html` i tekst opowieści w `opowiesc.html`. Po zmianie numeracji przypisów zachowaj zgodność liczb na obu stronach i stabilne identyfikatory źródeł. Uruchom w katalogu wydania kolejno

```bash
python3 -B narzedzia/eksport.py
python3 -B narzedzia/sprawdz.py
```

## Wskazówki do dalszej kwerendy

1. **Stacja.** Otwarcie przystanku rozstrzyga prasa z 1897 r. Ładunki wagonowe od 1 XII, drobnica i zwierzęta od 15 XII, podróżni od 1 I 1898. Rok 1890 z programu gminnego jest błędny. Nadal brakuje planu kolejki dla ręcznie popychanych wózków, dlatego na mapie są cztery punkty bez domniemanej linii toru.
2. **Nazwiska.** Domslau w indeksie katastru 1772/73. Film 6039, s. 116 i film 6041, s. 31. Sprawdź oryginały przed połączeniem osób o zbliżonych nazwiskach. W 1925 r. gmina wiejska miała 122 mieszkańców, a dobra 269. Wiersz dóbr (s. 20, nr 77) znamy z opracowania, warto obejrzeć skan.
3. **Szkoła i majątek.** W indeksie są sygnatury z Piły. Znane są tytuły i daty teczek, a zawartość wymaga kwerendy. Do ustalenia pozostają nazwiska powojennych nauczycieli, pierwsze roczniki, zamknięcie szkoły oraz miejsce przechowywania kroniki szkolnej.
4. **Wojna i powojenne rodziny.** Dane o jeńcach pochodzą z opracowania gminy. Wciąż przydałyby się listy imienne, niemiecka relacja z samego Domisławia i wspomnienia polskich osadników. Pamiętnik Klementyny Dominas opisuje sąsiedztwo. Numer „Gryfa” z marca 1988, s. 24–25, podaje, dokąd przyjechała i gdzie planowała zorganizować szkołę.
5. **Powojenne fotografie.** W gazetach z 3 XII 1991, 17 IX 1996 i 1 III 2002 są materiały o kaplicy, pałacu i planowanym cmentarzu. Strona odsyła do numerów prasowych. Nie przeniesiono współczesnych fotografii z gazet do repozytorium.

Opisy druków i map są przy poszczególnych reprodukcjach i w bibliografii. Ilustracja otwierająca stronę (stacja z pociągiem) powstała z pomocą AI i jest wyobrażeniem. Dawny arkusz Ruthenberg ze zbiorów Leibniz-Institut für Länderkunde w Lipsku jest przy mapie z punktami. Schemat okolicy i numerowane punkty służą orientacji. Nie wyznaczają współczesnych granic nieruchomości.

## Trzecie wydanie, 21 grudnia 2026 r.

Po sprawdzeniu kroniki ze źródłami poprawiono datę otwarcia przystanku, liczbę ludności z 1925 r., opis pożaru w PGR z 1967 r. i rozdział o telefonach. Dodano zamianę dóbr z 1425 r., dochody plebana z 1695 r., właścicieli majątku od Dörschlagów do Maxa Bernstena, agencję pocztową, osadników z 1928 r. i spór o rentę. Nowe źródła mają numery 70–91. Do wyjaśnienia pozostają podział dóbr z 1918 r. podany przez gminę, przejęcie majątku przez Landbank między 1903 a 1906 r. oraz obóz Landjahr z książki telefonicznej z 1942 r.

## Uzupełnienia z drugiego wydania

Nowe reprodukcje są fragmentami druków. Przypis pod każdą reprodukcją prowadzi do całego dokumentu. Przy relacjach osobistych podano autora i okoliczności powstania. Tropy archiwalne opisane w inwentarzach wymagają sprawdzenia w samych aktach.

- [Königliche Realschule und Königliches Progymnasium zu Dirschau, XXV. Jahresbericht](https://kpbc.umk.pl/Content/217556/PDF/dirschau_programm_1902_330_002.pdf#page=15)
- [„Wilhelmsburger Gemeindezeitung”, nr 27, 5 III 1901 r.](https://pdf.sub.uni-hamburg.de/kitodo/PPN1012344894_19010305.pdf#page=4)
- [Besitzwechsel, „Ostdeutsche Presse”, nr 136, 14 VI 1906 r.](https://kpbc.umk.pl/Content/276784/Publikacja-117884.pdf#page=3)
- [K.-D. Kreplin, Ost-Dok 3. Gemeindeseelenlisten und Ortspläne](https://www.pommerscher-greif.de/wp-content/uploads/2023/07/Gemeindeseelenlisten.pdf#page=49)
- [Nazwy miejscowe Polski, t. XV, hasło Sokole (2)](https://rcin.org.pl/ijp/Content/236243/Nazwy_15.pdf#page=37)
- [Klementyna Dominas, Czy warto było… (6), „Gryf” nr 7/1988](https://bibliotekacyfrowa.eu/Content/84/PDF/gryf8807_001.pdf#page=27)
- [Szczeciński Dziennik Wojewódzki z 5 VIII 1948 r., nr 13, poz. 103](https://jbc.bj.uj.edu.pl/Content/673456/0014_NDIGCZAS038538_106406120.pdf#page=17)
- [Uchwała WRN w Koszalinie nr 43/54 z 5 X 1954 r.](https://jbc.bj.uj.edu.pl/Content/674244/0018_NDIGCZAS038477_106109773.pdf#page=3)
- [Tadeusz Kubik, Gore!, „Głos Słupski”, 19 X 1967 r.](https://bibliotekacyfrowa.eu/Content/66946/PDF/72777.pdf#page=3)
- [„Głos Pomorza”, początek roku szkolnego 1986/87](https://bibliotekacyfrowa.eu/Content/6063/Image001.pdf#page=8)
- [„Głos Słupski”, nr 133 (1384), 10 VI 1996 r.](https://bibliotekacyfrowa.eu/Content/30510/29972-0001.pdf#page=16)
- [Prezydium Gromadzkiej Rady Narodowej w Sierpowie, 27/769/0](https://www.szukajwarchiwach.gov.pl/en/web/archiwum-panstwowe-w-koszalinie-oddzial-w-slupsku/zespoly?_ZespolyWeb_INSTANCE_zEpUTaJhvA5o_cur=8&_ZespolyWeb_INSTANCE_zEpUTaJhvA5o_delta=100&_ZespolyWeb_INSTANCE_zEpUTaJhvA5o_resetCur=false&p_p_id=ZespolyWeb_INSTANCE_zEpUTaJhvA5o&p_p_lifecycle=0&p_p_mode=view&p_p_state=normal)
- [Stefan Żurawski, „Słupskie Studia Historyczne” 2, 1993, s. 155–162](https://bazhum.muzhp.pl/media/texts/supskie-studia-historyczne/1993-tom-2/slupskie_studia_historyczne-r1993-t2-s155-162.pdf#page=3)
- [Szkoła będzie większa, „Głos Pomorza”, 25 VI 1987 r.](https://bibliotekacyfrowa.eu/Content/6290/Image001.pdf#page=8)
- [„Głos Pomorza”, wyniki Święta Ludowego w Sokolu, 1992](https://bibliotekacyfrowa.eu/Content/12243/5688-0001.pdf#page=6)
- [Padają jak muchy, „Głos Pomorza”, 11 V 1999 r.](https://bibliotekacyfrowa.eu/Content/13660/8207-0001.pdf#page=1)
