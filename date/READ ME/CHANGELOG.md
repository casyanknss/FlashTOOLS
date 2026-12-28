# FlashTOOLS — Jurnal de modificări

Lista modificărilor aduse proiectului, grupate pe domenii. Descrierea completă a funcțiilor actuale este în `README.md`.

Secțiunile 1–10 sunt cele existente, completate acolo unde codul actual diferă de ce era documentat. Secțiunile 11–14 descriu funcții găsite în cod și modificări anterioare. Secțiunile 15–26 cuprind modificările cele mai recente: foldere de export fără `Export Materials`, exportul HTML interactiv, audio în lecții, audio carduri în `audio_cards`, calitate HD implicită și numele fișierelor numerotate.

---

## 1. Export

- **Foldere pe tip și calitate:** FlashCARD se exportă în `flashcards`, `flashcards+` (cu imagini), `flashcardsHD` și `flashcards+HD`, direct în folderul aplicației (fără `Export Materials/`, vezi 18).
- **Subfoldere pe categorie și pereche de limbi:** în fiecare folder, cardurile se salvează în `<categorie>/<LIMBA-TERMEN>-<LIMBA-TRADUCERE>/` (ex: `animale/ID-RO/`), iar fișierele se numerotează pe subfolder: `01-termen.png`, `02-termen.png`... Perechea de limbi vine din coloanele alese la Termen și Traducere (`term id` + `term ro` → `ID-RO`). Cardurile fără categorie merg în `fara-categorie`. Aceeași structură se păstrează în `.zip`-ul de rezervă.
- **Export card cu card:** creare, PNG, scriere pe disc, curățare, apoi următorul card. Nu se mai construiește o arhivă zip în memorie.
- **Folder memorat:** folderul aplicației se alege o singură dată și se ține minte (IndexedDB). Shift+click pe butonul de export îl resetează. Dacă folderul a fost șters sau mutat, aplicația întreabă din nou.
- **Fallback fără acces la foldere** (Safari, Firefox, acces refuzat): cardurile se descarcă într-un singur `.zip` (JSZip), iar PDF-urile direct.
- **FlashQUIZ:** PDF în `quiz`, denumit `quiz <categorie> <număr>.pdf`. Testul interactiv merge în `Interactiv/quiz` (vezi 18).
- **FlashCLASS:** PDF în `class`, denumit `class <categorie> portret.pdf` sau `landscape.pdf`.
- **PDF-uri mai ușoare:** paginile se salvează ca JPEG (calitate 95), nu PNG.
- **Buton „Deschide folderul exportului”:** buton mic, pătrat, lângă fiecare buton de export. Apare după export, e semitransparent în timpul unui export și deschide o fereastră de fișiere direct în folderul exportului. În browserele fără acces la foldere afișează un mesaj cu numele fișierului descărcat.
- **Caseta „Ultimul export”:** în partea de jos a meniului lateral rămâne numele ultimului fișier exportat (din orice modul), cu calea în tooltip, până la următorul export.

## 2. Carusel 3D și slideshow (FlashCARD, FlashCARD+, FlashCLASS)

- Afișarea în grilă a fost înlocuită cu un **carusel 3D**. Cardul are dimensiunea reală, fixă, iar previzualizarea se scalează să încapă. Pe desktop cardurile laterale sunt estompate și translucide; pe mobil se vede un singur card. FlashQUIZ a rămas cu afișarea unui singur card.
- **Navigare:** săgeți sau A/D, glisare pe mobil, click pe card lateral sau pe bara de progres. Cardurile se construiesc doar în jurul poziției curente (±3).
- **Slideshow:** spațiu pornește/oprește, ↑/↓ schimbă viteza (0,5–10 s). Rulează o singură dată, de la primul la ultimul card, apoi se oprește. Se oprește și la schimbarea tabului.
- **Marker de capăt:** „🏁 Ultimul card” / „⏮ Primul card”, cu animație tip bounce și font dublu. Navigarea manuală rămâne în buclă.
- **Controler sub carusel:** contor `n / total` (stânga); ‹, ▶/⏸, ecran complet, › (centru); controale de viteză, butonul de sunet 🔊/🔇 și butonul **?** (dreapta). Butonul **?** deschide lista comenzilor.
- **Ecran complet (doar desktop):** buton sau tasta **F**, cu efect de zoom de la zona modulului la toată pagina. Preia fundalul principal și efectul de sticlă din pagina principală. Escape iese.

## 3. Interfață mobilă

- **Bară de sus:** buton de instrumente (stânga), logo centrat, dropdown cu pagina curentă (dreapta). Meniul lateral devine panou translucid (efect de sticlă).
- **Ascundere automată:** bara de sus și controlerul se ascund singure. Tragere în jos arată bara, tragere în sus arată controlerul. Cardul ocupă toată pagina, fără previzualizarea vecinilor.
- Zone sigure (notch, bara de jos), prag mobil/desktop aliniat la 900px, respectarea `prefers-reduced-motion`.
- Încercarea de ecran complet al browserului pe mobil (butonul „Ecran complet”, manifest PWA, pictograme) a fost **anulată**.

## 4. Fundaluri

- **Animația cu valuri a fost eliminată** (consuma memorie).
- Fiecare dintre cele 4 fundaluri (principal, FlashCARD/FlashCARD+, FlashQUIZ, FlashCLASS) are o imagine implicită în `date/backgrounds/` (`main`, `flashcards`, `quiz`, `lesson`). Fără imagine: fundal crem, respectiv modelul batik pe carduri.
- **Reset în doi pași** (vezi și secțiunea 14): butonul de reset a devenit un buton pătrat, lângă „Fundal carduri”, cu două trepte: fundal ales de utilizator → imaginea implicită → fără fundal.

## 5. Date și materiale

- **Fișiere numerotate:** `cards_N.tsv`, `lesson_N.tsv` (vechi: `lectii N.tsv`), `quiz_N.tsv` în `date/tsv/`; acceptate și cu underscore (vezi 20). La pornire se încarcă fișierul cu cel mai mare N pentru fiecare categorie. Numele vechi `cards.tsv` și `lectii.tsv` sunt încă recunoscute. Folderele se pot schimba din constanta `DATA_DIRS`.
- **FlashQUIZ** folosește `quiz_N.tsv` dacă există, altfel vocabularul din `cards`.
- **Meniul „Materiale”:** listează fișierele găsite pentru modulul curent; alegi oricând altul. Importul manual are prioritate până la reîncărcarea paginii.
- **Butoanele „Încarcă set exemplu” și „Setează ca implicit” au fost eliminate.** Setul exemplu rămâne în cod și se folosește strict dacă nu există materiale în folder. Datele „implicite” vechi din browser nu se mai folosesc.
- **Import mai robust:** codări UTF-8, UTF-16 și Windows-1252; câmpuri între ghilimele pe mai multe rânduri; mesaj cu rândurile sărite și duplicatele.
- **Imagini:** cache pe `categorie/id` (nu doar pe id), persistat în IndexedDB doar pentru alegerile manuale; încărcare automată cu cel mult 6 cereri simultane.

## 6. Alegerea coloanelor (butonul tabel)

- Buton mic, pătrat, lângă „Alege fișier”, în **FlashCARD, FlashCARD+ și FlashQUIZ** (nu și în FlashCLASS, unde lecțiile sunt fișiere individuale).
- Fereastra are trei meniuri: **Termen**, **Traducere**, **Categorie**, cu antetele fișierului. Butonul **?** din antetul ferestrei deschide un panou cu instrucțiuni explicative în română, engleză și indoneziană. Fereastra se închide cu butonul „Aplică modificări”, cu Escape sau cu click în afară, iar la închidere se aplică alegerile.
- **Antet nou:** `term id`, `term en`, `term ro`..., `cat id`, `cat en`, `cat ro`..., `id`.
- **Implicit:** termen = prima coloană `term xx`, traducere = a doua, categorie = prima coloană `cat xx` permisă. Fișierele vechi (`termen`, `traducere`, `categorie`) merg în continuare.
- **Categoria depinde de limbile alese** la Termen și Traducere (ex: `term en` + `term id` → `cat en`, `cat id`).
- **Termen și Traducere nu pot fi aceeași coloană:** coloana aleasă în celălalt meniu apare marcată cu „●”, iar o alegere identică afișează un mesaj. Coloana `id` și coloanele de categorie nu apar la Termen/Traducere.
- **Imaginile** se caută după coloana `id` și după `cat en` (`IMAGE_CATEGORY_COLUMN`), indiferent de categoria afișată.
- La închiderea ferestrei, deck-ul se reconstruiește doar din coloanele alese, datele vechi se eliberează, iar imaginile nefolosite se scot din memorie.
- Picker-ul funcționează și pe seturile exemplu din cod, care sunt păstrate ca tabele brute.
- **În FlashQUIZ** fereastra are încă două meniuri, **Formulare** și **Nume test**, fiecare cu o casetă de text (vezi secțiunea 12).

## 7. Aspectul cardurilor

- **Categorie (FlashCARD):** chenarul punctat a fost înlocuit cu un chenar în colțuri, de 1px, în culoarea accentului, ca la holderul de imagini.
- **Cuvinte cu cratimă:** se pot rupe pe rând nou după cratimă.
- **Limita fontului per card:** un cuvânt care nu se poate rupe nu poate depăși lățimea cardului la fonturi mărite; limita se calculează separat pentru termen și traducere.
- **FlashCARD+:**
  - termenul și traducerea au `line-height: 1.2`;
  - dacă unul sau amândouă trec pe mai multe rânduri, primesc `line-height: 1` și spațiul dintre blocuri scade de la 8px la 5px;
  - sub traducere există `padding-bottom: 5px`;
  - imaginea nu scade niciodată sub jumătate din înălțimea cardului (fontul nu mai crește peste acea limită).
- **Export fără suprapuneri:** rândurile termenului și traducerii sunt fixate la construirea cardului (fiecare rând cu înălțime și `line-height` explicite în pixeli), ca exportul să nu le rupă sau să nu le spațieze altfel decât previzualizarea.
- **Fontul JetBrains Mono** se aplică acum corect (numele din `@font-face` se potrivește cu cel din CSS).

## 8. Corecturi din auditul aplicației

- Eticheta sliderului de glass avea lipsă traducerea; alertele de import, fundal și citire fișier sunt traduse; `<html lang>` urmează limba aleasă.
- Quiz: cere minimum 4 traduceri distincte, nu repetă opțiunile; avansarea automată nu mai rulează dacă ai plecat din tab.
- Sortare după limba aleasă; nume de fișiere cu diacritice normalizate; id-uri cu `crypto.randomUUID`.
- Mesaj când spațiul browserului (localStorage) e plin; CSS invalid curățat.
- Accesibilitate: `aria-label` pe butoanele controlerului, `aria-current` pe tabul curent, Escape închide ferestrele și meniurile mobile.

## 9. Documentație și ajutor

- `README.md` rescris după aplicația actuală (structură de foldere, fișiere numerotate, alegerea coloanelor, export, carusel, fundaluri, persistență, depanare), apoi actualizat cu audio, Quiz+, testul interactiv, culorile de accent și resetul fundalurilor.
- Secțiuni noi în ajutorul din aplicație („Carusel, slideshow și export”, alegerea coloanelor, fișiere numerotate), în română, engleză și indoneziană. Ajutorul din aplicație nu acoperă încă audio, Quiz+ și testul interactiv.

## 10. Scripturi de pornire (în afara aplicației)

- **Mac:** script Automator adaptat (rulează de lângă `index.html`, deschide Chrome sau Opera, altfel întreabă ce aplicație să folosească și recomandă Chrome sau Opera).
- **Linux:** script `.sh` într-un singur fișier, pornit cu dublu-click după ce îl faci executabil.
- **Windows:** script `.bat` echivalent.
- Toate folosesc un port fix, ca originea `localhost:port` (setări, imagini alese manual, folder de export memorat) să rămână aceeași.

## 11. Audio (găsit în cod)

- **Fișiere audio:** `date/audio_cards/<categorie>/<limbă>/<id>.<ext>` (folderul se numea `date/audio/`, vezi 19), cu extensiile `mp3`, `wav`, `ogg`, `m4a`, `aac`. Categoria este cea din `cat en` (ca la imagini), limba este codul coloanei alese la Termen (`term id` → `id`), iar id-ul este primul id din coloana `id`. Căutarea se face automat, cu cel mult 6 cereri simultane, după încărcarea datelor.
- **FlashCARD și FlashCARD+:** cardurile cu audio primesc, la hover, un buton 🔊 în colțul din stânga sus. La navigarea manuală, cardul nou este citit automat la 0,2 s după ce apare.
- **Controler:** butonul 🔊/🔇 pornește sau oprește tot sunetul; cu sunetul oprit, butoanele de pe carduri dispar.
- **Slideshow cu audio:** sunetul începe la 1 s după apariția cardului, iar timpul de așteptare este cel mai mare dintre viteza aleasă și durata audio + 2 s (1 s la început, 1 s la sfârșit). Viteza nu poate scurta niciodată fereastra audio. Pe ultimul card se așteaptă la fel înainte de oprire.
- **FlashQUIZ:** vezi secțiunea 12.

## 12. FlashQUIZ extins (găsit în cod)

- **Quiz / Quiz+:** două butoane în partea de sus a barei de unelte. Quiz+ afișează lângă variante o casetă pătrată cu imaginea termenului (prima imagine a cardului), cu aceeași înălțime ca lista de variante.
- **Afișare categorie:** casetă bifabilă, dezactivată implicit; controlează categoria de pe card, din PDF și din testul interactiv.
- **Audio:** caseta „🔊 Audio” (activă implicit) arată butonul de sunet în antetul întrebării și citește termenul de fiecare dată când apare o întrebare, la 0,2 s după afișare.
- **Formulare:** coloană opțională în `quiz_N.tsv` (`phrasing` sau `formulare`, cu cod de limbă opțional). Textul înlocuiește eticheta „Întrebarea 1 din 10” pe card și în PDF. Termenul rămâne titlul. Nu se folosește când quiz-ul vine din `cards`.
- **Nume test:** coloană opțională (`test name`, `nume test`, `nama tes` și variante); prima valoare nevidă devine titlul testului interactiv. Fără ea, titlul este „Test”.
- **Casete de text în picker:** pentru Formulare și Nume test, textul scris în casetă înlocuiește textul din tabel pentru toate întrebările, respectiv pentru titlu; butonul ↺ revine la textul din tabel.
- **Test interactiv exportat:** butonul „Exportă interactiv” generează un singur fișier `test<număr>.html` în `Interactiv/quiz` (sau îl descarcă; înainte mergea în `quiz`, vezi 18).
  - Fonturile aplicației și imaginile (la Quiz+, reduse la maximum 640px) sunt încorporate în fișier; nu are nevoie de folderul `date/`.
  - Se rulează în 3 pași: nume + număr test + data și ora pornirii; testul interactiv, cu cronometru; rezultate blocate, cu scor, timp și un card PDF descărcabil.
  - Răspunsurile corecte se păstrează doar ca hash cu sare, nu în clar. Progresul și rezultatele se salvează în localStorage-ul browserului elevului, pe numărul testului.
  - Dacă fonturile nu pot fi citite (aplicația rulează ca `file://`), testul folosește fonturile sistemului și apare un mesaj.
- **PDF quiz:** 10 întrebări pe pagină, mai puține dacă întrebările lungi nu încap; cheia de răspunsuri are 150 de răspunsuri pe pagină. Dacă testul nu a fost pornit, PDF-ul se face din toată categoria selectată.

## 13. Culori de accent și aspect (aplicat)

- **Culoare de accent aleatoare:** paleta de 20 de perechi de culori se rotește cu o poziție aleatoare, aleasă la fiecare pornire sau refresh. Categoriile își păstrează locul una față de alta în buclă, iar cardurile fără categorie folosesc poziția de start. Cu o singură categorie, accentul se schimbă la fiecare refresh.
- **Schimbare la fișier nou:** poziția se alege din nou, mereu diferită de cea veche, la import manual (cards, quiz, lecții) și la alegerea altui fișier din meniul „Materiale”. Nu se schimbă la tab, limbă sau alegerea coloanelor.
- **Teal ca accent al interfeței** (`var(--c-teal)`): bara de progres a quiz-ului, semnătura din meniul lateral, butoanele `btn-primary` („Începe testul”, „Următoarea carte”, „Aplică modificări”), butoanele active Portret/Landscape și Quiz/Quiz+, casetele bifabile și caseta „Nr. carduri” (bordură și contur la selectare). Testul interactiv exportat își păstrează butonul coral.

## 14. Reset în doi pași pentru fundaluri (aplicat)

- **Buton pătrat de reset**, pe același rând cu „Fundal carduri” / „Fundal card test” / „Fundal card lecție”, ca `import-row`. Blocurile vechi „Resetează fundal carduri” au fost scoase; funcția comună este `buildBgControl`.
- **Prima apăsare** (fundal ales de utilizator): revine la imaginea implicită din `date/backgrounds/`, sau la batik dacă nu există. Iconița este ↺.
- **A doua apăsare** (imaginea implicită): elimină complet fundalul, inclusiv batikul. Iconița este o imagine tăiată. După aceea butonul dispare, iar alegerea unui fundal nou readuce totul la început.
- **Persistență:** starea „fără fundal” se salvează în localStorage (`bg.<slot>.none`), deci rămâne după reîncărcare și împiedică încărcarea imaginii implicite. Se aplică și la exporturile PNG și PDF.
- **Fereastra „Fundaluri”** (Acasă) folosește aceeași funcție de reset; butonul apare acolo doar când există un fundal ales de utilizator.
- Texte noi (`bg.resetDefault`, `bg.removeBg`) în română, engleză și indoneziană.

## 15. Export HTML interactiv: FlashCARD, FlashCARD+, FlashCLASS (aplicat)

- **Buton nou „Exportă HTML”** în bara de unelte a celor trei module. Exportă secțiunea afișată în acel moment (categoria aleasă, ordinea, fontul, fundalul) ca pagină interactivă, cu același carusel 3D și același player ca în aplicație.
- **Prima variantă (anulată):** totul într-un singur fișier HTML, cu poze și audio ca base64. Cu seturi mari dădea eroarea `RangeError: Invalid string length`, pentru că tot conținutul devenea un singur șir.
- **Varianta actuală:** pagină mică și un folder `date/` alăturat, ca la aplicația principală. Datele sunt o matrice într-un fișier JavaScript (`date/js/data.js`) încărcat cu `<script src>`, deci nu se folosește fetch, nu apar restricții CORS și pagina merge direct de pe disc.
- **Conținutul arhivei:** `index.html`, `date/css/style.css`, `date/js/data.js`, `date/js/player.js`, `date/fonts/` (Fraunces, Nunito, JetBrains Mono), `date/img/` (poze și fundaluri, fiecare o singură dată) și audio la aceleași căi relative ca în aplicație (`date/audio_cards/...`, `date/audio_lessons/...`).
- **Playerul exportat:** carusel 3D, bară de progres, slideshow cu viteză, sunet, lista comenzilor (?), taste și glisare. Pornește pe cardul curent, cu viteza și starea sunetului din aplicație. **Fără buton de ecran complet** (și fără tasta F) și fără descărcare PNG per card. La FlashCARD+ merg săgețile dintre pozele unui card, iar audio se redă direct din fișiere.
- **Ieșire mereu `.zip`:** `Interactiv/flashcards/` și `Interactiv/class/` (vezi 18). Generator ZIP propriu, fără compresie și fără JSZip. Fără acces la foldere, arhiva se descarcă normal.
- **Nume:** `flashcards[+][HD] <categorie>.zip` și `class <AAAA-LL-ZZ>.zip`; folderul din arhivă are același nume. Cu o singură categorie în deck și nicio categorie aleasă, aceea devine numele (înainte: „toate”).
- **Calitate:** HD păstrează pozele la rezoluția originală; Standard le reduce la 900 px. Fundalurile nu sunt reduse.
- **Corecturi apărute la testare:** șablonul HTML conținea `</script>` într-un bloc `text/plain`, ceea ce ar fi trunchiat `index.html`-ul exportat (acum etichetele sunt escapate și refăcute la export); la lecții, calea audio era tratată ca număr și textele nu redau nimic (corectat).
- Texte noi în română, engleză și indoneziană (`html.export`, `html.exporting`, `html.exported`, `html.audioMissing`, `html.failed`).

## 16. Audio în lecții (FlashCLASS) (aplicat)

- **Coloană nouă `id`** în `lesson_N.tsv` (antete recunoscute: `id`, `audio id`, `audio_id`, `audioid`), citită la încărcare.
- **Fișiere:** `date/audio_lessons/lesson_<N>/<id>_<antet>.wav`, cu N din numele fișierului încărcat. Numele vin din antetele coloanelor alese pentru termen, traducere, exemplu și traducere exemplu, cu spațiile înlocuite prin underscore: `1_termen.wav`, `1_traducere.wav`, `1_exemplu.wav`, `1_traducere_exemplu.wav`. Se încearcă `.wav`, apoi `mp3`, `ogg`, `m4a`, `aac`.
- **Textele devin butoane:** la hover apare un triunghi ▶ în culoarea accentului, între bara laterală și text, plus un chenar de 2px în aceeași culoare. Click pe tot textul redă sunetul, chiar cu sunetul general oprit.
- **Stare de redare:** chenarul rămâne aprins cât timp se redă sunetul și sub text apare o bară de progres de 3px, cu opacitate 50%. Un click nou oprește sunetul vechi.
- **Doar cardul activ reacționează:** pe cardurile laterale din carusel textele sunt inerte, fără triunghi sau chenar, iar click-ul doar aduce cardul în față, fără sunet.
- **Fără verificare în avans:** prima variantă ascundea butoanele și le arăta doar după o verificare cu HEAD, deci nu apărea nimic pe servere care nu răspund la HEAD și nu existau indicii. Acum fișierul se cere la click, iar dacă lipsește apare un mesaj cu calea căutată (`lsn.noAudio`, în trei limbi). Pe ecrane tactile triunghiul este vizibil permanent.
- **Aspect:** `.vocab-item` și `.example-item` au acum același `padding-left: 10px` (vocabularul avea 8px).
- Butoanele nu apar în PDF-ul exportat; în exportul HTML textele rămân butoane, cu audio copiat în arhivă.

## 17. Audio carduri: folderul `audio_cards` (aplicat)

- Folderul pentru audio-ul cardurilor s-a redenumit din `date/audio/` în `date/audio_cards/`. Restul regulilor (categorie după `cat en`, limba din coloana Termen, id-ul cardului, extensii, căutare cu cel mult 6 cereri simultane) au rămas neschimbate. Fișierele existente trebuie mutate în folderul nou.

## 18. Foldere de export și calitate implicită (aplicat)

- **`Export Materials/` a fost eliminat din toate căile.** Exporturile se creează direct în folderul aplicației, în subfoldere: `flashcards`, `flashcards+`, `flashcardsHD`, `flashcards+HD`, `quiz`, `class` și `Interactiv`. Funcția de alegere a folderului acceptă acum și căi cu mai multe niveluri (`Interactiv/flashcards`). Etichetele, mesajele și textele de ajutor în română, engleză și indoneziană au fost actualizate.
- **`Interactiv/`:** `Interactiv/flashcards` și `Interactiv/class` pentru arhivele HTML (vezi 15) și `Interactiv/quiz` pentru testul interactiv `test<număr>.html`. PDF-ul quiz a rămas în `quiz`.
- **Calitatea implicită este HD:** selectorul de la FlashCARD și FlashCARD+ pornește pe „Înaltă” (scara 3). La FlashCLASS și FlashQUIZ nu există selector; PDF-urile rămân la scara 2.
- Exporturile mai vechi din `Export Materials/` nu sunt mutate automat.

## 19. Documentația actualizată după cod (aplicat)

- **Numele fișierelor de lecții:** în aplicație numele este `lesson_N.tsv` (`lectii N.tsv` rămâne acceptat ca nume vechi). README-ul spunea `lectii N.tsv`; acum este corectat.
- **Fundal după nume** (găsit în cod, nedocumentat până acum): `date/img_cards/<categorie>/cards_N.png` pentru cardurile unei categorii și `date/backgrounds/quiz_N.png` / `lesson_N.png` pentru FlashQUIZ și FlashCLASS, cu N din fișierul `.tsv` încărcat. Fundalul ales manual are prioritate.

## 20. Fișiere numerotate cu underscore (aplicat)

- Căutarea din `date/tsv/` acceptă acum și `lesson_1.tsv`, nu doar `lesson_1.tsv`, la fel pentru `cards` și `quiz`. Funcționează atât când serverul listează folderul, cât și la încercarea directă a numerelor.

## 21. Redenumiri și modele de fișiere (aplicat)

- **Fișiere numerotate cu underscore:** numele canonic este acum `cards_N.tsv`, `quiz_N.tsv` și `lesson_N.tsv` (înainte `cards N.tsv` etc.). La pornire se caută întâi forma cu underscore, apoi cea veche cu spațiu, care rămâne citită. Mesajele, ajutorul (RO/EN/ID) și comentariile din cod au fost actualizate.
- **Folderul de imagini:** `date/f+/` s-a redenumit în `date/img_cards/` (imagini FlashCARD+ / Quiz+ și fundalul `cards_N.png` al categoriei). Fișierele existente trebuie mutate. Numele fundalurilor s-au schimbat în secțiunea 22.
- **Corectură de documentație:** exporturile PNG de la FlashCARD au structura `<categorie>/<categorie> <LIMBĂ-LIMBĂ>[+]/NN-<termen>.png`; README-ul scria `<categorie>/<LIMBĂ-LIMBĂ>`.
- **Folderul `exemple/`:** trei modele de date, fiecare cu `cards_1.tsv`, `quiz_1.tsv`, `lesson_1.tsv` și `README.md`, plus `00_INSTRUCTIUNI.md`. Modelele sunt: minimal (indoneziană → română), complet (trei limbi, mai multe poze pe card, `formulare` și `nume test`, lecții cu explicații) și engleză → română, cu id-uri care se repetă în categorii diferite. Instrucțiunile explică unde se pun fișierele, cum se leagă valorile din tabel (`cat en`, `id`, `term xx`, N din numele fișierului) de imagini, audio și fundaluri și ce primește fiecare export. Fișierele au fost verificate cu încărcătoarele din aplicație (coloane detectate, categorii, id-uri, condiția de minimum 4 răspunsuri distincte pe categorie la quiz).

## 22. Fundaluri numite după fișierul `.tsv` (aplicat)

- **Fundalurile urmează numele tabelului încărcat**, cu underscore: `cards_N.tsv` → `date/img_cards/<cat en>/cards_N.png` (fundalul cardurilor din categoria respectivă), `quiz_N.tsv` → `date/backgrounds/quiz_N.png`, `lesson_N.tsv` → `date/backgrounds/lesson_N.png`. N este numărul din numele fișierului încărcat; se acceptă `png`, `jpg`, `jpeg` și `webp`.
- **Compatibilitate:** numele vechi cu spațiu (`card N`, `cards N`, `quiz N`, `lesson N`) sunt încă acceptate, dar se caută după cele noi. Fundalul ales manual are în continuare prioritate. Același nume `cards_N` se caută și în folderul de imagini ales manual.
- Ajutorul din aplicație (RO/EN/ID), comentariile din cod, README-ul și modelele din `exemple/` folosesc numele noi.

## 23. Fundal principal numerotat: `main_N` (aplicat)

- **Fundalul principal implicit** se caută acum ca `date/backgrounds/main_N.<ext>` (`png`, `jpg`, `jpeg`, `webp`) și se ia fișierul cu **cel mai mare N**, ca actualizare. Numerele se compară ca numere (`main_10` bate `main_9`), iar golurile din numerotare sunt tolerate.
- **Cum se găsește N maxim:** din lista de fișiere a folderului (de exemplu `python3 -m http.server`); dacă serverul nu o oferă, se probează N = 1, 2, 3... cu cereri HEAD, până la 15 numere consecutive lipsă.
- **Prioritate:** fundalul ales manual (importul) rămâne prima alegere; fără alegere manuală se folosește `main_N` cu N maxim; dacă nu există niciunul, vechiul `main.<ext>`. „Resetează” revine la `main_N` cu N maxim.
- Doar fundalul principal este numerotat; `flashcards`, `quiz` și `lesson` rămân fișiere simple. Ajutorul din aplicație (RO/EN/ID) menționează regula. Numărul se citește la pornire.

## 24. Optimizări: lansatoare, cereri pe folder, imagini Blob, actualizare parțială, arhivă comprimată (aplicat)

- **Lansatoare:** `start.command` (macOS) și `start.bat` (Windows) pornesc `serve.py`, un server local mic (`http://localhost:8000` sau următorul port liber, doar pe `127.0.0.1`, cu `Cache-Control: no-cache`) și deschid aplicația în browser. Necesită Python 3. `serve.py` oferă și lista fișierelor din foldere, folosită la punctul următor. Portul 8000 este păstrat când este liber, pentru că folderul de export reținut de aplicație este legat de adresa paginii.
- **Audio: o cerere pe folder.** Înainte se făceau până la 5 cereri HEAD pe card (una per extensie). Acum se citește o singură dată lista fișierelor din `date/audio_cards/<cat en>/<limbă>/`, iar potrivirea cu id-ul cardului se face în memorie (nume real respectat, de exemplu `2.WAV`). Un folder inexistent (404) se consideră fără audio. Dacă serverul nu oferă lista, se revine la sondarea cu HEAD. Test: 8 carduri în 2 foldere = 2 cereri.
- **Imagini după id: doar `.png`**, o singură cerere per imagine (înainte până la 3 extensii, cu 404 la cele lipsă). Lista folderului `date/img_cards/<cat en>/` se citește o dată, deci fișierele care nu există nu se mai cer. Alegerea manuală a folderului acceptă în continuare `.jpg` / `.jpeg`.
- **Imagini ca Blob / object URL, dimensiune întreagă** (înainte data URL base64, cu ~33% mai mari în memorie). URL-urile se eliberează când se schimbă deck-ul sau se alege manual un folder. Consecințe tratate: exportul PNG/PDF transformă temporar imaginile în data URL doar pentru captură și le restaurează; exportul HTML scrie blob-urile direct ca fișiere (`date/img/`), fără base64; testul interactiv încorporează imaginile după micșorare (`shrinkImage` acceptă și blob:).
- **Actualizare parțială în loc de `render()`:** la sosirea în fundal a imaginilor, audio și fundalurilor se reconstruiesc doar cardurile vizibile (`refreshAssets`), iar mai multe sosiri în același cadru se unesc într-o singură actualizare (`scheduleAssetRefresh`). Caruselul, controlerul, slideshow-ul și sunetul nu se mai opresc. Fundalul principal se actualizează separat (`refreshBackgrounds`). Randarea completă rămâne pentru acțiunile utilizatorului și pentru încărcarea tabelelor.
- **Exportul HTML comprimat:** fișierele text și cele necomprimate (HTML, CSS, JS, WAV, fonturi) se comprimă în arhivă cu `CompressionStream` (deflate-raw); mp3, ogg, m4a, aac, png, jpg, webp, gif și fișierele foarte mici rămân stocate. Fără `CompressionStream`, arhiva se face ca înainte. Verificat cu `zipfile` din Python (integritate și conținut identic).
- **Nefăcut din lista propusă:** accesul la folder fără server și mutarea datelor din localStorage în IndexedDB (nu au fost cerute).

## 25. Lansator Windows cu iconiță în zona de notificări (aplicat)

- **Echivalentul pentru Windows** al aplicației de macOS (pornire invizibilă, verificarea programelor, iconiță cu meniu): `start.bat` pornește ascuns `flashtools.ps1`. Scriptul verifică `index.html`, caută Python 3 (lansatorul `py`, `python` din PATH, apoi folderele obișnuite de instalare; aliasul gol din Microsoft Store nu contează, fiindcă se verifică prin execuție), propune instalarea cu `winget` dacă lipsește (cu reîmprospătarea PATH după instalare), eliberează portul 8000 dacă îl ocupă un Python rămas de la o rulare anterioară (altfel trece la următorul port liber), pornește `serve.py` ascuns, așteaptă răspunsul serverului (cel mult ~10 secunde) și deschide Chrome, Opera sau Edge.
- **Iconiță în zona de notificări** (`NotifyIcon` din Windows Forms, fără pachete suplimentare, spre deosebire de `pyobjc` la macOS): „Deschide în Browser”, „Oprește serverul” (oprește serverul și închide iconița), dublu-click = deschide aplicația. Dacă serverul se oprește singur, iconița dispare. O singură instanță: un al doilea dublu-click doar redeschide browserul.
- **Fără descărcări cu adrese fixe:** instalarea merge prin `winget` (`Python.Python.3.12`; Chrome doar dacă `$InstallChromeIfMissing` este `$true`). Dacă `winget` lipsește, se deschide pagina de descărcare Python. Edge este folosit când nu există Chrome sau Opera.
- **`start-console.bat`:** varianta veche, cu fereastră vizibilă, pentru a vedea mesajele serverului la depanare.
- **`serve.py`** acceptă acum `--port N` și `--no-browser`.
- **Verificare:** scriptul a trecut de parserul PowerShell (7.4), iar căutarea Python-ului a fost încercată cu un `python.exe` care eșuează și unul valid. Iconița, meniul, `winget` și pornirea pe Windows nu au putut fi rulate aici; trebuie încercate pe un calculator Windows. `flashtools.ps1` este salvat ca UTF-8 cu BOM și fără ghilimele tipografice în șiruri (PowerShell le tratează ca delimitatori).

## 26. Aplicația macOS refăcută: linkuri directe `.pkg` / `.dmg` (aplicat)

- **Linkuri directe în loc de pagini web.** Scriptul avea `https://python.org` și `https://google.com`, adică pagini HTML, deci instalarea nu putea reuși. Acum: Python `https://www.python.org/ftp/python/3.13.11/python-3.13.11-macos11.pkg` (existent în listarea oficială `python.org/ftp`; versiunile vechi rămân acolo, deci linkul nu expiră) și Chrome `https://dl.google.com/chrome/mac/universal/stable/GGRO/googlechrome.dmg` (linkul universal, cel din documentația Google Chrome Enterprise; varianta fără `universal` livrează un Chrome vechi). Versiunea Python se schimbă dintr-o singură proprietate, `pythonVersion`.
- **Python:** `curl -f` (o eroare HTTP nu mai salvează o pagină ca „instalator”), verificarea semnăturii pachetului (`pkgutil --check-signature`, „Python Software Foundation”) înainte de rularea cu drepturi de administrator, fără `sudo` redundant, cu `with timeout` pentru descărcări mari.
- **Detectarea Python:** `command -v python3` găsea `/usr/bin/python3`, care fără Command Line Tools este doar un înlocuitor ce deschide instalarea acestora. Acum se caută un Python 3 care chiar rulează (framework python.org, Homebrew, `/usr/local`, iar `/usr/bin/python3` doar dacă `xcode-select -p` reușește), iar toate comenzile folosesc calea găsită.
- **PyObjC** se instalează cu `pip --user` (funcționează și fără drepturi de scriere în framework), fără `pip --upgrade pip`.
- **Chrome:** montare cu `-mountpoint` fix (fără nume de volum ghicit), copiere în `/Applications` sau, dacă nu există drept de scriere, în `~/Applications`, curățare la eroare.
- **Defect corectat: oprirea serverului oprea și browserul.** `lsof -t -i:8000` listează și procesele conectate la port (browserul), iar `kill -9` le închidea. Acum se folosește `-iTCP:8000 -sTCP:LISTEN` (doar procesul care ascultă) și, la pornire, doar procese Python. Aceeași corectură în `menubar.py`, verificată cu un server real și un client conectat: serverul se oprește, clientul rămâne.
- **Defect corectat: butonul „Anulează”** al dialogului de instalare Python nu oprea nimic (rezultatul nu era citit). Acum oprește scriptul.
- **Port:** dacă 8000 este ocupat de altceva decât Python, se trece la următorul port, iar `menubar.py` primește portul ca argument. **Server:** se folosește `serve.py` (fără cache, cu listare de foldere pentru încărcarea pe folder), cu `http.server` ca rezervă. **Iconița:** o singură instanță (`pkill` înainte de pornire).
- **Verificare:** `menubar.py` compilează, iar logica de oprire a fost testată. Fișierul AppleScript nu a putut fi compilat aici (nu există `osacompile`); structura blocurilor a fost verificată, dar scriptul trebuie încercat pe un Mac. Instalarea reală a Python și Chrome nu a fost rulată.

---

## Limite cunoscute

- `render()` reconstruiește toată pagina la acțiunile utilizatorului (limbă, categorie, font, alegeri); actualizarea parțială se aplică doar la sosirea în fundal a imaginilor, audio și fundalurilor (vezi 24).
- TSV-urile și fundalurile alese de utilizator rămân în localStorage (cu mesaj dacă nu încap).
- În PDF-ul de quiz, opțiunile foarte lungi se taie cu „…”; paginile sunt imagini, nu text selectabil.
- Un browser nu poate deschide un folder în Finder sau Explorer; butonul de folder deschide o fereastră de fișiere în folderul exportului (doar în browserele Chromium).
- Audio: fișierele se caută doar la încărcarea datelor. După schimbarea coloanelor din picker (de exemplu altă limbă la Termen), căutarea nu se repetă până la un fișier nou sau un refresh.
- Culoarea de accent se alege la încărcarea paginii, nu se salvează; la un refresh aceeași categorie primește altă culoare.
- Ajutorul din aplicație (`HELP_CONTENT`) nu menționează încă audio (carduri și lecții), Quiz+, testul interactiv, exportul HTML, resetul în doi pași și culoarea aleatoare. Căile de export din ajutor au fost actualizate.
- Exportul HTML copiază fonturile și audio din `date/` cu fetch, deci aplicația trebuie să ruleze printr-un server local; ca `file://` exportul iese fără sunet sau fonturi (apare un mesaj). Playerul exportat nu are ecran complet, iar pe mobil nu are ascunderea automată a controlerului.
- Arhivele HTML HD păstrează pozele originale și pot fi foarte mari; doar textele și fișierele WAV/fonturi se comprimă în arhivă (vezi 24).
- Audio în lecții: nu există verificare în avans, deci triunghiul apare și pentru rândurile ale căror fișiere lipsesc; la click apare doar mesajul cu calea. Dacă mapezi alte coloane la termen/traducere, numele fișierelor urmează antetele noi.
- PDF-urile FlashCLASS și FlashQUIZ au calitate fixă (scara 2), fără selector.
