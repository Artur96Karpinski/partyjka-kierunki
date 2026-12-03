# Kierunek „Świetlica”

Makieta: [`index.html`](index.html) (parametry `?screen=lobby|nick|game`, `?theme=light|dark`, `?state=…`, `?chrome=0`), podgląd 12 ramek: [`preview.html`](preview.html).

Stany do obejrzenia przez `?state=`:
- lobby: `twoj` (mój stolik czeka), `pusto`, `przestaw`;
- nick: domyślnie błąd spacji, `ok`, `zablokowany`;
- partia: domyślnie mój ruch z zaznaczeniem, `bicie`, `przeciwnik` (rozłączony), `remis`, `malo`, `laczenie`, `koniec`.

## 1. Idea: sala widziana z góry

Lobby to przestrzeń, a nie panel. Wchodzisz do świetlicy: najpierw stoi ściana z regałem na gry, przed nią rozciąga się podłoga z linoleum, a na niej stoją stoliki.

- **Gry to pudełka na regale**, ustawione grzbietem do ciebie. Każde ma swój format: warcaby to płaskie wysokie pudło, karty to niskie pudełeczka, kości to mała puszka. Szerokość kroju na grzbiecie (Anybody, oś `wdth`) dopasowuje się do szerokości pudełka. To jest jedyny „głośny” element lobby.
- **Ulubione to górna półka.** Przycisk „Przestaw pudełka” włącza tryb układania. Stuknięcie pudełka zdejmuje je na górną półkę albo odstawia na dół, a przesunięcie jest animowane (FLIP, 260 ms, bez animacji przy `reduced-motion`). Na komputerze można dodatkowo przeciągnąć pudełko. Lista jest jedna, a górna półka to jej początek.
- **„Wkrótce” to pudełka jeszcze w folii**: połysk folii i pasek taśmy na grzbiecie. Nazwa zostaje czytelna, bo folia leży pod tekstem. Pod regałem jedno zdanie wylicza, co jeszcze jest w folii. Na pudełkach nie ma znaczków ani chipów. Stuknięcie zafoliowanego pudełka daje komunikat „Szachy są jeszcze w folii. Rozpakujemy wkrótce.”
- **Wybrane pudełko jest wysunięte** (uniesione i przechylone, z pasem u dołu). Nośnikiem stanu jest kształt, nie sam kolor.
- **Czekający gracz siedzi przy stoliku.** Widać go z góry (włosy, ramiona w swetrze), a jego nick leży przed nim na papierowej wizytówce. Na blacie leżą mini‑plansza i zegar szachowy z tempem („5+3”). Naprzeciwko stoi **wolne krzesło**: żółte siedzisko z przerywanym obrysem, a na nim pion w kolorze, którym zagrasz (biały, czarny albo pół na pół przy losowaniu), i podpis „Wolne krzesło, zagrasz białymi”. Cały stolik to jeden cel dotyku, więc dosiadasz się jednym stuknięciem: gość przechodzi z lobby do gry jednym tapnięciem.
- **Założenie stołu to „Rozstaw stolik”.** Na telefonie przycisk jest przypięty na dole (AC-10). Na komputerze na podłodze jest dodatkowo wolne miejsce z przerywanym obrysem: „Tu zmieści się twój stolik”. Własny czekający stolik stoi pierwszy, siedzisz przy nim ty, a „Złóż stolik” to anulowanie (AC-14).
- **Partia to zbliżenie na jeden stolik**: blat ze słojami, składana plansza ze zgięciem przez środek, wizytówka przeciwnika po drugiej stronie i jeden fizyczny **zegar szachowy** z dwiema tarczami. Dźwignia jest uniesiona po stronie, której czas leci, tak jak w prawdziwym zegarze. Do tego tarcza w kolorze akcentu i ikona ▸. Zapis partii i czat to zeszyt: na telefonie wystaje spod stołu jako zakładka w linie, na komputerze leży otwarty obok planszy.
- **Czajka jest kibicem.** W lobby przycupnęła na regale, w partii na komputerze stoi na rogu planszy i patrzy, a w pustej sali czeka sama. Kibitz to przecież ten, kto zagląda przez ramię.

### Ciemny motyw: wieczór w świetlicy
To nie jest inwersja. Górne światło zgaszone, podłoga i ściana toną w ciemnej zieleni, a **nad każdym stolikiem świeci lampa** (ciepła plama światła wokół stolika w lobby i wokół planszy w partii). Papier (wizytówki, zeszyt) zostaje jasny, bo leży w świetle lampy, więc nicki dalej są ciemne na jasnym. Plansza i bierki są takie same w obu motywach.

## 2. Plan tokenów

| Token | Jasny | Ciemny | Rola |
|---|---|---|---|
| `--lino` / `--lino-2` / `--fuga` | `#D7DDD5` / `#D0D7CE` / `#C3CBC2` | `#17201D` / `#1A2420` / `#212C28` | podłoga sali; płytki 64 px w delikatną szachownicę |
| `--sciana` | `#E5E7E0` | `#121816` | ściana z regałem, nagłówek |
| `--regal-*` | rama `#87653F`, półka `#A47A4A` | rama `#5B452E`, półka `#6E5236` | regał (dekoracja, bez tekstu) |
| `--blat` / `--blat-gra` | `#EAD9B5` / `#E3D0A8` | `#3B342A` / `#231F1A` | blat stolika w lobby i w zbliżeniu |
| `--tusz` / `--tusz-2` | `#1E2B27` / `#4D5A55` | `#ECE6D7` / `#AAB4AE` | tekst; tusz to zieleń butelkowa, nie „prawie czarny” |
| `--papier` / `--na-papierze` | `#FBF7EC` / `#1E2B27` | `#ECE3CF` / `#1E2B27` | wizytówki, zeszyt (w ciemnym motywie zostają jasne) |
| `--akcent` / `--na-akcencie` | `#4A3B8C` / `#FFF` | `#B9A8FF` / `#1A1530` | fiolet z grzbietu czajki: główne akcje, aktywna tarcza zegara |
| `--wolne` | `#F0B429` + obrys `--tusz` | `#F5C451` | tylko wolne krzesło i wybrane pudełko, nic więcej |
| `--danger`, `--warn-*`, `--focus` | `#B3261E`, `#FFF0C7`/`#5E4100`, `#1A5FD0` | `#FF8A80`, `#3A3016`/`#F2C46B`, `#8AB4FF` | jak w design systemie |
| plansza | pola `#EAE0C8` / `#557265`, piony `#F6F0E1` / `#1F1A26` | bez zmian | plansza wspólna dla motywów |

Kontrasty policzone wzorem WCAG (do potwierdzenia skryptem `docs/ux/scripts/contrast.mjs` przed wdrożeniem): akcent / biały 9,1:1; tekst pomocniczy na linoleum 5,0:1; żółte krzesło / tusz 7,8:1 (żółty do linoleum ma tylko 1,4:1, dlatego krzesło **zawsze** ma obrys tuszem 2 px); jasny pion / pole ciemne 4,6:1; ciemny pion / pole ciemne 3,3:1; białe współrzędne / pole ciemne 5,3:1; ciemny akcent / `#1A1530` 8,5:1.

**Kroje** (Google Fonts, z latin-ext):
- **Anybody** (zmienna szerokość 50–150 %, grubość 400–900): grzbiety pudełek, „Twój ruch”, cyfry zegara, tytuły arkuszy. Szerokość wynika z obiektu: wąskie pudełko to wąski krój, a „Twój ruch” jest szeroki i ciężki.
- **Atkinson Hyperlegible Next**: cała reszta. Krój projektowany pod czytelność, z wyraźnymi „l/I/1” i polskimi znakami, co ma znaczenie przy nickach.

Skala: 12 / 14 / 16 / 20 / 24–26 / 30–34 / 40 px. Promienie mają hierarchię: papier 2–4 px, blat 8 px, przyciski 12 px, zegar 14 px, arkusze 20 px.

## 3. Szkice ASCII

### Lobby 360×740 (przewijanie = wejście w głąb sali)
```
┌──────────────────────────────┐
│ [czajka] Partyjka  [▌Siedzisz jako ✎]│  ściana
│                  Gość-7305   │
│  (czajka na regale) [Przestaw pudełka]│
│ ┌──────────────────────────┐ │
│ │▐W▌▐M▌                     │ │  górna półka = ulubione
│ │▐a▌▐a▌                     │ │
│ │═[5 czeka]══════════════════│ │
│ │▐S▌▐C▌▐T▌▐K▌▐M▌  (folia)    │ │  reszta, w folii
│ │════════════════════════════│ │
│ └──────────────────────────┘ │
│ Warcaby są rozpakowane… W folii czekają: …│
╞══════════ listwa ════════════╡
│ Sala warcabowa               │  podłoga (linoleum)
│ 5 stolików czeka…            │
│   (o)            (o)         │  osoba z góry
│ ┌──────────┐  ┌──────────┐   │
│ │żurawina  │  │marchewa_77│  │  wizytówka
│ │▦▦  [5+3] │  │▦▦  [3+2]  │  │
│ └──────────┘  └──────────┘   │
│   [◌ pion]       [◌ ◐]       │  wolne krzesło
│ Wolne krzesło  Wolne krzesło │
│ zagrasz białymi  kolor losowy│
├──────────────────────────────┤
│ [      Rozstaw stolik      ] │  przypięte, strefa kciuka
└──────────────────────────────┘
```

### Lobby 1280×800 (rzut sali: ściana z regałem po lewej, podłoga szeroko po prawej)
```
┌───────────────────────────────────────────────────────────────────────────┐
│ [czajka] Partyjka                                      [▌Siedzisz jako ✎] │
├──────────────────┬────────────────────────────────────────────────────────┤
│ ściana           ║ Sala warcabowa                          [Rozstaw stolik]│
│ (czajka)[Przestaw]║ 5 stolików czeka na drugą osobę…                      │
│ ┌──────────────┐ ║   (o)        (o)        (o)        (o)                │
│ │▐W▌▐M▌ notka  │ ║  [stolik]   [stolik]   [stolik]   [stolik]            │
│ │══════════════│ ║   [◌]        [◌]        [◌]        [◌]                │
│ │▐S▌▐C▌▐T▌▐K▌▐M▌│ ║                                                       │
│ │══════════════│ ║   (o)       ┌ ─ ─ ─ ─ ┐                               │
│ └──────────────┘ ║  [stolik]   │ + Tu zmieści się twój stolik │          │
│ W folii czekają… ║   [◌]       └ ─ ─ ─ ─ ┘                               │
└──────────────────┴────────────────────────────────────────────────────────┘
```

### Partia 360×740
```
┌──────────────────────────────┐
│ [‹]   ┌ żurawina ┐       [≡] │  wizytówka przeciwnika
│       └ ● gra czarnymi ┘     │
│┌────────────────────────────┐│
││                            ││
││   plansza 360×360          ││  zgięcie przez środek
││   (pole 45 px)             ││
│└────────────────────────────┘│
│          Twój ruch           │  Anybody 30 px, szeroki
│   Stuknij jedno z zaznaczonych pól.     │
│ ┌──┐   _▄▄_        ▄▄        ┌──┐│
│ │½ │ ┌─────────┬─────────┐ │⚑ ││  zegar szachowy: dźwignia
│ │Remis?│ żurawina│ ▸ ty    │ │Poddaj││  uniesiona nad aktywną tarczą
│ └──┘ │  3:41   │  2:57   │ └──┘│
│      └─────────┴─────────┘     │
│ ═ Zapis partii i czat  [1 nowa] ▲ │  zeszyt spod stołu
└──────────────────────────────┘
```

### Partia 1280×800
```
┌─────────────┬──────────────────────────────┬─────────────────┐
│ ZESZYT      │            (czajka na rogu)  │ [‹] żurawina [≡]│
│ Zapis partii│ ┌──────────────────────────┐ │ Ruch przeciwnika│
│ 1. c3–d4 …  │ │                          │ │ ┌──────┬──────┐ │
│ 2. …        │ │      plansza w ramie     │ │ │3:41 ▸│ 2:57 │ │
│ …           │ │      pod lampą           │ │ └──────┴──────┘ │
│─────────────│ │                          │ │ [½ Remis][⚑ Poddaj]│
│ Czat        │ └──────────────────────────┘ │                 │
│ [Napisz…][➤]│                              │ Gość-7305 (ty)  │
└─────────────┴──────────────────────────────┴─────────────────┘
```

## 4. Co odrzuciłem po przeglądzie planu i dlaczego

1. **Dwa osobne ekrany na telefonie (regał, potem sala).** Pierwszy szkic był w praktyce znów „siatka gier → lista stołów”, tylko w innym kostiumie. Zamiast tego lobby jest jedną ciągłą przestrzenią: ściana z regałem przechodzi przez listwę w podłogę sali, a przewijanie to wejście w głąb pomieszczenia. Pierwszy ekran nadal pokazuje wybór gier, a pierwszy rząd stolików wystaje spod zgięcia i zaprasza w dół.
2. **Pudełka frontem (okładki).** Wyszłaby siatka identycznych kart. Grzbiety o różnych formatach z pionowym napisem są gęstsze (7 gier mieści się w dwóch rzędach przy 360 px) i nie wyglądają jak szablon.
3. **Naklejka „wkrótce” na każdym pudełku.** Przy grzbiecie szerokości 46 px to byłby po prostu chip. Folia jest stanem fizycznym, a zdanie pod regałem mówi wprost, co jest w folii.
4. **Gwiazdka albo pinezka na pudełku do oznaczania ulubionych.** To właśnie ten przełącznik w rogu, który brief wyklucza. Tryb „Przestaw pudełka” jest jawny, dostępny z klawiatury i zgodny z metaforą.
5. **Parkiet i ceglasta czerwień.** Parkiet to banał, a czerwień była zbyt blisko terakoty. Wybrałem szarozielone linoleum, brzozowe blaty, fiolet z grzbietu czajki jako akcent i żółty wyłącznie dla wolnego krzesła.
6. **Dwa zegary przy nickach.** Tak wyglądała runda 1. Jeden zegar szachowy z dźwignią to jedno spojrzenie: widać, czyja tura i ile czasu zostało. Do tego trzy nośniki stanu: dźwignia (kształt), kolor tarczy i ikona ▸.
7. **Lamperia i wnętrze z PRL.** Odrzucone jako kicz. Z epoki zostało tylko linoleum i składana plansza.

## 5. Edytor nicku

- Telefon: arkusz dolny z dużą wizytówką, w której jest pole tekstowe (16 px+, tu 22 px, więc iOS nie powiększa strony). Arkusz siedzi przy dolnej krawędzi i podnosi się razem z klawiaturą (`interactive-widget=resizes-content` albo VisualViewport), więc pole zostaje nad klawiaturą (AC-5).
- Komputer: ta sama wizytówka jako dymek przypięty do wizytówki w nagłówku. To „twoja” kartka, nie modal na środku sali, a tło jest tylko lekko przygaszone.
- Walidacja wg D13 / AC-3, liczona w znakach (code points) po przycięciu spacji z brzegów. Nie ma błędu „nick zajęty”, bo nicki nie są unikalne (AC-4). Opis mówi wprost: „Ktoś inny może mieć taki sam.”

| Przypadek | Komunikat (pl) | Klucz |
|---|---|---|
| spacja albo znak o zerowej szerokości | Bez spacji. Zamiast niej wstaw _ albo -. | `nick.error.space` |
| < 3 | Za krótki. Nick ma od 3 do 20 znaków. | `nick.error.tooShort` |
| > 20 | Za długi. Nick ma od 3 do 20 znaków. | `nick.error.tooLong` |
| niedozwolony znak | Znak „{char}” nie przejdzie. Wolno: litery, cyfry, _ i -. | `nick.error.char` |
| zablokowany | Tego nicku nie wypiszemy na wizytówce. Wybierz inny. | `nick.error.blocked` |

## 6. Najważniejsze teksty (propozycje kluczy)

| Klucz | pl | en (szkic) |
|---|---|---|
| `lobby.shelf.rearrange` / `.done` | Przestaw pudełka / Gotowe | Rearrange boxes / Done |
| `lobby.shelf.wrapped` | W folii czekają jeszcze: {list}. | Still in shrink-wrap: {list}. |
| `lobby.shelf.wrappedTap` | {game} {jest/są} jeszcze w folii. Rozpakujemy wkrótce. | {game} is still in shrink-wrap. Coming soon. |
| `lobby.hall.title` | Sala warcabowa | Checkers hall |
| `lobby.hall.count` | {n} stolików czeka na drugą osobę. Stuknij wolne krzesło. (ICU plural) | {n} tables waiting for a second player. Tap an empty chair. |
| `lobby.table.freeChair` / `.youPlay` | Wolne krzesło / zagrasz {color} | Empty chair / you play {color} |
| `lobby.table.create` | Rozstaw stolik | Set up a table |
| `lobby.table.fold` | Złóż stolik | Fold the table |
| `lobby.empty` | Pusta sala. Rozstaw stolik, a ktoś zaraz się dosiądzie. | Empty hall. Set up a table and someone will join. |
| `game.turn.you` / `.them` | Twój ruch / Ruch przeciwnika | Your move / Opponent's move |
| `game.hint.select` / `.target` | Stuknij pion, potem pole. / Stuknij jedno z zaznaczonych pól. | Tap a piece, then a square. / Tap one of the marked squares. |
| `game.mustCapture` | Musisz bić. Zaznaczone piony mają bicie. | You must capture. |
| `game.notebook` | Zapis partii i czat | Score sheet and chat |
| `game.leave.title` / `.body` / `.confirm` / `.stay` | Wstać od stolika? / Wyjście oznacza poddanie partii. / Wyjdź i poddaj / Zostań przy stoliku | Leave the table? / Leaving resigns the game. / Leave and resign / Stay |

**Odchylenia od specu do decyzji Artura:** spec nazywa akcję „Utwórz stół”, a anulowanie „Anuluj”. Kierunek proponuje „Rozstaw stolik” i „Złóż stolik”. Zachowanie się nie zmienia, zmienia się tylko copy, więc jeśli kierunek wygra, trzeba zaktualizować AC-8, AC-10 i AC-14. Pozostałe kluczowe teksty („Twój ruch”, „Poddaj się”, „Przeciwnik rozłączony”, „Ponowne łączenie…”, „Wyjście oznacza poddanie partii”) są zgodne ze specem.

## 7. Plansza i interakcja (skrót)

- Plansza ma 360 px przy 360 px szerokości (pole 45 px, AC-27). Ramka pojawia się dopiero na desktopie, poza obszarem pól.
- Zgięcie składanej planszy to dwie linie 0,03 pola przez środek. Służy tylko charakterowi i nie niesie informacji.
- Piony widziane z góry mają rowki (słoje krążka). Damka to ten sam krążek z podwójnym brzegiem i koroną w kontrastowym kolorze, więc różni się kształtem. Wersja z dwoma przesuniętymi krążkami (stos) po renderze wyglądała jak zbite bierki odłożone na pole i została odrzucona.
- Na telefonie w pionie plansza jest dosunięta do „Twój ruch”. Luz nad nią zajmuje przeciwnik widziany z góry, który siedzi po drugiej stronie stołu. Na wysokich telefonach (≥ 680 px) rosną też zegar, „Twój ruch” i przyciski akcji.
- Zaznaczenie: pion uniesiony o 0,06 pola plus podwójny pierścień (biały i tusz). Ruch: kropka. Bicie: pierścień. Obowiązkowe bicie: pierścień przerywany. Ostatni ruch: biała ramka wewnątrz pola plus żółte tło. Fokus klawiatury: kwadratowa podwójna ramka.
- Tap‑to‑select i tap‑to‑place przez Pointer Events, `touch-action:none` tylko na planszy. Klawiatura: roving tabindex, strzałki, Enter/Spacja, Esc.
- Ruchy animują `transform` (250 ms), a zbite piony znikają przez `opacity` (150 ms). Przy `reduced-motion` czas wynosi 0.

## 8. Ryzyka wdrożenia (Vue + Tailwind v4 + SVG)

1. **Dwa zewnętrzne fonty** (Anybody zmienny plus Atkinson) to ok. 60–90 kB WOFF2. Trzeba self-hostować z podzbiorem latin + latin-ext, dać `font-display: swap`, a dla Anybody przyciąć osie (np. `wdth` 70–125, `wght` 600–900). W przeciwnym razie zagrożony jest budżet LCP. Krój systemowy z design systemu trzeba świadomie zastąpić osobnym PR-em z tokenami.
2. **Regał zależy od proporcji pudełek.** Każda nowa gra potrzebuje formatu pudełka (szerokość, wysokość, kolor, wzór grzbietu). To dane w konfiguracji gry, nie kod, ale ktoś musi je zaprojektować. Przy dużej liczbie gier (>15) trzeba będzie przemyśleć przewijanie regału w poziomie wewnątrz półki.
3. **Tekst pionowy** (`writing-mode: vertical-rl` + `rotate(180deg)`) działa wszędzie, ale czytniki ekranu muszą dostać nazwę z `aria-label` przycisku. Wizualny napis jest `aria-hidden`.
4. **Półki rysowane gradientem** (`repeating-linear-gradient` w rytmie wysokości wiersza) są tanie, ale wymagają stałej wysokości slotu. Przy powiększeniu tekstu do 200 % napisy na grzbietach mogą nie zmieścić się w pudełku. Potrzebny wariant dla `font-size` użytkownika (np. przejście na poziome etykiety przy dużym tekście, przez container query na wysokość).
5. **FLIP przy przestawianiu** to ok. 20 linii (albo `<TransitionGroup>` z `move-class` w Vue, które robi to samo). Nie potrzeba biblioteki.
6. **Stoliki z lekkim obrotem** (±1,6°) obracają też tekst wizytówki. Na ekranach o niskiej gęstości może to dawać rozmyte literki. W razie problemów obracamy tylko blat, a wizytówkę zostawiamy prosto.
7. **Czytelność w ciemnym motywie.** Lampy to tylko gradient pod stolikiem, a tekst stoi na papierze albo na ciemnej podłodze. Każdą parę trzeba przepuścić przez `contrast.mjs`, zwłaszcza `--tusz-2` na `--lino` z plamą światła.
8. **Arkusz nad klawiaturą** (AC-5) wymaga `interactive-widget=resizes-content` w meta viewport albo obsługi `visualViewport`. Na iOS to drugie jest pewniejsze.
9. **Plansza z HTML-ową siatką na SVG.** Interakcja i a11y idą przez siatkę `role="grid"` z 32 polami, a rysunek przez SVG `aria-hidden`. Dwie warstwy muszą mieć dokładnie tę samą geometrię, co zapewnia jeden kontener `aspect-ratio: 1`.
10. **Copy z metafory** („Rozstaw stolik”, „Złóż stolik”, „Wolne krzesło”) wymaga zgody Artura i aktualizacji specu. Angielska wersja (Kibitz) musi mieć własny dowcip, a nie dosłowne tłumaczenie.
