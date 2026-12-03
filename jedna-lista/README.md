# Kierunek „Jedna lista”

Runda 3 (nowoczesny minimalizm). Makieta: [`index.html`](index.html) (`?screen=lobby|nick|game`, `?theme=light|dark`, `?chrome=0`), podgląd 12 ramek: [`preview.html`](preview.html).

## Idea

Cała aplikacja to **jedna spokojna lista, która rozwija się w miejscu**. Gry są wierszami złożonymi z dużej typografii, a nie kartami. Stuknięcie w grę rozwija ją na miejscu: pod nazwą pojawiają się otwarte stoły i „Załóż stół”. Nie ma przejścia na inny ekran ani modala. Na desktopie ta sama lista zostaje po lewej, a rozwinięta gra otwiera się obok jako drugi, równorzędny obszar (master–detail) z dużym tytułem i oddychającymi odstępami. Jedynym „obrazkiem” w lobby jest mały geometryczny znak każdej gry (fragment jej planszy albo karty). Całą robotę robią krój, skala i rytm odstępów.

Ta sama zasada działa dalej. Edytor nicku na desktopie otwiera się pod nickiem, a nie jako okno na środku. Potwierdzenie „Poddaj” zamienia pasek akcji w pytanie w tym samym miejscu, bez dialogu nad planszą.

## Zasady

1. **Jedna lista, jeden poziom.** Bez zakładek, bez sekcji „Ulubione”. Przypięta gra wskakuje na górę tej samej listy ruchem 260 ms (FLIP, tylko `transform`). Grupę przypiętych oddziela wyłącznie większy odstęp (20 px), bez nagłówka.
2. **Jedna główna akcja na ekran.** W lobby jest to „Załóż stół” (na telefonie przypięte na dole w strefie kciuka, AC-10), a w partii plansza. Reszta to tekst albo cichy obrys.
3. **Hierarchię niesie typografia, nie ramki.** Gry dostępne mają nazwę w kolorze tekstu (600), a gry „wkrótce” w kolorze pomocniczym (500). Otwarta gra ma nazwę i znak w barwie marki. Między wierszami nie ma linii, są tylko odstępy.
4. **Liczby to typografia.** Tempo stołu (`5+3`) stoi po prawej jako duża liczba tabelaryczna zamiast pigułki „Zagraj”. Cały wiersz stołu to jeden cel dotyku.
5. **Ruch tylko w odpowiedzi na działanie:** przypięcie (260 ms), rozwinięcie gry (180 ms, zanik + 6 px), arkusz (200 ms), ruch bierki (250 ms), zbicie (150 ms). Przy `prefers-reduced-motion` wszystkie czasy wynoszą 0.
6. **Czajka występuje dwa razy:** w logo i przy wygranej (w arkuszu wyniku). Nigdzie więcej.

## Tokeny

**Krój:** jeden, [Schibsted Grotesk](https://fonts.google.com/specimen/Schibsted+Grotesk) (400–800, latin-ext). To groteska z prasowym rodowodem: ma wyraźny charakter w dużych stopniach (zwarte „a”, „g”, ostre zakończenia), dobrze składa polskie znaki diakrytyczne i ma cyfry tabelaryczne do zegarów (`font-variant-numeric: tabular-nums`).

| Rola | Stopień / interlinia | Waga |
|---|---|---|
| Tytuł gry w panelu (desktop) | 64 / 64, tracking −0,04 em | 700 |
| Zegar (telefon / desktop) | 36 / 40 · 44 / 48, tabular | 500, aktywny 700 |
| Nazwa gry w liście | 26 / 30 (desktop 28 / 32), tracking −0,022 em | 600 (wkrótce: 500) |
| „Twój ruch” | 22 / 28 (desktop 26 / 32) | 700 |
| Tempo stołu | 22 (desktop 28), tabular | 600 |
| Nick przy stole, pasek gracza | 18 / 24 (desktop 21 / 28) | 600 |
| Tekst, przyciski | 16–17 / 24 | 400 / 600 |
| Pomocniczy | 15 / 20–22 | 400 |

**Barwa:** jedna, śliwka. Tło jest prawie białe z lekkim śliwkowym odcieniem, a nie kremowe. Tekst ma barwę „śliwkowej czerni”, a nie `#111`.

| Token | Jasny | Ciemny | Kontrast (liczony wzorem WCAG, do tła) |
|---|---|---|---|
| `--bg` | `#F7F5F6` | `#19141A` | — |
| `--surface` (arkusze) | `#FFFFFF` | `#221B23` | — |
| `--raise` (wciśnięcie, hover) | `#EEE8EC` | `#2D242E` | — |
| `--text` | `#231A21` | `#F1ECEF` | 15,6 : 1 / 15,3 : 1 |
| `--muted` | `#6A6067` | `#ABA0A8` | 5,5 : 1 / 6,6 : 1 |
| `--control` (obrysy kontrolek) | `#8C7F88` | `#8E828C` | 3,5 : 1 / 4,9 : 1 |
| `--accent` (śliwka) | `#7A2E63` | `#E7A6D3` | 8,0 : 1 / 8,5 : 1 |
| `--on-accent` | `#FFFFFF` | `#19141A` | 8,8 : 1 / 9,3 : 1 do akcentu |
| `--accent-soft` (mój stół) | `#F1E4EC` | `#3A2536` | akcent na nim 7,0 / 7,2 |
| `--danger` | `#A3261F` | `#FF8F84` | 6,8 : 1 / ok. 8 : 1 |
| `--focus` | = `--text` | = `--text` | pierścień 3 px z odsunięciem 2 px |

**Plansza** (wspólna dla motywów i marek, płaska, bez gradientów i faktur):

| Token | Wartość | Kontrast |
|---|---|---|
| pole jasne / ciemne | `#E7E2D9` / `#78736A` (kamień) | 3,65 : 1 |
| pion jasny / ciemny | `#FBFAF7` + obrys `#2A2228` / `#2A2228` | do pola ciemnego 4,5 : 1 / 3,3 : 1 |
| współrzędne | `#5A534B` na jasnym, `#FFFFFF` na ciemnym | 5,9 : 1 / 4,7 : 1 |
| podpowiedź (kropka) | `#F4F1EA` + obrys `#2A2228` | 4,2 : 1 do pola |

Bierka to koło 0,76 pola z wewnętrznym pierścieniem 0,44 pola. Ten pierścień czyni z koła „warcabowy” pion bez faktury. **Damka** ma koronę z trzema zębami w miejscu pierścienia, więc różni się kształtem. Zaznaczenie to podwójny pierścień (jasny i ciemny), ruch zwykły kropka, bicie pierścień, a obowiązkowe bicie przerywana obwódka. Ostatni ruch oznacza jasna ramka pola. Każdy stan ma nośnik inny niż kolor.

**Odstępy:** skala 4, 8, 12, 16, 20, 24, 32, 48, 56, 64, 96. Na telefonie margines boczny wynosi 20 px, a treść panelu jest wcięta o 50 px (do linii nazwy gry). Na desktopie marginesy mają 64 px, a odstęp między listą i panelem 96 px.
**Promienie:** 10 (pola wyboru), 12 (przyciski, wiersze), 20 (górne rogi arkuszy). Karty nie istnieją, więc nie ma też „jednego promienia na wszystkim”.
**Cień:** tylko pod pływającymi elementami na desktopie (edytor nicku, arkusz wyniku). Lista i panel nie mają żadnego.

## Szkice

### Lobby, 360 px

```
┌────────────────────────────────┐
│ ⟡ Partyjka          Gość-4821 ✎│
│ Wybierz grę, a zobaczysz, kto  │
│ czeka na partyjkę.             │
│                                │
│ ▣ Warcaby                    ⊥ │  ← otwarta: nazwa w śliwce
│   4 stoły czekają              │
│      Wiśnia                5+3 │
│      ○ zagrasz białymi         │
│      hetman_K              3+2 │
│      ◐ kolor losowy            │
│      Zosia-88             10+5 │
│      ● zagrasz czarnymi        │
│      …                         │
│      Nowy stół: 5+3, kolor     │
│      losowy.  Zmień            │
│ ♟ Szachy                     ⊥ │
│   Wkrótce                      │
│ ✣ Chińczyk                   ⊥ │
│ …                              │
├────────────────────────────────┤
│ [          Załóż stół        ] │  ← przypięty, strefa kciuka
└────────────────────────────────┘
```

### Lobby, 1280 px (master–detail)

```
 ⟡ Partyjka                                                Gość-4821 ✎
 Wybierz grę, a zobaczysz…
                                     Warcaby
 ▣ Warcaby                  ⊥        Plansza 8×8, bicie jest obowiązkowe…
   4 stoły czekają
 ♟ Szachy                   ⊥        [ Załóż stół ]  Nowy stół: 5+3, kolor losowy.  Zmień
   Wkrótce
 ✣ Chińczyk                 ⊥        Czekają na drugą osobę
 ⧉ Tysiąc                   ⊥        Wiśnia                                  5+3
 ◇ Makao                    ⊥        ○ zagrasz białymi
 ⚄ Kości                    ⊥        hetman_K                                3+2
 ⧈ Młynek                   ⊥        ◐ kolor losowy
     5 / 12 kolumn  ── 96 px ──           7 / 12 kolumn
```

### Partia, 360 × 740

```
┌────────────────────────────────┐
│ ‹  hetman_K               3:48 │  68
│    czarne, 8 bierek            │
│┌──────────────────────────────┐│
││                              ││
││     plansza 360 × 360        ││  pole 45 px
││                              ││
│└──────────────────────────────┘│
│ Twój ruch              ▐ 4:12 ▌│  68, aktywny zegar w śliwce
│ Gość-4821 (ty), białe          │
│ [ Ruchy ] [ Remis ] [ Poddaj ] │  52, strefa kciuka
└────────────────────────────────┘
  po „Poddaj”, w tym samym miejscu:
│ Poddać partię?                 │
│ Wygraną dostaje przeciwnik.    │
│ [ Graj dalej ] [ Poddaj się ]  │
```

### Partia, 1280 × 800

```
 ┌──────────────────────────────┐    hetman_K                3:48
 │                              │    czarne, 8 bierek
 │                              │    Ruchy
 │       plansza 720 × 720      │    1.  c3–d4   f6–g5
 │                              │    2.  g3–h4   b6–a5  …
 │                              │
 │                              │    Twój ruch             ▐4:12▌
 └──────────────────────────────┘    [  Remis  ] [  Poddaj  ]
                                 64 px         360 px
```

Telefon w poziomie (844 × 390): plansza po lewej (≈ 382 px), po prawej kolumna z paskami graczy i trzema przyciskami. „Ruchy” otwiera arkusz.

## Ścieżka nowego gracza

| Krok | Co widzi | Stuknięcia |
|---|---|---|
| 1 | Wchodzi na stronę i dostaje nick „Gość-4821” bez formularza (AC-1). Warcaby, jedyna dostępna gra, są już rozwinięte, a pod nimi widać czekające stoły. | 0 |
| 2 | Stuka wiersz stołu, np. „Wiśnia, 5+3, zagrasz białymi”. Partia startuje (AC-16). | **1** |
| 3 | Widzi „Twój ruch”, stuka pion. Pojawiają się kropki możliwych pól. | **2** |
| 4 | Stuka pole i wykonuje pierwszy ruch. | 3 |

Do planszy z możliwością ruchu dochodzi się **w 1 stuknięciu**, a pierwszy ruch wymaga 3. Jeśli nikt nie czeka: „Załóż stół” na dole (1) i ekran oczekiwania w tym samym wierszu („Twój stół, czekasz na drugą osobę”). Tempo i kolor zmienia się przez „Zmień” w najwyżej 3 stuknięciach (AC-12). Kiedy w przyszłości będzie więcej dostępnych gier, rozwinięta zostaje ostatnio grana gra, więc ścieżka się nie wydłuża.

## Stany (w makiecie albo opisane)

- **Lobby:** gra rozwinięta lub zwinięta; gra „wkrótce” po rozwinięciu pokazuje jedno zdanie i przycisk „Przypnij”. Mój czekający stół to wiersz na `--accent-soft` z „Anuluj” (bez potwierdzenia, AC-14); wtedy wiersze innych stołów są wyłączone, a pod nimi stoi zdanie, dlaczego (AC-9). Pusty stan (AC-8): sam tekst „Nikt jeszcze nie czeka. Załóż stół, a ktoś zaraz się dosiądzie.” z „Załóż stół” na dole. Ładowanie: szkielety trzech wierszy stołów w miejscu listy. Baner „Trwa twoja partia” z „Wróć” stoi nad listą jako pierwszy wiersz, a nie jako pływający pasek.
- **Nick:** podpowiedź „3–20 znaków: litery, cyfry, _ i -.”, licznik `n/20`, błędy pod polem (ikona + tekst + obrys 2,5 px): za krótki, za długi, spacja, niedozwolony znak, nick zablokowany. Nie ma błędu „nick zajęty”, bo nicki się powtarzają (AC-4, D13), i opis sheetu mówi to wprost. Błąd pojawia się dopiero po opuszczeniu pola albo po 3. znaku, żeby nie krzyczeć od pierwszej litery.
- **Partia:** mój ruch lub ruch przeciwnika (tekst w moim pasku plus wypełniony zegar strony, która ma ruch), zaznaczenie, możliwe pola, obowiązkowe bicie (przerywana obwódka plus toast „Musisz bić…” po stuknięciu złej bierki, wibracja 40 ms), bicie wielokrotne (ta sama bierka zostaje zaznaczona), damka, ostatni ruch, mało czasu (< 10 s: zegar `--danger`, format `9,4`), koniec (arkusz wyniku). Rozłączenie przeciwnika i ponowne łączenie mają opis w specu (UX 0001). W tym kierunku: linia statusu w pasku przeciwnika („Rozłączony, czekamy 0:52”), a przy własnym rozłączeniu nakładka `--scrim` tylko na planszy z tekstem „Łączymy ponownie…”.

## Copy (pl)

| Klucz | Tekst |
|---|---|
| `lobby.lead` | Wybierz grę, a zobaczysz, kto czeka na partyjkę. |
| `lobby.game.waiting` | {n} stół czeka / stoły czekają / stołów czeka |
| `lobby.game.soon` | Wkrótce |
| `lobby.game.soonBody` | Ta gra jest w przygotowaniu. Przypnij ją, a będzie na górze listy, kiedy ruszy. |
| `lobby.pin` / `lobby.unpin` | Przypnij na górze listy: {game} / Odepnij: {game} |
| `lobby.create` | Załóż stół |
| `lobby.newTable` | Nowy stół: {tempo}, {color}. |
| `lobby.change` | Zmień |
| `lobby.waitingHeading` | Czekają na drugą osobę |
| `lobby.color.white/black/random` | zagrasz białymi / zagrasz czarnymi / kolor losowy |
| `lobby.own.title` / `.body` | Twój stół / Czekasz na drugą osobę. {tempo}, {color}. |
| `lobby.own.blocked` | Żeby dosiąść się do innego stołu, najpierw anuluj swój. |
| `lobby.empty` | Nikt jeszcze nie czeka. Załóż stół, a ktoś zaraz się dosiądzie. |
| `nick.title` / `.desc` | Zmień nick / Tak zobaczą cię inni przy stole. Nicki mogą się powtarzać. |
| `nick.help` | 3–20 znaków: litery, cyfry, _ i -. |
| `nick.err.*` | Nick musi mieć co najmniej 3 znaki. · Nick może mieć najwyżej 20 znaków. · Bez spacji. Zamiast nich możesz użyć _ albo -. · Dozwolone są tylko litery, cyfry, _ i -. · Tego nicku nie można użyć. Wybierz inny. |
| `nick.saved` | Zapisano nick. |
| `game.yourTurn` / `game.theirTurn` | Twój ruch / Ruch: {nick} |
| `game.resign.q` / `.body` / `.yes` | Poddać partię? / Wygraną dostaje przeciwnik. / Poddaj się |
| `game.draw.q` / `.yes` / `.sent` | Zaproponować remis? / Zaproponuj / Wysłano propozycję remisu. |
| `game.leave.q` / `.body` | Opuścić stół? / Partia trwa, więc to oznacza poddanie. |
| `game.keepPlaying` | Graj dalej |
| `game.mustCapture` | Musisz bić. Bierki z przerywaną obwódką mają bicie. |
| `game.result.win/loss/draw` | Wygrana / Przegrana / Remis |
| `game.result.new` / `.look` | Nowa partia / Zobacz planszę |

## Co odrzuciłem po przeglądzie planu

- **Terakota z design systemu na kremowym tle.** Według skilla to najczęstszy „tell” wygenerowanego projektu (krem + glina), a w lobby z listą tekstu wyglądałaby jak blog. Zamiast niej śliwka: swojska (śliwki, powidła, nalewka), ciepła, a rzadko spotykana w grach. **To odstępstwo od zatwierdzonych kolorów marki (Q-B4), więc wymaga decyzji Artura.** Kibitz zachowałby zieleń czajki jako swój jedyny akcent.
- **Linie między wierszami listy** (hairline jak w gazecie). Rytm odstępów wystarcza, a linie robiły z listy tabelę.
- **Pigułka/strzałka „Zagraj” w każdym wierszu stołu.** Zastąpiłem ją dużą liczbą tempa, bo cały wiersz jest celem.
- **Nagłówek sekcji „Przypięte”.** Łamał zasadę jednej listy, więc grupę oddziela teraz tylko odstęp.
- **Modal potwierdzenia poddania.** Pasek akcji sam zamienia się w pytanie: kciuk już tam jest, a plansza nie znika pod szarą warstwą.
- **Inter / system-ui.** Zastąpiłem go jednym krojem z charakterem i cyframi tabelarycznymi.
- **Drewniana plansza z gradientem.** Płaski „kamień” z pierścieniem w bierce jest rozpoznawalny kształtem, bez faktury.
- **Awatar-kółko z inicjałem w pasku gracza.** Nick jako tekst wystarcza, a kolor bierek jest podany słownie.

## Ryzyka wdrożenia (Vue + Tailwind v4 + SVG)

1. **Przenoszenie panelu między listą a obszarem obok.** W Vue nie przenosimy węzła DOM jak w makiecie, tylko renderujemy `<GamePanel>` warunkowo w jednym z dwóch miejsc (`v-if` po `useMediaQuery('(min-width:1024px)')`) albo przez `<Teleport>`. Zmiana szerokości okna montuje panel od nowa, więc stan „Zmień” trzeba trzymać w store, nie w komponencie.
2. **FLIP przy przypinaniu.** `<TransitionGroup>` z `move-class` robi to samo, ale wiersz musi mieć stabilny `key`, a rozwinięty panel w środku wiersza zmienia jego wysokość. Trzeba sprawdzić, czy ruch nie „skacze” przy otwartej grze. Kolejność przypiętych zapisujemy w `localStorage` (gość) z kluczem gry.
3. **Font z Google Fonts a budżet LCP.** Lepiej hostować samemu (subset latin + latin-ext, `woff2`, `font-display: swap`, preload jednej wagi zmiennej). Przed wyborem trzeba potwierdzić, że plik zawiera `tnum`, bo bez tego zegar „pływa”.
4. **Arkusz nicku nad klawiaturą (AC-5).** `interactive-widget=resizes-content` działa w Chromium; w WebKit potrzebny jest `visualViewport` i przesunięcie arkusza o `innerHeight − visualViewport.height`. Do sprawdzenia na prawdziwym iPhonie.
5. **Stacking context.** Przyklejony nagłówek z `z-index` tworzy kontekst, więc arkusz w nim nie przykryje doku. W Vue arkusze idą przez `<Teleport to="body">`, a nie zostają w nagłówku.
6. **Przejścia `transform` w SVG.** Pozycja bierki przez CSS `translate(Xpx, Ypx)` w jednostkach `viewBox` działa w Chromium i WebKit, ale `<TransitionGroup>` dla bierek nie jest potrzebny: wystarczy klasa przejścia i klucz bierki (`id`), nie pozycja.
7. **Plansza w pionie ma zapas wysokości** (≈ 160 px przy 740). To celowe: przy 640 px wysokości wszystko nadal się mieści bez przewijania. Trzeba to sprawdzić zrzutem 360 × 640.
8. **Makieta upraszcza reguły** (damka przesuwa się o jedno pole, przeciwnik gra losowo). Reguły i tak pochodzą z silnika na serwerze.
