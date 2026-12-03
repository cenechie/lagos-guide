# Detty December Lagos

A one-page guide for visitors to Lagos over the December season. It covers concerts and festivals, restaurants, bars and nightlife, cinemas, beaches, sights and shopping. Every place has its address, a photo where a free one exists, and a Directions button that opens Google Maps.

Live site (either link works):

- GitHub Pages: https://cenechie.github.io/lagos-guide/
- Railway: https://detty-december.up.railway.app

The Railway site mirrors the GitHub Pages site, so a change pushed to this repo shows on both links within a few minutes.

## What it does

- **Event cards** with date badges, the full date range and a countdown ("in 16 days", "on now", "ended").
- **Categories:** Events, Restaurants, Rooftop restaurants, Cafés, Bars & nightlife, Cinemas, Theatre & plays, Beaches & resorts, Kids & family, Things to do, Spas & nails, Sights & culture, Shopping.
- **Search** by name, artist or street, and an **area filter** (Victoria Island, Ikoyi, Lekki, Ikeja and others).
- **Saved list.** Visitors tap ♡ Save to build a plan. It is stored in their browser only (localStorage).
- **Shareable category links**, for example `#events`, `#food` or `#bars`.
- Works on phones, and in light and dark mode.

## Running it

It is a single static page with no build step and no dependencies.

- **Locally:** open `index.html` in a browser.
- **Any static host:** upload the folder as it is. GitHub Pages, Netlify and Vercel all work.
- **GitHub Pages:** in the repo, go to Settings → Pages, choose "Deploy from a branch", pick `main` and `/ (root)`.

## Editing the listings

All events and places are in two arrays near the top of the `<script>` in `index.html`:

- `E` holds events: `n` name, `s` start date, `e` end date (optional), `v` venue, `a` address, `ar` area, `img` photo key, `d` description.
- `L` holds places: `c` category (`food`, `roof`, `cafe`, `bars`, `cinema`, `stage`, `beach`, `kids`, `fun`, `spa`, `sights`, `shop`), `n`, `a`, `ar`, `img`, `cap` (photo caption, optional), `by` (photo credit for a non-Commons photo, optional), `ig` (Instagram handle without the @, optional), `d`.

To add a photo, put a JPEG in `img/`, use its file name (without `.jpg`) as the `img` key, and add the photographer and licence to the `P` object so the credit shows on the card. Leave `img` out and the card shows a placeholder instead.

## Accuracy

Event dates come from the Lagos State December 2026 calendar (Nairametrics, 28 Nov 2026), Vanguard, Pulse and organiser pages. Sources disagree on some Flytime Fest dates. Venue addresses come from travel guides and listing sites, and some of those listings are old. Check addresses, opening hours and dates before relying on them.

## Photo credits

All photos are from [Wikimedia Commons](https://commons.wikimedia.org) and are used under their Creative Commons licences. Each card also shows its credit. Some photos show the building or area a venue is in rather than the venue itself.

| File | Photographer | Licence |
|---|---|---|
| badagry.jpg | Linason Blessing | CC BY-SA 4.0 |
| bridge.jpg | Olasunkanmiariyo | CC BY-SA 4.0 |
| eko-convention.jpg | Gbagadastudios | CC BY-SA 4.0 |
| eko-hotel.jpg | Yemi festus | CC BY-SA 4.0 |
| elegushi.jpg | S.aderogba | CC BY-SA 4.0 |
| federal.jpg | Godmyhelper | CC BY-SA 4.0 |
| freedom.jpg | ReoMartins | CC BY-SA 4.0 |
| ilubirin.jpg | Oludeleadewalephotography | CC BY-SA 4.0 |
| lcc.jpg | Ashinze | CC BY-SA 4.0 |
| nike.jpg | Jeremy Weate | CC BY 2.0 |
| palms.jpg | Tbite | CC BY-SA 3.0 |
| shrine.jpg | Comradeayobami | CC BY-SA 4.0 |
| silverbird-cinema.jpg | Yufifalato722 | CC BY-SA 4.0 |
| silverbird.jpg | Omoeko Media | CC BY-SA 4.0 |
| suya.jpg | T. Obi | CC BY 2.0 |
| tarkwa.jpg | Liesel81 | CC BY-SA 4.0 |
| tbs.jpg | Isaacayodele32 | CC BY-SA 4.0 |
| terra.jpg | Anjie o | CC BY-SA 4.0 |
| theatre.jpg | Imaginepascal | CC BY-SA 4.0 |

The photos were resized to 720px for this site. The resized copies are shared under the same licences as the originals.

`w-bar.jpg` (W Bar Lounge), `vaniti.jpg` (Vaniti Lagos), `shiro.jpg` (Shiro Lagos), `ebonylife.jpg` (EbonyLife Cinemas), `boho.jpg` (Boho Lagos), `sailors-deck.jpg` (Sailors Lounge), `filmhouse.jpg` (the Filmhouse Cinemas logo) `lalas.jpg` (the Lala’s Bistro logo), `brunch-bar.jpg` (The Brunch Bar), `dulce.jpg` (Dulce), `cafe-mesi.jpg` (Café Mesi), `bakendales.jpg` (the Bakendales logo), `cafe-verde.jpg` (Cafe Verde), `cafeteria.jpg` (Cafeteria; watermarked mariamshittu.com, credited on the card), `brun.jpg` (Brun), `eric-kayser.jpg` (Eric Kayser, Victoria Island; used on all three branches), `ambrosial.jpg` (the Ambrosial logo) and the Eko Hotel event flyers `eko-zahara.jpg`, `eko-magic.jpg`, `eko-larry-j.jpg` and `eko-brunch.jpg` (credited to Eko Hotels & Suites on the cards) were supplied by the site owner and are not from Wikimedia Commons, so the Commons licences above do not cover them.
