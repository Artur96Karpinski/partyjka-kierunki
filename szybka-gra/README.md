# Kierunek „Szybka gra”

Runda 3. Makieta: [index.html](index.html) (`?screen=lobby|nick|game`, `?theme=light|dark`, `?chrome=0`, dodatkowo `?lobby=tables|one|empty|loading|own|ingame`, `?game=my|their|first|low|offer|oppoff|reconnect|over`, `?nick=ok|short|chars|blocked`). Podgląd 12 ramek: [preview.html](preview.html).

## Idea

**Jedna decyzja na ekran.** Lobby to nie katalog, tylko pytanie z gotową odpowiedzią: wielkie „Warcaby”, pod spodem tempo i to, co się stanie („2 osoby czekają na rywala. Dosiądziesz od razu.”), a w strefie kciuka jeden przycisk **Zagraj teraz**. System dosadza do najstarszego czekającego stołu albo zakłada nowy w domyślnym tempie. Lista gier leży niżej, krótka i cicha. Otwarte stoły i własne tempo/kolor to druga warstwa: na telefonie szuflada za linkiem „Wolisz wybrać stół albo tempo?”, na desktopie spokojna prawa kolumna. Nick nie zaczepia nikogo: gość gra jako „Gość-2614”, a zmiana jest jednym stuknięciem w chip w rogu.

Odważna jest tylko jedna rzecz: **typografia nazwy gry** (Bricolage Grotesque, wąska szerokość, optyczny rozmiar 96) i jedna barwa, **malina**, która zawsze znaczy „teraz ty działasz”: przycisk Zagraj teraz, aktywny zegar, napis „Twój ruch”. Reszta to papier, atrament i odstępy.

## Zasady

1. Każdy ekran ma jedną główną akcję w kolorze maliny. Lobby: Zagraj teraz. Nick: Zapisz nick. Partia: nic, bo akcją jest ruch na planszy (malina jest tu na zegarze, nie na przycisku).
2. Malina nie dekoruje. Jeśli coś jest malinowe, to znaczy „teraz” albo „ty”.
3. Bez kart, cieni i teł sekcji. Struktura to odstępy i linie włosowe tam, gdzie oddzielają pozycje listy.
4. Ruch tylko w odpowiedzi na działanie: przesunięcie gry po gwiazdce (200 ms, FLIP), uniesienie zaznaczonego piona (100 ms), mój ruch (150 ms), ruch przeciwnika (250 ms), arkusze (200 ms). Przy `prefers-reduced-motion` wszystko natychmiast, arkusze tylko zanikają (100 ms).
5. Czajka pojawia się dwa razy: w logo (głowa z czubem) i w jednym momencie: pustym stanie stołów albo wygranej.
6. Plansza jest płaska i rozpoznawalna przez kształt: pion = dysk z cienkim wewnętrznym pierścieniem, damka = ten sam dysk z koroną i mocniejszym pierścieniem. Bez gradientów i faktur.

## Tokeny

### Kolor

| Token | Jasny | Ciemny | Rola |
|---|---|---|---|
| `--paper` | `#FBF9FA` | `#1C1419` | tło (lekko różowa biel / śliwkowa czerń, nie neutralna szarość) |
| `--raise` | `#FFFFFF` | `#261C22` | arkusze, popover |
| `--ink` | `#2A1B26` | `#F4EDF1` | tekst, pierścień fokusu (śliwkowy atrament, nie czerń) |
| `--muted` | `#6E5F69` | `#B9A9B3` | tekst pomocniczy (5,7:1 / 7,9:1) |
| `--line` | `#E8E0E5` | `#3A2E35` | linie włosowe (dekoracyjne) |
| `--line-strong` | `#8C7C86` | `#8E7E88` | obrys pól i przycisków (3,7:1 / 4,6:1) |
| `--accent` (malina) | `#C0275B` | `#FF7AA6` | jedna barwa marki: Zagraj teraz, aktywny zegar, „Twój ruch” |
| `--on-accent` | `#FFFFFF` | `#1C1419` | tekst na malinie (5,7:1 / 7,3:1) |
| `--accent-soft` | `#F9E3EB` | `#3D2030` | wybrany segment, mój stół, aktywna zakładka |
| `--danger` | `#B3261E` | `#FF8A80` | poddanie, błąd nicku, mało czasu (z design systemu) |
| `--warn` / `--warn-soft` | `#7A4B00` / `#FBF0DC` | `#F2C46B` / `#3A2D16` | rozłączenie, ponowne łączenie |

Plansza (identyczna w obu motywach): pole jasne `#F1EAEE`, ciemne `#86707D` (wrzosowe), pion biały `#FFFFFF` z obrysem `#2A1B26`, pion czarny `#2A1B26`. Policzone ręcznie wzorem WCAG: jasne/ciemne pole 3,8:1, biały pion/ciemne pole 4,5:1, czarny pion/ciemne pole 3,6:1, białe współrzędne na ciemnym polu 4,5:1, współrzędne `#5A4652` na jasnym 7,3:1. Ostatni ruch: biała ramka wewnętrzna 0,06 pola (nośnik) + 16% bieli. Zaznaczenie: podwójny pierścień biały + atrament. Cel: kropka (ruch) albo pierścień (bicie). Przed wdrożeniem trzeba to przepuścić przez `docs/ux/scripts/contrast.mjs`.

### Krój

Jeden: **Bricolage Grotesque** (Google Fonts, latin-ext, zmienne osie: grubość 200–800, szerokość 75–100, rozmiar optyczny 12–96). Ma ciepło i lekką nieregularność, która pasuje do „partyjki”, a przy dużym rozmiarze optycznym i szerokości 84% robi z nazwy gry znak. Cyfry zegara nie polegają na `tnum` (nie potwierdziłem, że krój go ma): każda cyfra siedzi w komórce o stałej szerokości `.58em`, więc zegar nie skacze.

Skala (zbliżona do klasycznej skali Bringhursta): 14 · 15 · 16 · 18 · 21 · 28 · 36 · 44 · 64 · 128 px.
- 128 / 64: nazwa gry w lobby (desktop / telefon), 760, szerokość 84%, światło -0,03em
- 44 / 36: mój zegar (desktop / telefon); 32 / 28 zegar przeciwnika
- 36: nagłówek wyniku
- 21: „Twój ruch”, Zagraj teraz, tytuły arkuszy
- 18: wiersze gier, meta pod nazwą gry, pole nicku
- 16: tekst, 15: pomocniczy, 14: podpowiedzi

### Odstępy, promienie

Skala 4 px; najczęściej 8 / 12 / 16 / 20 / 28; desktop: kolumny z przerwą 96 px. Promienie mówią o hierarchii: 10 px kontrolki, 14 px przycisk główny, 20 px arkusze, 22 px chip nicku. Wiersze list nie mają promienia.

## Szkice

### Lobby, 360×740

```
+------------------------------------+
| (czajka) Partyjka    PL [Gość-2614✎]|
|                                    |
| Warcaby                            |  64 px, wąski krój
| 5 min + 3 s za ruch, kolor losowy  |
| • 3 osoby czekają na rywala.       |
|   Dosiądziesz od razu.             |
| Wolisz wybrać stół albo tempo?     |  link -> szuflada
|                                    |
| Gry                                |
| ---------------------------------- |
| ● Warcaby                       ★  |  ulubione na górze
| ○ Szachy              wkrótce   ☆  |
| ○ Chińczyk            wkrótce   ☆  |
| ...                                |
| Gwiazdka przenosi grę na górę.     |
|====================================|
| [          Zagraj teraz          ] |  przypięty, 64 px
+------------------------------------+
```

### Lobby, 1280×800

```
+---------------------------------------------------------------+
| (czajka) Partyjka                  PL  [Grasz jako Gość-2614 ✎]|
|                                        |                      |
| Warcaby                                | Czekają przy         |
| (128 px)                               | warcabach 3          |
| 5 min + 3 s za ruch, kolor losowy      | -------------------- |
| • 3 osoby czekają na rywala.           | Kropka_88    ● czarne|
| [   Zagraj teraz   ]                   | 5 min + 3 s          |
|                                        | Wojtas       ◐ losowo|
| Gry                                    | Zosia-Mrówka ○ białe |
| ● Warcaby                          ★   |                      |
| ○ Szachy             wkrótce       ☆   | Własny stół          |
| ...                                    | Tempo [3+2][5+3✓][10+5]
|                                        | Kolor [Białe][Czarne][Losowo✓]
|                                        | [Załóż stół]         |
+---------------------------------------------------------------+
```

### Partia, 360×740

```
+------------------------------------+
| <       Warcaby 5 min + 3 s      ≡ |  56; tu też wjeżdża baner
| ● Kropka_88                  3:58  |  60
| Ruch przeciwnika                   |
| +--------------------------------+ |
| |                                | |
| |          plansza 360           | |
| |                                | |
| +--------------------------------+ |
| ○ Gość-2614 (ty)        [▸ 4:12]   |  84, zegar w malinie gdy mój ruch
| Twój ruch                          |
| [Zaproponuj remis] [ Poddaj się ]  |  72 + safe-area
+------------------------------------+
```
56 + 60 + 360 + 84 + 72 = 632 px, zostaje zapas na paski przeglądarki. ≡ otwiera szufladę Ruchy / Czat.

### Partia, 1280×800

```
+--------------------------------------------+-----------------+
|                                            | < Warcaby 5+3   |
|                                            | ● Kropka_88 3:58|
|            plansza 720×720                 |-----------------|
|                                            | Ruchy | Czat    |
|                                            | 1. c3–d4 f6–g5  |
|                                            | ...             |
|                                            |-----------------|
|                                            | ○ Gość-2614 (ty)|
|                                            | Twój ruch [4:12]|
|                                            | [Remis][Poddaj] |
+--------------------------------------------+-----------------+
```

Telefon w poziomie (844×390): plansza po lewej na całą wysokość, prawa kolumna jak na desktopie, ale ruchy/czat zostają w szufladzie.

## Ścieżka nowego gracza

1. Otwiera stronę. Dostaje nick „Gość-2614” bez formularza (AC-1). Widzi „Warcaby”, informację, że ktoś czeka, i przycisk Zagraj teraz. **0 stuknięć.**
2. Stuka **Zagraj teraz** (1). Przycisk pokazuje „Szukam stołu…” (≤ 1 s). Jeśli ktoś czeka, od razu trafia na planszę. Jeśli nikt, w tym samym miejscu widzi „Czekasz na rywala” z przyciskiem „Anuluj stół”.
3. Na planszy stuka swój pion (2): podświetla się z możliwymi polami. Stuka pole (3): **pierwszy ruch wykonany.**

Od wejścia do planszy: 1 stuknięcie. Od wejścia do pierwszego ruchu: 3 (1 + zaznacz + postaw); przeciąganiem 2. Wybór konkretnego stołu: 2 stuknięcia (link + wiersz). Własny stół z innym tempem i kolorem: link + tempo + kolor + Załóż stół = 4 (AC-12: tempo i kolor mieszczą się w 3).

## Stany w makiecie

- Lobby: czekają 3 stoły, czeka 1 stół, nikt nie czeka (pusty stan z czajką w stołach, Zagraj teraz zakłada stół), ładowanie (szkielety + „Sprawdzam, kto czeka…”), mój stół czeka (wiersz „Twój stół” + „Anuluj” obok, w dolnym pasku „Czekasz na rywala” + „Anuluj stół”), trwa moja partia (pasek w kolorze `accent-soft` + przycisk „Wróć do partii”).
- Nick: poprawny, za krótki, niedozwolony znak, zablokowany. Walidacja startuje po pierwszym opuszczeniu pola albo zapisie, nie przy każdej literze. Brak błędu „nick zajęty” (AC-4, D13). Telefon: arkusz dolny, pole na górze arkusza, więc zostaje nad klawiaturą (AC-5). Desktop: popover pod chipem, bez przyciemniania tła.
- Partia: twój ruch, ruch przeciwnika (przeciwnik rusza się sam), pierwszy ruch z odliczaniem 30 s (przycisk „Anuluj partię” bez potwierdzenia), mało czasu (zegar `danger` + klepsydra + format `8,4`), propozycja remisu (baner na miejscu górnego paska: Odrzuć / Przyjmij, nie zasłania planszy ani zegarów), przeciwnik rozłączony (baner z odliczaniem 60 s, ikona przekreślonej sieci przy nicku), ponowne łączenie (nakładka na planszę, mój zegar z przerywanym obrysem), koniec partii (arkusz: czajka tylko przy wygranej, Rewanż / Wróć do lobby).
- Bicie obowiązkowe: stuknięcie piona bez bicia pokazuje komunikat „Musisz bić…” i dwa krótkie pulsy przerywanego pierścienia na pionach, które mogą bić. Bicie wielokrotne: pion zostaje zaznaczony, cele pokazuje pierścień.

## Copy i klucze i18n

| Klucz | pl | en |
|---|---|---|
| `lobby.play` | Zagraj teraz | Play now |
| `lobby.searching` | Szukam stołu… | Finding a table… |
| `lobby.meta` | {tempo} za ruch, {color} | {tempo} per move, {color} |
| `lobby.status.many` | {count} czekają na rywala. Dosiądziesz od razu. (plural ICU) | {count} waiting for an opponent. You'll join right away. |
| `lobby.status.one` | {nick} czeka na rywala. Dosiądziesz od razu. | {nick} is waiting for an opponent. You'll join right away. |
| `lobby.status.none` | Teraz nikt nie czeka. Założysz stół, a rywal dosiądzie. | Nobody's waiting right now. We'll open a table for you. |
| `lobby.more` | Wolisz wybrać stół albo tempo? | Rather pick a table or time control? |
| `lobby.waiting` | Czekasz na rywala | Waiting for an opponent |
| `lobby.cancelTable` | Anuluj stół | Cancel table |
| `lobby.inGame` | Trwa twoja partia z {nick} | Your game with {nick} is on |
| `lobby.backToGame` | Wróć do partii | Back to the game |
| `lobby.games` | Gry | Games |
| `lobby.soon` | wkrótce | soon |
| `lobby.favHint` | Gwiazdka przenosi grę na górę listy. | The star moves a game to the top. |
| `lobby.tables` | Czekają przy warcabach | Waiting at checkers |
| `lobby.empty.title` | Teraz nikt nie czeka | Nobody's waiting |
| `lobby.empty.body` | Załóż stół, a ktoś do ciebie dosiądzie. | Open a table and someone will join you. |
| `lobby.own` | Twój stół | Your table |
| `table.new` | Własny stół | Your own table |
| `table.tempo` / `table.color` | Tempo / Twój kolor | Time control / Your colour |
| `table.white` / `black` / `random` | Białe / Czarne / Losowo | White / Black / Random |
| `table.you.white` / `black` / `random` | grasz białymi / grasz czarnymi / kolor losowo | you play white / black / random colour |
| `table.rules` | Warcaby 8×8, zasady międzynarodowe. Minuty na partię plus sekundy doliczane po każdym ruchu. | 8×8 checkers, international rules. Minutes per game plus seconds added after each move. |
| `table.create` | Załóż stół | Open table |
| `nick.title` | Twój nick | Your nickname |
| `nick.label` | Tak zobaczą cię inni gracze | This is how other players see you |
| `nick.help` | 3–20 znaków: litery, cyfry, _ i - | 3–20 characters: letters, digits, _ and - |
| `nick.err.space` | Bez spacji. Zamiast niej użyj _ albo - | No spaces. Use _ or - instead |
| `nick.err.short` | Za krótki. Potrzeba co najmniej 3 znaków | Too short. At least 3 characters |
| `nick.err.long` | Za długi. Najwyżej 20 znaków | Too long. 20 characters max |
| `nick.err.chars` | Dozwolone są tylko litery, cyfry, _ i - | Only letters, digits, _ and - |
| `nick.err.blocked` | Tego nicku nie można użyć. Wybierz inny | This nickname isn't allowed. Pick another |
| `nick.save` / `nick.saved` | Zapisz nick / Nick zapisany | Save nickname / Nickname saved |
| `nick.note` | Nicki mogą się powtarzać. Przy stole twój ma dopisek „(ty)”. | Nicknames can repeat. At the table yours is marked "(you)". |
| `game.yourTurn` | Twój ruch | Your move |
| `game.theirTurn` | Ruch przeciwnika | Opponent's move |
| `game.waitingMove` | Czekasz na ruch | Waiting for their move |
| `game.firstMove` | Twój ruch, zostało {s} s | Your move, {s} s left |
| `game.mustCapture` | Musisz bić. Zaznaczone piony mają bicie. | You must capture. The marked pieces can. |
| `game.offerDraw` / `game.drawSent` | Zaproponuj remis / Remis zaproponowany | Offer a draw / Draw offered |
| `game.drawOffer` | {nick} proponuje remis | {nick} offers a draw |
| `game.accept` / `game.decline` | Przyjmij / Odrzuć | Accept / Decline |
| `game.resign` / `game.abort` | Poddaj się / Anuluj partię | Resign / Cancel game |
| `game.resign.title` | Poddać partię? | Resign this game? |
| `game.resign.body` | {nick} dostanie zwycięstwo. | {nick} will get the win. |
| `game.keepPlaying` | Graj dalej | Keep playing |
| `game.leave.title` / `body` / `yes` | Opuścić stół? / Wyjście oznacza poddanie partii. / Wyjdź i poddaj | Leave the table? / Leaving means resigning. / Leave and resign |
| `game.oppOffline` | Przeciwnik rozłączony. Czekamy na powrót jeszcze {time} | Opponent disconnected. Waiting {time} more |
| `game.reconnecting` | Łączę ponownie… | Reconnecting… |
| `game.log` / `moves` / `chat` | Ruchy i czat / Ruchy / Czat | Moves and chat / Moves / Chat |
| `game.noMoves` | Jeszcze nikt się nie ruszył. | No moves yet. |
| `result.win` / `loss` / `draw` / `aborted` | Wygrana / Przegrana / Remis / Partia anulowana | Win / Loss / Draw / Game cancelled |
| `result.rematch` / `result.lobby` | Rewanż / Wróć do lobby | Rematch / Back to lobby |

Formy bez rodzaju (zasada 6 design systemu). Nazwa marki tylko z `{brand}`.

## Dostępność

- Cele dotyku ≥ 44 px (przycisk główny 64, wiersze stołów 64, gry 52, segmenty 48), odstęp ≥ 8 px.
- Fokus: pierścień 3 px w kolorze atramentu (`--ink`), odsunięty 2 px, niezależny od marki. Na planszy podwójna ramka pola (atrament + biel).
- Plansza: `role="grid"`, wiersze `row`, grywalne pola `gridcell` z etykietą „c3, biały pion, zaznaczony, możliwy ruch”; roving tabindex, strzałki, Enter/Spacja, Esc. Region `aria-live` ogłasza ruch przeciwnika i wynik.
- Segmenty to natywne radio (strzałki działają bez JS). Gwiazdki: `aria-pressed` + pełna etykieta „Dodaj do ulubionych: Szachy”. Gry „wkrótce”: `aria-disabled`, stuknięcie daje krótki komunikat.
- Arkusze: `role="dialog"`/`alertdialog`, pułapka fokusu, Esc, powrót fokusu; w potwierdzeniu poddania fokus startuje na „Graj dalej”, a ta bezpieczna akcja jest na dole (bliżej kciuka).
- Żaden stan nie stoi na samym kolorze: aktywny zegar ma ▸, mało czasu ma klepsydrę i inny format, rozłączenie ma ikonę i tekst, wybrany segment ma ✓, wybrana gra ma wypełnione kółko.

## Co odrzuciłem po przeglądzie planu

1. **Kremowe tło i terakota.** Pierwszy szkic wziął akcent Partyjki z design systemu (`#B4432A`) na ciepłym kremie. To dokładnie najczęstszy „wygenerowany” zestaw. Zamieniłem na różowawą biel i malinę: dalej ciepło i swojsko (sok malinowy, nie salon), ale własne. Zmiana akcentu marki to osobna decyzja Artura i osobny PR tokenów.
2. **Siatka kafli z ikonami gier** (2 kolumny, ikona w kółku, „Zagraj” w każdym kaflu). Zamieniona na cichą listę tekstową z jedną gwiazdką. Kafle krzyczałyby równo z przyciskiem głównym.
3. **Krój monospace na zegary.** Zamiast drugiej rodziny: stałe komórki cyfr w tym samym kroju.
4. **Licznik „1 248 graczy online” pod nazwą gry.** Zamieniony na zdanie, które mówi, co się stanie po stuknięciu.
5. **Osobna sekcja „Ulubione”.** Brief wymaga jednej listy; gwiazdka przesuwa grę na górę z krótką animacją.
6. **Awatary z inicjałami przy graczach.** Kolor bierek (mini-dysk) mówi więcej i zajmuje mniej.
7. **Akcent na planszy** (malinowe zaznaczenie i ostatni ruch). Plansza zostaje wspólna dla marek, jak w design systemie §6.

## Ryzyka wdrożenia (Vue + Tailwind v4 + SVG)

- **Zagraj teraz to zmiana zachowania spoza specu.** Spec (AC-6–16) zakłada wybór stołu albo „Utwórz stół” przypięty na dole (AC-10). Szybka gra potrzebuje reguły dopasowania („najstarszy czekający stół w tym tempie; jeśli brak, dowolny; jeśli brak, nowy stół 5+3 losowo”) i obsługi wyścigu z AC-17 po stronie serwera (jedno wywołanie `QuickPlay`, nie dwa kroki w kliencie). Wymaga decyzji Artura i aktualizacji specu.
- **Nowy akcent i krój** to zmiana tokenów i decyzji z design systemu (§2.2 kolory zatwierdzone, §2.3 krój systemowy dla budżetu). Bricolage jako zmienny font z latin-ext to ok. 60–90 kB woff2; trzeba go hostować samemu, z `font-display: swap`, preloadem i podzbiorem, i sprawdzić LCP. Jeden plik zmienny zamiast kilku grubości.
- **Ulubione** trzeba gdzieś trzymać: dla gościa `localStorage`, później konto. Kolejność listy nie może skakać przy ładowaniu (CLS), więc ulubione czytamy przed pierwszym renderem.
- **Lista stołów w szufladzie** dzieli komponent z prawą kolumną desktopu; w Vue jeden komponent, a „szuflada vs kolumna” to klasy zależne od breakpointu, jak w makiecie. Uwaga na BUG-003 (lista przesuwa się pod palcem): zamrożenie aktualizacji przy wciśniętym wskaźniku musi działać też w szufladzie.
- **Plansza** w makiecie używa CSS `transform` na elementach SVG w jednostkach `px` = jednostki użytkownika. Działa w Chromium, WebKit i Firefoksie, ale warto potwierdzić to Playwrightem na WebKit. Logika ruchów w makiecie jest uproszczona (bez reguły bicia maksymalnego); w aplikacji legalne ruchy przychodzą z serwera.
- **`[hidden]` i kolizje klas:** makieta ma `[hidden] { display: none !important }` i prefiksy `lb-`, `tb-`, `nk-`, `gm-`. W Vue z Tailwindem odpowiednik to `v-show`/`v-if` zamiast atrybutu.
- **Baner w miejscu górnego paska** (remis, rozłączenie) ma stałą wysokość 56 px, więc nie przesuwa planszy. Długie tłumaczenia (np. en/de) muszą się zmieścić w dwóch liniach przy 360 px.
- **Ciemny motyw:** plansza jest jasna także w ciemnym motywie (spójność z design systemem); jeśli na żywo będzie razić, rozważyć przyciemnienie tylko jasnych pól (np. `#D9CFD4`) i ponownie policzyć kontrasty.
