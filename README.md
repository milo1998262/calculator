# 🧮 Calcolatrice JS

Calcolatrice funzionale costruita con **HTML, CSS e JavaScript vanilla**.

🔗 **Live:** [tuousername.github.io/calculator](https://tuousername.github.io/calculator)

---

## ✨ Funzionalità

- Operazioni base: **addizione, sottrazione, moltiplicazione, divisione**
- Gestione **divisione per zero** con messaggio di errore
- Supporto completo **tastiera** (0-9, operatori, Enter, Esc, Backspace)
- Calcolo in **catena** (es. 3 + 4 × 2 senza premere = prima)
- Correzione floating point (es. 0.1 + 0.2 → 0.3 e non 0.30000000004)
- Feedback visivo sui tasti alla pressione (mouse e tastiera)

## ⌨️ Scorciatoie tastiera

| Tasto | Azione |
|---|---|
| `0–9`, `.` | Inserisci cifra |
| `+`, `-`, `*`, `/` | Operatori |
| `Enter` o `=` | Calcola |
| `Esc` o `Backspace` | Reset (AC) |
| `%` | Percentuale |

## 🛠 Tecnologie

| Tecnologia | Utilizzo |
|---|---|
| HTML5 | Struttura della calcolatrice |
| CSS3 | Grid layout dei tasti, design dark mode, animazioni |
| JavaScript | Logica di calcolo, gestione stato, eventi tastiera |

## 💡 Concetti JavaScript usati

- Gestione **stato** con variabili (valore corrente, precedente, operatore)
- `parseFloat` e `toPrecision` per la precisione numerica
- `addEventListener` per tastiera e click
- `dataset` per leggere i dati dai bottoni HTML
- Gestione **errori** runtime (divisione per zero)

## 🚀 Come eseguire

```bash
git clone https://github.com/TUOUSERNAME/calculator.git
open index.html
```

---

*Marco Rossi · 2025*
