# Plattorna

Plattorna is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://plattorna.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/plattorna

> Jordens krafter formar landskapet. Titta på bilden och tryck på det som stämmer – plattgränser, vulkaner, jordbävningar, vittring, erosion och avlagring. Geografi åk 4–6.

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

## About this app

Jordens krafter formar landskapet. Titta på bilden och tryck på det som stämmer – plattgränser, vulkaner, jordbävningar, vittring, erosion och avlagring. Geografi åk 4–6.

![Plattorna](public/kort.png)

**Spela:** https://plattorna.skolappar.org · **På Skolappar:** [skolappar.org/app/plattorna](https://www.skolappar.org/app/plattorna) · öppen källkod (MIT)

## Om appen

Plattorna tränar jordens endogena och exogena processer. En scen ritas upp och eleven trycker på det av tre kort som stämmer. Frågan står skriven och läses också upp.

Tre nivåer, fem uppgifter i varje:
• Nivå 1 – Jordens inre krafter (endogena): vad som händer vid en plattgräns när plattorna krockar (bergskedja), glider isär (magma stiger upp, vulkan), glider förbi varandra (jordbävning) eller när en havsplatta böjs ned under en kontinent (djuphavsgrav).
• Nivå 2 – Krafter som nöter ned (exogena): frostvittring, floderosion, vinderosion, glaciärerosion och växtrotens vittring.
• Nivå 3 – Vad krafterna lämnar efter sig: avlagring (floddelta, sanddyn, morän), rundslipade stenar och glaciärdalar.

Ett rätt svar ger en stjärna om det kom på första försöket; ett fel kostar ingen stjärna. Efter ett fel kommer en uppmaning att titta igen, efter två försök pulserar rätt kort. All text finns också skriven, så appen fungerar med ljudet avstängt.

Appen lär: att känna igen och namnge de krafter som bygger upp och nöter ned landskapet, och att skilja på vad som händer inne i jorden och på ytan.

## Läroplanen

Plattorna följer Lgr22 och tränar det här centrala innehållet:

- **Geografi, åk 4–6 – Geografiska förhållanden, mönster och processer:** Introduktion till jordens endogena och exogena processer, samt hur dessa formar och förändrar landskapet. (GE.4-6.1.1)

## Om Skolappar

Plattorna är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Plattorna körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.cjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
