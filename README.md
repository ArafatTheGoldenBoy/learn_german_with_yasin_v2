# Learn German with Yasin — v2

Seven self-contained HTML files for learning German. No installation, no build
step, no internet connection, no dependencies. Double-click a file and it runs
in the browser.

Everything — the drill engine, the full dataset, the styling — is inlined into
each file. There is nothing to `npm install` and nothing that phones home.

> **v1** ([learn_german_with_yasin](https://github.com/ArafatTheGoldenBoy/learn_german_with_yasin))
> is a React Native / Expo mobile app for user-built vocabulary lists. This is a
> different project that happens to share the name: a much larger offline
> grammar and phone-call trainer built around German verb *Rektion* (case
> government).

## The files

All seven must stay in the same folder — they link to each other.

| File | What it is |
|---|---|
| `Rektion.html` | **The app.** Start here. 18 drill modes over the full dataset. |
| `Telefon.html` | Job-application phone calls. Standalone, six views. |
| `Grammatik.html` | Grammar reference, 14 sections, formatted for printing. |
| `Lernkarten.html` | Cut-out flashcards (Ctrl+P, duplex, flip on long edge). |
| `Bericht.html` | Printable progress report. |
| `Telefon-Notfallkarte.html` | One-page emergency card to keep by the phone. |
| `Telefon-Phrasebuch.html` | All 413 phone sentences, printable, DE / EN / BN. |

`START HIER.txt` is the original German quick-start guide.

## What's in it

- 1,923 verbs with full forms and 5,769 example sentences
- 1,000 adjectives · 202 nouns · 223 Rektion verbs
- 1,011 prefix verbs derived from 215 base verbs
- 301 noun-verb collocations · 1,923 word families
- 100 in-depth profiles · 80 practice exercises with answer keys
- 18 drill modes on a 5-box Leitner schedule (1/3/7/14/30 days)
- 413 phone sentences across 11 call situations, with Bangla translations

None of it is generated. It all comes from hand-built source files.

## Interface

Three languages: German UI with optional English and Bangla glosses, toggled
per-language from the top left.

**Keyboard** — `1`–`8` switch views, number keys answer, `1`/`2`/`3` grade a card
(again / ok / confident), `/` jumps to search, `Esc` leaves a drill, `Space` or
`Enter` continues.

**Audio** — the ♪ / ▶ buttons use your operating system's German
text-to-speech voice. If nothing plays, no German voice is installed:
Windows → Settings → Time & Language → Language → add German;
macOS → System Settings → Accessibility → Spoken Content.

**Bangla text** — offline, the browser falls back to the OS Bangla font. On
Windows: Settings → Apps → Optional Features → "Bengali Supplemental Fonts".
Android, iOS and macOS already ship it.

## Progress is stored per browser

Progress lives in the **browser's** `localStorage`, not in the file. That means:

- Use the same browser every time.
- Don't move the folder after starting — some browsers key storage to the path.
- Private / incognito windows lose everything on close.
- Back up regularly: **Fortschritt → Sicherung → Export JSON**. That export is
  the only backup there is; Import restores it.

`Rektion.html` and `Telefon.html` store separately — the Rektion export does not
include your Telefon marks.

To use it on a phone, put the folder in cloud storage and open the file from the
phone's browser. Progress there is independent (different browser, different
storage).

## License

MIT — see [LICENSE](LICENSE).
