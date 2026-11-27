# Aukso Barzda – Barber Shop

Statinė barberio svetainė, padaryta su HTML ir CSS (be JavaScript).

## Puslapiai

| Failas | Turinys |
|---|---|
| [index.html](index.html) | Pagrindinis puslapis: paslaugų kainoraštis (lentelė), darbo laikas |
| [apie.html](apie.html) | Apie mus: barbershopo filosofija, etiketas ir taisyklės, lokacija |
| [galerija.html](galerija.html) | Meistrų atliktų darbų galerija |
| [anketa.html](anketa.html) | Registracijos vizitui forma |

## Struktūra

```
├── index.html
├── apie.html
├── galerija.html
├── anketa.html
├── css/
│   ├── style.css     # bendras visų puslapių stilius
│   └── my_.md        # pastabos apie selektorius, inherit ir !important
└── images/           # logotipas, meistrų nuotraukos, favicon
```

## Tinklalapio schema

Visų puslapių HTML struktūra ta pati:

```
body
├── header#main-header        – logotipas ir pavadinimas
├── nav                       – meniu (ul.nav-menu)
├── div#layout-container      – 2 stulpelių turinys (flex 1 : 3)
│   ├── aside.sidebar         – šoninė juosta
│   └── main.content-area     – pagrindinis turinys
└── footer#main-footer        – poraštė
```

## Užduoties reikalavimų atitiktis

### Turinys

| # | Reikalavimas | Kur įgyvendinta |
|---|---|---|
| 1 | Bent 4 puslapiai, viena dalykinė sritis | 4 puslapiai, tema: barberio paslaugos |
| 2 | Vieningas dizainas | Visi puslapiai naudoja tą patį [css/style.css](css/style.css) ir tą pačią struktūrą |
| 3 | 2–3 stulpelių turinys, yra header, footer ir aside | `aside.sidebar` + `main.content-area` (flex), `header`, `footer` |
| 4 | Lentelės, sąrašai | Kainoraščio lentelė `index.html`, sąrašai `ul.info-list`, `ol.styled-list` |
| 5 | Bent 4 meniu punktai | Pagrindinis, Apie mus, Galerija, Registracija vizitui |
| 6 | Paveikslėlių blokas (bent 6 pav.) | `galerija.html`, 6 nuotraukos `.gallery-grid` bloke |
| 7 | Anketa-forma su įvairiais input tipais | `anketa.html`: text, email, tel, date, number, radio, checkbox, select, submit, reset |
| 8 | Be karkasų ir bibliotekų | Tik HTML ir CSS |

### CSS

| # | Reikalavimas | Pavyzdys |
|---|---|---|
| 1 | Palikuonių selektorius | `.nav-menu li a`: taikomas visiems `<a>` bet kokiame gylyje `.nav-menu` viduje |
| 1 | Klasės selektorius | `.subtitle`, `.sidebar-box`: žymimas tašku, galima naudoti daug kartų |
| 1 | ID selektorius | `#main-header`, `#layout-container`: žymimas grotelėmis, vienas elementas puslapyje, didesnis specifiškumas už klasę |
| 2 | Tinklalapio schema | Žr. skyrių [Tinklalapio schema](#tinklalapio-schema) |
| 3 | `inherit` | `.btn-submit { font-family: inherit; }`: mygtukas perima `body` šriftą. Ištrynus `inherit`, mygtukas grįžta prie sisteminio šrifto |
| 4 | `!important` | `.sidebar-box { color: #c5a059 !important; }` laimi prieš stipresnį `#layout-container .sidebar-box` (#888888). Ištrynus `!important`, tekstas tampa pilkas |

Išsamesni paaiškinimai, kaip tai pademonstruoti: [css/my_.md](css/my_.md).

## Paleidimas

Nieko diegti nereikia, tiesiog naršyklėje atidaryk `index.html`.
