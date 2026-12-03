# Kierunek „Kapsle”

Status: propozycja kierunku wizualnego dla marki Partyjka (2026-12-02), jedna z trzech do wyboru. Makieta: [`index.html`](index.html) (`?screen=lobby|nick|game`, `?theme=light|dark`, `?demo=0` ukrywa pasek makiety), tablica: [`preview.html`](preview.html).

## 1. Idea

Partyjka dzieje się w parku. Betonowy stolik z wpuszczoną szachownicą z lastryka, emaliowane tabliczki z ulicami i szyldy sklepów, kapsle od oranżady zbierane do słoika, a ktoś zagląda graczom przez ramię i komentuje. Ten kierunek przenosi te materiały do interfejsu:

- **Plansza to stolik.** Pola z lastryka (jasne kamyki i zielony kamień), ramka z betonu. Bierki to kapsle z 21 karbami na brzegu, jak w prawdziwych kapslach.
- **Ważne rzeczy są z emalii.** Kobaltowa tabliczka z białą wewnętrzną linią to znak marki, kafel gry, w którą da się już grać, i przycisk główny.
- **„Wkrótce” to goła blacha.** Gry jeszcze niedostępne mają ocynkowaną, szarą tabliczkę z przerywaną linią. O stanie mówi materiał, a nie dopisek.
- **Oranżada znaczy „teraz”.** Żółto-pomarańczowy kolor dostaje tylko to, co dzieje się w tej chwili: zegar gracza na ruchu, przypięta gwiazdka, wybrana gra, ostatni ruch na planszy.
- **Kreda służy tylko do podpowiedzi.** Pola, na które można postawić kapsel, to kredowe kropki na kamieniu.

Czym różni się od dwóch pozostałych kierunków: nie ma tu papieru, druku ani ornamentu. Są twarde, miejskie materiały (beton, kamień, emalia, blacha), chłodne szarości z jednym kobaltem i jedną oranżadą. Kształty są użytkowe (prostokąty o zaokrąglonych rogach jak tabliczki, okręgi z karbami) i nie mają w sobie nic z wycinanki ani z rysunku ptaka.

## 2. Tokeny

### 2.1 Paleta

| Rola | Nazwa | Jasny | Ciemny | Uwagi |
|---|---|---|---|---|
| tło | beton / asfalt nocą | `#E3E4DF` | `#1C2125` | delikatne nakrapianie z dwóch `radial-gradient` |
| powierzchnia | lastryko | `#F6F6F2` | `#272D32` | arkusze, lista stołów, panele |
| tekst | asfalt | `#1E2328` | `#ECEBE6` | |
| emalia (marka) | kobalt | `#1E3F94` | `#2A4FAE` | tabliczki, przycisk główny; tekst na niej zawsze `#FFFFFF` |
| sygnał „teraz” | oranżada / lampa sodowa | `#F0A21C` | `#F5B82E` | aktywny zegar, gwiazdka, wybrana gra; tekst na nim to asfalt |
| błąd, poddanie | czerwień szyldu | `#B3262B` | `#FF8A80` | |

Tokeny pomocnicze: `--muted` `#50575C` / `#A8AFB3`, `--surface-2` `#D6D8D2` / `#333A40`, `--border-strong` `#7A817E` / `#7E878D`, `--steel` (goła blacha) `#CED1CB` / `#3A4248`, `--accent` (link, aktywne elementy na tle) `#1E3F94` / `#9DB6FF`, `--table` (beton stolika) `#B4B8B1` / `#4A5257`.

Kontrasty, liczone wzorem WCAG 2.x tak jak w `docs/ux/scripts/contrast.mjs` (najgorszy przypadek):

| Para | Jasny | Ciemny | Wymóg |
|---|---|---|---|
| tekst / tło · powierzchnia · surface-2 | 12,4 · 14,6 · 11,0 | 13,6 · 11,7 · 9,7 | 4,5 |
| muted / tło · powierzchnia · surface-2 | 5,8 · 6,8 · 5,1 | 7,3 · 6,3 · 5,2 | 4,5 |
| biały / emalia | 9,6 | 7,4 | 4,5 |
| asfalt / oranżada | 7,5 | 9,1 | 4,5 |
| accent jako tekst / tło | 7,4 | 8,2 | 4,5 |
| czerwień jako tekst / powierzchnia · tekst na czerwieni | 6,0 · 6,5 | 7,1 · 7,1 | 4,5 |
| tekst · muted / goła blacha | 10,3 · 4,8 | 8,6 · 4,6 | 4,5 |
| gwiazdka oranżadowa / emalia | 4,5 | 4,2 | 3 |
| obrys pól (border-strong) / tło | 3,1 | 4,5 | 3 |

Oranżada na tle ma tylko 1,7:1 (jasny motyw), więc aktywny zegar ma zawsze obrys 2 px w kolorze asfaltu, a aktywny pasek gracza ma tekst „Twój ruch” z ikoną ▸. Sam kolor nigdy nie niesie stanu.

### 2.2 Typografia

Jedna rodzina w trzech szerokościach, **Sofia Sans** (Lettersoup, licencja OFL, latin-ext, pełne polskie znaki). Wąskie kroje groteskowe to język polskich tabliczek ulicznych i tablic przystankowych z lat 60. i 70. Pisane są tu jednak normalnie, małymi literami, bez kapitalików.

| Rola | Krój | Rozmiar / interlinia | Waga |
|---|---|---|---|
| Nagłówek ekranu („W co gramy?”) | Sofia Sans Extra Condensed | 40/40, od 768 px 49/49 | 800 |
| Nazwa gry na tabliczce, tytuł arkusza | Sofia Sans Extra Condensed | 30/32 · 28/28 | 800 |
| Sekcja („Stoły do warcabów”), tempo stołu | Sofia Sans Extra Condensed | 31/31 · 25/25 | 800 |
| Zegar | Sofia Sans Condensed, `tabular-nums` | 31/31, desktop 39/39 | 700 |
| Nick, przyciski, zakładki | Sofia Sans Condensed | 18/22 · 18/18 | 600–700 |
| Tekst, pola formularza | Sofia Sans | 16/24 (pola min. 16 px na iOS) | 400–600 |
| Pomocniczy | Sofia Sans | 14–15/20 | 400–600 |

Skala oparta na stosunku 1,25 (16 · 20 · 25 · 31 · 39 · 49), z 18 i 30 jako wartościami pośrednimi dla wąskich krojów.

### 2.3 Kształty, promienie, cienie

Promienie rosną z rangą przedmiotu, nie ma jednego promienia na wszystko:

| Element | Promień | Skąd |
|---|---|---|
| pole formularza, zegar | 8 px | wytłoczona blaszka |
| tabliczka emaliowana: kafel gry, przycisk | 10 px + linia wewnętrzna 1,5 px odsunięta o 4 px | emaliowany szyld |
| tablica ogłoszeń: lista stołów, karta nicku | 14 px, wiersze rozdzielone kreską przerywaną | tablica w parku |
| arkusz dolny | 20 px (tylko górne rogi) | |
| betonowy stolik wokół planszy | 10 px na telefonie, 24 px na desktopie | wylewany beton |
| kapsel, awatar | okrąg z 21 karbami | kapsel |

Cieni rozmytych nie ma. Tabliczka ma twardą „krawędź blachy” (`0 3px 0` w ciemniejszym kobalcie), która po naciśnięciu zmniejsza się do 1 px, a przycisk przesuwa się w dół o 2 px. Kapsle na planszy mają statyczny cień przesunięty o 2–5 jednostek.

### 2.4 Ruch

Wartości jak w design-system (§2.5): ruch własny 150 ms, ruch przeciwnika 250 ms, arkusze 200 ms. Jedyny ruch, który nie wynika bezpośrednio z akcji gracza, to przesuwanie kafli przy przypinaniu gwiazdką (FLIP, 320 ms). Przy `prefers-reduced-motion` kafle przeskakują od razu, kapsle pojawiają się bez animacji, a arkusze tylko zanikają (100 ms).

## 3. Plansza i bierki

Warcaby 8×8 na zasadach międzynarodowych (spec 0001, D1). SVG `viewBox="0 0 800 800"`, jedno pole to 100 jednostek. Pod SVG leży siatka HTML 8×8 (`role="grid"`), która obsługuje dotyk, klawiaturę i czytniki ekranu.

| Element | Wygląd | Wartości |
|---|---|---|
| Pole jasne (niegrywalne) | lastryko: tło `#DEDCD4` + okruchy (biel, szarość, rdza) | wzór SVG 230×230, inny niż pole, więc się nie powtarza |
| Pole ciemne (grywalne) | zielony kamień `#66746B` + okruchy o niskim kontraście | |
| Ramka | betonowy blat stolika, nakrapiany | 4 px na telefonie (żeby pole miało 44 px), 24 px na desktopie |
| Pion biały | biały kapsel `#E4E3DC`, nadruk: czerwony pierścień z kropką `#C1272D` | |
| Pion czarny | grafitowy kapsel `#17181A`, nadruk w kolorze oranżady | |
| **Damka** | **kapsel odwrócony**: widać zagięte karby od spodu (przerywany pierścień), wkładkę i wytłoczoną koronę | różnica kształtem: korona zamiast pierścienia z kropką |
| Zaznaczenie | kapsel uniesiony o 5 jednostek + podwójny pierścień (biały w środku, asfalt na zewnątrz) | |
| Możliwy ruch | kredowa kropka: biała, z obrysem w kolorze asfaltu, krawędź poszarpana filtrem `feTurbulence` | |
| Ostatni ruch | oranżadowa poświata 25% + biała ramka wewnętrzna 6 jednostek | nośnikiem jest ramka |
| Fokus klawiatury | podwójna ramka pola (asfalt 3 px + biel 3 px) | kwadrat, a nie okrąg, więc nie myli się z zaznaczeniem |
| Współrzędne | w rogach skrajnych pól, Sofia Sans Condensed 700, 24 jednostki (≈ 10,5 px przy 360 px) | biel na ciemnym polu, `#4A4F4C` na jasnym |

Kontrasty planszy (plansza jest taka sama w obu motywach):

| Para | Kontrast | Wymóg |
|---|---|---|
| pole jasne / pole ciemne | 3,6 | 3 |
| kapsel biały / pole ciemne · kapsel czarny / pole ciemne | 3,8 · 3,6 | 3 |
| kapsel biały / pole ostatniego ruchu · kapsel czarny / to samo pole | 3,1 · 4,4 | 3 |
| ramka ostatniego ruchu / pole ciemne · / pole z poświatą | 4,9 · 4,0 | 3 |
| kropka kredy: biel / pole ciemne · obrys / pole ciemne | 4,9 · 3,2 | 3 |
| korona czerwona / wkładka biała · korona oranżadowa / wkładka grafitowa | 5,4 · 7,5 | 3 |
| współrzędne: biel / pole ciemne · `#4A4F4C` / pole jasne | 4,9 · 6,1 | 4,5 |

Uwaga: przy poświacie 38% biały kapsel miał tylko 2,8:1, dlatego poświata ma 25%, czyli tyle samo co w obecnym design-system.

## 4. Układy

### 4.1 Lobby

Telefon 360 px (pion):
```
┌──────────────────────────────────┐
│[czajka|Partyjka]   (K) kuba_z_b… ✎│ nagłówek: znak marki + nick (stuknięcie = edytor)
│ W co gramy?                      │ Extra Condensed 40, kobalt
│ Gwiazdka przypina grę na górze.  │
│ ● 214 osób w parku, 37 partii    │ kto online (na ≥ 640 px w nagłówku)
│┌──────────────┐┌──────────────┐  │
││◎        ★    ││⚀        ★    │  │ ulubione na górze tej samej listy
││Warcaby       ││Kości         │  │ emalia = dostępna; blacha = wkrótce
││4 stoły czekają││Wkrótce      │  │
│└▀▀▀▀▀▀────────┘└──────────────┘  │ ▀ = pasek oranżady: wybrana gra
│┌──────────────┐┌──────────────┐  │
││Szachy     ☆  ││Chińczyk   ☆  │  │
│└──────────────┘└──────────────┘  │ … Tysiąc, Makao, Młynek
│ Stoły do warcabów (4)            │
│ ┌──────────────────────────────┐ │ tablica: jeden panel, wiersze
│ │(B) Babcia_Hela   5 + 3 ○białe│ │ rozdzielone kreską przerywaną;
│ │    czeka od 2 min            │ │ cały wiersz to jeden cel (68 px)
│ │- - - - - - - - - - - - - - - │ │
│ │(Z) Zbyszek_z_t…  3 + 2 ◐losowo│ │
│ └──────────────────────────────┘ │
│ [         Załóż stół           ] │ przypięty na dole, 52 px + safe-area
└──────────────────────────────────┘
```
Gość dochodzi do gry w 2 stuknięciach: „Warcaby” (przewija do stołów) i wiersz stołu. Jeśli warcaby są już przypięte, a stoły widać na ekranie, wystarczy jedno stuknięcie.

Desktop ≥ 1024 px: trzy kolumny, nie wąska kolumna telefonu na środku.
```
┌─────────────────────────────────────────────────────────────────────────────┐
│[czajka|Partyjka]  ● 214 osób w parku                        (K) kuba_z_bloku ✎│
├───────────────────────────┬──────────────────────────────────┬──────────────┤
│ W co gramy?               │ Stoły do warcabów (4) [Załóż stół]│ W parku teraz│
│ ┌─────────┐ ┌─────────┐   │ ┌──────────────────────────────┐ │ (B) Babcia_H…│
│ │Warcaby ★│ │Kości   ★│   │ │(B) Babcia_Hela  5 + 3  ○ białe│ │ (T) teściowa…│
│ └─────────┘ └─────────┘   │ │(Z) Zbyszek_z_…  3 + 2  ◐ losowo│ │ …            │
│ ┌─────────┐ ┌─────────┐   │ │(M) Majka-88    10 + 5  ● czarne│ │ ┌──────────┐ │
│ │Szachy  ☆│ │Chińczyk☆│   │ │(P) pan_Rysio    5 + 3  ○ białe│ │ │Grasz jako│ │
│ └─────────┘ └─────────┘   │ └──────────────────────────────┘ │ │kuba_z_b… │ │
│ … (od 1360 px trzy kolumny kafli)                            │ │[Zmień]   │ │
└───────────────────────────┴──────────────────────────────────┴──────────────┘
```
Telefon w poziomie: dwie kolumny (gry | stoły). Tablet 768 px: jedna kolumna, kafle w 4 kolumnach.

### 4.2 Edytor nicku

Telefon: arkusz dolny, pole jest u góry arkusza, więc zostaje nad klawiaturą (AC-5). Desktop: wyśrodkowany dialog 520 px.
```
┌──────────────────────────────────┐
│              ────                │
│ Twój nick                     ✕  │
│ Nick przy stole                  │
│ ┌──────────────────────── 11/20┐ │ błąd: obrys 3 px czerwony + ⚠ + tekst
│ │Babcia_Hela                   │ │
│ └──────────────────────────────┘ │
│ Od 3 do 20 znaków: litery, …     │
│ ⚠ Ten nick jest zajęty. Może …   │
│ (Babcia_Hela_z_parku) (Babcia_…) │ podpowiedzi jako chipy 44 px
│ Tak zobaczą cię przy stole       │
│ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │ betonowy blat
│ ░(K) kuba_z_bloku (ty) ○   5:00░ │ prawdziwy pasek gracza z partii
│ [          Zapisz nick         ] │ nieaktywny (aria-disabled), gdy błąd
└──────────────────────────────────┘
```
Walidacja na żywo (spec D13): pusty, za krótki, spacja, niedozwolony znak, zajęty. Podgląd pokazuje ostatni poprawny nick.

### 4.3 Partia

Telefon 360×740 (pion). Plansza ma 352 px (pole 44 px) plus 4 px betonu z każdej strony:
```
┌──────────────────────────────────┐
│ ‹  Stół 14                    ⋯  │ 52
│    Warcaby 8×8, 5 + 3            │
│         (wolne miejsce)          │ nadmiar wysokości idzie nad grę
│(B) Babcia_Hela ●     ┌──────────┐│ 64, zegar przeciwnika
│    gra czarnymi      │     3:41 ││
│┌────────────────────────────────┐│
││ lastryko 8×8, kapsle           ││ 360
││  ◉ zaznaczony kapsel           ││
││  ·  kredowe kropki             ││
│└────────────────────────────────┘│
│(K) kuba_z_bloku (ty) ○ ┏━━━━━━━━┓│ 64; aktywny zegar = oranżada
│ ▸ Twój ruch            ┃ ▸ 4:58 ┃│ z obrysem + tekst „Twój ruch”
│[½ Remis][⚑ Poddaj się][Ruchy i czat 2]│ 52 + safe-area, strefa kciuka
└──────────────────────────────────┘
```
Budżet: 52 + 64 + 360 + 64 + 68 = 608 px. Przy 740 px zostaje 132 px zapasu; przy 640 px plansza pozostaje 352 px, a z paskiem przeglądarki maleje (`min()` w `--board`).

Telefon w poziomie: plansza po lewej na całą wysokość, po prawej kolumna: nagłówek, pasek przeciwnika, odstęp, pasek własny, akcje (prawy kciuk).

Desktop 1280×800:
```
┌───────────────────────────────────────────────────────────────────────────┐
│ ‹ [czajka|Partyjka]  Stół 14, Warcaby 8×8, 5 + 3                        ⋯ │ 68
├────────────────────────────────────────────────┬──────────────────────────┤
│   ╔════════════ beton 24 px ═══════════╗       │(B) Babcia_Hela     3:41  │
│   ║                                    ║       ├──────────────────────────┤
│   ║     plansza 660 px                 ║       │ Ruchy                    │
│   ║     (min(wysokość, szerokość − 380 │       │ 12. d2–e3   c7–d6        │
│   ║      − marginesy), maks. 780)      ║       │ 13. …                    │
│   ║                                    ║       │- - - - - - - - - - - - - │
│   ║                                    ║       │ Czat                     │
│   ║                                    ║       │ Babcia_Hela: Dzień dobry…│
│   ║                                    ║       │ [Napisz do przeciwnika][➤]│
│   ║                                    ║       ├──────────────────────────┤
│   ║                                    ║       │(K) kuba_z_bloku (ty) 4:58│
│   ╚════════════════════════════════════╝       │ [½ Remis] [⚑ Poddaj się] │
└────────────────────────────────────────────────┴──────────────────────────┘
```
Na desktopie szuflada staje się stałym panelem (bez `role="dialog"`), a przycisk „Ruchy i czat” znika.

### 4.4 Stany partii, których makieta nie pokazuje

| Stan | Wygląd w tym kierunku |
|---|---|
| Mało czasu (< 10 s) | zegar: czerwona emalia, ikona klepsydry, format `9,4` (w makiecie zaprogramowany, pojawia się przy dojściu do 10 s) |
| Przeciwnik rozłączony | linia statusu w pasku przeciwnika: ikona przekreślonej sieci + „Rozłączony, 0:47” w kolorze `--warning`. Awatar-kapsel traci kolor (szarość blachy), więc widać to też kształtem i tonem |
| Ponowne łączenie | nakładka na planszy (scrim) z kapslem kręcącym się wokół osi; przy reduced-motion kapsel stoi |
| Propozycja remisu od przeciwnika | pasek akcji zastąpiony emaliowaną tabliczką „Babcia_Hela proponuje remis” z przyciskami „Przyjmij” / „Odrzuć” (nie zasłania planszy) |
| Obowiązkowe bicie | kapsle, które muszą bić: przerywany pierścień kredą wokół + toast „Musisz bić” |
| Pisanie na czacie na telefonie | arkusz zwija się do paska z polem i ostatnią wiadomością, przyklejonego do klawiatury (`visualViewport`). Zegary przechodzą w jedną linię 32 px nad planszą: 32 + 352 + 56 ≈ 440 px, czyli tyle, ile zostaje nad klawiaturą na 740 px. Plansza nie znika |

## 5. Interakcje w makiecie

- Gwiazdka przypina grę: kafel przeskakuje na górę tej samej listy (FLIP 320 ms, przy reduced-motion od razu). Fokus zostaje na gwiazdce, a region live ogłasza „Kości: przypięta na górze listy”.
- Stuknięcie „Warcaby” przewija do stołów (na desktopie stoły są obok). Kafel „wkrótce” pokazuje toast.
- Stuknięcie wiersza stołu przenosi do partii.
- Partia: stuknij swój kapsel, potem kredową kropkę. Przeciwnik odpowiada po około 1,5 s. Działa klawiatura (strzałki, Enter/Spacja, Esc) i ogłoszenia dla czytników ekranu. Makieta **nie** egzekwuje bić ani bicia obowiązkowego i nie obsługuje przeciągania. To robi silnik, a interakcja opisana jest w UX 0001 §5.
- „Poddaj się” i strzałka „wstecz” zawsze pytają o potwierdzenie (czerwony pasek u góry dialogu, fokus na „Graj dalej”, na telefonie bezpieczna akcja na dole).

## 6. Teksty (pl)

Teksty nowe albo zmienione względem UX 0001. Pozostałe zostają.

| Klucz | pl | en |
|---|---|---|
| `lobby.games.title` | W co gramy? | What are we playing? |
| `lobby.games.hint` | Gwiazdka przypina grę na górze listy. | The star pins a game to the top. |
| `lobby.games.favourite` (aria) | Ulubiona gra: {game} | Favourite game: {game} |
| `lobby.games.pinned` / `.unpinned` (live) | {game}: przypięta na górze listy / {game}: odpięta | {game}: pinned to the top / {game}: unpinned |
| `lobby.games.soon` | Wkrótce | Coming soon |
| `lobby.games.soonToast` | {game} jeszcze w drodze. Gwiazdka przypnie je na górze, gdy będą gotowe. | {game} is on its way. Star it to see it at the top when it is ready. |
| `lobby.games.waitingTables` | {n} stół czeka / stoły czekają / stołów czeka | {n} table(s) waiting |
| `lobby.online` | {n} osób w parku | {n} people in the park |
| `lobby.tables.title` | Stoły do warcabów | Checkers tables |
| `lobby.tables.hint` | Warcaby 8×8, zasady międzynarodowe. Wybierz stół, żeby usiąść. | 8×8 checkers, international rules. Pick a table to sit down. |
| `lobby.tables.side.white` / `.black` / `.random` | białe / czarne / losowo | white / black / random |
| `lobby.park.title` | W parku teraz | In the park now |
| `lobby.park.status.waiting` / `.playing` / `.browsing` | czeka przy stole / gra w warcaby / rozgląda się | waiting at a table / playing checkers / looking around |
| `nick.title` | Twój nick | Your nickname |
| `nick.label` | Nick przy stole | Nickname at the table |
| `nick.help` | Od 3 do 20 znaków: litery, cyfry, _ i -. Bez spacji. | 3 to 20 characters: letters, digits, _ and -. No spaces. |
| `nick.error.empty` | Wpisz nick, żeby inni wiedzieli, z kim grają. | Enter a nickname so others know who they are playing. |
| `nick.error.tooShort` | Za krótki. Nick musi mieć co najmniej 3 znaki. | Too short. Use at least 3 characters. |
| `nick.error.space` | Spacja nie przejdzie. Zamiast niej wstaw _ albo -. | Spaces are not allowed. Use _ or - instead. |
| `nick.error.char` | Znak „{char}” nie przejdzie. Użyj liter, cyfr, _ albo -. | “{char}” is not allowed. Use letters, digits, _ or -. |
| `nick.error.taken` | Ten nick jest zajęty. Może któryś z tych? | This nickname is taken. How about one of these? |
| `nick.preview` | Tak zobaczą cię przy stole | This is how you will look at the table |
| `nick.save` / `nick.saved` | Zapisz nick / Nick zapisany | Save nickname / Nickname saved |
| `game.table` | Stół {n} | Table {n} |
| `game.status.playsWhite` / `.playsBlack` | grasz białymi / gra czarnymi | you play white / plays black |
| `game.log.open` | Ruchy i czat | Moves and chat |
| `game.chat.placeholder` | Napisz do przeciwnika | Message your opponent |
| `game.resign.confirm.title` / `.body` | Poddać partię? / Wygrana przypadnie przeciwnikowi. Tej decyzji nie da się cofnąć. | Resign the game? / Your opponent gets the win. This cannot be undone. |
| `game.resign.confirm.cancel` | Graj dalej | Keep playing |
| `game.leave.confirm.title` / `.ok` / `.cancel` | Wyjść od stołu? / Wyjdź i poddaj / Zostań | Leave the table? / Leave and resign / Stay |
| `game.draw.sent` | Wysłano | Sent |
| `game.illegal.noMove` | Ten pion nie ma teraz ruchu | This piece has no move right now |

## 7. Co zmieniłem po przeglądzie planu pod kątem generyczności

Pierwszy plan był „plakatem PRL”: kremowe tło papieru, czerwień z granatem, wąski krój pisany samymi wersalikami (w stylu Bebas), raster, każda gra jako tabliczka w innym kolorze i neonowy napis „Partyjka” pisanką. Przegląd wykazał, że:

1. **Kremowe tło z czerwienią** to pierwszy z typowych wzorców, a do tego brief zakazuje kremu z terakotą. Zamieniłem papier na **beton** (chłodna szarość z nakrapianiem), który bierze się z samego tematu, czyli parkowego stolika.
2. **Wersaliki w nagłówkach i etykietach** to typowy szablon. Wybrałem krój z małymi literami w trzech szerokościach (Sofia Sans) i nie ma w makiecie ani jednej etykiety pisanej wersalikami.
3. **Każda gra w innym kolorze** dawała tęczową siatkę jednakowych kart, za blisko wycinanki i zestawu kart SaaS. Teraz kolor tabliczki koduje stan: emalia oznacza grę, w którą da się grać, a goła blacha grę, która dopiero będzie.
4. **Neon** był drugim „najgłośniejszym” elementem obok planszy. Zgodnie z zasadą „zdejmij jeden dodatek” wyrzuciłem go. Nocny motyw nawiązuje teraz do żółtej lampy sodowej nad asfaltem (oranżada `#F5B82E`), a nie do czerni z kwaśnym akcentem.
5. **Miękki szary cień pod każdą kartą** zastąpiłem twardą krawędzią blachy pod tabliczkami. Lista stołów nie składa się z kart, tylko z jednej tablicy z wierszami rozdzielonymi kreską.
6. **Kreda** miała być tłem dekoracyjnym. Zostawiłem ją w jednym miejscu, gdzie niesie znaczenie: jako podpowiedzi ruchów na planszy.

Najbardziej zapamiętywalnym elementem pozostaje plansza (lastryko i kapsle), a reszta interfejsu jest celowo cicha.

## 8. Ryzyka i koszt wdrożenia (Vue + Tailwind v4 + SVG)

- **Fonty.** Design-system używa dziś systemowego stosu fontów ze względu na budżet LCP. Sofia Sans w trzech szerokościach to około 4–6 plików WOFF2 latin-ext (szacunkowo 20–30 kB każdy). Rekomendacja: hostować u siebie, wczytać tylko wagi 400/600 (Sofia Sans), 700 (Condensed) i 800 (Extra Condensed), `font-display: swap`, preload tylko kroju zegara. To wymaga decyzji Artura, bo zmienia regułę z design-system §2.3.
- **Plansza.** Lastryko to dwa wzory `<pattern>` (około 130 wielokątów), generowane raz. Kapsle to cztery `<symbol>` wstawiane przez `<use>`. W Vue: komponent `BoardDefs.vue` (jedno `<defs>` na aplikację) i `Board.vue`, który przesuwa `<g>` przez `transform` w jednostkach viewBox. Koszt jest umiarkowany, większy niż przy płaskich kołach, ale bez nowych zależności.
- **Filtr kredy** (`feTurbulence`) na kropkach podpowiedzi może kosztować na słabym Androidzie przy wielu kropkach naraz (długie ruchy damki). Plan awaryjny: wyrenderować kształt kropki raz jako `<path>` bez filtra.
- **Plansza wspólna dla marek** (design-system §6). Kapsle i lastryko pasują też do Kibitza, ale nadruk kapsli (czerwień i oranżada) i kobaltowe tabliczki są dziś „partyjkowe”. Do decyzji: czy plansza zostaje wspólna (prościej, jeden zestaw zrzutów wizualnych), czy Kibitz dostaje własne kolory nadruku przez tokeny `--cap-print-*`.
- **Tokeny.** Paleta zastępuje obecne neutralne tło i akcent Partyjki (`#B4432A`). Zgodnie z zasadą to osobny PR z aktualizacją `docs/ux/scripts/contrast.mjs` (nowe pary: oranżada, blacha, plansza). Zrzuty wizualne zmienią się wszystkie.
- **Tailwind v4.** Tokeny przez `@theme inline` jak dziś, dochodzą `--color-plate`, `--color-signal`, `--color-steel`, `--color-table`. Krawędź tabliczki i wewnętrzna linia emalii to dwa `box-shadow`. Warto zrobić z nich jedną klasę narzędziową `plate`, zamiast powtarzać je w komponentach.
- **Rozbieżności z dokumentacją do wyjaśnienia:**
  1. Brief prosi o stan „zajęty nick”, a spec AC-4 mówi, że nicki **nie są unikalne**. W makiecie stan jest pokazany, ale w produkcie ten komunikat pasuje raczej do listy zablokowanych nicków (D6), na przykład: „Tego nicku nie można użyć. Wybierz inny.”
  2. Przykładowy nick „Babcia Hela” ma spację, której reguła D13 zabrania. W makiecie użyłem „Babcia_Hela”.
  3. Lobby z siatką gier zmienia zakres UX 0001 (obecne lobby to tylko lista stołów). Ta zmiana zachowania produktu wymaga decyzji Artura.
