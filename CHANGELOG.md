# Changelog

## 0.1.9 - 2026-12-03

- **Panel nad poznámkou pri hromadnej úprave úloh bol v tme prázdny** (#59280): tlačidlá
  (tučné, kurzíva, nadpisy, zoznamy…) boli tmavé štvorčeky bez ikon, vidno bolo len emoji.
  Plošné pravidlo pre tlačidlá prepisovalo celé pozadie, a s ním aj obrázok ikony. Tlačidlá
  panela sú teraz z neho vylúčené a v tme sa prefarbia filtrom ako ostatné ikony jadra.
  Týka sa všetkých miest bez rich editora.

## 0.1.8 - 2026-11-23

- **Kontextové menu nad úlohami (pravý klik) bolo v tme nečitateľné:** svetlý text na bielom
  pozadí. Tmavé pozadie mieril selektor na triedu, ktorú menu v Redmine 6.1 nemá. Teraz má
  menu aj podmenu tmavé pozadie, tmavý hover položky a nedostupné položky ostávajú tlmené.

## 0.1.7 - 2026-11-05

- **V zozname úloh nebolo v tme vidieť „% hotovo“.** Pravidlá, ktoré farbia riadky zoznamu,
  zafarbili aj bunky malej tabuľky ukazovateľa, takže pásik splynul s riadkom. Teraz je
  pásik zelený (uzavreté plno, hotové priesvitne) na tmavej dráhe s okrajom, aj v riadkoch
  s prioritou a pri hoveri.

## 0.1.6 - 2026-10-05

- **V nastavení Notification filter neboli v tme vidieť názvy východzích stavov** (nadpisy
  skupín prechodov „New", „In Progress"…). Plugin má farby natvrdo v `<style>` svojej
  stránky — nadpis takmer čierny. Teraz svetlý text, popisy a šípky stlmené, linka vľavo
  v farbe okrajov tmavého režimu.

## 0.1.5 - 2026-10-02

- **V okne AI issue creatora bol zadaný text v tme nečitateľný** (a popisok „What needs
  to be done?" tiež). Pluginy používajú `--previo-grey700` ako najtmavší text, téma ho
  nedefinuje a tmavý režim ho neprepínal — padal na záložnú takmer čiernu. Teraz je
  v palete tmavého režimu, takže sa opravili naraz aj nadpisy a tučný text v AI zhrnutí.

## 0.1.4 - 2026-09-25

- **Rozbalené selecty (filtre, formuláre) boli biele s bielym textom.** Téma kreslí
  zoznam sama s natvrdo bielym pozadím. Teraz je tmavý, zvolená položka modrá; platí to
  aj pre zoznamy stĺpcov v Options.

## 0.1.3 - 2026-09-25

- **Text v command palete (Ctrl+K) bol v tme takmer čierny** — vpisovaný text aj názvy
  výsledkov. Teraz sú svetlé, vybraný riadok svetlejšou červenou.

## 0.1.2 - 2026-09-25

- **Zoznam úloh v tme nerozlišoval priority.** Podfarbenie riadkov podľa priority
  z témy prebili tmavé bunky, takže High, Urgent aj Immediate vyzerali ako Normal.
  Teraz majú tmavé odtiene v rovnakom poradí ako vo svetlom režime.
- **Nadpisy v paneli notifikácií boli takmer čierne.** Neprečítané sú teraz biele
  a tučné, prečítané svetlosivé; bodka pri neprečítaných je výraznejšia.

## 0.1.1 - 2026-09-24

- **Vysúvacie menu na mobile bolo svetlé a nečitateľné.** Téma mu dáva pozadie
  z najtmavšieho konca sivej škály, lebo v svetlom režime je to tmavé menu s bielym
  textom. Tmavý režim celú škálu otáča — a menu, ktoré bolo tmavé už predtým, tým
  zosvetlel na svetlosivé so svetlomodrými odkazmi. Pozadie je teraz natvrdo tmavé
  a text svetlý.
- **My page ukazovala prerušované rámčeky okolo blokov.** Jadro ich kreslí bielou,
  takže na bielom pozadí nie sú vidieť a šedé sú len počas ťahania bloku. Na tmavom
  pozadí svietili stále. Teraz sú neviditeľné a pri ťahaní sa ukážu ako doteraz.
- Rámček samotných blokov na My page bol takmer biely (jadro `#d0d7de`) — zjednotený
  s rámčekmi ostatných boxov.
- Fotoaparát `extra/shots.mjs` vie `#flyout` (šírka mobilu s otvoreným menu)
  a `#drag` (My page počas ťahania bloku).

## 0.1.0 - 2026-09-16

Prvá verzia — prepínač tmavého režimu v hlavičke.

- Ikona mesiaca sedí **medzi lievikom (filter mailov) a odhlásením**. Poradie určuje
  plugin sám pre všetky tri položky naraz, lebo poradie v DOM je iné než to, čo má
  človek vidieť, a téma si ho prehadzuje cez flex `order`.
- Ikona sa kreslí **maskou plnenou `currentColor`**, nie obrázkom s natvrdo zapísanou
  farbou. Každá naša téma má hlavičku inak — `previo-grey` svetlú so sivými ikonami,
  ostatné tmavú s bielymi — a takto vyzerá prepínač správne v každej z nich bez toho,
  aby od niektorej závisel.
- Voľba sa ukladá **k účtu** (`UserPreference`), nie do prehliadača, takže človeka
  nasleduje na ktorýkoľvek počítač. localStorage je len poistka proti bliknutiu.
- Príznak `data-dark` sa nasadzuje **v hlavičke stránky**, nie až v JS na jej konci —
  inak by pri každom prekliku bliklo do biela.

Tmavá šablóna má vyše 500 riadkov a nedalo sa to spraviť menej: jadro Redmine 6.1 nemá
farby v premenných (85 kB CSS, **440 natvrdo zapísaných farieb**, nikde
`prefers-color-scheme`). Najúčinnejšia časť je preto prehodenie sivej škály, na ktorej
stoja naše témy (`--previo-grey50..600`, `--p3-*`) — tým stmavne naraz to, čo by sa inak
prekrývalo po jednom pravidle.

Tmavý je aj **popis úlohy a komentáre**, vrátane plochy rich editora, jeho vyskakovacej
lišty, palety pod `/` a okna na vkladanie odkazu — každý plugin si nesie vlastné biele
pozadie, takže bez toho vyzeral detail úlohy ako panda. To isté platí pre panel
notifikácií, command palette, okná AI asistenta, emoji picker a prilepený pruh s názvom
úlohy pri rolovaní.

Prezreté a doladené obrazovky: **detail úlohy, zoznam úloh, zoznam projektov, Prehľad
projektu, Aktivita, Moja stránka, Môj účet a stránka používateľa.** Najviac práce dali tri
miesta, ktoré si téma alebo jadro kreslia natvrdo bielou: boxy (`#content .box` — bez toho
zostali „Členovia" v prehľade a všetky sekcie Môjho účtu biele), dátumové hlavičky
v Aktivite a riadky tabuliek, ktoré **nemajú triedy `odd`/`even`** (napríklad „Projekty"
na stránke používateľa).

Samostatnú zmienku si zaslúži **hlavička komentára** (`h4.journal-header`): jadro jej dáva
svetlé pozadie a sivý text, takže nad každým komentárom zostal biely pruh s nečitateľným
menom a dátumom — hoci text komentára pod ním tmavý bol.

Testy: 10 kontrol v prehliadači (poradie ikony sa meria **súradnicami**, nie poradím
v DOM; jasnosť pozadia musí klesnúť pod 60 z 255).
