# FlashTOOLS
======================================================================
TERMS OF USE & LICENSE AGREEMENT
======================================================================
Copyright (c) 2026 [c4514n](https://www.patreon.com/cw/Adventure_IOT). 
All Rights Reserved.

This software application, its source code, assets, and accompanying 
TSV databases are provided exclusively to active Patreon subscribers. 

PERMITTED:
- Running the app locally on your personal devices (Mac, PC, Tablet).
- Printing physical quiz sheets/flashcards for your personal use.

PROHIBITED:
- Sharing, re-selling, or redistributing the HTML/JS files or TSVs.
- Re-uploading the application or assets to public cloud drives, 
  GitHub repositories, or forums.
======================================================================

Aplicație educațională pentru învățarea limbii indoneziene, într-un singur fișier HTML, cu patru module: **FlashCARD**, **FlashCARD+**, **FlashQUIZ** și **FlashCLASS**. Interfața este în română, engleză și indoneziană (steagurile din meniul lateral). Lista modificărilor este în `CHANGELOG.md`.

---

## 1. Cum pornești aplicația

Recomandat: **server local + Chrome, Edge, Opera sau Brave**. Cel mai simplu pornești serverul cu lansatorul din folderul aplicației: **`start.command`** (macOS, dublu-click) sau **`start.bat`** (Windows, dublu-click). Amândouă rulează `serve.py` (necesită Python 3): serverul pornește pe `http://localhost:8000` (sau pe următorul port liber), doar pe calculatorul tău, fără cache pentru fișierele modificate, și deschide aplicația în browser. Se oprește cu Ctrl+C sau închizând fereastra. Pe macOS, dacă fișierul nu pornește, rulează o dată `chmod +x start.command` (la descărcare permisiunea se poate pierde; prima deschidere poate cere „Deschide” din meniul click-dreapta). Manual merge și `python3 -m http.server 8000`.

**Windows, `start.bat`:** dublu-click, fără fereastră deschisă. `start.bat` pornește `flashtools.ps1` (Windows PowerShell, deja instalat), care: verifică `index.html`; verifică Python 3 și, dacă lipsește, îți propune să-l instaleze cu `winget` (Windows poate cere confirmare); pornește serverul ascuns pe `http://localhost:8000` (dacă portul e ocupat de un Python rămas de la o rulare anterioară, îl oprește; altfel trece la următorul port liber); deschide aplicația în Chrome, Opera sau Edge (în această ordine; toate sunt Chromium, deci exportul în foldere funcționează); și lasă o **iconiță în zona de notificări** (jos-dreapta, lângă ceas) cu meniul „Deschide în Browser” și „Oprește serverul”. Dublu-click pe iconiță deschide aplicația. Un al doilea dublu-click pe `start.bat` doar redeschide browserul. Dacă ceva nu merge, `start-console.bat` pornește serverul într-o fereastră vizibilă, cu mesajele lui. Chrome nu se instalează automat (Edge e deja în Windows); pentru instalare automată, în `flashtools.ps1` schimbi `$InstallChromeIfMissing` în `$true`. `flashtools.ps1` trebuie păstrat salvat ca UTF-8 cu BOM, ca să se afișeze corect diacriticele.

**macOS, aplicația FlashTOOLS** (`FlashTOOLS.applescript` + `menubar.py`): în Automator faci un Document nou, tip Aplicație, cu acțiunea „Run AppleScript”, lipești textul din `FlashTOOLS.applescript` și salvezi `FlashTOOLS.app` în folderul cu `index.html`, `serve.py` și `menubar.py`. La dublu-click: verifică Python 3 (cauți un Python real, nu înlocuitorul `/usr/bin/python3` care cere Command Line Tools); dacă lipsește, descarcă pachetul oficial `python-3.13.11-macos11.pkg` de la `python.org`, verifică semnătura „Python Software Foundation” și îl instalează (cere parola de administrator); instalează PyObjC pentru iconiță (`pip --user`); dacă lipsește Google Chrome, descarcă imaginea universală `googlechrome.dmg` de la `dl.google.com` și îl copiază în `/Applications` (sau `~/Applications`); pornește `serve.py` ascuns pe `http://localhost:8000` (sau pe următorul port liber); deschide Chrome, Opera sau browserul implicit; și lasă o iconiță în bara de meniuri („⚡️ FlashTOOLS”) cu „Deschide în Browser” și „Oprește Serverul”. Pentru o altă versiune de Python schimbi `pythonVersion` din primele rânduri ale scriptului.

Deschiderea directă a fișierului (`file://`) funcționează, dar browserul blochează citirea automată a fișierelor din `date/` și exportul în foldere poate să nu fie disponibil.

**Folosește mereu același port.** Setările (limba, fundaluri, imagini alese manual și folderul de export memorat) sunt legate de adresa `localhost:port`. Dacă portul se schimbă, browserul le tratează ca pe un alt site și le pierzi.

### Structura de foldere

```
index.html
start.command           lansator macOS (pornește serverul local)
start.bat               lansator Windows (fără fereastră, cu iconiță în zona de notificări)
flashtools.ps1          scriptul lansatorului Windows (Python, server, browser, iconiță)
FlashTOOLS.applescript  textul aplicației macOS (se lipește într-o aplicație Automator)
menubar.py              iconița din bara de meniuri macOS (necesită PyObjC)
start-console.bat       varianta Windows cu fereastră vizibilă (mesaje de eroare)
serve.py                serverul local folosit de lansatoare (opțiuni: --port N, --no-browser)
date/
  tsv/
    cards_1.tsv        vocabular (FlashCARD, FlashCARD+, FlashQUIZ)
    cards_2.tsv        fișiere numerotate; se ia cel mai mare număr
    lesson_1.tsv       lecții (FlashCLASS); coloana id leagă rândurile de audio
    quiz_1.tsv         deck dedicat FlashQUIZ (opțional)
  img_cards/
    <categorie>/
      101.png            imagini FlashCARD+ și Quiz+, denumite după id
      102.jpg
  audio_cards/
    <categorie>/
      <limbă>/
        101.mp3          audio per cuvânt, denumit după id (opțional)
  audio_lessons/
    lesson_1/            numărul vine din lesson_1.tsv (opțional)
      1_termen.wav       <id>_<antet coloană>.wav (vezi 2.6.1)
      1_traducere.wav
  backgrounds/
    main_1.jpg, main_2.jpg   fundal principal implicit: se ia cel mai mare N (altfel main.jpg)
    flashcards.png       textură implicită carduri FlashCARD / FlashCARD+
    quiz.png             textură implicită card FlashQUIZ
    lesson.png           textură implicită fișe FlashCLASS
  fonts/                 Fraunces.ttf, Nunito.ttf, JetBrainsMono.ttf
  js/                    dom-to-image-more.min.js, jszip.min.js, jspdf.umd.min.js
flashcards/ flashcards+/ flashcardsHD/ flashcards+HD/ quiz/ class/ Interactiv/
                         create de aplicație în folderul aplicației, la primul export (vezi secțiunea 4)
```

La pornire, aplicația caută singură fișierele numerotate din `date/tsv/` (vezi 1.1), imaginile din `date/img_cards/`, audio din `date/audio_cards/` și `date/audio_lessons/` și fundalurile din `date/backgrounds/`. Ce nu găsește, rămâne pe setul exemplu sau pe aspectul de bază.

### 1.1 Fișiere numerotate (conținut nou periodic)

Nu rescrie fișierele existente: adaugă altele noi, cu următorul număr, în `date/tsv/`:

```
cards_1.tsv    cards_2.tsv    cards_3.tsv ...
lesson_1.tsv   lesson_2.tsv ...
quiz_1.tsv     quiz_2.tsv ...
```

- La pornire, pentru **fiecare categorie** (`cards`, `lesson`, `quiz`) aplicația încarcă fișierul cu **cel mai mare număr**. Fișierele mai vechi rămân pe disc, dar nu sunt încărcate.
- Numele trebuie să fie `<categorie>_N.tsv`, cu underscore între nume și număr, fără paranteze: `cards_3.tsv`, `quiz_1.tsv`, `lesson_1.tsv`. Numele vechi cu spațiu (`cards 3.tsv`, `lectii 1.tsv`) sunt încă citite, dar folosește forma nouă.
- **FlashQUIZ** folosește `quiz_N.tsv` dacă există; altfel folosește vocabularul din `cards`. Formatul fișierului de quiz este cel de vocabular, cu două coloane opționale în plus (vezi secțiunea 3).
- **Meniul „Materiale”** din meniul lateral (lângă „Alege fișier”) listează toate fișierele găsite pentru modulul curent; alegi oricând altul. La FlashQUIZ meniul are și opțiunea „Vocabular FlashCARD”.
- **Setul exemplu** din cod se folosește strict dacă nu există materiale în folder. Numele vechi `cards.tsv` și `lectii.tsv` sunt încă recunoscute.
- La încărcare apare un mesaj cu fișierele alese, de exemplu „Date încărcate: cards_5.tsv, lesson_3.tsv”.
- Un fișier importat manual în FlashQUIZ are prioritate față de `quiz_N.tsv` până la reîncărcarea paginii.
- Aplicația citește lista fișierelor din folder (merge cu `python3 -m http.server`); dacă serverul nu o oferă, încearcă numerele 1, 2, 3... (în ambele forme, cu spațiu și cu underscore) și se oprește după 15 numere consecutive lipsă, deci golurile mici în numerotare sunt tolerate.
- Folderele se pot schimba din constanta `DATA_DIRS` din `index.html`.
- La fiecare fișier nou (import manual sau altă alegere din „Materiale”), culoarea de accent a cardurilor se schimbă (vezi 2.8).

---

## 2. Harta aplicației

### 2.1 Desktop (peste 900px)

```
┌─────────────┬──────────────────────────────────────────┐
│   MENIU     │            [Bară de navigare sus]        │
│  LATERAL    ├──────────────────────────────────────────┤
│  (stânga,   │         CONȚINUT MODUL ACTIV             │
│   fix)      │   (carusel 3D / test / carusel lecții)   │
│             │   [progres + controler slideshow]        │
└─────────────┴──────────────────────────────────────────┘
```

**Meniul lateral:** logo animat „ID”, titlul și insigna modulului activ (număr de carduri, întrebări sau lecții), caseta de import și explicații, bara de unelte a modulului, caseta „Ultimul export” (numele ultimului fișier exportat, cu calea în tooltip), steagurile de limbă și semnătura.

**Bara de sus:** Acasă, FlashCARD, FlashCARD+, FlashQUIZ, FlashCLASS și butonul **?** pentru ajutor.

### 2.2 Mobil (900px sau mai puțin)

- **Bară de sus:** butonul de instrumente în stânga, logo centrat, iar în dreapta un dropdown cu pagina curentă și lista paginilor (plus Ajutor).
- **Meniul de instrumente:** panou lateral translucid, care glisează din stânga și conține tot ce e în meniul lateral de pe desktop.
- **În FlashCARD, FlashCARD+ și FlashCLASS:** cardul ocupă toată pagina, fără previzualizarea cardurilor vecine. Bara de sus și controlerul se ascund singure după ~3,5 secunde. **Tragere în jos** arată bara de sus, **tragere în sus** arată controlerul (progres și slideshow), iar tragerea în sens invers le ascunde. **Glisare stânga-dreapta** schimbă cardul.
- În Acasă și FlashQUIZ bara de sus rămâne mereu vizibilă.

### 2.3 Acasă

Patru carduri, câte unul pentru fiecare modul. Butonul **Fundaluri** (în meniul de instrumente) deschide panoul cu 4 sloturi de fundal, iar sliderul **Efect glass fundal** (0–100%) controlează blur-ul semitransparent peste fundalul principal.

### 2.4 FlashCARD / FlashCARD+

Cardurile se răsfoiesc într-un **carusel 3D** (vezi 2.7). Dimensiunea cardului real e fixă; previzualizarea se scalează să încapă în spațiul disponibil.

| Control | Funcție |
|---|---|
| **Alege fișier** | Import manual .csv/.tsv. |
| **Butonul tabel** (pătrat, lângă „Alege fișier”) | Alegerea coloanelor pentru Termen, Traducere și Categorie (vezi 3.1). |
| **Materiale** | Meniu cu fișierele numerotate găsite în `date/tsv/` pentru această categorie; cel mai nou e ales la pornire. |
| **Categorie** | Afișează doar cardurile dintr-o categorie. |
| **Calitate** | Standard (2×) sau Înaltă / HD (3×), pentru export. **HD este implicită.** La exportul HTML, HD păstrează pozele la rezoluția originală, iar Standard le reduce la 900 px. |
| **Font +/−** | Mărimea textului de pe carduri (pe ecran și la export). |
| **Exportă toate** | Exportă fiecare card ca PNG (vezi secțiunea 4). |
| **Exportă HTML** | Arhivă `.zip` cu o pagină interactivă (carusel și player) a cardurilor afișate, cu poze și audio (vezi 4.1). |
| **Fundal carduri + buton de reset** | Textura din spatele cardurilor. Butonul pătrat de lângă el se resetează în doi pași (vezi secțiunea 5). |
| **Alege folder imagini** (doar FlashCARD+) | Alegere manuală a folderului cu imagini, dacă nu sunt în `date/img_cards/`. |

- Pe cardul central apare, la hover, butonul ⬇ pentru exportul acelui card și, dacă există audio pentru el, butonul 🔊 în colțul din stânga sus.
- Cuvintele cu cratimă pot fi rupte pe rând nou după cratimă.
- Cardurile fără imagine (FlashCARD) arată categoria jos, într-un chenar cu colțuri în culoarea accentului.
- FlashCARD+ arată imaginea (sau mai multe, cu săgeți și puncte) în holder; exportul folosește mereu prima imagine.

### 2.5 FlashQUIZ

Un card de test pe rând, cu 4 variante.

| Control | Funcție |
|---|---|
| **Quiz / Quiz+** | Quiz+ arată lângă variante imaginea termenului, într-o casetă pătrată. |
| **Categorie** | Limitează testul la o categorie. |
| **Nr. carduri** | Limitează testul la un număr ales, la întâmplare; gol sau 0 înseamnă „toate”. |
| **Afișare categorie** | Arată sau ascunde categoria pe card, în PDF și în testul interactiv (dezactivat implicit). |
| **🔊 Audio** | Arată butonul de sunet din antetul întrebării și citește termenul la fiecare întrebare nouă, la 0,2 s după afișare (activ implicit; doar dacă există fișier audio). |
| **Începe testul** | Pornește testul pe ecran. |
| **Exportă PDF** | Foaie de test plus cheie de răspunsuri (vezi secțiunea 4). |
| **Exportă interactiv** | Un fișier HTML cu testul, pentru elevi (vezi 2.5.1). |
| **Fundal card test + buton de reset** | Textura antetului întrebării (reset în doi pași, vezi secțiunea 5). |

- **Navigare:** A/D sau ←/→. Răspunsul corect avansează singur, iar la un răspuns greșit apeși spațiu sau D.
- Sunt necesare minimum 4 carduri cu **minimum 4 traduceri diferite** în categoria aleasă.
- **Exportă PDF:** 10 întrebări pe pagină (mai puține dacă întrebările lungi nu încap), plus cheie de răspunsuri, cu antet și casetă Name / Test nr / Date pe fiecare pagină.
- Butonul de tabel din FlashQUIZ deschide alegerea coloanelor, cu două meniuri în plus: **Formulare** și **Nume test** (vezi 3.1).

#### 2.5.1 Test interactiv

„Exportă interactiv” generează un singur fișier `test<număr>.html`, pe care îl dai elevilor. Fonturile și imaginile (la Quiz+) sunt încorporate în el, deci nu are nevoie de folderul `date/` și se deschide direct în browser.

1. **Pasul 1:** elevul își scrie numele; vede numărul testului și data și ora pornirii.
2. **Pasul 2:** testul, cu cronometru. Răspunsul corect avansează singur, iar la un răspuns greșit apeși „Următoarea carte” sau spațiu. Navigare cu A/D sau ←/→.
3. **Pasul 3:** rezultate blocate (nume, număr test, dată, timp, scor), cu un card PDF descărcabil.

- Titlul testului este valoarea din coloana „Nume test”, altfel „Test”.
- Răspunsurile corecte nu sunt păstrate în clar în fișier, ci doar ca hash cu sare.
- Progresul și rezultatele se salvează în browserul elevului, pe numărul testului; după terminare, rezultatele nu mai pot fi modificate.
- Dacă aplicația rulează ca `file://`, fonturile nu pot fi încorporate și testul folosește fonturile sistemului (apare un mesaj).
- Se folosesc întrebările testului pornit; dacă nu ai pornit unul, se construiește un test nou din categoria aleasă, cu „Nr. carduri” respectat.

### 2.6 FlashCLASS

Fișele de lecție se răsfoiesc în același carusel 3D, la dimensiunea reală a paginii (portret sau landscape).

| Control | Funcție |
|---|---|
| **Portret / Landscape** | Orientarea previzualizării și a exportului PDF. |
| **Font +/−** | Mărimea textului, separat pentru fiecare orientare. |
| **Antet +/−** | Cât din înălțimea fișei ocupă partea de sus (antet + explicație). |
| **Export PDF** | Un PDF cu o pagină per lecție (vezi secțiunea 4). |
| **Exportă HTML** | Arhivă `.zip` cu pagina interactivă a lecțiilor, cu audio (vezi 4.1). |
| **Fundal card lecție + buton de reset** | Textura antetului fișei (reset în doi pași, vezi secțiunea 5). |
| **Categorie** | Afișează doar lecțiile dintr-o categorie. |

Fiecare fișă are: antet colorat (în el apare **footnote-ul** lecției, nu categoria, intenționat), explicație, o linie punctată în culoarea categoriei, vocabular (1/3) și exemple (2/3), apoi un subsol cu categoria și numărul de cuvinte. Fiecare secțiune își micșorează textul automat, cât e nevoie, ca să nu depășească spațiul. Vocabularul și exemplele au același spațiu între bara laterală și text (`padding-left: 10px`).

#### 2.6.1 Audio în lecții

Dacă `lesson_N.tsv` are coloana `id` și există fișierele audio (vezi secțiunea 3), **textele devin butoane de sunet**: termenul, traducerea, exemplul și traducerea exemplului.

- **La hover** pe un text apare un triunghi ▶ în culoarea accentului, între bara laterală și text, iar textul primește un chenar de 2px în aceeași culoare.
- **Click pe tot textul** redă sunetul. Un click nou oprește sunetul curent și îl pornește pe cel nou. Redarea merge și cu sunetul general oprit.
- **Cât timp se redă sunetul**, chenarul rămâne aprins, iar sub text apare o bară de progres de 3px, în culoarea accentului, cu opacitate 50%, care se umple pe măsură ce înaintează sunetul.
- **Doar cardul activ reacționează.** Pe cardurile din stânga și din dreapta textele sunt inerte: nu apare triunghi sau chenar, iar click-ul pe card doar îl aduce în față, fără sunet.
- Fișierul nu se verifică în avans. Dacă lipsește, la click apare un mesaj cu calea căutată (de exemplu „Fișier audio negăsit: date/audio_lessons/lesson_1/11_termen.wav”). Un rând fără `id`, sau un exemplu gol, nu are buton.
- Pe ecrane tactile triunghiul este vizibil permanent. În PDF nu apar butoane.

### 2.7 Carusel 3D și slideshow

| Acțiune | Cum |
|---|---|
| Card următor / anterior | →/D și ←/A, glisare pe mobil, butoanele ‹ ›, click pe un card lateral |
| Salt direct | click pe bara de progres |
| Pornește / oprește slideshow | **spațiu** sau butonul ▶/⏸ |
| Viteză slideshow | **↑** mai repede, **↓** mai lent (0,5–10 s, pas de 0,5 s) sau butoanele − / + |
| Ecran complet (doar desktop) | tasta **F** sau butonul din controler; **Esc** iese |
| Sunet | butonul 🔊/🔇 din controler |
| Lista comenzilor | butonul **?** din controler |

- Pe desktop, cardul central e clar, iar cele laterale sunt înclinate, estompate și translucide. Sub ~620px lățime se vede un singur card.
- **Slideshow:** merge de la primul la ultimul card și se oprește singur, fără buclă. Dacă îl pornești de pe ultimul card, începe de la primul. Se oprește și când schimbi tabul.
- **Slideshow cu audio:** sunetul începe la 1 s după apariția cardului. Timpul pe card este cel mai mare dintre viteza aleasă și durata audio + 2 s (1 s la început, 1 s la sfârșit), deci o viteză mare nu taie niciodată audio.
- **Navigare manuală în FlashCARD / FlashCARD+:** cardul nou este citit automat la 0,2 s după ce apare, dacă sunetul e pornit.
- **Marker de capăt:** când ajungi pe ultimul card (înainte) apare „🏁 Ultimul card”, iar pe primul (înapoi) apare „⏮ Primul card”, cu animație tip bounce. Navigarea manuală rămâne în buclă.
- Sub carusel apar bara de progres (coral pe ultimul card) și contorul `n / total`.
- **Ecranul complet** preia fundalul principal și efectul glass din pagina principală.

### 2.8 Culori de accent

- Culoarea de accent a unui card vine din categoria lui, dintr-o paletă de 20 de perechi de culori.
- **Poziția de start în paletă este aleatoare** la fiecare pornire sau refresh: toate categoriile se rotesc împreună, deci își păstrează locul una față de alta, dar culorile se schimbă. Cu o singură categorie, accentul diferă la fiecare refresh. Cardurile fără categorie folosesc poziția de start.
- Poziția se alege din nou, mereu diferită de cea veche, când încarci un fișier nou: import manual (cards, quiz, lecții) sau altă alegere din „Materiale”. Nu se schimbă la tab, limbă sau alegerea coloanelor.
- Elementele interfeței (bara de progres a quiz-ului, butoanele principale, butoanele active Portret/Landscape și Quiz/Quiz+, casetele bifabile, caseta „Nr. carduri”, semnătura) folosesc culoarea fixă `--c-teal`.

---

## 3. Formate de import

> **Modele gata făcute:** folderul `exemple/` are 3 seturi de fișiere (`cards_1.tsv`, `quiz_1.tsv`, `lesson_1.tsv`), fiecare cu instrucțiuni. `exemple/00_INSTRUCTIUNI.md` explică și cum se leagă tabelele de imagini, audio și fundaluri în materialele exportate.

Fișiere `.tsv` sau `.csv`, prima linie fiind antetul. Coloanele nu țin cont de litere mari/mici. Fișierul poate fi UTF-8, UTF-16 sau Windows-1252 (de exemplu salvat din Excel); câmpurile între ghilimele pot avea mai multe rânduri.

### Vocabular (`cards_N.tsv`)

**Antet recomandat:** `term id`, `term en`, `term ro`... (orice `term xx`, `xx` fiind codul limbii), `cat id`, `cat en`, `cat ro`..., `id`.

| Coloană | Obligatoriu | Implicit / alias-uri |
|---|---|---|
| termen | da | prima coloană `term xx`. Fișiere vechi: `termen`, `cuvânt`, `frază`, `term`, `word`, `întrebare`, `question` |
| traducere | da | a doua coloană `term xx`. Fișiere vechi: `traducere`, `translation`, `meaning`, `answer`, `răspuns` |
| categorie afișată | nu | prima coloană `cat xx` permisă pentru limbile alese. Fișiere vechi: `categorie`, `category`, `tag`, `topic`, `familie`, `family` |
| id imagine | nu | `id`, `imageid`, `image_id`, `imagine`, `image`, `img`, `imgid`, `cardid`, `flashcardid`, `poza` |

- Imaginile și audio se caută în folderul numit după coloana **`cat en`** (nu după categoria afișată), deci poți afișa categoriile în orice limbă fără să muți fișierele.
- Mai multe imagini pentru un cuvânt: id-uri separate prin virgulă sau punct și virgulă. Audio folosește primul id.
- Dacă lipsește coloana de id, cardurile primesc id-uri `1, 2, 3...` după ordinea rândurilor.
- După import, dacă sunt rânduri sărite (fără termen sau traducere) sau duplicate, apare un mesaj cu numărul lor.

### 3.1 Alegerea coloanelor (butonul tabel)

Butonul pătrat de lângă „Alege fișier” (în FlashCARD, FlashCARD+ și FlashQUIZ) deschide fereastra cu meniurile **Termen**, **Traducere** și **Categorie**. Butonul **?** din fereastră arată instrucțiunile.

- **Termen și Traducere nu pot fi aceeași coloană.** Coloana aleasă în celălalt meniu e marcată cu „●”, iar o alegere identică afișează un mesaj.
- Meniurile listează coloanele `term xx`; meniul de categorie arată doar categoriile limbilor alese la Termen și Traducere.
- Imaginile rămân legate de coloana `id` și de `cat en`; categoria afișată apare pe carduri și în meniul de categorii.
- Fereastra se închide cu „Aplică modificări”, cu Escape sau cu click în afară; la închidere, datele se reîncarcă doar cu coloanele alese.
- **Audio:** limba din folderul `date/audio_cards/<categorie>/<limbă>/` este codul coloanei alese la Termen (`term id` → `id`).
- **În FlashQUIZ** apar în plus meniurile **Formulare** și **Nume test**, fiecare cu o casetă de text: textul scris acolo înlocuiește textul din tabel (pentru toate întrebările, respectiv pentru titlu), iar ↺ revine la textul din tabel.

### Lecții (`lesson_N.tsv`)

Coloane: `id` (opțională, pentru audio), `lecție`, `categorie`, `termen`, `traducere`, `exemplu`, `traducere exemplu`, `explicație`, `notă`. Rândurile cu aceeași valoare în coloana `lecție` devin o singură fișă. Categoria și footnote-ul (`notă`) se iau din primul rând care le are. La FlashCLASS nu există alegere de coloane.

### Quiz (`quiz_N.tsv`)

Același format ca vocabularul; fiecare rând devine o întrebare. Dacă fișierul lipsește, FlashQUIZ folosește vocabularul din `cards`. Două coloane opționale, valabile doar în `quiz_N.tsv`:

| Coloană | Alias-uri | Efect |
|---|---|---|
| formulare | `phrasing`, `formulare` (cu cod de limbă opțional) | Textul înlocuiește eticheta „Întrebarea 1 din 10” pe card și în PDF. Termenul rămâne titlul. |
| nume test | `test name`, `test_name`, `testname`, `nume test`, `nama tes`, `test xx` | Prima valoare nevidă devine titlul testului interactiv. |

### Imagini FlashCARD+ și Quiz+ (`date/img_cards/<categorie>/`)

Numele fișierului este id-ul din coloana de imagine, **doar `.png`** (`101.png`), într-un subfolder cu numele din `cat en`. Imaginile se citesc ca Blob / object URL, la dimensiunea întreagă. Alegerea manuală a folderului acceptă în continuare și `.jpg` / `.jpeg`. Perechea `categorie/id` e unică, deci același id poate exista în categorii diferite. La alegerea manuală a folderului, aplicația ia în calcul și numele subfolderelor; dacă nu găsește potrivire pe categorie, folosește id-ul simplu.

### Audio carduri (`date/audio_cards/<categorie>/<limbă>/`)

Numele fișierului este primul id al cardului, cu extensia `mp3`, `wav`, `ogg`, `m4a` sau `aac` (`101.mp3`). Categoria este cea din `cat en`, iar limba este codul coloanei alese la Termen. Cardurile fără fișier audio funcționează normal, fără butoane de sunet. Fișierele se caută o singură dată, după încărcarea datelor.

### Audio lecții (`date/audio_lessons/lesson_<N>/`)

- **Folderul:** `lesson_<N>`, unde N este numărul din numele fișierului încărcat (`lesson_1.tsv` sau `lesson_1.tsv` → `date/audio_lessons/lesson_1/`).
- **Legătura cu rândurile:** coloana `id` din `lesson_N.tsv`, câte un id pe rând (antete recunoscute: `id`, `audio id`, `audio_id`, `audioid`).
- **Numele fișierului:** `<id>_<antetul coloanei>.wav`, cu spațiile din antet înlocuite cu underscore. Antetul se ia din coloanele alese pentru termen, traducere, exemplu și traducere exemplu. Cu antetele obișnuite, pentru rândul cu id 1:

| Text | Fișier |
|---|---|
| termen | `1_termen.wav` |
| traducere | `1_traducere.wav` |
| exemplu | `1_exemplu.wav` |
| traducere exemplu | `1_traducere_exemplu.wav` |

- **Formate:** se încearcă mai întâi `.wav`, apoi `mp3`, `ogg`, `m4a`, `aac`.
- Comportamentul în aplicație este descris la 2.6.1.

---

## 4. Export

Exporturile se salvează direct în **folderul aplicației** (cel cu `index.html`), în subfoldere create automat, în Chrome / Edge / Opera / Brave. Nu mai există folderul intermediar `Export Materials/`.

| Ce exporți | Subfolder | Nume fișier |
|---|---|---|
| FlashCARD, calitate standard | `flashcards/<categorie>/<categorie> <LIMBĂ-LIMBĂ>` | `01-termen.png` |
| FlashCARD+, calitate standard | `flashcards+/<categorie>/<categorie> <LIMBĂ-LIMBĂ>+` | `01-termen.png` |
| FlashCARD, HD | `flashcardsHD/<categorie>/<categorie> <LIMBĂ-LIMBĂ>` | `01-termen.png` |
| FlashCARD+, HD | `flashcards+HD/<categorie>/<categorie> <LIMBĂ-LIMBĂ>+` | `01-termen.png` |
| FlashQUIZ, PDF | `quiz` | `quiz <categorie> <număr>.pdf` |
| FlashCLASS, PDF | `class` | `class <categorie> portret.pdf` sau `class <categorie> landscape.pdf` |
| FlashCARD / FlashCARD+, HTML interactiv | `Interactiv/flashcards` | `flashcards[+][HD] <categorie>.zip` |
| FlashCLASS, HTML interactiv | `Interactiv/class` | `class <AAAA-LL-ZZ>.zip` |
| FlashQUIZ, test interactiv | `Interactiv/quiz` | `test<număr>.html` |

- **Calitatea implicită este HD** (selectorul de la FlashCARD / FlashCARD+ pornește pe „Înaltă”). FlashQUIZ și FlashCLASS nu au selector de calitate; PDF-urile lor se fac la scara 2.
- **Cardurile se procesează pe rând** (creare, PNG, scriere pe disc, curățare, următorul), fără arhivă în memorie.
- **Subfoldere la carduri:** în fiecare categorie, subfolderul se numește `<categorie> <LIMBĂ-LIMBĂ>` (cu `+` la FlashCARD+); `<LIMBĂ-LIMBĂ>` vine din coloanele alese la Termen și Traducere (`term id` + `term ro` → `ID-RO`). Numerotarea `01`, `02`... se face separat în fiecare subfolder. Cardurile fără categorie merg în `fara-categorie`.
- Dacă nu ai ales o categorie, în numele PDF-urilor apare „toate”. Exportul FlashCLASS suprascrie fișierul cu același nume; la FlashQUIZ numărul din antet face ca fiecare export să fie un fișier nou.
- **Prima dată** alegi folderul aplicației; aplicația îl ține minte. **Shift+click** pe butonul de export îl resetează. Dacă folderul a fost șters sau mutat, ești întrebat din nou.
- **Butonul de folder** (pătrat, lângă butonul de export) apare după primul export și deschide o fereastră de fișiere direct în folderul exportului (doar în browserele Chromium; în rest afișează numele fișierului descărcat).
- **Fallback** (Safari, Firefox, mobil, sau acces refuzat): cardurile FlashCARD se descarcă într-un singur `.zip` (de exemplu `flashcardsHD.zip`, cu aceeași structură de foldere în el), iar PDF-urile, arhivele HTML și testul interactiv se descarcă direct.
- Paginile PDF sunt imagini JPEG (calitate 95).
- Exporturile cu fundal propriu folosesc fundalul curent al modulului, inclusiv starea „fără fundal”.
- Exporturile mai vechi, făcute în `Export Materials/`, rămân unde sunt; le poți muta manual.

### 4.1 Export HTML interactiv (FlashCARD, FlashCARD+, FlashCLASS)

Butonul **Exportă HTML** din bara de unelte creează o arhivă `.zip` cu o pagină care funcționează ca aplicația: același carusel 3D, aceleași cărți și același player, pentru cardurile sau lecțiile afișate în acel moment (categoria aleasă, ordinea, fontul, fundalul).

**Numele arhivei** (și al folderului din ea):

- FlashCARD / FlashCARD+: `flashcards[+][HD] <categorie>`, de exemplu `flashcards+HD animale.zip`. Dacă nu ai ales categoria, dar toate cardurile aparțin uneia singure, aceea devine numele; altfel apare „toate”.
- FlashCLASS: `class <data curentă>`, de exemplu `class 2026-10-25.zip`.

**Conținutul arhivei** (folderul `<nume>/`):

```
index.html                  scheletul paginii
date/
  css/style.css             stilurile aplicației
  js/data.js                matricea de date: cardurile, căile spre poze și audio
  js/player.js              playerul
  fonts/                    Fraunces.ttf, Nunito.ttf, JetBrainsMono.ttf
  img/                      pozele și fundalurile, fiecare o singură dată
  audio_cards/...           audio carduri, la aceleași căi ca în aplicație
  audio_lessons/...         audio lecții, la aceleași căi ca în aplicație
```

- **Fără fetch:** datele sunt într-un fișier JavaScript încărcat cu `<script src>`, iar pozele și audio sunt fișiere obișnuite, deci pagina se deschide direct de pe disc (`file://`), fără server și fără restricții CORS. Dezarhivezi arhiva și deschizi `index.html`.
- **Player:** carusel 3D, bară de progres, slideshow cu viteză, sunet, lista comenzilor (?), tastele ←/→/A/D, spațiu, ↑/↓, Escape (închide lista) și glisare pe mobil. Pornește pe cardul la care ești în aplicație, cu viteza și starea sunetului de acum. **Nu are buton de ecran complet** și nici descărcare PNG per card.
- **FlashCARD / FlashCARD+:** cardurile cu audio au butonul 🔊, citirea automată la navigarea manuală funcționează ca în aplicație, iar la FlashCARD+ merg și săgețile dintre pozele unui card.
- **FlashCLASS:** textele din lecții sunt butoane de sunet, cu același triunghi, chenar și bară de progres ca în aplicație (2.6.1).
- **Calitate:** HD păstrează pozele la rezoluția originală; Standard le reduce la 900 px. Fundalurile nu sunt reduse. Arhivele HD pot fi mult mai mari.
- **Fără acces la folder** (Firefox, Safari): arhiva se descarcă normal.
- **Condiție:** exportul copiază fonturile și audio din `date/`, deci aplicația trebuie să ruleze printr-un server local. Dacă un fișier audio sau font lipsește, exportul se termină și apare un mesaj; cardurile respective rămân fără sunet.
- **Compresie:** fișierele text și cele necomprimate (HTML, CSS, JS, WAV, fonturi) se comprimă în arhivă cu `CompressionStream` (deflate-raw); mp3, ogg, m4a, aac, png, jpg, webp și gif rămân stocate, fiind deja comprimate. Dacă browserul nu are `CompressionStream`, arhiva se face fără compresie.

---

## 5. Fundaluri

Există 4 sloturi: **principal**, **FlashCARD/FlashCARD+**, **FlashQUIZ** și **FlashCLASS**. Nu mai există animație de fundal.

- Fiecare slot are o imagine implicită în `date/backgrounds/` (`main`, `flashcards`, `quiz`, `lesson`; `.png`, `.jpg`, `.jpeg` sau `.webp`).
- **Fundalul principal** se caută ca `main_N.jpg` (și `.png`, `.jpeg`, `.webp`) și se ia fișierul cu **cel mai mare N**, adică ultima actualizare (`main_1.jpg`, `main_2.jpg`, `main_3.jpg` → se folosește `main_3.jpg`). Dacă nu există niciunul, se folosește vechiul `main.jpg`. Un fundal ales manual are prioritate; „Resetează” revine la `main_N` cu cel mai mare N. Numărul se citește la pornire, deci după ce adaugi un `main_N` nou reîncarci pagina. Celelalte fundaluri (`flashcards`, `quiz`, `lesson`) nu au variantă numerotată.
- Poți alege oricând altă imagine de pe disc.
- Dacă lipsește imaginea implicită, fundalul principal e crem, iar texturile de carduri rămân modelul batik.
- Texturile de carduri se aplică doar în interiorul cardurilor, nu pe fundalul ferestrei.

### Fundal după nume

Fundalul poate fi legat de materialul încărcat:

- **FlashCARD / FlashCARD+:** dacă folderul categoriei (`date/img_cards/<categorie>/`) conține `cards_N.png` (sau `.jpg`, `.jpeg`, `.webp`), acesta devine fundalul cardurilor din categoria respectivă. N este numărul din `cards_N.tsv` încărcat.
- **FlashQUIZ și FlashCLASS:** în `date/backgrounds/` se caută `quiz_N.png` și `lesson_N.png`, cu N din `quiz_N.tsv`, respectiv `lesson_N.tsv`.
- **Nume vechi:** `card N`, `cards N`, `quiz N` și `lesson N` (cu spațiu) sunt încă acceptate, dar se caută după numele noi.
- **Prioritate:** fundalul ales manual, apoi cel după nume, apoi fundalul implicit al slotului (`quiz`, `lesson`, `flashcards`).

### Reset în doi pași

Lângă butonul de alegere a fundalului din FlashCARD / FlashCARD+, FlashQUIZ și FlashCLASS există un buton pătrat de reset, cu iconiță diferită în fiecare stare:

| Starea curentă | Iconița butonului | Apăsare |
|---|---|---|
| Fundal ales de tine | ↺ | revine la imaginea implicită din `date/backgrounds/` (sau la batik, dacă nu există) |
| Imaginea implicită | imagine tăiată | elimină complet fundalul, inclusiv batikul |
| Fără fundal | butonul dispare | alege un fundal nou ca să reiei ciclul |

Starea „fără fundal” se salvează și rămâne după reîncărcare; împiedică și încărcarea imaginii implicite. Butonul „Resetează” din fereastra „Fundaluri” (Acasă) folosește aceeași logică și apare doar când ai ales tu un fundal.

---

## 6. Persistență

| Unde | Ce se salvează |
|---|---|
| localStorage | limba, fundalurile alese de tine, starea „fără fundal” a fiecărui slot, intensitatea glass; în testul interactiv: progresul și rezultatele elevului |
| IndexedDB | imaginile FlashCARD+ alese manual, folderul de export memorat |
| Neșalvat | imaginile și audio încărcate automat din `date/` (se citesc din nou la fiecare pornire), culoarea de accent aleasă la încărcare |

Dacă spațiul browserului se umple, aplicația afișează un mesaj că setarea nu a fost salvată. Toate acestea sunt legate de acel browser și de adresa `localhost:port`.

---

## 7. Note tehnice

- **Export imagini/PDF:** `dom-to-image-more` (randare prin SVG `foreignObject`), `jsPDF` pentru PDF și `JSZip` pentru fallback-ul zip.
- **Export card:** fiecare card se construiește separat pentru export, la dimensiunea de proiectare, deci nu depinde de ce se vede în carusel.
- **Carusel:** se construiesc doar cardurile din jurul poziției curente (cel mult ±3), deci previzualizarea rămâne ușoară și cu multe carduri.
- **Încărcare imagini și audio:** pentru fiecare folder (`date/audio_cards/<cat en>/<limbă>/`, `date/img_cards/<cat en>/`) se face **o singură cerere** pentru lista de fișiere (merge cu `serve.py`, `python3 -m http.server` și cu serverele cu listare de foldere). Se cer apoi doar fișierele care există, cu cel mult 6 cereri simultane; un folder inexistent (404) înseamnă că nu are fișiere. Dacă serverul nu oferă lista, se revine la sondarea fișier cu fișier (HEAD pentru audio). Imaginile sunt doar `.png`. Lista unui folder se ține minte până la reîncărcarea paginii. Audio din lecții nu se verifică în avans: fișierul se cere la click.
- **Imagini ca Blob:** pozele cardurilor se păstrează ca object URL (nu ca text base64) și se eliberează când se schimbă deck-ul. La exportul PNG/PDF, pentru captură, devin temporar data URL; la exportul HTML se scriu direct ca fișiere în `date/img/`.
- **Actualizare parțială:** când imaginile, audio sau fundalurile ajung în fundal, se reconstruiesc doar cardurile vizibile, fără `render()` complet; caruselul, controlerul, slideshow-ul și sunetul rămân pornite. Mai multe sosiri în același cadru se unesc într-o singură actualizare. Acțiunile tale (schimbare de limbă, categorie, font) fac în continuare randare completă.
- **Test interactiv:** șablonul este încorporat în `index.html` (`#test-template`); răspunsurile corecte se păstrează ca hash cu sare.
- **Export HTML (FlashCARD, FlashCARD+, FlashCLASS):** șabloanele sunt în `index.html` (`#html-export-template` și `#html-export-player`). Cardurile se construiesc cu aceleași funcții ca în aplicație și se salvează ca HTML; pozele și fundalurile din HTML sunt scoase în fișiere (`date/img/`) și înlocuite cu căi relative, iar matricea de date se scrie în `date/js/data.js`. Arhiva este scrisă de un mic generator ZIP propriu (fără compresie), deci nu depinde de JSZip.
- **Traduceri:** tabel central `L10N_TABLE` (RO/EN/ID); textele de ajutor sunt în `HELP_CONTENT`. Ajutorul din aplicație nu acoperă încă audio (carduri și lecții), Quiz+, testul interactiv, exportul HTML și resetul în doi pași.
- **Accesibilitate:** controlerul are `aria-label`, tabul curent are `aria-current`, Escape închide modalele și meniurile mobile, iar `prefers-reduced-motion` oprește tranzițiile și animația markerului.
- **Zone sigure:** bara de sus, controlerul și markerul respectă `env(safe-area-inset-*)` (notch, bara de jos).

---

## 8. Depanare rapidă

| Problemă | Cauză probabilă / soluție |
|---|---|
| Datele din `date/` nu se încarcă automat | Fișierul e deschis ca `file://`; folosește un server local. Verifică și numele: `cards_3.tsv`, cu underscore între nume și număr, fără paranteze. |
| Se încarcă un fișier mai vechi | Se ia cel mai mare număr din nume; verifică numerotarea și că fișierul nou e în `date/tsv/`. |
| O imagine FlashCARD+ nu apare | Verifică calea `date/img_cards/<categorie>/<id>.png`, unde `<categorie>` este valoarea din `cat en`; consola (F12) listează id-urile fără imagine. |
| Nu apare butonul de sunet pe card | Lipsește fișierul `date/audio_cards/<categorie>/<limbă>/<id>.mp3` sau limba nu corespunde coloanei alese la Termen. După schimbarea coloanelor, audio se caută din nou abia la un fișier nou sau la refresh. |
| Exportul nu scrie în foldere | Folosește Chrome/Edge/Opera/Brave. În alte browsere cardurile vin ca `.zip`, iar PDF-urile și arhivele HTML se descarcă. Shift+click pe butonul de export resetează folderul. |
| Mi-au dispărut setările sau folderul de export | Portul serverului s-a schimbat; folosește mereu același port. |
| Fundalul implicit nu se vede | Lipsesc fișierele din `date/backgrounds/` (nume exacte: `main_N` sau `main`, `flashcards`, `quiz`, `lesson`), fișierul e deschis ca `file://`, sau ai apăsat de două ori resetul (starea „fără fundal”): alege un fundal nou. |
| Fundalul de carduri a dispărut complet | Ai folosit resetul de două ori; alege din nou un fundal ca să reiei ciclul. |
| Culoarea cardurilor s-a schimbat | Este intenționat: poziția din paletă se alege la fiecare refresh și la fiecare fișier nou. |
| Diacriticele sunt stricate la import | Salvează fișierul ca UTF-8; Windows-1252 și UTF-16 sunt totuși recunoscute automat. |
| „Niciun card încă” | Antetul fișierului nu are coloanele recunoscute (vezi secțiunea 3). |
| FlashQUIZ nu pornește | Sunt necesare minimum 4 carduri cu 4 traduceri diferite în categoria aleasă. |
| Textele din lecții nu au triunghi la hover | Fișierul `lesson_N.tsv` nu are coloana `id`, rândul nu are id, sau numele fișierului nu conține un număr (`lesson_1.tsv`), deci aplicația nu știe ce folder `lesson_N` să folosească. Cardurile din părți sunt inerte; trece pe cardul activ. |
| La click pe text apare „Fișier audio negăsit” | Verifică calea afișată: `date/audio_lessons/lesson_<N>/<id>_<antet>.wav`, cu spațiile din antet înlocuite prin underscore (`1_traducere_exemplu.wav`). |
| Lecția nu se încarcă din `date/tsv/` | Numele trebuie să fie `lesson_N.tsv` (sau vechile `lesson N.tsv` și `lectii N.tsv`). |
| Exportul HTML iese fără sunet sau fără fonturi | Aplicația rulează ca `file://`; exportul citește fișierele din `date/` cu fetch și are nevoie de un server local. |
| Exportul HTML este foarte mare | Folosești calitatea HD, care păstrează pozele originale. Alege Standard pentru poze de maximum 900 px. |
| Testul interactiv are alt font | Exportul s-a făcut din `file://` și fonturile nu au putut fi încorporate; exportă printr-un server local. |
| Export cu fundal lipsă la prima încercare | Rulează exportul încă o dată; prima rulare „încălzește” motorul de randare. |
