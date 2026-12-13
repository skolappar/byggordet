# Bygg ordet

Bygg ordet is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://byggordet.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/byggordet

> Kotten visar en bild och säger ordet: ”Solen.” I bricklådan ligger tre stavelsebrickor, och barnet drar sol och en på plats tills hela ordet sägs högt. Sex tvåstaviga ord, där en bricka hör till ett annat ord och ska lämnas kvar.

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

## Lgr22

- Svenska årskurs 1–3, Läsa och skriva: ”Gemensam och enskild läsning. Sambandet mellan ljud och bokstav. Strategier för att avkoda, förstå och tolka ord, begrepp och texter.” (SV.1-3.1.1)

## About this app

Kotten visar en bild och säger hela ordet: *Solen. Bygg ordet!* Under bilden finns två tomma
rutor och i bricklådan tre stavelsebrickor — två som hör till ordet, en som hör till ett annat.
Barnet drar (eller trycker) brickorna på plats, hör varje stavelse sägas, och när båda rutorna är
fyllda sägs hela ordet högt. Sex ord → fest där varje byggt ord kan tryckas på och höras igen.

- **Tränar:** stavelsesyntes (fonologisk medvetenhet), ljud–skrift-koppling, ordning och arbetsminne.
- **Ingen förlust:** fel bricka skakar vänligt och går tillbaka; efter två försök lyser rätt bricka.
- **Ingen text att läsa:** bilden och rösten bär uppgiften; stavelserna står på brickorna.

## Ord (10, sex slumpas per omgång)

| ord | stavelser | bild |
| --- | --- | --- |
| solen | sol + en | sol |
| katten | katt + en | katt |
| bilen | bil + en | bil |
| huset | hus + et | hus |
| fisken | fisk + en | fisk |
| bollen | boll + en | boll |
| hästen | häst + en | häst |
| musen | mus + en | mus |
| blomman | blom + man | blomma |
| stjärnan | stjär + nan | stjärna |

Distraktorn är alltid en stavelse som hör till ett annat ord i listan, aldrig "en"/"an" i fel
ord (den kan alltså vara rätt ljud men fel ord — det är meningen att barnet ska lyssna på helheten).

## Filer

- `index.html`, `app.js` (allt i canvas), `kotten.js` (figuren), `ljud/` (röst från Shipholm:
  `roster.txt` → `rost.py` → `lines.js` + `rosten.js` + mp3), `sw.js`, `manifest.webmanifest`,
  `icon-180.png`, `icon-512.png`, `delningsbild.png`, `larare.html`.

## Publicering

    bash verktyg/publicera.sh byggordet
    bash verktyg/publicera.sh spel hubben

Live: https://byggordet.shipholm.dev/

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
