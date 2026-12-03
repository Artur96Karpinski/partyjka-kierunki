# Kierunek „Wycinanka” — Partyjka

Status: propozycja kierunku wizualnego (makieta, nie kod aplikacji) · 2026-12-02
Pliki: [`index.html`](index.html) (makieta: `?screen=lobby|nick|game`, `?theme=light|dark`, dla partii też `?state=my|their|low|offline`, dla lobby `?tables=0`), [`preview.html`](preview.html) (12 ramek: 3 ekrany × telefon/desktop × jasny/ciemny).

## 1. Idea

Polska wycinanka ludowa, ale jako współczesny interfejs, a nie skansen. Z **Kurpiów** bierzemy dyscyplinę: jednobarwny, spokojny papier dla całego „chromu” (nagłówki, listy, formularze). Z **Łowicza** bierzemy warstwy nasyconego koloru, ale tylko tam, gdzie toczy się zabawa: plansza, bierki, kafelki gier i czajka.

Jedna rzecz ma zostać w pamięci: **bierka jak wycięta rozeta z ząbkowanym brzegiem** na zielonych kwadratach naklejonych na różowy papier. Ten sam ząbek (rozeta albo zygzak nożyczek do ząbkowania) wraca w kilku miejscach: awatary, ramka planszy, górna krawędź arkusza, pasek aktywnego gracza. Nic poza tym nie jest ozdobą.

Ton: ciepły i swojski („Serduszkiem przypniesz grę na początek listy”, „Nikt teraz nie czeka. Załóż stół, a ktoś zaraz się dosiądzie.”), bez form rodzajowych (zasada 6 design systemu).

## 2. Tokeny

### 2.1 Paleta (jasny / ciemny)

Rdzeń to 6 barw papieru. Ciemny motyw to „czarny papier” wycinanki łowickiej, ale w odcieniu bakłażanu, a nie neutralnej czerni.

| Token | Jasny | Ciemny | Rola |
|---|---|---|---|
| `--paper` | `#F4F2F8` chłodna biel bibuły | `#17112B` granatowy papier | tło strony |
| `--sheet` / `--sheet-2` | `#FFFFFF` / `#EBE7F2` | `#241B3F` / `#30264F` | powierzchnie, segmenty |
| `--ink` | `#241433` bakłażan | `#F6F0FF` | tekst, „podklejka” (twardy cień papieru) |
| `--fuksja` | `#C8176A` | `#FF6FAE` | akcent marki: przycisk główny, aktywny zegar, tura |
| `--zielen` | `#0B7A4B` | (plansza bez zmian) | pola grywalne, dostępna gra |
| `--zolty` | `#F5C02E` | `#FFD24A` | podpowiedzi ruchu, mało czasu, damka |
| uzupełniające | kobalt `#2A44B8`, fiolet `#6A2C91` | `#9DB0FF`, `#C99BF0` | fokus (jasny), kafelki „wkrótce” |
| `--danger` | `#B42318` | `#FF8A7A` | poddanie, błąd |

Kontrasty (wzór WCAG 2.x, policzone ręcznie; przy wdrożeniu przepuścić przez `docs/ux/scripts/contrast.mjs`):

| Para | Jasny | Ciemny | Wymóg |
|---|---|---|---|
| `--ink` / `--paper` | 15,5:1 | 16,3:1 | 4,5 |
| `--ink-soft` (`#5B4E6B` / `#C3B8DA`) / `--paper` | 6,9:1 | 9,0:1 | 4,5 |
| `--on-fuksja` / `--fuksja` | 5,6:1 | 7,1:1 | 4,5 |
| `--fuksja` jako tekst / `--paper` | 5,0:1 | 7,1:1 | 4,5 |
| `--line-strong` (obrys pól) / `--sheet` | 4,0:1 | 4,4:1 | 3 |
| `--focus` / `--paper` (kobalt / żółty) | 7,2:1 | 12,7:1 | 3 |
| `--danger` / `--sheet` | 6,6:1 | 6,9:1 | 4,5 |

Kafelki gier „wkrótce” mają blade tinty (`#DDF1E6`, `#DFE4FA`, `#FBE0EC`, `#FBEFC6`, `#ECE0F5`, `#FCE3D3`; w ciemnym ich ciemne odpowiedniki), na nich tekst `--ink` i emblemat w mocnej barwie tintu (≥ 3:1).

### 2.2 Typografia

| Rola | Krój | Ustawienia | Dlaczego |
|---|---|---|---|
| Nagłówki, znak słowny, awatary | **Anybody** (Google Fonts, latin-ext) | `wght 800–850`, `font-stretch 120–130%` | szeroki, ciężki, płaski — litery wyglądają jak wycięte z jednego arkusza; oś szerokości pozwala zwęzić nagłówek na 360 px bez zmiany kroju |
| UI, tekst, zegary | **Signika** (Anna Giedryś, polska projektantka; latin-ext) | 400 / 600 / 700, oś `GRAD` −20 w ciemnym motywie | humanistyczny, czytelny w małych stopniach, dobre ogonki; oś GRAD kompensuje „rozlewanie się” jasnego tekstu na ciemnym tle |

Skala (klasyczna, wg Bringhursta, zaokrąglona do pikseli): 13 / 15 / **17 (tekst)** / 21 / 28 / 36 px, interlinia 18 / 21 / 25 / 27 / 32 / 40. Zegar: 30 px (telefon), 40 px (desktop), `tabular-nums`. Pola formularzy ≥ 16 px. Bez wersalików w etykietach, bez kroju mono.

Oba kroje mają podzbiór `latin-ext` (sprawdzone w `METADATA.pb` repozytorium google/fonts), czyli ąćęłńśźż. Ó jest w `latin`.

### 2.3 Kształty

Zamiast jednego promienia na wszystko — **hierarchia cięć**:

| Element | Kształt | Sens |
|---|---|---|
| Bierki, awatary | rozeta (12 / 10 ząbków) | „wycięte krążki” |
| Ramka planszy, górna krawędź arkusza | zygzak / falbanka nożyczek | brzeg arkusza papieru |
| Kafelki gier, wiersze stołów, zegary | `border-radius` + `corner-shape: bevel` (ścięte rogi) | papier cięty nożem |
| Przyciski, przyciski akcji | `corner-shape: scoop` (wklęsłe rogi) | „bilet” do kliknięcia |
| Pigułki (nick, „Zagraj”, serduszko) | pełne zaokrąglenie | małe elementy |

Cienie to **twarde przesunięte warstwy** (`3px 3px 0` w kolorze `--line` lub `--layer`), nigdy rozmyty szary cień — tak wygląda papier naklejony na papier. `corner-shape` działa w Chromium; w Safari/Firefox spada do zwykłych zaokrągleń (akceptowalne, bez zmiany układu).

### 2.4 Ruch

Bez animacji „na wejście”. Ruch tylko jako odpowiedź: własny ruch 150 ms, ruch przeciwnika 250 ms, arkusz 200 ms, przestawienie ulubionych (FLIP) 260 ms. Przy `prefers-reduced-motion` wszystko 0 ms, arkusze tylko zanikanie.

## 3. Plansza i bierki (warcaby 8×8, D1 specu)

- **Pola niegrywalne:** różowy papier `#F9D3E3` z małym czterolistnym kwiatkiem (dekoracja tylko tam, gdzie nigdy nie stoi bierka).
- **Pola grywalne:** zielony papier `#0B7A4B`, każdy kwadrat lekko obrócony (±0,7°, deterministycznie) i podłożony ciemniejszym różem — „ręcznie naklejone”. Kontrast róż/zieleń 3,97:1.
- **Ramka** (tylko gdy plansza ≥ 420 px, żeby na 360 px zachować pola 45 px, AC-27): zygzak w kolorze `--ink` (w ciemnym: jasny papier), pod nim pasek fuksji i żółci.
- **Pion biały:** biała rozeta 12 ząbków, pierścień fuksji, żółta kropka. Na zieleni 5,4:1.
- **Pion czarny:** bakłażanowa rozeta, żółty pierścień, fuksjowa kropka. Na zieleni 3,2:1.
- **Damka:** pod rozetą druga, żółta rozeta 16 ząbków (podwójny brzeg) + ośmioramienna gwiazda zamiast kropki. Różnica kształtem, nie kolorem.
- **Zaznaczona bierka:** biała gwiazda-słońce (16 promieni) z obrysem `--ink` pod bierką + uniesienie o 0,06 pola.
- **Możliwy ruch:** żółty romb z obrysem; **pole końcowe bicia:** pusty romb (żółty na ciemnym obrysie). Romb zamiast kropki — motyw wycinankowy i różny od zaznaczenia.
- **Obowiązkowe bicie:** przerywany biały pierścień.
- **Ostatni ruch:** biała ramka wewnątrz pola startowego i końcowego + przerywany „ślad” rozety na polu startowym.
- **Fokus klawiatury:** podwójna ramka pola (ciemna na zewnątrz, biała w środku), jak w design systemie §6.4.
- **Zbite:** w pasku gracza mini-rozeta koloru przeciwnika i licznik „×4”.

Plansza jest identyczna w obu motywach (zasada z design systemu §6), zmienia się tylko kolor zygzaka ramki.

## 4. Układ

### Lobby — telefon 360 px
```
┌──────────────────────────────────┐
│ [czajka] Partyjka   (K kuba_z… ✎)│ nagłówek 60 + safe-area
├──────────────────────────────────┤
│ W co gramy?                      │ Anybody 28
│ 214 osób online, 37 stołów w grze│
│ ┌──────┐┌──────┐┌──────┐         │ siatka 3 kol.; ulubione (♥) na górze
│ │▦ ♥  ││⚄  ♥ ││♜  ♡ │          │ Warcaby: pełny zielony papier, wycięty emblemat
│ │Warcaby││Kości ││Szachy│         │ „wkrótce”: blady tint, emblemat jako
│ │4 stoły││Wkrótce││Wkrótce│        │ przerywana linia „do wycięcia”
│ └──────┘└──────┘└──────┘         │
│ ♥ Serduszkiem przypniesz grę…    │
│ Warcaby: stoły czekają   4 stoły │
│ (B) Babcia_Hela  5+3, losowy [Zagraj]│ cały wiersz = 1 cel (≥ 64 px)
│ (Z) Zdzichu_z_działki …   [Zagraj]│
├──────────────────────────────────┤
│ [   Załóż stół do warcabów    ]  │ przypięty pasek w strefie kciuka
└──────────────────────────────────┘
```
Gość: lobby → stuknięcie w stół = gra (1 stuknięcie); warcaby są wybrane domyślnie jako jedyna dostępna gra.

### Lobby — desktop ≥ 1024 px
```
┌ [czajka] Partyjka ─────────────────────── 214 osób online  (K kuba_z_bloku ✎) ┐
│ W co gramy?                   │ Warcaby: stoły czekają │ ┌ Twój profil ──────┐ │
│ ┌──────┐┌──────┐┌──────┐      │ (B) Babcia_Hela [Zagraj]│ │ (K) kuba_z_bloku  │ │
│ │Warcab││Kości ││Szachy│      │ (Z) Zdzichu…   [Zagraj]│ │ [✎ Zmień nick]    │ │
│ └──────┘└──────┘└──────┘      │ (O) Ola-z-Ursusa …     │ └───────────────────┘ │
│ ┌──────┐┌──────┐┌──────┐      │ (P) pan_Henio …        │ ┌ W lobby i przy … ─┐ │
│ │Chińcz││Tysiąc││Makao │ …    │ [Załóż stół]           │ │ 6 osób ze statusem│ │
└───────────────────────────────┴────────────────────────┴───────────────────────┘
  1,3fr                           1fr                       288 px
```

### Edytor nicku
Telefon: arkusz dolny z falbanką u góry, przypięty nad klawiaturą (`--kb` z VisualViewport, bez przesuwania układu pod spodem). Kolejność: podgląd paska gracza („Tak zobaczą cię przy stole”) → pole z licznikiem → komunikat → [Anuluj][Zapisz nick]. Desktop: ten sam formularz jako dialog 480 px z falbanką u góry i u dołu, lobby widoczne pod przyciemnieniem.

Stany: domyślny (pomoc „3–20 znaków: litery, cyfry, _ i -.”), błąd (obrys 3 px `--danger`, ikona ⚠, tekst, `aria-invalid`), podgląd zawsze pokazuje **ostatni poprawny** nick. Komunikaty: za krótki, za długi, spacja, niedozwolony znak, nick zablokowany. Makieta otwiera się w stanie błędu („kuba z bloku” → „Bez spacji. Zamiast niej wpisz _ albo -.”).

> **Uwaga do briefu:** brief prosi o stan „zajęty nick”, ale spec mówi, że nicki **nie są unikalne** (AC-4). Ten sam stan błędu pokazuje więc nick z listy zablokowanych (D6): „Tego nicku nie można użyć. Wybierz inny.” Jeśli kiedyś pojawią się zarezerwowane nicki kont, użyją tego samego wyglądu.

### Partia — telefon 360×740 (bez przewijania)
```
┌──────────────────────────────────┐
│ ‹  Warcaby, 5 min + 3 s na ruch  │ 52 + safe-area
│                                  │ (wolne miejsce rozkłada się równo)
│ (B) Babcia_Hela   ○×3   [ 4:12 ] │ pasek przeciwnika 60
│ ┌──────────────────────────────┐ │
│ │  plansza 360×360, pole 45 px │ │ bez ramki poniżej 420 px
│ └──────────────────────────────┘ │
│▚(K) kuba_z_bloku (ty)  [▸ 2:47 ] │ mój pasek 60: tło fuksja-soft,
│▚    Twój ruch  ●×4               │ zygzak przy lewej krawędzi, zegar w fuksji
├──────────────────────────────────┤
│ [½ Remis] [⚑ Poddaj się] [Ruchy i czat•1] │ 72 + safe-area, strefa kciuka
└──────────────────────────────────┘
```
Budżet: 52 + 60 + 360 + 60 + 72 ≈ 604 px przy 740. Ruchy i czat w arkuszu dolnym z zakładkami; arkusz jedzie nad klawiaturą, plansza pod nim się nie zmienia.

### Partia — telefon poziomo (844×390)
Plansza na pełną wysokość po lewej, po prawej kolumna 280–340 px: powrót + tempo, pasek przeciwnika, mój pasek, [Remis][Poddaj się], [Ruchy i czat] na dole kolumny (prawy kciuk).

### Partia — desktop ≥ 1024 px
```
┌ [czajka] Partyjka   Warcaby, 5 min + 3 s na ruch          [‹ Wróć do lobby] ┐
│                 ┌──────────────────────────────┐  ┌ (B) Babcia_Hela  [4:12]┐│
│                 │                              │  ├ Ruchy ────────────────┤│
│                 │   plansza ≈ 700 px           │  │ 1. c3–d4  f6–g5 …      ││
│                 │   z ramką-zygzakiem          │  ├ Czat przy stole ──────┤│
│                 │                              │  │ (B) Powodzenia, młody! ││
│                 │                              │  │ [Napisz…]   [Wyślij]   ││
│                 └──────────────────────────────┘  ├ (K) kuba_z_bloku [▸2:47]┤│
│                                                   │ [½ Zaproponuj remis][⚑]││
└───────────────────────────────────────────────────┴────────────────────────┘
```
Plansza przyklejona do panelu (384 px); górny pasek panelu = gracz u góry planszy, dolny = ja.

Stany w makiecie (`?state=`): `my` (zaznaczony pion f4, dwa romby), `their` (ruch przeciwnika, plansza bez zmian wyglądu), `low` (zegar żółty z klepsydrą, format `8,4`), `offline` (przeciwnik: „Brak połączenia, czekamy 0:47”). Ruch wykonany w makiecie przełącza turę, a po ~1,6 s przeciwnik odpowiada (ruch 250 ms). „Poddaj się” i „Wróć do lobby” w trakcie partii pytają o potwierdzenie (fokus startowy na „Graj dalej”, na telefonie bezpieczna akcja na dole).

## 5. Teksty (propozycje kluczy i18n)

| Klucz | pl | en |
|---|---|---|
| `lobby.games.title` | W co gramy? | What are we playing? |
| `lobby.games.favHint` | Serduszkiem przypniesz grę na początek listy. | Tap the heart to pin a game to the top. |
| `lobby.games.favAria` | {game} w ulubionych | {game} in favourites |
| `lobby.games.soon` | Wkrótce | Coming soon |
| `lobby.games.tablesWaiting` | {n} stół czeka / stoły czekają / stołów czeka | {n} table(s) waiting |
| `lobby.tables.title` | {game}: stoły czekają | {game}: open tables |
| `lobby.tables.empty` | Nikt teraz nie czeka. Załóż stół, a ktoś zaraz się dosiądzie. | Nobody's waiting. Open a table and someone will join. |
| `lobby.tables.play` | Zagraj | Play |
| `lobby.create` | Załóż stół do warcabów | Open a checkers table |
| `nick.title` | Twój nick | Your nickname |
| `nick.preview` | Tak zobaczą cię przy stole | This is how others see you |
| `nick.help` | 3–20 znaków: litery, cyfry, _ i -. | 3–20 characters: letters, digits, _ and -. |
| `nick.error.space` | Bez spacji. Zamiast niej wpisz _ albo -. | No spaces. Use _ or - instead. |
| `nick.error.short` | Za krótki. Nick ma co najmniej 3 znaki. | Too short. Use at least 3 characters. |
| `nick.error.blocked` | Tego nicku nie można użyć. Wybierz inny. | This nickname isn't allowed. Pick another. |
| `nick.save` | Zapisz nick | Save nickname |
| `game.waitingForYou` | Czekasz na ruch | Waiting for their move |
| `game.opponentOffline` | Brak połączenia, czekamy {time} | Disconnected, waiting {time} |
| `game.drawOffer` / `.sent` | Zaproponuj remis / Remis zaproponowany | Offer a draw / Draw offered |
| `game.resign.title` | Poddać partię? | Resign this game? |
| `game.resign.body` | {nick} wygra tę partię. Tego nie da się cofnąć. | {nick} wins this game. This can't be undone. |
| `game.resign.confirm` / `.cancel` | Poddaj partię / Graj dalej | Resign / Keep playing |
| `game.drawer` | Ruchy i czat | Moves and chat |

Pozostałe (`game.turn.*`, zegar, wynik) bez zmian względem [UX 0001](../../0001-mvp-guest-checkers.md).

## 6. Co zmieniłem po przeglądzie planu pod kątem generyczności

1. **Tło:** w pierwszym planie było kremowe „papierowe” tło z czerwienią kurpiowską — to jeden z najczęstszych domyślnych wyborów (krem + ciepły akcent). Zmieniłem na chłodną, lekko liliową biel bibuły i bakłażanowy tusz.
2. **Krój nagłówków:** planowałem antykwę (Półtawski Nowy) — za blisko spodziewanego kierunku „atlas ptaków” i za blisko trendu „szeryfowy nagłówek”. Zamieniłem na szeroki, płaski Anybody, który wygląda jak litery wycięte nożyczkami.
3. **Plansza:** zieleń + biel czytała się jak stolik w parku (kierunek „kapsle”). Pola niegrywalne są teraz różowym papierem z kwiatkiem — to od razu Łowicz.
4. **Karty:** pierwszy szkic miał jednakowe zaokrąglone karty z miękkim cieniem. Wprowadziłem hierarchię cięć (rozeta / zygzak / ścięty róg / wklęsły róg) i twarde przesunięte warstwy zamiast rozmytych cieni.
5. **Kafelki „wkrótce”:** zamiast wyszarzenia — emblemat narysowany przerywaną linią „do wycięcia”. Stan wynika z metafory, a nie z obniżonej przezroczystości.
6. **Lustro przed wyjściem:** usunąłem ornament nad nagłówkiem i dodatkowy romb przy czajce. Symetryczną parę czajek zostawiłem tylko w pustym stanie listy stołów.

## 7. Ryzyka i koszt wdrożenia (Vue + Tailwind v4 + SVG)

- **Fonty:** dwa kroje z Google Fonts (~35–45 kB woff2 dla latin + latin-ext). Lepiej hostować je samemu (`@fontsource-variable/anybody`, `@fontsource-variable/signika` albo pliki w `web/public`) z `font-display: swap` i preloadem tylko Signiki. Obecny design system zakłada stos systemowy — to jest zmiana tokenów (osobny PR, decyzja Artura).
- **`corner-shape`:** tylko Chromium. Fallback to zwykły `border-radius`, więc ryzyko jest kosmetyczne, ale zrzuty wizualne z Playwright WebKit będą się różnić od Chromium (to normalne, osobne bazy).
- **Plansza:** rozety, gwiazdy i zygzak to ścieżki liczone raz (stałe w module `boardShapes.ts`), nie per klatka. Lekko obrócone pola to statyczny SVG — bez kosztu runtime. Bierki animujemy `transform` na `<g>`, jak w makiecie. Koszt: średni (nowy komponent `PieceRosette.vue`, zmiana `Board.vue`).
- **Tokeny:** paleta mieści się w istniejącej strukturze `tokens.css` (`--paper`→`--bg`, `--sheet`→`--surface`, `--fuksja`→`--accent` dla `data-brand="partyjka"`). Plansza dziś jest „wspólna dla marek”; ta propozycja nadaje jej charakter Partyjki — trzeba zdecydować, czy Kibitz dostaje ten sam papier, czy własny zestaw `--board-*`.
- **Kontrasty:** czarny pion na zieleni ma 3,2:1 — powyżej progu, ale bez zapasu. Nie rozjaśniać zieleni. Liczby z tabel trzeba potwierdzić skryptem `contrast.mjs` przed PR-em tokenów.
- **Arkusz nad klawiaturą:** makieta używa VisualViewport (`--kb`) i domyślnego `interactive-widget`, żeby plansza nie zmieniała rozmiaru przy otwarciu czatu. Do sprawdzenia na prawdziwym iPhonie.
- **Ulubione:** makieta trzyma je w pamięci. W aplikacji: `localStorage` dla gościa (później konto), animacja FLIP ~30 linii w composable `useFlip()`. Brak zmian w backendzie.
- **Ograniczenia makiety:** logika ruchów jest uproszczona (bez bicia wielokrotnego i przeciągania), służy tylko pokazaniu stanów. Makiety nie dało się obejrzeć w przeglądarce w tej sesji (brak dostępu do powłoki), więc układ 360 px sprawdziłem tylko w kodzie, nie na zrzucie.
