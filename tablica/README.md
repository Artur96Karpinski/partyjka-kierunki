# Kierunek „Tablica”

Status: propozycja kierunku wizualnego, runda 2 (2026-12-02). Nie zmienia `docs/ux/design-system.md`; jeśli Artur go wybierze, tokeny wejdą tam osobnym PR-em.

Pliki: [`index.html`](index.html) (makieta, parametry `?screen=lobby|nick|game`, `?theme=light|dark`, `?chrome=0`, dodatkowo `?state=` z przełącznika makiety), [`preview.html`](preview.html) (12 ramek).

## 1. Idea

Lobby to **filcowa tablica z wtykanymi literkami**, taka jak menu nad ladą w barze mlecznym: „Pierogi ruskie ........ 9,50”. U nas zamiast cen są żywe liczby: „Warcaby ........ 4 stoły czekają”. Interfejs prowadzi typografia. Nie ma kart, kafelków, awatarów ani ikon tam, gdzie wystarczy słowo.

Metafora wyznacza układ i zachowanie, nie tylko wygląd:

| Element | Jak wynika z tablicy |
|---|---|
| Wybór gry | Nazwy gier to duże literki ułożone jedna pod drugą, z kropkowanym prowadnikiem do liczby (jak cena w menu): „Warcaby ······ 4 stoły”, a pod spodem „Czekają na rywala, gra teraz 18 osób.”. Liczby są czerwonymi literkami, tak jak w barze wyróżnia się ceny. Warcaby (jedyna grywalna gra) są domyślnie rozwinięte, więc ich stoły widać od razu pod wierszem. |
| Ulubione | „Na górę” przekłada wiersz na górę tablicy: wiersz przesuwa się (FLIP, 320 ms), a jego literki na chwilę „wychodzą z rowka” i wsuwają się z powrotem (22 ms odstępu między literami). Ulubione rosną do rozmiaru „dania dnia”. Pod nimi jest pusty rowek, który oddziela je od reszty listy. To jedna lista, nie osobna zakładka. |
| „Wkrótce” | Wiersz jeszcze nie ułożony, ale czytelny: literki stoją wyraźnie krzywiej niż w gotowych wierszach, a ostatnia jest jeszcze niewciśnięta (przechylona i obniżona). Nazwa zawsze daje się przeczytać. Czytnik ekranu słyszy „Szachy, wkrótce”. |
| Stoły | Pod-pozycje gry, jak warianty pierogów pod jednym daniem: nick ........ tempo, a pod spodem zdanie z perspektywy gracza: „Grasz czarnymi, czeka 2 min” i czerwone „siadam”. Cały wiersz to jeden cel dotyku. |
| Założenie stołu | Dopisujesz linijkę do tablicy, układając zdanie: „Gram **5+3** i biorę **co wypadnie**”. Każde słowo w zdaniu to grupa radio. Domyślne wartości są już wybrane, więc wystarczy jedno stuknięcie („Dopisz na tablicę”). |
| Nick | Na telefonie arkusz dolny z polem pisanym literkami tablicy. Na desktopie mała tabliczka zawieszona pod nickiem, bez zaciemniania tablicy. |
| Partia | Plansza dominuje. Tura i zegary to literki: linia gracza, który ma ruch, mówi wielkim napisem („Twój ruch” / „Ruch przeciwnika”), a jego zegar jest duży, czerwony i podkreślony. Linia drugiego gracza jest cicha. |
| Wynik | Na środek planszy zawieszamy pasek tablicy z napisem „Wygrana” i powodem. Plansza zostaje widoczna nad i pod paskiem. |
| Ciemny motyw | Nie inwersja: to ta sama tablica wieczorem. Filc jest butelkowozielony, literki kremowe jak plastik, a z góry pada ciepłe światło lampy nad ladą (gradient radialny u góry ekranu). Rama ciemnieje. |

Maskotka: czajka narysowana w SVG (czubek z dwóch piór, czarny śliniaczek, biała twarz z pręgą, opalizujący zielono-fioletowy grzbiet, rdzawe podogonie, różowe nogi). Siedzi na ramie tablicy przy nazwie marki i zagląda w pusty stan, czyli dosłownie kibicuje.

## 2. Plan tokenów

### Kolory

| Token | Jasny | Ciemny | Rola |
|---|---|---|---|
| `--felt` | `#D2E0D4` seledynowy filc | `#18342B` butelkowa zieleń | tło tablicy |
| `--panel` | `#E2ECE3` | `#1F4236` | wpuszczona część tablicy (panel stołów na desktopie), arkusze |
| `--ink` | `#1E2B25` | `#F1ECDC` | literki |
| `--muted` | `#4B5D54` | `#AFC2B6` | tekst pomocniczy, prowadniki |
| `--red` | `#A8301F` | `#FF8E78` | czerwone literki: liczby, aktywny zegar, błędy walidacji, „Poddaj się” |
| `--wood` | `#7A5A3C` | `#4A3524` | rama tablicy, ramka planszy, górna krawędź arkuszy |
| `--focus` | `#1546C0` | `#FFD24A` | pierścień fokusu (3 px, odsunięty 2 px) |

Plansza (wspólna dla obu motywów): pola jasne `#EDE6D3`, pola grywalne **musztardowy filc** `#8C6A2E` z rowkami, bierki: kremowy plastik `#F4EFE2` i grafit `#232523` z wytłoczonym pierścieniem. Damka ma literę **D** i podwójny brzeg (kształt, nie kolor).

Kontrasty policzone ręcznie wzorem WCAG 2.x (do potwierdzenia skryptem `docs/ux/scripts/contrast.mjs` przed wejściem do design systemu):

| Para | Jasny | Ciemny | Wymóg |
|---|---|---|---|
| `--ink` / `--felt` | 10,8:1 | 11,7:1 | 4,5 |
| `--muted` / `--felt` | 5,1:1 | 7,2:1 | 4,5 |
| `--red` / `--felt` · / `--panel` | 4,9:1 · 5,6:1 | 6,0:1 · 5,0:1 | 4,5 |
| `--focus` / `--felt` | 5,8:1 | 9,3:1 | 3 |
| kremowa bierka / pole grywalne | 4,3:1 | | 3 |
| grafitowa bierka / pole grywalne | 3,1:1 | | 3 |
| pole jasne / pole grywalne | 4,0:1 | | 3 |
| białe współrzędne / pole grywalne | 4,98:1 | | 4,5 |
| ostatni ruch: bierka kremowa · grafitowa · biała ramka | 3,3 · 4,1 · 3,8:1 | | 3 |
| kropka podpowiedzi / pole grywalne | 4,5:1 | | 3 |

Uwaga: `--red` pełni dwie role (wyróżnienie i błąd). Błąd nigdy nie opiera się na samym kolorze: ma tekst i grubszą (5 px) linię pola.

### Typografia

- **Big Shoulders Display** 600/800 (Google Fonts, latin-ext): literki tablicy. Wąski, szyldowy krój z charakterem, mieści „Chińczyk” w 46 px na 360 px. Używany do nazw gier, nicków, tempa, zegarów, napisów tury i przycisków. Każda litera w napisach-bohaterach jest osobnym elementem, lekko przekrzywionym (±1,35°, ±0,6 px), deterministycznie, więc zrzuty są stabilne.
- **Atkinson Hyperlegible** 400/700: cały tekst pomocniczy, opisy, komunikaty. Krój projektowany pod czytelność dla słabowidzących, co pasuje do drobnych komunikatów.
- Skala (telefon / desktop): nazwa gry 34 / 46 px, gra ulubiona lub dostępna 46 / 68 px, nick przy stole 25 / 38, tempo 27 / 40, napis tury 31 / 52, zegar aktywny 46 / 88, zegar nieaktywny 30 / 46, tekst 15–16 / 16–17 px.
- Cyfry zegara stoją w komórkach o stałej szerokości (0,56 em), więc są tabularne niezależnie od kroju i nie skaczą.
- Sentence case wszędzie, żadnych wersalików, żadnych etykiet nad treścią.

### Układ i rytm

Filc ma rowki co 9 px; wysokości wierszy są wielokrotnościami tego rytmu tam, gdzie się da. Na telefonie wszystko jest wyrównane do lewej (jak tablica), prowadniki wypełniają przestrzeń do prawej krawędzi.

## 3. Szkice ASCII

### Lobby, 360×740

```
╔══════════════════════════════════╗ ← rama (6 px)
║ (czajka) Partyjka      grasz jako║
║                       Gość-1907̲  ║
║                                  ║
║ Warcaby ············ 4 stoły odepnij ← ulubiona + dostępna, 46 px
║ Czekają na rywala, gra teraz 18 osób.

║ ┃ Mundek-77 ··············· 5+3   ║ ← stoły jako pod-pozycje
║ ┃ Grasz białymi, dopiero co siadam║
║ ┃ Grażka ·················· 3+2   ║
║ ┃ Kolor losowy, czeka minutę siadam
║ ┃ Tadek-z-Bałut ··········· 5+3   ║
║ ┃ ...                             ║
║ Kośc\i ·········· wkrótce  odepnij║ ← ulubiona, ostatnia literka niewciśnięta
║                                   ║ ← pusty rowek
║ Szach\y ········· wkrótce  na górę║
║ Chińczy\k ······· wkrótce  na górę║
║ ...                               ║
╟───────────────────────────────────╢
║ [        Dopisz stół            ] ║ ← dok w strefie kciuka
╚═══════════════════════════════════╝
```

### Lobby, 1280×800

```
╔════════════════════════════════════════════════════════════════════════╗
║ (czajka) Partyjka                                   grasz jako Gość-1907 ║
║                                                                          ║
║ Warcaby ············ 4 stoły   odepnij ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ ║
║▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ Czekają na rywala, najnowsze u góry:▓║
║ Czekają na rywala, gra teraz 18 osób. Mundek-77 ······················ 5+3 ▓║
║ Kośc\i ·········· wkrótce   odepnij ▓ Grasz białymi, dopiero co    siadam ▓║
║                                     ▓ Grażka ························· 3+2 ▓║
║ Szach\y ········· wkrótce   na górę ▓ ...                                 ▓║
║ Chińczy\k ······· wkrótce   na górę ▓ ─────────────────────────────────── ▓║
║ Tysią\c ········· wkrótce   na górę ▓ Albo dopisz swój stół:              ▓║
║ Maka\o ·········· wkrótce   na górę ▓ Gram 3+2 5̲+̲3̲ 10+5                   ▓║
║ Młyne\k ········· wkrótce   na górę ▓ i biorę białe czarne c̲o̲ ̲w̲y̲p̲a̲d̲n̲i̲e̲    ▓║
║ Teraz w lokalu 214 osób.    English ▓ [ Dopisz na tablicę ]               ▓║
╚══════════════════════════════════════════════════════════════════════════╝
 ▓ = jaśniejsza, wpuszczona część tablicy; wiersz otwartej gry przechodzi
     w nią bez przerwy, jak zakładka, więc widać, czyje to stoły.
```

Dwie nierówne części (5 : 6), nie trzy kolumny. Prawa nie jest „panelem online”: to dalszy ciąg wybranej pozycji menu. Liczba osób w lokalu to jedno zdanie w stopce tablicy.

### Partia, 360×740

```
┌──────────────────────────────────┐
│ Opuść stół           Warcaby, 5+3│ 44
│ Tadek-z-Bałut                4:12│ 66  ← cicha linia przeciwnika
│ czarne, 11 bierek                │
│┌────────────────────────────────┐│
││                                ││
││        plansza 360×360         ││ pole 45 px
││                                ││
│└────────────────────────────────┘│
│ Twój ruch                   3:57 │ 66  ← głośna linia, zegar czerwony
│ Gość-1907 (ty), białe…      ‾‾‾‾ │      i podkreślony
│ Przeciwnik: e7–f6    Zapis partii│ 44  ← linijka z ostatnim ruchem
├──────────────────────────────────┤
│ Zaproponuj remis       Poddaj się│ 64  ← strefa kciuka
└──────────────────────────────────┘
```

Potwierdzenia i propozycje nie otwierają okien na planszy: linijka ruchu zamienia się w pytanie („Poddać tę partię? Przegrasz od razu.”), a pasek akcji w odpowiedzi („Gram dalej” / „Poddaję się”). Wysokość się nie zmienia, więc plansza nie skacze.

### Partia, 1280×800 (i telefon w poziomie)

```
╔═════════════════════════════════════════════════════════════════╗
║  ┌──────────────────────────────┐   Opuść stół   Warcaby, 5+3   ║
║  │                              │   Tadek-z-Bałut               ║
║  │                              │   czarne, 11 bierek           ║
║  │                              │   4:12                        ║
║  │      plansza 704×704         │   Przeciwnik: e7–f6           ║
║  │                              │   1.  e3–f4   b6–a5           ║
║  │                              │   2.  f4–g5   h6×f4  (zapis)  ║
║  │                              │   …                           ║
║  │                              │   Twój ruch                   ║
║  │                              │   Gość-1907 (ty), białe       ║
║  │                              │   3:57  (88 px, czerwony)     ║
║  └──────────────────────────────┘   Zaproponuj remis  Poddaj się║
╚═════════════════════════════════════════════════════════════════╝
```

Telefon w poziomie (844×390): ten sam układ, plansza ma wysokość ekranu (≈ 366 px), kolumna boczna ≈ 420 px, linia gracza w jednym wierszu (napis + zegar), zapis partii przewija się w środku kolumny. Tablet w pionie (768 px): układ telefonu w pionie, plansza ≈ 740 px.

## 4. Stany pokazane w makiecie

Przełącznik „Makieta” po lewej (ukryty przy `?chrome=0`):

- Lobby: są stoły; pusto (czajka zagląda: „Pusto przy warcabach.”); mój stół czeka (wiersz „Twój stół” na górze z „Anuluj”, dok mówi „Twój stół już wisi na tablicy.”, AC-9).
- Nick (`?screen=nick`): pole otwarte z wartością „Pestka 92”, żeby od razu było widać walidację („Bez spacji. Połącz słowa znakiem _ albo -.”). Walidacja działa na żywo: za krótki, za długi, niedozwolony znak (nazywa ten znak), zablokowany nick (w makiecie: `idiota`, `admin`, `moderator`). Nicki nie są unikalne, więc komunikatu „zajęty” nie ma (AC-4, D13).
- Partia: twój ruch z zaznaczonym pionem g3 i dwiema podpowiedziami, ruch przeciwnika, mało czasu (zegar na czerwonym pasku, format `0:08.4`, słowa „mało czasu”), przeciwnik rozłączony (odliczanie w linii przeciwnika), propozycja remisu, potwierdzenie poddania, wygrana. Stuknięcie pionu i podpowiedzi naprawdę wykonuje ruch (makieta zna tylko proste ruchy do przodu).

Nie ma w makiecie, a trzeba zaprojektować w dokumencie UX funkcji: ekran oczekiwania po dopisaniu stołu (AC-13), „Anuluj partię” przed pierwszym ruchem (AC-32, ta sama pozycja co „Poddaj się”), baner ponownego łączenia, „Partia otwarta w innym miejscu”, menu gry z wibracjami i językiem.

## 5. Co odrzuciłem po przeglądzie planu i dlaczego

1. **Tablica odjazdów z klapkami (split-flap).** Pierwszy odruch przy „tablicy”, ale to już kliszowy efekt, wymaga ciągłej animacji (budżet INP i `prefers-reduced-motion`) i nie ma nic wspólnego z Polską partyjką. Tablica z literkami z baru mlecznego jest swojska i statyczna, ruch pojawia się tylko, gdy coś się zmienia.
2. **Wersaliki na całej tablicy.** Prawdziwe tablice z literkami często są pisane wersalikami, ale to jest dokładnie ten „AI tell” (all caps), a w Big Shoulders wersaliki są mniej czytelne na 360 px. Zostały małe litery.
3. **Czarny filc z białymi literkami i jednym czerwonym akcentem.** To szablon „prawie czarne tło + jeden jaskrawy akcent”. Ciemny motyw to butelkowa zieleń z ciepłym światłem lampy, a jasny to seledyn ścian baru mlecznego.
4. **Siatka gier jako tabliczek na desktopie.** Wróciłoby do „siatki kart”. Na desktopie nazwy gier rosną do 68 px i nadal są jedną kolumną; szerokość dostaje panel stołów jako dalszy ciąg wybranej pozycji.
5. **Trzy przyciski w obramowaniach na dole partii.** Zostały dwa słowa na listwie, a zapis partii przeniosłem do linijki z ostatnim ruchem (na telefonie to otwiera arkusz, na desktopie zapis jest stale widoczny).
6. **Szarozielona plansza.** Za blisko planszy z kierunku „Kapsle”. Pola grywalne są z musztardowego filcu, z tymi samymi rowkami co tablica.
7. **Kółka z inicjałami przy nickach.** Usunięte bez zastępstwa: nick jest napisem, a „(ty)” odróżnia gracza (AC-4).
8. **Przycisk ze strzałką „→” lub gwiazdką do przypinania.** Zamiast tego słowa „na górę” / „odepnij” jako podkreślony link na końcu wiersza.

## 6. Interakcje i ruch (czasy)

| Zdarzenie | Ruch | Czas |
|---|---|---|
| Przypięcie / odpięcie gry | wiersze przesuwają się (FLIP, `transform`), literki przypiętej gry wsuwają się do rowka (`translate`, `opacity`) | 320 ms + 22 ms na literę |
| Zmiana liczby czekających stołów | stara cyfra wypada w dół, nowa wsuwa się z góry | 120 + 160 ms |
| Arkusz | wysunięcie z dołu; tabliczka nicku na desktopie opada o 8 px | 200 ms |
| Zaznaczenie piona | uniesienie o 2 px + podwójny pierścień | 150 ms |
| `prefers-reduced-motion` | wszystko powyżej natychmiast, bez przesunięć | 0 ms |

Ruch nie startuje sam z siebie przy ładowaniu strony. Jedyny „moment” to przekładanie wiersza, które odpowiada na działanie gracza.

## 7. Dostępność

- Literki-bohaterowie są `aria-hidden`, a obok jest ukryty tekst z pełnym słowem, więc czytnik nie czyta pojedynczych liter.
- Wiersz gry to `<button aria-expanded>`, a „na górę” to osobny, sąsiedni przycisk (bez zagnieżdżania). Po przypięciu region `aria-live` mówi „Warcaby przypięte na górze tablicy.”.
- Wiersz stołu to jeden `<button>` z pełnym opisem („Siądź do stołu: Grażka, 3 min + 2 s, kolor losowy, czeka minutę”).
- Zdanie „Gram … i biorę …” to dwie grupy `radio`, sterowane strzałkami; wybrana opcja ma czerwony pasek pod spodem i pełny kolor (nie tylko kolor).
- Plansza: `role="grid"`, roving tabindex, strzałki (w poziomie skok o 2 pola po polach grywalnych, w pionie po przekątnej), Enter/Spacja stuka, Esc odznacza. Fokus pola: podwójna ramka ciemna i biała.
- Pole nicku ma 38 px (≥ 16 px, iOS nie powiększa), `aria-invalid`, `aria-describedby` na komunikat i regułę. Meta viewport ma `interactive-widget=resizes-content`, a arkusz jest przyklejony do dołu, więc pole zostaje nad klawiaturą (AC-5).
- Cele dotyku ≥ 44×44 px (wiersze stołów 64 px, dok 56 px, akcje partii 48 px).

## 8. Ryzyka wdrożenia (Vue + Tailwind v4 + SVG)

1. **Dwa kroje z Google Fonts** łamią obecną decyzję o systemowym stosie fontów (budżet LCP i JS). Trzeba je hostować samemu (`woff2`, podzbiór latin + latin-ext, ok. 25–35 kB na krój), `font-display: swap` i `size-adjust` w fallbacku, żeby nie było przesunięć układu (CLS). Big Shoulders po polsku trzeba sprawdzić na wszystkich znakach diakrytycznych w 800. Nowy krój to decyzja Artura.
2. **Litery jako osobne elementy** (komponent `<BoardLetters text="Warcaby" :missing="[2]" />`). Tylko w kilku napisach-bohaterach, nigdy w listach z wieloma pozycjami; zegar przelicza tylko zmienione cyfry. Przy złym wdrożeniu to dużo węzłów DOM i ryzyko INP.
3. **Przenoszenie listy stołów** między wierszem gry (telefon) a panelem (desktop). W Vue to `<Teleport>` z `:to` zależnym od `useMediaQuery`, albo dwa miejsca renderowania z `v-if`. Trzeba uważać na fokus przy zmianie orientacji.
4. **FLIP przy przypinaniu**: w Vue `<TransitionGroup>` robi to natywnie (`move-class`), więc nie potrzeba biblioteki. Animacja liter to osobna, krótka sekwencja WAAPI.
5. **Plansza**: makieta jest siatką CSS, wdrożenie ma być w SVG (design system §6.1). Rowki filcu na polach to `pattern` w SVG. Litera „D” na damce zależy od języka (w `en`: „K”), więc idzie przez i18n, a w testach wizualnych `pl` i `en` się różnią.
6. **Kolory planszy zmieniają się** względem design systemu (musztarda zamiast brązu). To zmiana tokenów, więc osobny PR i przeliczenie `contrast.mjs`.
7. **Akcent marki**: tablica używa czerwonych literek zamiast terakoty Partyjki. Dla Kibitz wystarczy podmienić `--red` i kolor filcu w konfiguracji marki; trzeba to sprawdzić na kontrastach.
8. **Odmiana liczebników** („1 stół czeka / 4 stoły czekają / 5 stołów czeka”) wymaga form mnogich w i18n (`vue-i18n` ma je wbudowane, polskie reguły trzeba podać).
9. **`background-attachment: fixed`** na filcu jest ignorowane na iOS. Rowki przewijają się z treścią, więc trzeba to tylko zaakceptować.
