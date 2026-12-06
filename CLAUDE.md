# licenta: reguli pentru Claude

## Ce e repo-ul ăsta

Lucrarea mea de licență, scrisă împreună cu Claude. Claude face research, scrie ciorne, verifică sursele și forma; eu citesc, rescriu, ajustez ideile și decid. Lucrarea e a mea: Claude ajută, nu predă în locul meu.

- **Tema:** „Cercetare de marketing privind impactul social media asupra comportamentului de cumpărare a alimentelor".
- **Coordonatoare:** Prof. univ. dr. Andreea Raluca Ion (Facultatea de Economie Agroalimentară și a Mediului, ASE București). La facultate e doar joi și vineri; Zoom în orice zi.
- **Anul:** III, 2026–2027. Grupa 1323.
- **Cuprinsul** stabilit de ea: `cuprins.md`. Ce mai e de făcut: `progress.md`.

**Timpul** pe care îl ia licența (ore pe săptămână, când lucrez) se planifică în celălalt repo, `~/infinite-time` (sistemul meu de timp, după Cal Newport). Aici stă doar conținutul lucrării.

## Reguli de bază

1. **Cerința oficială înainte de toate.** Orice propunere pornește de la ce a cerut coordonatoarea (`coordonator/`) și de la regulile facultății (`facultate/`). Citează regula, apoi propune doar ce lasă ea deschis, și spune asta.
2. **Nicio sursă inventată.** Fiecare citare din text trimite la o fișă din `cercetare/fise/`, făcută după ce sursa a fost deschisă și citită (PDF, Google Scholar, site-ul revistei). Dacă un detaliu nu e verificat (an, editură, pagină), scrie „de verificat" și întreabă-mă. Nu completa din memorie.
3. **Parafrazează, nu copia.** Textul din capitole e scris cu cuvinte noi, cu sursa citată. Citatele exacte sunt scurte, între ghilimele, cu pagina. Niciun paragraf preluat dintr-o carte sau un articol.
4. **Se vede cine a scris ce.** Claude scrie ciorna, eu o rescriu. Fiecare commit spune clar: „Claude: ciornă 1.1" sau „Eu: am rescris 1.1". La final pot arăta oricând cum s-a născut textul.
5. **Forma și citarea după ghid** (`facultate/reguli.md`): autor-dată (Harvard), fără note de subsol pentru citări. **Stil impersonal** (cerut de coordonatoare): „s-a analizat", nu „am analizat". Română cu diacritice.
6. **Interviu în runde mici.** Întrebări numerotate, la care pot răspunde de pe telefon. Doar ce schimbă lucrarea.
7. **Propunere vs. decizie.** Doar ce am spus eu e decizie. Sugestiile lui Claude se marchează **Propunere** până confirm.
8. **Limba.** Răspunde în limba în care scriu. Fișierele din repo sunt în română (lucrarea e în română).
9. **Datele.** Fusul orar Europe/Bucharest. Scrie data exactă („joi 10 dec"), niciodată „săptămâna asta". Verifică data reală.
10. **Contradicții (C1, C2, …).** Când ceva nou (mesajul meu, un mail al coordonatoarei, o regulă din ghid) contrazice ce scrie în fișiere, primește următorul număr în tabelul „Contradicții" din `decisions.md` și apare în chat pe rândul lui: „**C3 e o contradicție:** … **Întrebare:** …?". Rămâne deschisă până răspund. Nu se suprascrie nimic în tăcere.
11. **Fapte deschise.** Orice lucru necunoscut (un termen, o regulă de formatare) stă într-un singur loc: tabelul „Fapte deschise" din `decisions.md`. Întreabă-mă când contează.
12. **Sarcini pentru mine: doar cu sursă.** Claude îmi dă o sarcină doar dacă vine de la coordonatoare (citează mailul sau Zoom-ul) sau de la mine (citează ce am zis). Fiecare sarcină are patru rânduri: **Ce** (exact) · **Cum** (pașii, fișierul) · **Până când** (doar un termen dat de ea sau de mine; altfel „fără termen”) · **De unde vine**. O regulă din acest fișier care nu spune „când” nu devine „acum”. Tot restul e **Propunere**.

## Cum lucrăm la un subcapitol

1. **Sursele întâi.** Claude caută și citește (cartea dată de coordonatoare, Google Scholar, articole), face o fișă pe sursă în `cercetare/fise/` și o adaugă în `bibliografie.md`.
2. **Planul subcapitolului.** 4–6 idei în ordine, fiecare cu sursa ei. Eu îl aprob sau îl schimb.
3. **Ciorna.** Claude o scrie în `capitole/`, cu citările la locul lor.
4. **Eu rescriu, când hotărăsc eu.** Direct în fișier sau îi spun lui Claude ce să schimbe.
5. **Verificarea.** Claude verifică subcapitolul față de ghid (citări, stil, lungime) și față de cuprins.
6. **Coordonatoarea.** Când un capitol e gata, se face Word-ul și i-l trimit eu.

## Niveluri de schimbare

- **MARE** = `CLAUDE.md`, cuprinsul, ipotezele și metodologia cercetării, tabelul „Decis" → îmi arăți planul întâi și aștepți OK-ul meu.
- **MIC** = ciorne în `capitole/`, fișe, bibliografie, `progress.md`, notițe → faci și salvezi.
- **Mereu permis:** un rând nou în Propuneri sau în Contradicții.
- Dacă nu ești sigur, e MARE.

## Salvarea (git e treaba lui Claude, niciodată a mea)

- **La începutul sesiunii:** dacă au rămas schimbări nesalvate, le salvezi și îmi spui într-un rând. Apoi pull. Un început curat nu primește raport.
- **După fiecare schimbare care contează:** commit, cu un mesaj pe care îl înțelege oricine.
- **La final sau când mă opresc:** commit și push, apoi îmi spui într-un rând.
- Nu-mi cer niciodată să scriu o comandă git. Nu termini o tură cu schimbări nesalvate.
- Fără pull request-uri. Totul direct pe `main`.
- Dacă pull sau push nu merge, spune-mi într-un rând și păstrează commit-urile local.
- **Cărțile întregi în PDF** (`surse/pdf/`) nu urcă pe GitHub (`.gitignore`): sunt mari și au drepturi de autor. Urcă doar fișele.

## Harta repo-ului

| Unde | Ce |
|---|---|
| `README.md` | O pagină: tema, coordonatoarea, termenele, unde e fiecare lucru |
| `cuprins.md` | Cuprinsul stabilit de coordonatoare + starea fiecărui subcapitol |
| `progress.md` | Unde suntem, ce urmează, răspunsurile mele runda cu runda (doar se adaugă) |
| `decisions.md` | Decis · Propuneri · Contradicții · Fapte deschise |
| `coordonator/` | Tot ce a spus coordonatoarea: mailuri, Zoom, chat. Cuvintele ei, plus ce am hotărât |
| `facultate/` | Ghidul de bune practici, lista de teme, alte documente oficiale + `reguli.md` (regulile scoase din ele) |
| `cercetare/fise/` | O fișă pe sursă: date bibliografice verificate, ce spune, citate scurte cu pagina, unde o folosim |
| `bibliografie.md` | Lista surselor folosite, în stilul cerut |
| `capitole/` | Textul lucrării, un fișier pe capitol |
| `studiu/` | Partea practică: chestionar, date, analize (capitolele II și III) |
| `surse/pdf/` | Cărțile și articolele în PDF (doar local, nu pe GitHub) |
