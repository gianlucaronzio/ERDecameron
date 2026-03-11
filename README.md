# 📜 La Novella Perduta — Escape Room Boccaccio

> *Un'escape room interattiva ambientata nel Monastero di San Lorenzo, Firenze, Anno Domini 1353.*

---

## 🎮 Demo live

Dopo aver abilitato GitHub Pages (vedi sotto), il gioco sarà disponibile su:

```
https://TUO-USERNAME.github.io/NOME-REPO/
```

---

## 📖 Di cosa si tratta

Sei un **filologo**. Hai scoperto che esiste una novella inedita di Giovanni Boccaccio — la
centounesima — nascosta nel Monastero di San Lorenzo. La **Confraternita del Codice Sigillato**
la custodisce da secoli e non vuole che venga alla luce.

Per trovare il manoscritto devi attraversare **7 stanze del monastero**, rispondere a
**35 domande** sul Decameron e sopravvivere con sole **2 vite** 🕯️🕯️.

### 🏰 Le 7 Stanze

| # | Stanza | Tema delle domande |
|---|--------|--------------------|
| 🚪 | Il Portone d'Ingresso | Struttura del Decameron |
| ✍️ | Lo Scriptorium | Ser Ciappelletto · Andreuccio da Perugia |
| 📚 | La Biblioteca *(⚠️ libri avvelenati)* | Landolfo Rufolo |
| ⛪ | La Cappella Oscura | Lisabetta da Messina |
| 🍗 | Il Refettorio | Chichibio · Nastagio degli Onesti |
| 🌿 | Il Giardino del Chiostro | Nastagio degli Onesti · Federigo degli Alberighi |
| 🏰 | La Torre dei Segreti | Federigo degli Alberighi · Temi chiave |

### ⚙️ Meccaniche

- **Mappa navigabile** — le stanze si sbloccano in sequenza
- **Inventario** — ogni stanza consegna un oggetto collezionabile
- **Schermata di transizione** tra stanza e stanza con l'oggetto trovato
- **2 vite globali** — una vita persa per ogni risposta sbagliata
- **Atmosfera unica** per ogni stanza: colori, testi narrativi e ambientazioni diverse
- **Rivelazione finale** del manoscritto con l'autografo segreto di Boccaccio

---

## 🚀 Pubblicare su GitHub Pages — guida completa

### Prerequisiti

- Un account [GitHub](https://github.com)
- [Git](https://git-scm.com/) installato sul tuo computer

---

### Passo 1 — Crea il repository su GitHub

1. Vai su [github.com/new](https://github.com/new)
2. Scegli un nome, es. **`boccaccio-escape-room`**
3. Lascia il repository **pubblico**
4. **Non** spuntare "Add a README file"
5. Clicca **Create repository**

---

### Passo 2 — Carica i file

Apri il terminale nella cartella dove hai scaricato i file e lancia:

```bash
git init
git add index.html README.md
git commit -m "feat: La Novella Perduta — escape room Boccaccio"
git branch -M main
git remote add origin https://github.com/TUO-USERNAME/boccaccio-escape-room.git
git push -u origin main
```

> Sostituisci `TUO-USERNAME` con il tuo username GitHub e
> `boccaccio-escape-room` con il nome che hai scelto.

---

### Passo 3 — Abilita GitHub Pages

1. Vai nel tuo repository su GitHub
2. Clicca su **Settings** (icona ingranaggio) in alto
3. Nel menu laterale sinistro clicca **Pages**
4. Sotto *"Branch"* seleziona **`main`** e cartella **`/ (root)`**
5. Clicca **Save**

Dopo circa 1 minuto il gioco sarà live su:
```
https://TUO-USERNAME.github.io/boccaccio-escape-room/
```

GitHub mostrerà il link direttamente nella sezione Pages.

---

### Aggiornare il gioco in futuro

Ogni volta che modifichi `index.html`:

```bash
git add index.html
git commit -m "update: descrizione della modifica"
git push
```

GitHub Pages si aggiornerà automaticamente entro pochi secondi.

---

## 📂 Struttura del progetto

```
boccaccio-escape-room/
├── index.html   ← l'intero gioco (HTML + CSS + JS, zero dipendenze)
└── README.md    ← questo file
```

Il gioco è un **singolo file HTML autocontenuto**:
- Zero dipendenze npm · zero build step
- Funziona aprendo `index.html` direttamente nel browser
- Compatibile con GitHub Pages, Netlify, Vercel e qualsiasi hosting statico

---

## 📚 Argomenti trattati

- **Ser Ciappelletto** — Dec. I, 1 · ironia religiosa, confessione fraudolenta
- **Andreuccio da Perugia** — Dec. II, 5 · Fortuna, tre disavventure a Napoli
- **Landolfo Rufolo** — Dec. II, 4 · fortuna cieca, il corsaro e la botte
- **Lisabetta da Messina** — Dec. IV, 5 · amore tragico, il vaso di basilico
- **Chichibio** — Dec. VI, 4 · l'ingegno che salva, il motto pronto
- **Nastagio degli Onesti** — Dec. V, 8 · la visione nella pineta di Classe
- **Federigo degli Alberighi** — Dec. V, 9 · la liberalità, il falcone
- **Struttura del Decameron** — cornice, brigata, giornate, temi, narratori

---

## ✏️ Personalizzare il gioco

Tutto il contenuto è in `index.html`. Per modificare domande o stanze:

**Aggiungere una domanda** — trova l'array `const Q=[...]` e aggiungi:
```js
{q:"La tua domanda?", opts:["A","B","C","D"], c:0, e:"Spiegazione della risposta corretta."}
```
*(campo `c` = indice della risposta corretta, da 0 a 3)*

**Modificare una stanza** — trova l'array `const ROOMS=[...]`
e modifica i campi `ambiance`, `flavorText` o `lock` della stanza che ti interessa.

---

## 📄 Licenza

MIT — libero di usare, modificare e distribuire con attribuzione.

---

*«Ogni novella è uno specchio dove non si riflette il mondo, ma chi lo guarda.»*
*— Giovanni Boccaccio, Certaldo 1375*
