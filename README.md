# DreamKit Effects Library

Live demos of every DreamKit page effect: 45 effects that play on the page while someone reads, each one firing at a marked line in the story.

Built by Presley Designs for DreamKit.

## What's here

```
index.html                 Gallery: browse by genre, tap an effect to open its demo
effects/<name>/index.html  One self-contained demo per effect (HTML, CSS, JS, no build step)
```

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

then visit http://localhost:8000. Each effect also has a direct link, e.g. `index.html#shatter`.

## Effects

| Genre | Effects |
| --- | --- |
| Horror | Knife slash (`rip`), Blood drip (`bleed`), Claw scratches (`claws`), Possessed text (`possessed`), Lights out (`lightsout`), Bloody handprint (`handprint`), Eyes in the dark (`eyes`) |
| Romance | Petal dissolve (`romance`), Lipstick kiss (`kiss`), Rain on glass (`rain`), Letter fold (`letterfold`), Fade to gold (`gold`), Ink tears (`tears`) |
| Fantasy | Dragon fire (`dragonfire`), Spell burn (`spell`), Map unfold (`map`), Portal (`portal`), Frost (`frost`) |
| Sci-fi | Glitch (`glitch`), Hologram (`hologram`), Warp jump (`warp`), System alert (`alert`), Decrypt (`decrypt`) |
| Thriller | Redacted (`redacted`), Clue highlight (`clue`), Phone buzz (`buzz`), Bullet holes (`bullets`), Typewriter (`typewriter`) |
| Action | Shatter (`shatter`), Explosion (`explosion`), Impact frame (`impact`), Car crash (`crash`) |
| Drama | Water damage (`water`), Memory fade (`memory`), Crumple (`crumple`), Burned photo (`photo`) |
| Comedy | Record scratch (`scratch`), Spit take (`spit`), Text pratfall (`pratfall`), Stamp (`stamp`) |
| Any genre | Heartbeat (`heartbeat`), Screen shake (`shake`), Weather (`weather`), Chapter transitions (`chapter`), Reader choice (`choice`) |

Folder names are in brackets.

## How the demos work

- Each demo is a scrollable story page with a marked line. The effect fires when that line scrolls into view (IntersectionObserver, bottom 35% of the view excluded).
- Sound is made in the browser with Web Audio and is off until the reader turns it on.
- Reduced-motion settings skip straight to each effect's end state.
- Timing, marker attributes and engine rules for every effect are in the DreamKit Effects Logic Table doc.
