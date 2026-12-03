# Kierunek „Na żywo”

Status: propozycja kierunku wizualnego, runda 2 (2026-12-02). Makieta: [`index.html`](index.html) (`?screen=lobby|nick|game`, `?theme=light|dark`, `?chrome=0`), zestaw 12 ramek: [`preview.html`](preview.html).

## 1. Pomysł

**Najpierw widzisz, że tu się gra.** Kibic to ten, kto zagląda przez ramię, więc lobby nie zaczyna się od katalogu gier, tylko od toczących się partii. Pierwszy ekran to sala, w której coś się dzieje: żywe plansze z ruchami, które właśnie padają, i stoły z jednym wolnym krzesłem.

Metafora wyznacza cztery rzeczy:

| Element | Jak wynika z metafory |
|---|---|
| **Wybór gry** | Gry to **sale**. Przełącznik sal to pasek nazw złożonych dużym krojem, jak szyld nad drzwiami: aktywna sala ma 39 px (desktop 61 px) i wagę 900, pozostałe 20/25 px. Zmiana sali przełącza, co dzieje się poniżej (jak kanał), nie otwiera nowej strony. |
| **Ulubione** | Salę się **przypina** przyciskiem „Przypnij salę na początek” pod paskiem. Nazwa fizycznie przesuwa się na początek paska (animacja FLIP, 350 ms, `transform`), dostaje mały czubek czajki i ląduje przed kreską oddzielającą „twoje sale” od reszty. Działa też dla sal zamkniętych: przypięta zamknięta sala będzie pierwsza w dniu otwarcia. |
| **„Wkrótce”** | Sala **zamknięta**: w pasku jej nazwa jest złożona cienką odmianą (w sali zgaszone światło, szyld wciąż na drzwiach) z dopiskiem „wkrótce” (przypięta zamknięta sala: „przypięta, wkrótce”). Po wejściu widać rysunek krzeseł postawionych do góry nogami na stołach i jedno zdanie, bez chipów i kłódek. |
| **Czekający gracze** | Nie wiersze z awatarem, tylko **stół z jednym wolnym krzesłem**: po lewej zajęte krzesło (z kolorem bierek założyciela), na blacie tempo złożone dużą cyfrą, po prawej puste krzesło z przerywanym obrysem i słowem „Usiądź”. Cały stół to jeden cel dotyku: z lobby do partii **jednym stuknięciem**. |

Czajka jest kibicem: siedzi przy ścianie partii i rzadko komentuje, i to tylko wtedy, gdy na wyróżnionej planszy pada bicie albo damka. Ma własny krój (Shantell Sans), żeby było jasne, że to głos ptaka, a nie interfejsu.

Ekran partii: plansza dominuje, a nad nią widać liczbę kibiców (oko + „9 kibiców”). Wszystko, co nie jest grą, siedzi w szufladzie „Trybuna”: kto patrzy, komentarz czajki, ruchy i ustawienia.

**Jedyny odważny element: typografia przełącznika sal.** Reszta jest spokojna: jedna rodzina kroju w UI, płaskie powierzchnie, obrys 2 px tylko tam, gdzie coś jest obiektem (stół, dymek, plansza).

## 2. Plan tokenów

### Kolory

| Token | Jasny („popołudnie w sali”) | Ciemny („wieczór, lampy nad stołami”) | Rola |
|---|---|---|---|
| `--paper` | `#ECEFE8` | `#0E1A19` | tło: blada szałwia / głęboka butelkowa zieleń |
| `--card` | `#F7F9F4` | `#172725` | blaty stołów, dymki, arkusze |
| `--ink` | `#182A26` | `#E6EDE6` | tekst, obrysy obiektów (zielony atrament, nie czerń) |
| `--ink-2` | `#4A5C56` | `#9DB0A8` | tekst pomocniczy |
| `--plume` | `#5A3D99` | `#B9A2F0` | akcent marki: fiolet z grzbietu czajki (przyciski główne, wolne krzesło, przypięcie) |
| `--lamp` | `#E2B33C` | `#E8BC4A` | **czyj ruch**: zapalona lampa nad stołem. Tło aktywnego zegara i paska gracza. Tekst na lampie zawsze `--ink` jasnego motywu |
| `--danger` | `#B3261E` | `#FF8A80` | poddanie, błędy |

Ciemny motyw nie jest inwersją: sala jest wieczorem przyciemniona, a nad każdą toczącą się planszą pali się lampa. Pod żywymi planszami i pod planszą partii leży ciepła plama światła (`--pool`, `box-shadow`, statyczna). Zamknięte sale zostają po prostu ciemne.

Policzone kontrasty (wzór WCAG 2.x, do potwierdzenia skryptem `docs/ux/scripts/contrast.mjs` przy wdrożeniu):

| Para | Jasny | Ciemny |
|---|---|---|
| `--ink` / `--paper` | 12,7:1 | 14,9:1 |
| `--ink-2` / `--paper` | 6,1:1 | 7,8:1 |
| `--plume` / `--paper` (tekst) | 7,0:1 | 7,9:1 |
| `--on-plume` / `--plume` | 8,2:1 | ok. 8:1 |
| `--on-lamp` / `--lamp` | 7,6:1 | ok. 9:1 |
| `--line-strong` / `--paper` (obrys kontrolek) | 3,5:1 | 4,6:1 |

### Plansza (wspólna dla obu motywów)

| Token | Wartość | Kontrast |
|---|---|---|
| pole grywalne `--sq-d` | `#5E8F7C` (szałwia) | — |
| pole jasne `--sq-l` | `#E8EEE2` | 3,1:1 do pola grywalnego |
| bierka biała `--pc-w` | `#FBF9F2` | 3,5:1 do pola grywalnego |
| bierka czarna `--pc-b` | `#241A3A` (śliwkowa czerń, fiolet czajki) | 4,4:1 do pola grywalnego |
| współrzędne, kropki podpowiedzi, narożniki ostatniego ruchu | `#0A1512` | 5,0:1 do pola grywalnego |

- **Damka dostaje czubek czajki**: zakręcone pióro w kontrastowym kolorze + drugi pierścień. Różnica kształtem, nie kolorem.
- Zaznaczenie: pierścień lampy + cienki pierścień atramentu na zewnątrz (atrament niesie kontrast). Podpowiedź: kropka 0,28 pola; bicie: pierścień. Ostatni ruch: plama lampy + cztery narożniki. Fokus klawiatury: podwójna kwadratowa ramka (ciemna i biała). Bicie obowiązkowe: kreskowany pierścień.

### Typografia

| Rola | Krój | Uwagi |
|---|---|---|
| Wszystko w UI, także szyld sal i cyfry zegarów | **Schibsted Grotesk** 400–900 (Google Fonts, latin-ext) | Grotesk z wyraźnym charakterem w grubych odmianach; ma cyfry tabelaryczne. Szyld sal: 900, światło −0,035 em |
| Głos czajki (tylko dymki) | **Shantell Sans** 400 | Nieformalny, „pisany ręką” krój. Nigdzie poza czajką |

Skala (stosunek ok. 1,25): 12 · 14 · 16 · 20 · 25 · 31 · 39 · 61 px. Zegar partii 31 px / 900. Bez wersalików w etykietach, bez nadtytułów.

### Kształt i ruch

- Promienie: 6 (bierki/pola i plansza), 12 (przyciski, pasek gracza), 20 (arkusze). Stoły: 14.
- Obrys 2 px `--ink` tylko na obiektach (stół, dymek, arkusz), nie na każdym pudełku. Brak miękkich cieni.
- Ruch: przesunięcie bierki 350 ms `cubic-bezier(.2,.7,.2,1)` (na żywych planszach; w partii obowiązuje budżet AC-26 ≤ 300 ms, więc wdrożenie użyje `--dur-move` 250 ms), arkusz 220 ms, przesunięcie sali 350 ms. Tylko `transform` i `opacity`. Przy `prefers-reduced-motion` wszystko natychmiast, a żywe plansze zwalniają do jednego ruchu na 4 s bez animacji.

## 3. Szkice ASCII

### Lobby, 360×740

```
┌────────────────────────────────────┐
│ (czajka) Partyjka   [Siedzisz jako]│  56
│                     [Gość-1937  ] PL│
│ ⌒Warcaby  ⌒Tysiąc │ Chińczyk Szachy›│  szyld sal, przewijany w bok
│ przypięta, 14…  przypięta, wkrótce  │  „przypięta” słownie, nie tylko czubek
│ [⌒ Odepnij salę]                [‖] │  jeden rząd; pauza jako ikona 44×44

│ ┌──────────────┐ ● Jadźka   ┌─────  │
│ │  żywa        │   3:12     │ następ-│  przewijanie z przyciąganiem,
│ │  plansza     │ 👁 9 kibiców│ na     │  kolejna partia wystaje o 24 px
│ │  172 px      │ [Zajrzyj]  │ partia │
│ │              │ ○ Mruk     │        │
│ └──────────────┘   ▸2:48    └─────   │
│ (czajka)╭ Jadźka od trzech ruchów  ╮│
│         ╰ krąży wokół piona…       ╯│
│ Czekają na rywala  4                 │
│ ▐█▌ Halinka_K    5+3  Usiądź     ┊ ┊ │  stół: zajęte krzesło | blat | wolne krzesło
│ ▐█▌ czeka 2 min        grasz czarn.  │
│ ▐█▌ Kowal_Tadek  3+2  Usiądź     ┊ ┊ │
│ ┌──────────────────────────────────┐ │
│ │      Rozstaw własny stół         │ │  przypięty dół, strefa kciuka
│ └──────────────────────────────────┘ │
└────────────────────────────────────┘
```

### Lobby, 1280×800

```
┌────────────────────────────────────────────────────────────────────────────────────┐
│ (czajka) Partyjka                                              [Siedzisz jako] PL  │
│ ⌒WARCABY(61 px)  ⌒Tysiąc │ Chińczyk  Szachy  Makao  Kości  Młynek                  │
│ przypięta, 14 partii…  przypięta, wkrótce   wkrótce  ...                            │
│ [⌒ Odepnij salę] [‖]                                                                │
│ ┌──────────────┐ ● Jadźka 3:12   ┌─────┐ ● Teresa-W  3:27  ┌─────┐ ● Kasztan  2:11 │
│ │              │                 │żywa │ 👁 4 kibiców      │żywa │ 👁 2 kibiców    │
│ │  wyróżniona  │ 👁 9 kibiców    │141px│ ○ Grzybiarz_77    │     │ ○ Lodziarz      │
│ │  partia      │ [Zajrzyj]       └─────┘                   └─────┘                 │
│ │  300 px      │                 ┌─────┐ ● Bartek_P        ┌─────┐ ● Józef-Malina  │
│ │              │ ○ Mruk  ▸2:48   │żywa │ ○ Wiesia_z_ROD    │żywa │ ○ Ptysia        │
│ └──────────────┘                 └─────┘                   └─────┘                 │
│ (czajka)╭ Jadźka od trzech ruchów… ╮  │ Ciocia_Ala ma damkę…  │ U Lodziarza ciasno… │
│ Czekają na rywala 4                                          [Rozstaw własny stół]  │
│ ▐█▌ Halinka_K 5+3 Usiądź ┊┊  ▐█▌ Kowal_Tadek 3+2 ┊┊  ▐█▌ Mirabelka 10+5 ┊┊  ▐█▌ …   │
└────────────────────────────────────────────────────────────────────────────────────┘
```

Szerokość pracuje na metaforę: ściana żywych stołów o różnej wadze (jedna wyróżniona, cztery mniejsze, każda z miejscem na pełne nicki), czajka-kibic pod ścianą z ostatnimi komentarzami, a na dole, jak bar wzdłuż sali, rząd stołów z wolnym krzesłem. Rząd stołów mieści się w 800 px bez przewijania (szacunek: ok. 760 px).

### Partia, 360×740 i 1280×800

```
360×740                                1280×800
┌──────────────────────────────┐      ┌───────────────────────────────────┬──────────────┐
│ ● Zenek-Kosz          [4:12] │ 60   │                                   │● Zenek  4:12 │
│ 👁 9 kibiców  Ostatni: d6–e5 │ 44   │                                   │👁 9  d6–e5   │
│ ┌──────────────────────────┐ │      │          plansza 768 px           │┌────────────┐│
│ │                          │ │      │                                   ││ Trybuna    ││
│ │     plansza 360 px       │ │      │                                   ││ kto patrzy ││
│ │     (pole 45 px)         │ │      │                                   ││ czajka     ││
│ │                          │ │      │                                   ││ ruchy      ││
│ └──────────────────────────┘ │      │                                   ││ ustawienia ││
│ ═ Trybuna  9 kibiców, ruchy ^│ 56   │                                   │└────────────┘│
│ ┌──────────────────────────┐ │      │                                   │▓○ Ty  ▸2:57▓│
│ │▓○ Gość-1937 (ty)  ▸2:57 ▓│ │ 60   │                                   │[½ remis][⚑]  │
│ │▓ (lampa) Twój ruch       ▓│ │      └───────────────────────────────────┴──────────────┘
│ └──────────────────────────┘ │
│ [½ Zaproponuj remis][⚑ Poddaj]│ 52 + safe-area
└──────────────────────────────┘
```

Telefon w poziomie (844×390) używa układu desktopowego: plansza 378 px po lewej, kolumna 280 px z paskami graczy, skróconą trybuną (tylko kto patrzy i ustawienia) i akcjami na dole kolumny.

## 4. Porównanie z diagnozą rundy 1

| Zarzut rundy 1 | Jak jest tutaj |
|---|---|
| Nagłówek „W co gramy?” + siatka identycznych kafelków gier | Nie ma nagłówka ani kafelków gier. Gry to szyld sal w jednym pasku; pierwszy widok to toczące się partie. |
| Ikonka serca/gwiazdy w rogu karty | Przypięcie to przycisk z pełnym tekstem pod szyldem i widoczny ruch nazwy na początek paska. |
| Chipy „wkrótce” | Cienka odmiana kroju + „otwieramy wkrótce”; po wejściu krzesła na stołach. |
| Wiersze „kółko z inicjałem + nick + pigułka Zagraj” | Stół z dwoma krzesłami: zajęte z kolorem bierek, wolne z obrysem przerywanym. Żadnych awatarów z inicjałem. |
| Prawa kolumna „online” | Brak. Kibice to liczba przy partii i lista w trybunie; prawa krawędź ściany należy do czajki i jej komentarzy o partiach. |
| Pasek trzech równych przycisków na dole partii | Szuflada to „krawędź trybuny” nad paskiem gracza, a remis i poddanie należą do twojego miejsca przy stole. |
| Powtórzone copy i nicki | Nowe nicki (Halinka_K, Mruk, Jadźka, Zenek-Kosz, Mirabelka…), CTA „Rozstaw własny stół”, „Usiądź”, „Zajrzyj”. |

## 5. Co odrzuciłem po przeglądzie planu

1. **Pionowy spis sal w lewej kolumnie na desktopie + siatka po prawej.** To był dokładnie szkielet „boczny panel + siatka”. Zamieniłem na jeden poziomy szyld nad ścianą, taki sam na telefonie i desktopie. Szerokość dostaje ściana partii.
2. **Czerwona kropka „NA ŻYWO” i czarne tło z jednym jaskrawym akcentem.** To nadawczy banał i jeden z domyślnych wyglądów. Zamiast tego **lampa**: żółty sygnał „ktoś teraz myśli” nad stołem, w zegarach żywych partii i w pasku gracza. To samo znaczenie w lobby i w partii.
3. **Kolejka czekających jako prawa kolumna.** Wyglądałaby jak kolumna „online” z rundy 1. Przeniosłem ją na dół jako „bar” stołów; na telefonie jest pod żywą partią, tuż nad przyciskiem w strefie kciuka.
4. **Komentarze czajki zmieniane co kilka sekund.** Ruch nieproszony przez użytkownika. Teraz czajka odzywa się tylko przy biciu lub damce na wyróżnionej partii, a dymek tylko podmienia tekst (`opacity`).
5. **Ikonka kłódki na zamkniętych salach.** Zastąpiona typografią (cienka odmiana) i ilustracją krzeseł na stołach.
6. **Krój display z szeryfem do szyldu.** Ciepły szeryf na kremowym tle to pierwszy z „domyślnych” wyglądów. Zostałem przy jednym grotesku, a charakter daje skala 39/61 px i waga 900.

## 6. Stany pokazane i opisane

- **Lobby:** sala otwarta z żywymi partiami; sala zamknięta (stuknij „Szachy” w szyldzie); przypinanie i odpinanie z animacją; wstrzymanie podglądu (WCAG 2.2.2, automatycznie zmieniające się treści). Nieopisane w makiecie, ale wynikające z metafory:
  - *Brak czekających:* w miejscu stołów jeden pusty stół z dwoma wolnymi krzesłami i tekstem „Nikt jeszcze nie czeka. Rozstaw stół, a ktoś się dosiądzie.” + przycisk.
  - *Brak żywych partii:* ściana pokazuje jedną pustą planszę w ustawieniu początkowym: „Na razie cisza. Pierwsza partia dzisiaj może być twoja.”
  - *Twój czekający stół (AC-9):* pierwszy na liście, twoje krzesło świeci lampą, wolne krzesło z tekstem „Czekasz na rywala” i osobny przycisk „Anuluj” (≥ 44 px, 8 px odstępu).
  - *Ładowanie:* szkielety plansz (pola `--paper-2`), bez migotania.
- **Nick:** arkusz dolny (telefon) i dymek przy „Siedzisz jako” (desktop). Na górze podgląd, „Tak zobaczą cię rywal i kibice”: twoja tabliczka z zegarem. Walidacja zgodna z AC-3 i D13: 3–20 znaków, litery Unicode, cyfry, `_`, `-`, bez spacji; lista zakazanych. **Nicki nie są unikalne (AC-4), więc nie ma błędu „nick zajęty”.** Przy spacji makieta proponuje poprawkę jednym stuknięciem („Może Kazio_z_parteru?”). Lista reguł ma znaki ✓/✕, nie tylko kolor. Przycisk anulowania mówi, co się stanie: „Zostaw Gość-1937”.
- **Partia:** twój ruch (lampa na twoim pasku), ruch przeciwnika (lampa na górze, „Ruch przeciwnika”), zaznaczenie + podpowiedzi, ostatni ruch, damka, „Musisz bić” (kreskowane pierścienie), potwierdzenie poddania i opuszczenia stołu, propozycja remisu (toast u góry). Pozostałe stany (ponowne łączenie, przeciwnik rozłączony, wynik, rewanż) zostają jak w [UX 0001](../../0001-mvp-guest-checkers.md); w tym kierunku zmienia się tylko ich skórka (lampa gaśnie przy rozłączeniu: pasek przeciwnika z przerywanym obrysem i odliczaniem).

## 7. Copy (wybrane klucze i18n)

| Klucz | pl | en |
|---|---|---|
| `lobby.halls.label` | Sale z grami | Game rooms |
| `lobby.hall.pin` / `.unpin` | Przypnij salę na początek / Odepnij salę | Pin room to the front / Unpin room |
| `lobby.hall.meta` | {live} partii, {waiting} czeka | {live} games, {waiting} waiting |
| `lobby.hall.soon` | wkrótce | soon |
| `lobby.hall.closedTitle` | {game} jeszcze zamknięte | {game} isn't open yet |
| `lobby.hall.closedBody` | Krzesła stoją na stołach. Przypnij salę, a będzie na początku listy w dniu otwarcia. | Chairs are still up on the tables. Pin the room and it'll be first on the list when it opens. |
| `lobby.live.pause` / `.resume` (etykieta ikony, `aria-label` + `title`) | Zatrzymaj ruchy na żywych planszach / Wznów ruchy na żywych planszach | Pause live boards / Resume live boards |
| `lobby.hall.pinned` | przypięta | pinned |
| `lobby.live.peek` | Zajrzyj | Take a look |
| `lobby.live.watchers` | {n} kibiców | {n} watching |
| `lobby.seats.title` | Czekają na rywala | Waiting for an opponent |
| `lobby.seat.sit` | Usiądź | Take the seat |
| `lobby.seat.youGet` | grasz białymi / grasz czarnymi / kolor losowy | you play white / you play black / random colour |
| `lobby.create` | Rozstaw własny stół | Set up your own table |
| `lobby.me` | Siedzisz jako | Playing as |
| `nick.title` | Jak cię podpisać przy stole? | What name goes on your seat? |
| `nick.preview` | Tak zobaczą cię rywal i kibice | This is what your opponent and watchers see |
| `nick.error.space` | Spacja nie przejdzie. Może {suggestion}? | Spaces don't work here. How about {suggestion}? |
| `nick.error.char` | Znak „{char}” nie przejdzie. Zostają litery, cyfry, _ i -. | "{char}" isn't allowed. Use letters, digits, _ and -. |
| `nick.error.short` / `.long` | Za krótki. Potrzeba co najmniej 3 znaków. / Za długi. Najwyżej 20 znaków. | Too short: at least 3 characters. / Too long: 20 characters at most. |
| `nick.error.blocked` | Tego nicku nie można używać. Wybierz inny. | This name can't be used. Pick another one. |
| `nick.save` / `nick.keep` | Zapisz nick / Zostaw {nick} | Save name / Keep {nick} |
| `game.trybuna` | Trybuna | Stands |
| `game.turn.mine` / `.theirs` | Twój ruch / Ruch przeciwnika | Your move / Opponent's move |
| `game.resign.confirm` | Poddać partię? · Poddaj partię · Graj dalej | Resign the game? · Resign · Keep playing |
| `game.leave.confirm` | Opuścić stół? Wyjście oznacza poddanie partii. · Wyjdź i poddaj | Leave the table? Leaving resigns the game. · Leave and resign |
| `bird.capture` | {nick} bije. Kibice wstrzymują oddech. | {nick} captures. The crowd holds its breath. |
| `bird.king` | {nick} ma damkę! Należy się czubek. | {nick} has a king! Crest well earned. |

Komentarze czajki są w czasie teraźniejszym („bije”, „ma”), więc nie wymagają form rodzajowych (zasada 6 design systemu).

## 8. Ryzyka wdrożenia (Vue + Tailwind v4 + SVG)

1. **Zakres MVP.** Kibicowanie, czat i lista ruchów są w specu 0001 **poza MVP** (sekcja „Poza zakresem”). Ten kierunek najmocniej działa, gdy lobby dostaje strumień ruchów z trwających partii. Wariant na MVP: ściana pokazuje tylko liczbę trwających partii i plansze czekających stołów w ustawieniu początkowym, a „Zajrzyj”, licznik kibiców i trybuna (poza ustawieniami i „Opuść stół”) wchodzą razem z funkcją kibicowania. To decyzja produktowa dla Artura.
2. **Koszt serwera i sieci.** Żywa ściana = subskrypcja lobby na ruchy z N partii. Trzeba ograniczyć ją do wybranych partii (np. 9 najczęściej oglądanych), wysyłać same ruchy (MessagePack), a nie stany, i wstrzymywać przy `visibilitychange`.
3. **Wydajność na telefonie.** Na 360 px renderujemy tylko widoczną partię i jej sąsiada (`IntersectionObserver`), reszta to statyczne SVG. Jedna pętla animacji dla całej ściany, ruch przez `transform` na `<g>` (w SVG jednostka `px` w `translate()` to jednostka `viewBox` — działa w Chromium, WebKit i Gecko, ale wymaga testu wizualnego). Budżet INP: przypinanie sali z FLIP mierzy pozycje tylko w pasku.
4. **Fonty.** Dwa kroje z Google Fonts kosztują LCP. Na produkcji: samodzielnie hostowane podzbiory latin + latin-ext w WOFF2, `font-display: swap`, Shantell Sans ładowany leniwie (tylko dla dymków). Design system przewidywał fonty systemowe; zmiana wymaga osobnego PR-u tokenów i decyzji Artura.
5. **Zmiana akcentu marki.** Design system ma zatwierdzoną terakotę `#B4432A` dla Partyjki (Q-B4). Ten kierunek proponuje fiolet czajki `#5A3D99` + lampę `#E2B33C` jako kolor tury i nową planszę (szałwia + śliwka). Każda z tych zmian to osobny PR tokenów + przebieg `contrast.mjs`.
6. **Kolor tury ≠ akcent marki.** Lampa jest wspólna dla marek (jak plansza), więc Kibitz dostaje tę samą sygnalizację tury, a różni się tylko akcentem przycisków.
7. **Klawiatura na iOS.** `interactive-widget=resizes-content` nie działa w Safari; arkusz nicku musi tam liczyć wysokość z `visualViewport` (AC-5).
8. **Szyld sal na wąskich ekranach i w innych językach.** 39 px/900 przy długich nazwach (np. „Chińczyk” w innych językach może być dłuższy) wymaga `container queries` i testu snapshotów dla `en` na 360 px.
9. **Makieta używa uproszczonego silnika** (bez bicia wielokrotnego i damek „latających”). Na podpowiedzi i ruchy w produkcji odpowiada prawdziwy silnik z serwera.
