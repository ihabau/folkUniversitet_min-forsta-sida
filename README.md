# Min första sida — Vecka 35

**Kurs:** Grunderna i HTML & Semantisk Webbutveckling · Vecka 35
**Skola:** Folkuniversitetet
**Workshop/guide:** https://regal-choux-578278.netlify.app/

## Beskrivning

Det här är mitt första projekt på webbutvecklingsutbildningen. Workshopen går
ut på att sätta upp arbetsytan i VS Code, bygga ett komplett HTML-skelett för
hand och lära sig skriva semantisk kod — utan CSS, fokus ligger helt på
struktur och betydelse.

Tema för sidan: workshopens kontrollfrågor besvarade direkt på sidan
(checkpoint-svar, tre taggar med motiveringar och trestegsmetoden).

Semantisk HTML innebär att man väljer taggar efter vad innehållet *betyder* —
t.ex. `header` för sidhuvud, `main` för huvudinnehåll och `footer` för sidfot —
så att strukturen blir tydlig för både människor och verktyg (skärmläsare,
sökmotorer), istället för att bara använda `div` som säger ingenting om
betydelsen.

## Mål

När projektet är klart ska jag kunna:

1. Öppna och strukturera ett projekt i VS Code.
2. Skriva ett komplett och giltigt HTML-skelett för hand.
3. Förstå och förklara vad semantisk HTML är och varför det används.
4. Använda trestegsmetoden för att välja taggar istället för att gissa `div`.

**Trestegsmetoden:**

1. Vad *är* innehållet? (sidhuvud? huvudinnehåll? rubrik? länk?)
2. Vilken tagg matchar betydelsen? (`header`, `main`, `footer`, ...)
3. Tänker jag "bara en låda"? Stanna — gissa inte `div`, gå tillbaka till steg 1.

## Filstruktur

```
min-forsta-sida/
├── index.html   # Själva sidan
└── README.md    # Det här dokumentet
```

## Så här kör du projektet

1. Öppna mappen i VS Code (**File → Open Folder…** → `min-forsta-sida`).
2. Högerklicka på `index.html` → **Reveal in Explorer/Finder** (eller dra
   filen till Chrome/Edge) och dubbelklicka.
3. Arbetsflöde: skriv i VS Code → spara (`Ctrl+S` / `Cmd+S`) → ladda om i
   webbläsaren (`Ctrl+R` / `Cmd+R`). Webbläsaren visar det som finns på
   disk — inte det du glömt spara.

## Krav på koden

- Komplett skelett: `DOCTYPE`, `html`, `head` (med meta + `title`), `body`.
- Minst tre semantiska sektioner: `header`, `main`, `footer` (`section`
  inuti `main` räknas).
- Minst: `h1`, `h2`, `p` och `a`.
- Ingen CSS — fokus på giltig struktur och taggar jag kan förklara.

## Länkar

- Workshop/guide (interaktiv): https://regal-choux-578278.netlify.app/
- VS Code: https://code.visualstudio.com/ (webbversion: https://vscode.dev)

## Klart-check

- [x] Jag har en egen mapp + `index.html` som öppnas i webbläsaren.
- [x] Skelettet är komplett: DOCTYPE, html, head (meta + title), body.
- [x] Jag har minst tre semantiska områden (`header`, `main`, `footer` — gärna `section`).
- [x] Jag använder minst `h1`, `h2`, `p` och `a`.
- [x] Jag kan peka på tre taggar och säga **varför** (betydelse — steg 1 → 2).
- [x] Jag kan säga vad semantisk HTML är (egna ord, 1–2 meningar).
- [x] Jag kan kort beskriva trestegsmetoden när jag väljer tagg.
- [x] Jag vet varför det vore sämre att byta ut `header` mot `div`.
