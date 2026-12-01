[README.md](https://github.com/user-attachments/files/35677392/README.md)
# pami-prenova-spletna-stran
Šolski projekt – predlog prenove spletne strani podjetja Pami d.o.o. (HTML in CSS, brez JavaScripta)
# PAMI – predlog prenove spletne strani

Šolska projektna naloga: **Izdelava spletne strani s pomočjo umetne inteligence**.
Spletna stran je predlog prenove strani podjetja **Pami d.o.o. Nova Gorica**, ki že 30 let prodaja obutev v več kot 90 trgovinah po Sloveniji.

Stran je izdelana **samo s HTML in CSS**, brez JavaScripta, programskih ogrodij in že izdelanih predlog.

---

## Vsebina strani

| Razdelek | Kaj vsebuje |
|---|---|
| Glava | logotip PAMI, meni, povezava »I love my job« do zaposlitve |
| Hero | glavni naslov »Obuvamo vas že 30 let«, kratek opis in gumba |
| Pas prednosti | 30 let, lastne in svetovne znamke, 90+ trgovin, strokovni prodajalci |
| Izberite svojo trgovino | tri karte (PAMI in La Scarpa, Paprika in ARS, plesna obutev Esmeralda) s povezavami na originalne strani |
| O podjetju | osnovni podatki in številke v karticah |
| Naša zgodba | časovnica od leta 1990 do danes |
| Blagovne znamke | lastne in svetovne znamke ter tekoči trak |
| Izbor trgovin | tabela trgovin z naslovi in delovnim časom |
| Postani del naše ekipe | opis dela, pričakovanja, ponudba in prijava |
| Kontakt | naslov, telefon, e-pošta in podatki o podjetju |

## Struktura mape

```
pami/
├── index.html        – vsebina strani (HTML)
├── style.css         – oblikovanje strani (CSS)
├── README.md         – ta opis
└── images/
    ├── logo-pami.png
    ├── logo-lascarpa.png
    ├── logo-paprika-ars.png
    ├── logo-esmeralda.png
    ├── karta-pami-lascarpa.png
    ├── karta-ars-paprika.png
    ├── i-love-my-job.png
    ├── ikona-30let.svg
    ├── ikona-cevelj.svg
    ├── ikona-trgovina.svg
    └── ikona-prodajalec.svg
```

## Kako stran odpreš

Prenesi mapo in dvakrat klikni datoteko `index.html`. Stran se odpre v brskalniku.

---

## Izpolnjene zahteve naloge

### HTML

- pravilna struktura HTML5 (`<!DOCTYPE html>`, `html`, `head`, `body`)
- jezik dokumenta `lang="sl"`, kodiranje `UTF-8` in naslov `title`
- en glavni naslov `h1` in več podnaslovov `h2` in `h3`
- odstavki `p`, poudarjeno `strong` in poševno `em` besedilo
- slike `img` z opisom `alt` (logotipi in ikone)
- delujoče povezave `a` (na podstrani podjetja, `mailto:` in `tel:`, povezave znotraj strani)
- neurejeni seznami `ul` (blagovne znamke, zaposlitev)
- tabela z glavo `th` in vrsticami `tr` / `td` (izbor trgovin)
- razdelki `div` in `section`
- vodoravna črta `hr`
- komentarji v kodi `<!-- ... -->`

### CSS (ločena datoteka `style.css`)

- `background-color`, `color`, `font-family`, `font-size` (več velikosti), `font-weight`
- `text-align`, `margin`, `padding`, `border`, `width`, `max-width`
- selektor elementa (npr. `body`, `h2`, `table`), selektor razreda (npr. `.karta`, `.razdelek`) in selektor ID (npr. `#domov`, `#lokacije`, `#noga`)

### Dodatni izzivi

- zaobljeni robovi (`border-radius`) – gumbi in oznake znamk
- senčenje (`box-shadow`) – karte, hero, polja pri zaposlitvi
- učinki ob prehodu miške (`:hover`) – meni, gumbi, karte, tabela, znamke
- oblikovanje povezav (`text-decoration`)
- slika za ozadje (`background-image`) – rumeno-bele diagonalne črte
- gladki prehodi (`transition`) in animacije (`@keyframes`)

## Animacije (samo CSS)

- rumeno-bele črte v ozadju se premikajo (`crte-premik`)
- rumena podlaga naslovov se nariše od leve proti desni (`narisi`)
- tekoči trak z imeni blagovnih znamk (`tekoci`)
- utripajoč rdeč kvadratek v zgornji vrstici in krogci na časovnici
- kartica v glavnem delu se ob odprtju strani pomakne navzgor (`pridiGor`)
- v novejših brskalnikih se dogodki na časovnici pokažejo ob drsenju (`animation-timeline: view()`)

## Barve

Barve so povzete z originalnih strani podjetja:

| Barva | Koda | Uporaba |
|---|---|---|
| rumena (La Scarpa) | `#ffee00` | okvirji naslovov, črte, poudarki |
| modra (PAMI) | `#28367d` | letnice, številke, povezave |
| rdeča (Paprika) | `#e50019` | gumbi, oznake svetovnih znamk |
| črna | `#231f20` | vrstica, gumbi, tabela, noga |

---

## Postopek izdelave

1. **Pregled navodil**: prebrala sem zahteve projektne naloge (HTML, CSS, dodatni izzivi).
2. **Zbiranje vsebine**: pregledala sem strani pami.si, pami-lascarpa.si in ars-paprika.si ter zbrala podatke o zgodovini podjetja, trgovinah in znamkah.
3. **Analiza sloga**: iz posnetkov zaslona originalnih strani sem določila barve, pisavo in značilne elemente (rumeni okvirji naslovov, diagonalne črte, okrogli gumbi).
4. **Struktura HTML**: s pomočjo umetne inteligence sem izdelala osnovno strukturo in dodala vse zahtevane elemente.
5. **Oblikovanje CSS**: v ločeni datoteki `style.css` sem oblikovala stran in dodala animacije.
6. **Preizkus**: stran sem odprla v brskalniku, preverila delovanje povezav in prikaz na telefonu ter popravila napake.
7. **Objava**: stran sem naložila na GitHub in jo objavila z GitHub Pages.

## Viri

- [pami.si](https://pami.si/)
- [pami-lascarpa.si – O podjetju](https://pami-lascarpa.si/o-podjetju)
- [ars-paprika.si](https://ars-paprika.si/)
- [W3Schools](https://www.w3schools.com/)

---

*Šolski projekt. Logotipi in blagovne znamke so last podjetja Pami d.o.o. To ni uradna spletna stran podjetja.*
