# Brickpussel

Det klassiska skjutpusslet för låg- och mellanstadiet. Barnet trycker på brickorna intill den tomma
rutan för att skjuta dem på plats, tills siffrorna eller bilden ligger i rätt ordning. Börjar på
2×2 och går upp till 8×8.

**Spela:** https://brickpussel.skolappar.org · En del av [Skolappar](https://www.skolappar.org) – pedagogiska appar av föräldrar · öppen källkod (MIT)

![Brickpussel](public/kort.png)

Började som ett Google AI Studio-projekt och körs nu fristående.

## Vad du kan göra

- **Sju nivåer**, från Uppvärmning (2×2) till Legend (8×8). Nästa nivå låses upp när du klarar
  den du står på.
- **Välj tema**: siffror, färgspektrum eller en av 17 bilder (hund, katt, lejon, tåg, pizza …).
- **Demoläge** på startsidan: ett 3×3-pussel blandas och löser sig självt så att man ser hur
  brickorna rör sig.
- **Poäng** efter nivå, antal drag och tid, med rekord per nivå.
- Blandningen ger alltid ett lösbart pussel.
- Klickljud vid varje drag (Web Audio, inga ljudfiler).
- Nivå och rekord sparas lokalt i webbläsaren.

## Kom igång

```bash
npm install
npm run dev      # utvecklingsserver på port 3000
npm run build    # produktionsbygge till dist/
npm run preview  # förhandsgranska bygget
```

Docker-bygget använder Node 22.

## Docker

```bash
docker build -t brickpussel .
docker run --rm -p 8080:8080 brickpussel
```

Servern ligger bakom nginx med `deploy/nginx.conf`.

## Integritet

- Ingen inloggning, inga kakor, ingen analys.
- Det som sparas är upplåst nivå och rekord, i `localStorage` under `brickpussel_level` och
  `brickpussel_highscores`.
- Bilderna ligger i `public/images/` och typsnittet Fredoka i `public/fonts/` – inget hämtas
  från andra servrar.
- Vinstrutan visar ett fast grattismeddelande – appen anropar inga externa tjänster.

## Struktur

```
App.tsx                   nivåer, teman, poäng, demoläge, vinstruta
components/Board.tsx      spelplanen
components/Tile.tsx       en bricka (siffra, färg eller bildbit)
services/gameLogic.ts     blandning, lösbarhet, vinstkontroll, poäng
index.html                startskärm och typsnitt
public/images/            bilderna till bildteman
deploy/nginx.conf         nginx-konfiguration
```

## Licens

MIT – se [LICENSE](LICENSE).

## Play it

**https://brickpussel.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/f9fd1ce4-0f17-4e03-84cd-127ccf37a867

> Skjutbara brickor i en kvadrat med en ledig lucka – sortera talen i ordning. Lugnt, svårt och beroendeframkallande.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
