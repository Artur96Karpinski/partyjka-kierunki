# Kierunek „Atlas” (Partyjka)

Status: propozycja kierunku wizualnego (2026-12-02), do porównania z kierunkami „wycinanka ludowa” i „kapsle i stoliki w parku”. Pliki: [`index.html`](index.html) (makieta, `?screen=lobby|nick|game`, `?theme=light|dark`, `?chrome=0` chowa przełącznik), [`preview.html`](preview.html) (12 ramek + 2 dodatkowe w poziomie).

## 1. Idea

Stary polski atlas ptaków, otwarty na tablicy z czajką znad stawu, **wydrukowany na risografie**. Mamy trzy farby: granat, staw (morska zieleń) i malina. Pasowanie jest lekko przesunięte, w miejscu nadruku farby się nakładają, a na papierze widać ziarno. Czajka występuje jak ilustracja z atlasu, z podpisem gatunkowym *Vanellus vanellus*. Plansza wygląda jak tablica z atlasu. Ciemne pola są odbite drugą matrycą przesuniętą o ułamek pola. Bierki to otoczaki znad stawu: każdy ma trochę inny owal, a spod spodu wystaje malinowa warstwa.

**Jedno miejsce na odwagę: przesunięte pasowanie.** Dostają je tylko: znak słowny, nagłówek lobby, napis „Twój ruch”, przycisk główny, aktywny zegar, rama planszy na desktopie i otoczaki. Wszystko inne jest spokojne. To płaskie powierzchnie papieru, cienkie obrysy i nic poza tym.

Ton: ciepły i swojski, ale przez przedmiot (atlas, kamyki, staw), a nie przez krem i terakotę.

## 2. Tokeny

### 2.1 Paleta

| Token | Jasny | Ciemny | Rola |
|---|---|---|---|
| `--paper` (tło) | `#E4E8D6` papier atlasowy, chłodny szarozielony | `#12262B` staw nocą | tło strony, z ziarnem |
| `--sheet` (powierzchnia) | `#F1F3E6` | `#1B3338` | kafle, wiersze, arkusze |
| `--ink` (farba 1, granat) | `#1F2A55` | `#E4E8D6` | tekst, rysunek klucza, przycisk główny, aktywny zegar |
| `--teal` (farba 2, staw) | `#0E6E6E` | `#6CC4B6` | ilustracje, awatary-otoczaki, liczniki, „4 stoły czekają” |
| `--malina` (farba 3) | `#C2305F` | `#FF7FA6` | warstwa nadruku, gwiazdka ulubionych, znaczniki pasowania |
| `--danger` | `#A8233F` | `#FF8FA0` | poddanie, błąd nicku, mało czasu |

Pomocnicze: `--ink-muted` `#4A5474` / `#A9B8B0`, `--sheet-2` `#D8DEC6` / `#244147`, `--line-strong` `#5F6B78` / `#7F9A98`, `--teal-soft` `#C9DCD2` / `#1F4044`, `--focus` `#1A5FD0` / `#8AB4FF` (bez zmian względem design systemu).

Kontrasty, policzone ręcznie wzorem WCAG 2.x (przed wdrożeniem trzeba je przepuścić przez `docs/ux/scripts/contrast.mjs`):

| Para | Jasny | Ciemny | Wymóg |
|---|---|---|---|
| `--ink` / `--paper` | 11,1 | 12,6 | 4,5 |
| `--ink-muted` / `--paper` · / `--sheet` | 6,0 · 6,7 | 7,6 · 6,4 | 4,5 |
| `--ink-muted` / `--sheet-2` | 5,4 | 5,3 | 4,5 |
| `--teal` jako tekst / `--sheet` · / `--paper` | 5,4 · 4,9 | 6,5 · 7,6 | 4,5 |
| `--on-ink` / `--ink` (przycisk główny, aktywny zegar) | 11,1 | 12,6 | 4,5 |
| `--danger` / `--sheet` · / `--paper` | 6,3 · 5,6 | 6,1 · 7,3 | 4,5 |
| `--malina` jako grafika / `--sheet` (gwiazdka) | 4,8 | 5,6 | 3 |
| biały / `--malina` (awatar, licznik) | 5,4 | — (ciemny tekst: 6,6) | 4,5 |
| `--line-strong` / `--paper` · / `--sheet` | 4,4 · 4,8 | 5,2 · 4,4 | 3 |
| `--focus` / `--paper` | 4,7 | 7,5 | 3 |

Uwaga: `--teal` jako tekst **nie** może stać na `--sheet-2` (4,4:1). Malina jako tekst na jasnym papierze ma tylko 4,3:1, więc stempel „wkrótce” w jasnym motywie bierze `--danger`.

### 2.2 Typografia

| Rola | Krój | Uzasadnienie |
|---|---|---|
| Wyświetlanie: znak słowny, nagłówki, nazwy gier, „Twój ruch”, podpis gatunkowy (italic) | **Besley** (Google Fonts, latin-ext, 500–900 + italic) | Clarendon z XIX wieku, krój z plansz, etykiet i atlasów. Mało kontrastowy szeryf blokowy, a nie wysokokontrastowy szeryf „magazynowy”. Pod risografem wygląda jak odbity farbą |
| Tekst i UI: przyciski, nicki, zegary, formularze | **Atkinson Hyperlegible Next** (latin-ext, 200–800 + italic) | Projektowany pod czytelność przy słabym wzroku. Wyraźnie odróżnia l/I/1 i 0/O, co się przydaje w nickach typu `Ola_K` czy `Staszek_88`. Cyfry zegara w `tabular-nums` |

Oba kroje mają pełne `ąćęłńóśźż` (sprawdzone w METADATA.pb repozytorium google/fonts: `latin-ext`).

Skala według klasycznej skali Bringhursta (12 · 14 · 16 · 18 · 21 · 24 · 36 · 48):

| Rozmiar | Użycie |
|---|---|
| 12 | stempel „wkrótce”, podpis pod czajką |
| 14 | meta (tempo, status online, pomoc) |
| 16 | tekst, przyciski, pole czatu (min. 16 px: iOS nie powiększa strony) |
| 18 | nazwa gry, nick w pasku gracza, pole nicku |
| 21 | nagłówki paneli, „Ruch: Babcia_Hela” |
| 24 | tytuł arkusza, „Warcaby, otwarte stoły” |
| 26 / 36 | zegar: telefon / desktop |
| 28 / 36 | „Twój ruch”: telefon / desktop |
| 36 / 48 | „W co gramy?”: telefon / desktop |

Zero wersalików, zero etykiet nad nagłówkami. Wszystko jest w sentence case.

### 2.3 Kształty (świadomie różne promienie)

| Kształt | Wartość | Gdzie |
|---|---|---|
| Tablica atlasu | `3px` | kafle gier, plansza, dialog na desktopie, panel ruchów |
| Przycisk / pole | `8px` | przyciski, pola, wiersze stołów, zegar |
| Arkusz | `22px` tylko u góry | arkusz nicku, szuflada ruchów i czatu na telefonie |
| Otoczak | `52% 48% 44% 56% / 58% 50% 50% 42%` | awatary z inicjałem, licznik stołów, mini-bierki koloru |
| Pigułka | `999px` | chip nicku w nagłówku, podpowiedzi nicków |

Bez cieni rozmytych. Głębię daje wyłącznie **przesunięta warstwa maliny** (−3 px, +3 px, obrót −0,7°) pod elementem głównym.

### 2.4 Ziarno i nadruk

- Ziarno: `feTurbulence` w data-URI jako `background-image` tła i powierzchni. Jest statyczne i kafelkowane co 180 px, bez `mix-blend-mode` na całym ekranie, więc kosztuje tyle, co jeden obrazek.
- Nadruk tekstu: `text-shadow: -.045em .04em 0` malina z przezroczystością 0,45–0,55. Kontrast tekstu liczymy od farby głównej, nadruk jest tylko ozdobą.
- Nadruk elementów: pseudo-element `::before` z `z-index:-1` i `isolation:isolate` na rodzicu.

## 3. Plansza i bierki

Wariant z specu: **warcaby 8×8, zasady międzynarodowe** (D1). Pole przy 360 px ma 45 px (AC-27).

| Element | Wygląd | Nośnik niekolorowy | Kontrast |
|---|---|---|---|
| Pole jasne | `#ECEEDD` + rastrowe kropki farby stawu (35 % krycia) | — | 3,1 do pola ciemnego |
| Pole ciemne (grywalne) | `#4F9088`, druga matryca **przesunięta o (0,03; −0,02) pola** względem siatki, ziarno | — | — |
| Pion ciemny | otoczak `#1F2A55`, jasny refleks, ziarno | owal | 3,7 do pola |
| Pion jasny | otoczak `#F4F5EA`, granatowy obrys, dwie kreski cieniowania jak w rycinie | owal | 3,4 do pola |
| Nadruk pod bierką | ta sama elipsa w malinie (60 % krycia), przesunięta o (−0,05; +0,055) | — | ozdoba |
| Damka | ten sam otoczak + wewnętrzny pierścień + **stempel głowy czajki z czubkiem** w kolorze przeciwnym | kształt stempla | 12+ do bierki |
| Zaznaczenie | bierka uniesiona o 0,05 pola + pierścień w kolorze papieru + zewnętrzny pierścień granatowy | dwa pierścienie | papier 3,4 do pola, granat 3,7 |
| Możliwe pole | kropka r = 0,14 pola, papier + granatowy obrys | kropka | 3,4 / 3,7 |
| Ostatni ruch | **znaczniki pasowania** (narożniki drukarskie) na polu startowym i końcowym | kształt narożników | 3,4 do pola |
| Współrzędne | „naklejki okazowe”: granat na papierze w rogu skrajnych pól (cyfry z lewej, litery na dole) | tekst | 12,6 |
| Fokus klawiatury | potrójna ramka wewnątrz pola: granat, papier, granat | kwadrat (zaznaczenie to owal) | ≥ 3,4 |
| Ramka (tylko ≥ 1024 px i w poziomie) | 6 px granatu + malinowa kopia ramy przesunięta o (−7, +7) px | — | 11 do tła |

Te same znaczniki pasowania oznaczają wybrany kafel gry w lobby. W całym produkcie znaczą więc jedno: „to tu”.

Nieobecne w makiecie, ale zaprojektowane:
- **Bicie obowiązkowe:** przerywany pierścień w kolorze papieru wokół bierek, które muszą bić, i napis „Musisz bić” w pasku tury.
- **Pole końcowe bicia wielokrotnego:** pusty pierścień zamiast kropki.
- **Przeskoczona bierka w sekwencji:** krycie 0,45 i znak ✕ wycięty w papierze.
- **Zbita bierka:** „duch” otoczaka (krycie 0,3) na czas animacji. Licznik w pasku gracza („zbite 4”).

Plansza jest **identyczna w obu motywach**. Zmienia się tylko kolor ramy. To jest jednak plansza **specyficzna dla Partyjki**, a design system (§6) zakłada planszę wspólną dla marek. Do decyzji Artura: albo tablica atlasu staje się wspólną planszą obu marek, albo plansza dostaje warianty per marka (więcej snapshotów).

## 4. Układ

### 4.1 Lobby

Telefon 360×740 (przewijane, przycisk główny przyklejony w strefie kciuka):
```
┌──────────────────────────────┐
│ [czajka] Partyjka  (M Mietek✎)│  nagłówek; chip nicku otwiera arkusz
│ W co gramy?          [czajka]│  36 px Besley z nadrukiem; mała tablica
│ Gwiazdka przypina…  Vanellus │
│ ┌────────★┐ ┌────────★┐      │  ulubione (★ malina) zawsze na górze
│ │ ilustr. │ │ ilustr. │      │  2 kolumny, kafel = tablica atlasu
│ │ Warcaby │ │ Tysiąc  │      │  wybrany kafel: znaczniki pasowania
│ │4 stoły… │ │[wkrótce]│      │
│ └─────────┘ └─────────┘      │
│   … Szachy, Chińczyk, Makao, Kości, Młynek
│ Warcaby, otwarte stoły (4)   │
│ (B) Babcia_Hela        [Graj]│  cały wiersz = 1 cel; 2 stuknięcia
│     5 min + 3 s, grasz ○ białymi
│ (K) kuba_z_bloku       [Graj]│
├──────────────────────────────┤
│ [  Załóż stół przy warcabach ]│  przyklejony, + safe-area
└──────────────────────────────┘
```
Desktop ≥ 1200 px (trzy kolumny; 1024–1199: dwie, „Teraz online” spada pod spód):
```
┌──────────────────────────────────────────────────────────────────────┐
│ [czajka] Partyjka                214 osób gra teraz  [PL|EN] (M Mietek✎)│
├─────────────────────────────────┬──────────────────┬─────────────────┤
│ W co gramy?  (48 px)            │ Warcaby, otwarte │ Teraz online    │
│ ┌────┐┌────┐┌────┐              │ stoły (4)        │ (B) Babcia_Hela │
│ │War.││Tys.││Sza.│  siatka      │ wiersze stołów   │ (O) Ola_K       │
│ └────┘└────┘└────┘  auto-fill   │ …                │ …               │
│ ┌────┐┌────┐┌────┐  min 148 px  │ [  Załóż stół  ] │ ┌ tablica ────┐ │
│ │Chi.││Mak.││Koś.│              │ (przyklejone)    │ │ czajka      │ │
│ └────┘└────┘└────┘ ┌────┐       │                  │ │ Vanellus v. │ │
│                    │Mły.│       │                  │ └─────────────┘ │
└─────────────────────────────────┴──────────────────┴─────────────────┘
```
Tablet 768 px: 3 kolumny kafli, stoły pod spodem, przycisk w pasku kciuka.

Gwiazdka: osobny przycisk 44×44 obok przycisku kafla (rodzeństwo, nie zagnieżdżenie), `aria-pressed`. Po stuknięciu kafel jedzie na górę animacją FLIP (280 ms, tylko `transform`; przy `prefers-reduced-motion` przeskakuje od razu). Fokus zostaje na gwiazdce, region live ogłasza „Tysiąc na początku listy”. Gry „wkrótce” też można oznaczyć gwiazdką, bo kolejność listy to sprawa gracza.

### 4.2 Edytor nicku

Telefon: arkusz dolny (88 svh max) nad przyciemnionym lobby. Desktop: wyśrodkowany dialog 460 px w ramie tablicy (promień 3 px).
```
┌──────────────────────────────┐
│ ─── uchwyt                   │
│ Twój nick                 [✕]│
│ Pod jakim nickiem grasz?     │
│ ┏━━━━━━━━━━━━━━━━━━━━━ 12/20┓│  obrys --danger 2,5 px
│ ┃ kuba_z_bloku              ┃│
│ ┗━━━━━━━━━━━━━━━━━━━━━━━━━━━┛│
│ ⚠ Ten nick jest już zajęty.  │  ikona + tekst, role=alert
│ (kuba_z_bloku2) (kuba_z_parteru)  propozycje 44 px
│ 3–20 znaków: litery, cyfry…  │
│ ┌ Tak zobaczą cię przy stole ┐│  podgląd = prawdziwy pasek gracza
│ │ (K) kuba_z_bloku (ty) [5:00]││
│ └────────────────────────────┘│
│ [ Anuluj ]  [  Zapisz nick  ]│  strefa kciuka + safe-area
└──────────────────────────────┘
```
Walidacja na żywo (długość, znaki, zajęty). Przycisk „Zapisz nick” jest zawsze aktywny. Przy błędzie wraca fokus do pola. Klawiatura ekranowa: arkusz trzyma się `visualViewport` (jak w PR 36), pole i przyciski zostają nad klawiaturą. Podgląd chowa się, gdy wysokość widoku spada poniżej 420 px.

### 4.3 Partia

Telefon 360×740, bez przewijania (`100dvh`, plansza = `min(100cqi, 100cqb)`):
```
┌──────────────────────────────┐
│ [<]  Warcaby 5 min + 3 s  [≡]│ 44
│ (B) Babcia_Hela      [ 3:41 ]│ 56  przeciwnik u góry
│     ● czarne, zbite: 2       │
│┌────────────────────────────┐│
││                            ││
││   plansza 360×360          ││ pole 45 px
││   (otoczaki, naklejki      ││
││    współrzędnych)          ││
│└────────────────────────────┘│
│        Twój ruch             │ ~60 „Twój ruch” 28 px z nadrukiem
│   Stuknij bierkę, potem pole.│
│▌(M) Mietek_Warcab (ty)[▸2:58]│ 56  aktywny: granat + malinowy nadruk
│     ○ białe, zbite: 4        │
├──────────────────────────────┤
│[Ruchy i czat ①][Remis][Poddaj]│ 52 + safe-area, strefa kciuka
└──────────────────────────────┘
```
„Ruchy i czat” otwiera szufladę (70 svh) z zakładkami Ruchy / Czat. Przy 360×640 plansza zjeżdża do ok. 349 px. Klawiatura w czacie: szuflada podnosi się z `visualViewport`, a w portrecie plansza zostaje częściowo zasłonięta. To jest **ryzyko** (wymóg „plansza widoczna przy klawiaturze”). Proponuję, żeby na telefonie pole czatu było szybką odpowiedzią: wiersz nad paskiem akcji, a plansza zmniejsza się przez `cqb`, bo kontener planszy już jest `container-type:size`.

Telefon w poziomie 844×390:
```
┌───────────────┬──────────────────────────────┐
│               │ [<] Warcaby 5 min + 3 s  [≡] │
│   plansza     │ (B) Babcia_Hela     [ 3:41 ] │
│   390×390     │ Twój ruch                    │
│               │ (M) Mietek_Warcab  [▸ 2:58 ] │
│               │ [Ruchy i czat][Remis][Poddaj]│
└───────────────┴──────────────────────────────┘
```
Desktop 1280×800:
```
┌────────────────────────────────────────────────────────────────────┐
│ [czajka] Partyjka  [<]  Warcaby 5 min + 3 s                     [≡]│
├──────────────────────────────────────────┬─────────────────────────┤
│   ┌──────────────────────────────┐       │ (B) Babcia_Hela  [3:41] │
│   │ rama 6 px granat             │       ├─────────────────────────┤
│   │ + malinowa kopia ramy        │       │ Ruchy | Czat            │
│   │ przesunięta o (−7, +7)       │       │ 1. c3–d4   f6–g5        │
│   │   plansza ≈ 700 px           │       │ …                       │
│   │                              │       │ 10. e1–f2  h6–g5        │
│   └──────────────────────────────┘       ├─────────────────────────┤
│                                          │ Twój ruch  (36 px)      │
│                                          │ (M) Mietek_Warcab [▸2:58]│
│                                          │ [  Remis  ][ Poddaj się ]│
└──────────────────────────────────────────┴─────────────────────────┘
```
Przeciwnik jest na górze kolumny (na wysokości swoich bierek), ja na dole przy akcjach. Ruchy i czat są stale widoczne, bez szuflady.

Stany pokazane w makiecie (przełącznik „M”): Twój ruch / ruch przeciwnika (po ruchu), przeciwnik rozłączony (przerywany obrys zegara, ikona sieci, „Rozłączono. Czekamy jeszcze 0:52”), mało czasu (tło `--danger`, ikona ostrzeżenia, format `8,4`), koniec partii po poddaniu („Przegrana”, akcje zamieniają się w „Do lobby” i „Rewanż”), propozycja remisu („Wysłano” + toast), dialogi poddania i wyjścia ze stołu (akcja bezpieczna na dole, fokus startowy na niej).

## 5. Ruch

| Co | Czas | Uwagi |
|---|---|---|
| Ruch bierki (własny i przeciwnika) | 250 ms `cubic-bezier(.2,.7,.2,1)` | `transform` na grupie SVG |
| Przestawienie kafla po gwiazdce (FLIP) | 280 ms | Web Animations API |
| Arkusz / szuflada / dialog | 220 ms | wjazd 40 px + `opacity` |
| Naciśnięcie przycisku | 150 ms `scale(.98)` | — |

Brak animacji bez akcji użytkownika: nadruk i ziarno są statyczne. Przy `prefers-reduced-motion: reduce` wszystkie czasy spadają do 1 ms, a kafle i bierki przeskakują.

## 6. Teksty (nowe lub zmienione względem UX 0001)

| Klucz | pl | en |
|---|---|---|
| `lobby.games.title` | W co gramy? | What shall we play? |
| `lobby.games.hint` | Gwiazdka przypina grę na początek listy. | The star pins a game to the top of the list. |
| `lobby.games.favourite` (aria, przycisk przełączany) | Ulubiona gra: {game} | Favourite game: {game} |
| `lobby.games.pinned` (live) | {game} na początku listy | {game} is now at the top |
| `lobby.games.soon` | wkrótce | coming soon |
| `lobby.games.soonToast` | Ta gra jeszcze się szykuje. Gwiazdka przypnie ją na górę listy. | This game isn't ready yet. The star will pin it to the top. |
| `lobby.games.waiting` | {count, plural, one {# stół czeka} few {# stoły czekają} other {# stołów czeka}} | {count, plural, one {# table waiting} other {# tables waiting}} |
| `lobby.title` | {game}, otwarte stoły | {game}: open tables |
| `lobby.createTable` | Załóż stół (zmiana z „Utwórz stół”) | Create table |
| `lobby.createTableFor` | Załóż stół przy: {game} | Create a {game} table |
| `lobby.online` | {count} osób gra teraz | {count} people playing now |
| `lobby.whoOnline` | Teraz online | Online now |
| `nickname.label` | Pod jakim nickiem grasz? | What's your nickname? |
| `nickname.error.taken` | Ten nick jest już zajęty. Wybierz inny albo weź jedną z propozycji. | That nickname is taken. Pick another or use a suggestion. |
| `nickname.preview` | Tak zobaczą cię przy stole | This is how others will see you |
| `nickname.save` | Zapisz nick | Save nickname |
| `game.turn.opponentNamed` | Ruch: {nick} | {nick} to move |
| `game.turn.hint` | Stuknij bierkę, potem pole. | Tap a piece, then a square. |
| `game.turn.premoveHint` | Możesz już wybrać bierkę na następny ruch. | You can pick your next piece already. |
| `game.panel.open` | Ruchy i czat | Moves and chat |
| `game.captured.mine` | zbite {count} | captured {count} |
| `game.opponent.disconnected` | Rozłączono. Czekamy jeszcze {time} | Disconnected. Waiting {time} more |
| `game.draw.sentToast` | Zaproponowano remis. {nick} ma chwilę na odpowiedź. | Draw offered. {nick} has a moment to answer. |
| `game.resign.stay` | Graj dalej | Keep playing |
| `chat.placeholder` | Napisz wiadomość | Write a message |
| `mascot.caption` | Czajka (Vanellus vanellus). Siedzi przy każdym stole i kibicuje, ale nigdy nie podpowiada. | Lapwing (Vanellus vanellus). Sits at every table and watches, but never gives hints. |

Uwagi do specu: reguła D13 nie zna „zajętego nicku” (nicki gości nie muszą być unikalne). Stan „zajęty” pokazałem, bo wymaga go brief. Wejście do specu wymaga decyzji. Licznik zbitych jest bezrodzajowy („zbite: 2”), zgodnie z zasadą 6 design systemu.

## 7. Dostępność (skrót)

- Cele ≥ 44×44 px (pola planszy 45 px, gwiazdka 44, wiersz stołu 64, przyciski 48–52). Odstęp ≥ 8 px.
- Plansza: SVG tylko do rysowania (`aria-hidden`), na wierzchu siatka `<button role="gridcell">` z roving tabindex. Strzałki przeskakują jasne pola, Enter/Spacja wybiera, Esc odznacza. Etykiety typu „d4, biały pion, zaznaczona”, „e5, puste, możliwy ruch”, „g5, czarny pion, ostatni ruch”.
- Region live: ruch przeciwnika, zmiana tury, ulubione. Zegar ma `role="timer"` i nie ogłasza sekund.
- Fokus: 3 px `--focus` z odsunięciem 2 px. Na planszy działa własna potrójna ramka.
- Każdy stan ma drugi nośnik: kształt, ikonę albo tekst. Gwiazdka: wypełniona / obrys. Aktywny gracz: pionowa kreska + odwrócony zegar + ikona ▸. Wybrany kafel: grubsza rama + znaczniki pasowania.
- `touch-action:none` tylko na planszy. `dvh`/`svh`, `env(safe-area-inset-*)`, `viewport-fit=cover`.

## 8. Co zmieniłem po przeglądzie planu pod kątem generyczności

1. **Twarde przesunięte cienie pod każdą kartą** (pierwszy szkic) dawały znany neo-brutalistyczny „sticker look”. Teraz nadruk dostaje tylko 7 elementów (§1). Jest obrócony o ułamek stopnia i ma kolor farby, nie czerni, więc czyta się jako błąd pasowania, a nie jako cień. Kafle i wiersze nie mają żadnego cienia.
2. **Pseudołacińskie nazwy gier** („Calculi duodecim” pod Warcabami) wyrzuciłem. Były zabawne, ale gracz musiałby je rozszyfrowywać. Łacina została tylko pod czajką, gdzie jest prawdziwa.
3. **Numery tablic „Tabl. I, II, III”** na kaflach usunąłem, bo lista gier nie jest sekwencją. Numeracja została tylko w zapisie partii, gdzie ruchy naprawdę są kolejne.
4. **Malinowy pierścień zaznaczenia** zamieniłem na pierścień papieru + granat. Malina na polu stawu ma ok. 1,5:1, więc zaznaczenie byłoby tylko kolorem.
5. **Współrzędne poza planszą** (margines jak w atlasie) zabierały 4 % szerokości i pole spadało poniżej 44 px. Zamieniłem je na naklejki okazowe w rogach pól: 12,6:1 na obu kolorach pól.
6. **Tło** świadomie nie jest kremowe: chłodny szarozielony papier, a w ciemnym motywie głęboka zieleń stawu zamiast prawie-czerni. Akcent to malina i granat, nie terakota.
7. Pierwotnie miała to być para szeryf o wysokim kontraście + grotesk. Zamieniłem ją na **Clarendona (Besley) + Atkinson Hyperlegible Next**, bo krój plakatowo-etykietowy pasuje do druku sitowego i atlasu, a Atkinson wnosi czytelność nicków.

## 9. Ryzyka i koszt wdrożenia (Vue + Tailwind v4 + SVG)

- **Tokeny:** zmiana `tokens.css` to kilkanaście zmiennych (osobny PR tokenów). Nadruk i otoczak jako utility w `@utility` Tailwinda (`riso-print`, `rounded-pebble`). Koszt mały.
- **Fonty:** dwa kroje z Google Fonts to ok. 60–90 kB WOFF2 (Besley variable + Atkinson 3 wagi) poza budżetem JS, ale wpływają na LCP. Rekomendacja: self-hosting podzbiorów latin + latin-ext, `font-display: swap`, preload tylko Besley 800 (nagłówek). Bez fontów zostają Rockwell/Georgia i system-ui, a układ trzyma się dzięki `size-adjust`.
- **Ziarno:** statyczny data-URI, bez kosztu JS. Na słabym Androidzie trzeba sprawdzić, czy `feTurbulence` w tle nie podnosi LCP. W razie czego zamienić na mały PNG (~4 kB).
- **Plansza:** zmiana tylko w warstwie rysowania (otoczaki to elipsy z deterministycznym „losem” z indeksu pola, więc snapshoty są stabilne). Siatka `role="grid"` nad SVG już pasuje do §6.6 design systemu. Przesunięcie matrycy to jeden `transform` na grupie pól. Koszt: średni, głównie snapshoty.
- **Plansza per marka:** konflikt z zasadą „plansza identyczna w obu markach” (§6 design systemu). Wymaga decyzji Artura.
- **Szuflada czatu przy klawiaturze** w portrecie: patrz §4.3. Do zaprojektowania szczegółowo, gdy czat wejdzie do zakresu (dziś jest poza MVP).
- **Cyfry tabelaryczne** Atkinson Hyperlegible Next: makieta zakłada `tnum`. Jeśli wariant okaże się niepełny, zegar dostaje `min-width` w `ch`, żeby nie skakał.
- **Weryfikacja wizualna:** makieta była sprawdzana przeglądem kodu pod 360 px (siatki, `min-width:0`, brak stałych szerokości > 360). Nie było uruchomienia w przeglądarce, bo to środowisko nie dawało powłoki. Przed pokazaniem Arturowi warto otworzyć `preview.html` i zerknąć na ramki 360×740.
