# Kierunek „Pierwsza partia”

Runda 3, nowoczesny minimalizm. Makieta: [`index.html`](index.html) (`?screen=lobby|nick|game`, `?state=nowy|powracajacy`, `?theme=light|dark`, `?chrome=0`, dla partii też `?step=start|bicie|rozlaczony|koniec`, dla lobby `?tables=0`). Podgląd 12 ramek: [`preview.html`](preview.html).

## Idea

Projektujemy dla osoby, która jest tu pierwszy raz: przyszła z linku od znajomego, nie zna serwisu i może nie pamiętać zasad warcabów. Nie ma samouczka ani karuzeli powitalnej. Interfejs uczy przez działanie: pod planszą (na telefonie) albo w panelu bocznym (na desktopie) stoi **jedno zdanie** mówiące, co teraz zrobić. Zdanie zmienia się razem z sytuacją na planszy: „Stuknij jeden ze swoich jasnych pionów”, potem „Teraz stuknij kropkę”, przy pierwszym biciu „Bicie jest obowiązkowe”. Każda podpowiedź pokazuje się raz i znika po pierwszym użyciu. Można je wyłączyć jednym stuknięciem albo w menu „Więcej”.

Gdy podpowiedzi są wyłączone albo już zużyte, to samo miejsce zostaje **wskaźnikiem tury**: „Twój ruch.” plus ostatni ruch przeciwnika. Linia narratora jest więc stałym elementem układu, a nie dymkiem dodanym na wierzch. Nie zasłania planszy i nie przesuwa układu.

Lobby też dawkuje: nowy gracz widzi jedną grę (warcaby) z otwartymi stołami i jeden zwinięty wiersz „Pozostałe gry wkrótce (6)”. Powracający widzi pełną listę, ulubione na górze tej samej listy.

## Zasady

1. **Jedno zdanie na raz.** Na ekranie partii jest najwyżej jedna podpowiedź. Tekst ma tytuł (co zrobić) i jedno zdanie wyjaśnienia (dlaczego).
2. **Podpowiedź wskazuje też na planszy.** Gdy narrator mówi „stuknij pion”, piony, które mogą się ruszyć, dostają cienką białą obwódkę. Gdy mówi „bicie jest obowiązkowe”, piony, które muszą bić, mają przerywaną obwódkę. Tekst i plansza mówią to samo.
3. **Jedna barwa marki: malina.** Przycisk główny, aktywny zegar, tło podpowiedzi (wersja jasna), gwiazdka ulubionych, kropka wybranej gry. Nigdzie indziej.
4. **Zaokrąglenia z hierarchią, nie jeden promień.** Im większa i bardziej „zewnętrzna” powierzchnia, tym większy promień (tabela tokenów niżej).
5. **Bez kart.** Lobby to lista z liniami, nie siatka kafelków. Jedyne powierzchnie tonalne: grupa stołów, panel wybranej gry na desktopie, linia podpowiedzi.
6. **Ruch tylko w odpowiedzi.** Ruch przeciwnika (250 ms), własny ruch (150 ms), przesunięcie gry do ulubionych (FLIP 200 ms), arkusz (200 ms), drgnięcie narratora przy niedozwolonym stuknięciu (300 ms). Przy `prefers-reduced-motion` wszystko natychmiast, arkusze tylko zanikają.
7. **Czajka raz.** Logo (sylwetka z czubem i jedną kreską w kolorze marki) i ekran wygranej. Nic więcej.

## Tokeny

### Kolory

| Token | Jasny | Ciemny | Użycie |
|---|---|---|---|
| `--bg` | `#FAF8F7` | `#18141A` | tło |
| `--tint` | `#F3EEEF` | `#231D24` | grupa stołów, przyciski ciche, panel |
| `--line` | `#E4DCDF` | `#3A3139` | linie list (dekoracyjne) |
| `--ink` | `#241C21` | `#F4EEF1` | tekst, fokus |
| `--muted` | `#6C6067` | `#B9ADB4` | tekst pomocniczy |
| `--edge` | `#8E8288` | `#8A7D85` | obrys pól i przełączników |
| `--accent` (malina) | `#B3294F` | `#F07D9C` | akcja główna, aktywny zegar |
| `--on-accent` | `#FFFFFF` | `#18141A` | tekst na akcencie |
| `--accent-soft` | `#F8E3E8` | `#3B2230` | tło podpowiedzi |
| `--low` | `#F5B83D` | `#F5B83D` | zegar < 10 s (z klepsydrą i dziesiątymi) |
| `--danger` | `#A1221F` | `#FF8E86` | poddanie, błędy |
| `--warn` / `--warn-soft` | `#7A4B00` / `#FBEFD6` | `#F2C46B` / `#3A2E16` | przeciwnik rozłączony |

Kontrasty policzone ręcznie wzorem WCAG (do sprawdzenia skryptem `docs/ux/scripts/contrast.mjs` przed wdrożeniem): `--ink`/`--bg` ok. 16:1 i 14:1; `--muted`/`--tint` 5,2:1 i 7,6:1; biały na malinie 6,3:1; ciemny na malinie (ciemny motyw) 7,0:1; malina jako tekst na `--bg` 5,9:1 i 7,0:1; malina na `--accent-soft` 5,1:1 i 5,6:1; `--edge` do `--bg` 3,5:1 i 4,6:1; `--ink` na `--low` 9,5:1.

Malina zamiast terakoty: jest ciepła i swojska (malinowy sok, malinowa landrynka), ale nie wpada w klisze „ciepłego kremu z terakotą”. Neutralne mają lekki śliwkowy odcień, żeby ciemny motyw nie był zimną czernią.

### Plansza (wspólna dla motywów)

| Token | Wartość | Kontrast |
|---|---|---|
| pole jasne | `#EFE7E3` | do pola ciemnego 3,7:1 |
| pole ciemne (grywalne) | `#86707A` | biały pion 4,6:1, ciemny pion 3,4:1, białe współrzędne 4,55:1 |
| ostatni ruch | wypełnienie `#A38C95` + biała ramka wewnętrzna | ramka jest nośnikiem stanu |
| pion jasny | `#FFFFFF`, obrys `#2B2028`, rowek wewnętrzny | kształt, nie faktura |
| pion ciemny | `#2B2028`, rowek jasny | |
| damka | ten sam pion + korona + drugi pierścień | różnica kształtem |
| kropka ruchu | biała, obrys ciemny | |
| pierścień końca bicia (AC-22) | biały pierścień + cienki ciemny | |
| musi bić | przerywany pierścień biały + ciemny | |
| fokus klawiatury | ramka kwadratowa ciemna + biała | |

Plansza nie używa maliny (zasada z design system §2.2: plansza jest wspólna dla marek).

### Typografia

Jeden krój: **Atkinson Hyperlegible Next** (Google Fonts, latin-ext, wagi 400/500/700/800). Zaprojektowany przez Braille Institute dla czytelności: wyraźnie różne `I l 1`, `O 0`, otwarte kształty. To uzasadnienie wprost z briefu: osoba pierwszy raz w serwisie, często na telefonie w ruchu. Ma charakter (lekko nieregularne, „ludzkie” zakończenia), a cyfry zegara z `tabular-nums` się nie trzęsą.

| Rola | Rozmiar / interlinia | Waga |
|---|---|---|
| powitanie lobby | 32/37 (desktop 40/46) | 800, tracking −0,02 em |
| nazwa gry w liście | 22/26 | 700 |
| tytuł arkusza | 22 | 800 |
| tytuł podpowiedzi | 20 (desktop 25) | 800 |
| tekst | 16–17/1,45 | 400 |
| pomocniczy | 14–15 | 400–500 |
| zegar | 30 (desktop 44) | 800, tabular |

Skala ok. 1,25. Bez wersalików, bez etykiet nad nagłówkami.

### Promienie (hierarchia)

| Token | Wartość | Gdzie |
|---|---|---|
| `--r-xl` | 28 px | arkusz dolny (górne rogi), panel wybranej gry na desktopie, dialog |
| `--r-lg` | 20 px | grupa stołów, linia podpowiedzi, plansza na desktopie, popover nicku |
| `--r-md` | 14 px | przyciski, wiersz stołu, pole tekstowe, zegar |
| `--r-sm` | 10 px | opcja w przełączniku segmentowym (wewnątrz `--r-md`) |
| `--r-full` | pigułka | tylko przycisk nicku i przełącznik on/off |
| 0 | | plansza na telefonie (od krawędzi do krawędzi) |

### Odstępy

Skala 4 px. Najczęściej 8 / 12 / 16 / 24; sekcje 28–40; na desktopie odstęp kolumn 56. Cele dotyku 44–52 px, odstęp ≥ 8 px.

## Szkice

### Lobby, 360 px, nowy gracz

```
┌──────────────────────────────────┐
│ (czajka) Partyjka   PL [Gość-4821✎]│
│                                    │
│ Zagrajmy w warcaby.                │
│ Stuknij stół, żeby usiąść          │
│ naprzeciw. Zasady podpowiemy       │
│ w trakcie gry.                     │
│────────────────────────────────────│
│ Warcaby •                          │
│ 4 stoły czekają                    │
│ Czekają na przeciwnika             │
│ ╭────────────────────────────────╮ │
│ │ Jagoda-W                5+3  › │ │
│ │ ○ grasz białymi                │ │
│ │ Lucek                   3+2  › │ │
│ │ ◐ kolor losowo                 │ │
│ │ ...                            │ │
│ ╰────────────────────────────────╯ │
│ Pozostałe gry wkrótce (6)       ⌄  │
│────────────────────────────────────│
│ [Załóż stół]  [   Zagraj teraz   ] │  ← przypięte, strefa kciuka
└──────────────────────────────────┘
```

Powracający: „Cześć, Bronka.”, pełna lista 7 gier, ★ Warcaby i ★ Młynek na górze, gwiazdka przy każdej grze. Stuknięcie gwiazdki przesuwa wiersz na górę (FLIP 200 ms).

### Lobby, 1280 px

```
(czajka) Partyjka                                       PL [Bronka ✎]

Cześć, Bronka.               ╭───────────────────────────────────────────╮
Ulubione gry trzymamy        │ Warcaby                    [Zagraj teraz] │
na górze.                    │ Plansza 8×8, zasady międzynarodowe.       │
                             │ ╭───────────────────────────────────────╮ │
─────────────────────────    │ │Własny stół [3+2|5+3|10+5] [Losowo|B|C]│ │
▌★ Warcaby •          ★      │ │                          [Załóż stół] │ │
  4 stoły czekają            │ ╰───────────────────────────────────────╯ │
─────────────────────────    │ Czekają na przeciwnika                    │
 ★ Młynek             ★      │ ╭───────────────────────────────────────╮ │
  wkrótce                    │ │Jagoda-W     ○ grasz białymi     5+3  ›│ │
─────────────────────────    │ │Lucek        ◐ kolor losowo      3+2  ›│ │
  Szachy              ☆      │ │Wiktor_88    ● grasz czarnymi   10+5  ›│ │
  ...                        │ ╰───────────────────────────────────────╯ │
                             ╰───────────────────────────────────────────╯
     ~380 px                                    reszta szerokości
```

### Partia, 360 × 740

```
┌──────────────────────────────────┐
│ ● Jagoda-W                ┌────┐ │  64
│   czarne                  │5:00│ │
├──────────────────────────────────┤
│                                  │
│        plansza 360 × 360         │  pole 45 px
│        (od krawędzi do krawędzi) │
│                                  │
├──────────────────────────────────┤
│ ○ Gość-4821 (ty)          ┏━━━━┓ │  64   aktywny zegar: malina + ▸
│   Pierwszy ruch: zostało 24 s ┃▸4:57┃│
│ ╭──────────────────────────────╮ │
│ │ Stuknij jeden ze swoich      │ │  ~92  linia narratora
│ │ jasnych pionów.              │ │       (tło malinowe-jasne = podpowiedź)
│ │ Obwódka pokazuje piony...    │ │
│ │ Wyłącz podpowiedzi           │ │
│ ╰──────────────────────────────╯ │
│ [ Remis ] [ Anuluj partię ] [⋯]  │  68 + safe-area
└──────────────────────────────────┘
```

Suma stałych elementów ok. 300 px, więc plansza ma pełne 360 px przy wysokości od ok. 680 px. Przy 640 px wysokości narrator kurczy się do 72 px (media query), plansza ma wtedy ok. 344 px (zob. ryzyka).

Telefon w poziomie (844 × 390): plansza z lewej (wysokość ekranu), po prawej kolumna: przeciwnik, narrator, ja, akcje. Lista ruchów tylko w „Więcej”.

### Partia, 1280 × 800

```
┌───────────────────────────────────────────────┬────────────────────────┐
│                                               │ ● Jagoda-W     ┌──────┐│
│                                               │   czarne       │ 5:00 ││
│                                               ├────────────────────────┤
│                                               │╭──────────────────────╮│
│          plansza 752 × 752                    ││ Bicie jest           ││
│          (promień 20)                         ││ obowiązkowe.         ││
│                                               ││ Pion w przerywanej   ││
│                                               ││ obwódce musi...      ││
│                                               ││ Wyłącz podpowiedzi   ││
│                                               │╰──────────────────────╯│
│                                               │ Ruchy (2)              │
│                                               │ 1. c3–d4   f6–e5       │
│                                               │                        │
│                                               ├────────────────────────┤
│                                               │ ○ Gość-4821 (ty) ┏━━━━┓│
│                                               │   Twój ruch      ┃4:51┃│
│                                               │[Zaproponuj remis][Poddaj się][⋯]│
└───────────────────────────────────────────────┴────────────────────────┘
```

Podpowiedzi na desktopie nie są dymkami. To spokojny blok w panelu, w tym samym miejscu przez całą partię.

### Edytor nicku

Telefon: arkusz dolny (promień 28), tytuł „Twój nick”, jedno pole 52 px z autofokusem, pod nim zasada „Od 3 do 20 znaków: litery, cyfry, _ i -.” i licznik `9/20`, przycisk „Zapisz nick” na całą szerokość. `interactive-widget=resizes-content` w meta viewport trzyma arkusz nad klawiaturą bez przesuwania lobby (AC-5). Desktop: popover 380 px przypięty pod przyciskiem nicku, bez przyciemnienia tła.

Walidacja zgodna z AC-3 i D13 (NFC, przycięcie brzegów, długość w punktach kodowych, `\p{L}\p{N}_-`). Nicki nie są unikalne (AC-4), więc nie ma komunikatu „nick zajęty”. Komunikaty (ikona ⚠ + tekst + czerwony obrys 2 px, nie tylko kolor):

| Przypadek | Tekst |
|---|---|
| < 3 znaki | Za krótki. Nick musi mieć co najmniej 3 znaki. |
| > 20 znaków | Za długi. Nick może mieć najwyżej 20 znaków. |
| spacja / znak zerowej szerokości | Bez spacji. Zamiast niej użyj _ albo -. |
| inny znak | Dozwolone są tylko litery, cyfry, _ i -. |
| zablokowany | Tego nicku nie można użyć. Wybierz inny. |

Błąd pokazuje się po opuszczeniu pola albo przy zapisie, potem aktualizuje się na żywo (nie krzyczymy w trakcie pisania). Wyjątek: przekroczenie 20 znaków od razu.

## Ścieżka nowego gracza

| Krok | Co widzi | Stuknięcia |
|---|---|---|
| 0 | Otwiera link. Lobby: „Zagrajmy w warcaby.”, lista stołów, na dole „Zagraj teraz”. Nick „Gość-4821” nadany sam (AC-1). | 0 |
| 1 | Stuka „Zagraj teraz” (albo konkretny stół). Dołącza do stołu, w którym dostaje białe, więc zaczyna. Plansza, zegary, narrator: „Stuknij jeden ze swoich jasnych pionów.”, piony z ruchem mają obwódkę. | **1** |
| 2 | Stuka pion. Pion lekko się unosi, kropki pokazują pola. Narrator: „Teraz stuknij kropkę.” | 2 |
| 3 | Stuka kropkę. Pierwszy ruch wykonany. Narrator: „Ruch przeciwnika. Jego czas płynie u góry…” | **3** |
| 4 | Przeciwnik odpowiada (animacja 250 ms, ostatni ruch w ramkach). Gdy pojawia się bicie: „Bicie jest obowiązkowe.” i przerywane obwódki. | |
| 5 | Kolejne podpowiedzi tylko przy nowych sytuacjach: bicie wielokrotne („Bij dalej.”), pierwsza damka („Masz damkę.”). Potem narrator mówi już tylko „Twój ruch.” | |

Na planszy gracz jest po **1 stuknięciu**, a pierwszy ruch wykonuje po **3** (1 + zaznacz + postaw). Dwa ostatnie stuknięcia to sam ruch, którego nie da się skrócić bez przeciągania.

Jeśli nikt nie czeka: pusty stan „Nikt teraz nie czeka. Załóż stół, a ktoś zaraz się dosiądzie.” z przyciskiem „Załóż stół”. Arkusz ma rozsądne domyślne ustawienia (5+3, losowo), więc to też są 2 stuknięcia do czekania.

## Stany pokryte w makiecie

- Lobby: nowy / powracający, rozwinięte „Pozostałe gry wkrótce”, wybrana gra „wkrótce”, brak stołów (`?tables=0`), mój czekający stół z „Anuluj” (inne stoły wyłączone, AC-9). Po ok. 3,5 s ktoś się dosiada i startuje partia.
- Partia: start z timerem pierwszego ruchu, „Anuluj partię” przy `Ply == 0` (bez potwierdzenia, D15), potem „Poddaj się” z potwierdzeniem (akcja bezpieczna „Graj dalej” na dole i z fokusem). Remis: wysłany, odrzucony, zablokowany do własnego ruchu (AC-34). Niedozwolone stuknięcie: „Musisz bić.” albo „Ten pion nie ma teraz ruchu.” z drgnięciem narratora i wibracją. Bicie wielokrotne (kropki kolejnych lądowań, pierścień pola końcowego, ✕ na zbitych). Zegar < 10 s: żółte tło, klepsydra, dziesiąte. Przeciwnik rozłączony z odliczaniem. Wynik w arkuszu (czajka tylko przy wygranej), „Zobacz planszę” zamyka arkusz.
- „Więcej”: lista ruchów (telefon), Podpowiedzi, Wibracje, Język, Opuść stół (po pierwszym ruchu z potwierdzeniem „Wyjście oznacza poddanie partii.”).

Przeciwnik w makiecie to prosty skrypt: w trybie nowego gracza w dwóch pierwszych odpowiedziach chętnie „podstawia” pion, żeby pokazać podpowiedź o biciu. Silnik w makiecie upraszcza zasady (nie sprawdza remisów), prawdziwe zasady są w silniku C#.

## Odrzucone po przeglądzie planu

| Pierwszy pomysł | Dlaczego odrzucony | Co zamiast |
|---|---|---|
| Karuzela powitalna „Jak grać” przed pierwszą partią | Dodaje stuknięcia przed grą, nikt jej nie czyta | podpowiedzi w chwili, gdy są potrzebne |
| Dymki (coach marks) nad planszą na telefonie | Zasłaniają piony dokładnie tam, gdzie gracz patrzy; skaczą przy obrocie | stała linia narratora pod planszą |
| Siatka kafelków gier z ikonami | Klasyczny „SaaS-owy” zestaw kart; przy jednej dostępnej grze to sześć martwych kafli | typograficzna lista, „wkrótce” zwinięte |
| Inter + niebieski przycisk + szare tło z białymi kartami | Domyślny minimalizm, bez marki | Atkinson Hyperlegible Next, malina, jedna płaszczyzna |
| Krem + szeryf + terakota | Klisza „ciepłego” projektu, brief zakazuje terakoty | chłodnawy, lekko śliwkowy neutral + malina |
| Druga barwa (żółta) dla „twojego ruchu” | Dwie ciepłe barwy konkurują; żółty zostaje tylko jako ostrzeżenie | aktywny zegar w malinie + ▸ + słowa „Twój ruch” |
| Kółka z inicjałami jako awatary | Szablon; gość nie ma zdjęcia | mały krążek w kolorze bierek |
| Przycisk „Zagraj” w każdym wierszu stołu | Hałas; cały wiersz jest celem | wiersz = przycisk, szewron jako jedyny znak |
| Osobna zakładka „Ulubione” | Brief: ulubione w tej samej liście | gwiazdka przesuwa grę na górę |
| Czajka jako przewodnik mówiący podpowiedzi | Metafora i dekoracja, czego Artur nie chce | czajka tylko w logo i przy wygranej |

## Copy (wybór kluczy i18n)

| Klucz | pl | en |
|---|---|---|
| `lobby.hello.new` | Zagrajmy w warcaby. | Let's play draughts. |
| `lobby.hello.newSub` | Stuknij stół, żeby usiąść naprzeciw. Zasady podpowiemy w trakcie gry. | Tap a table to sit down. We'll explain the rules as you play. |
| `lobby.hello.back` | Cześć, {nick}. | Hi, {nick}. |
| `lobby.hello.backSub` | Ulubione gry trzymamy na górze. Gwiazdka dodaje kolejne. | Your favourite games stay on top. Tap the star to add more. |
| `lobby.soon.toggle` | Pozostałe gry wkrótce ({n}) | More games coming soon ({n}) |
| `lobby.soon.note` | {game} jest w drodze. Oznacz grę gwiazdką, a będzie na górze listy. | {game} is on its way. Star it and it will sit at the top. |
| `lobby.waiting` | Czekają na przeciwnika | Waiting for an opponent |
| `lobby.empty` | Nikt teraz nie czeka. Załóż stół, a ktoś zaraz się dosiądzie. | Nobody's waiting right now. Open a table and someone will join. |
| `lobby.playNow` | Zagraj teraz | Play now |
| `lobby.create` | Załóż stół | Open a table |
| `lobby.youGet.white` / `.black` / `.random` | grasz białymi / grasz czarnymi / kolor losowo | you play white / you play black / random colour |
| `game.hint.select` | Stuknij jeden ze swoich jasnych pionów. | Tap one of your light pieces. |
| `game.hint.selectSub` | Obwódka pokazuje piony, które mogą się ruszyć. | The outline shows which pieces can move. |
| `game.hint.place` | Teraz stuknij kropkę. | Now tap a dot. |
| `game.hint.placeSub` | Pion idzie po skosie, o jedno pole do przodu. | Pieces move diagonally, one square forward. |
| `game.hint.capture` | Bicie jest obowiązkowe. | Capturing is compulsory. |
| `game.hint.captureSub` | Pion w przerywanej obwódce musi przeskoczyć pion przeciwnika. | The piece with a dashed outline must jump the opponent's piece. |
| `game.hint.multi` | Bij dalej. | Keep jumping. |
| `game.hint.king` | Masz damkę. | You have a king. |
| `game.hint.off` | Wyłącz podpowiedzi | Turn off tips |
| `game.turn.mine` / `.theirs` | Twój ruch. / Ruch przeciwnika. | Your move. / Opponent's move. |
| `game.illegal.mustCapture` | Musisz bić. | You must capture. |
| `game.firstMove` | Pierwszy ruch: zostało {s} s | First move: {s} s left |
| `game.draw.short` / `.full` | Remis / Zaproponuj remis | Draw / Offer a draw |
| `game.draw.declined` | Przeciwnik odrzucił remis. Możesz zaproponować znowu po swoim ruchu. | Draw declined. You can offer again after your move. |
| `game.resign.confirmTitle` | Poddać partię? | Resign this game? |
| `game.resign.keepPlaying` | Graj dalej | Keep playing |
| `game.oppGone` | Przeciwnik rozłączony. Czekamy jeszcze {t}. Potem wygrywasz przez porzucenie. | Opponent disconnected. Waiting {t} more, then you win by abandonment. |
| `nick.title` / `.save` | Twój nick / Zapisz nick | Your nickname / Save nickname |

Reszta tekstów jest w makiecie. Żaden tekst nie zawiera nazwy marki; nazwa w logo pochodzi z `useBrand()`.

## Dostępność

- Fokus: 3 px w kolorze `--ink`, odsunięty 2 px (w ciemnym motywie jasny). Zamiast niebieskiego `--focus` z obecnego design systemu, bo pierścień w kolorze tekstu ma > 14:1 do tła w obu motywach. Do decyzji przy zmianie tokenów.
- Plansza: jeden przystanek Tab, strzałki przesuwają kwadratową ramkę fokusu, Enter/Spacja = stuknięcie, Esc = odznaczenie, pole ogłaszane w regionie live („d4, biały pion”). Docelowo `role="grid"` jak w design system §6.6 (makieta używa `role="application"` dla prostoty).
- Narrator ma swój region live: zmiana tury i podpowiedzi są ogłaszane raz. Tytuł dokumentu dostaje „(Twój ruch)”.
- Stan nigdy tylko kolorem: aktywny zegar ma ▸ i słowa w linii statusu, mało czasu ma klepsydrę i dziesiąte, „musi bić” ma przerywaną linię, błąd nicku ma ikonę i tekst.
- Przełączniki `role="switch"`, segmenty `role="radiogroup"` ze strzałkami, arkusze z pułapką fokusu, Esc i powrotem fokusu.
- `touch-action: none` tylko na planszy; reszta strony zachowuje powiększanie.

## Ryzyka wdrożenia (Vue + Tailwind v4 + SVG)

1. **Font.** Atkinson Hyperlegible Next to ok. 25–35 kB na wagę (latin + latin-ext, woff2). Trzy wagi (400/700/800) zmieszczą się w budżecie, ale trzeba je hostować samemu (`@fontsource` albo pliki w `public/`), z `font-display: swap` i preloadem jednej wagi. Obecny design system zakłada font systemowy, więc to zmiana tokenów w osobnym PR. Trzeba sprawdzić `tnum` w finalnej wersji kroju; w razie braku zegar dostaje stałą szerokość cyfr przez `min-width` w `ch`.
2. **Logika podpowiedzi** to osobny, czysty composable (`useHints`): wejście to stan partii (legalne ruchy, zaznaczenie, częściowa ścieżka, `ply`), wyjście to klucz podpowiedzi. „Widziane” trzymamy w `localStorage` per urządzenie (gość nie ma konta), a przełącznik „Podpowiedzi” też tam. Do testów jednostkowych (Vitest), bez DOM.
3. **Domyślny stan „nowy / powracający”** trzeba ustalić z backendem: najprościej „brak ulubionych i brak rozegranych partii na tym urządzeniu” = nowy. Ulubione w MVP tylko lokalnie. To zmiana zakresu względem specu 0001 (lobby z wieloma grami nie jest w MVP), więc wymaga decyzji Artura i aktualizacji specu.
4. **Wysokość 360 × 640.** Plansza spada do ok. 344 px (pole 43 px, AC-27 wymaga 44). Rozwiązanie: na niskich ekranach narrator chowa drugie zdanie i ma 56 px. Do sprawdzenia w Playwright na profilu 360 × 640.
5. **Animacja ruchu w SVG.** `transform` CSS na `<g>` działa w Chromium i WebKit, ale jednostki to jednostki `viewBox`. W komponencie trzeba trzymać stałe `id` bierek (klucz `v-for`), inaczej Vue przerysuje element i animacja zniknie.
6. **Zaokrąglona plansza na desktopie** wymaga `overflow: hidden` na `<svg>` albo `clip-path` na kontenerze; na telefonie plansza jest bez zaokrągleń (od krawędzi do krawędzi).
7. **`[hidden]` i klasy z `display`.** Makieta ma globalne `[hidden]{display:none !important}` i prefiksy klas `lb-`, `gm-`, `nk-`, `sh-`, `mn-`, `rs-`. W Vue to i tak załatwia `v-if` / `v-show`, ale reguła warta przeniesienia do `base.css`.
8. **Klawiatura ekranowa przy nicku.** `interactive-widget=resizes-content` działa w Chromium; iOS Safari go ignoruje, więc arkusz potrzebuje `visualViewport` jako zapasu.
9. **Przeciąganie** jest w makiecie pominięte (tylko stuknięcia). Pointer Events zgodnie z design system §6.5.
