# Traitstack

Turn a ZIP of PNG layers into a full NFT collection. Traitstack reads your folders as trait layers, stacks them in the order you set, and renders every token at the resolution you drew it. Each token is unique and comes with its own metadata file.

It is one HTML file with no dependencies and no build step. Everything runs in the browser, so the art never leaves the device.

## Run it

Open `index.html` in a current browser, or host the file on any static host. Chrome, Edge, Firefox and Safari 16.4 or later all work. Chrome and Edge also get **Save to a folder**, which writes files straight to disk and suits very large collections.

## How to pack a ZIP

```
my-collection.zip
├── 1 Background/
├── 2 Body Alien/        one body per token:
├── 2 Body Human/        these two merge
├── 5 Eyes/
│   ├── round.png
│   └── laser#2.png      weight 2
├── 8 Hair (no hats)/    never used with Hats
├── 8 Hair (hats yes)/
└── 9 Hats/
```

| Convention | What Traitstack does |
|---|---|
| One folder per layer | Each folder becomes a layer. Empty folders are kept as empty layers. |
| Number at the start of a folder name (`5Eyes`, `05_Eyes`, `5 Eyes`) | Sets the stacking order. The lowest number sits at the back. |
| Folders that differ only in brackets (`Hair (no hats)`, `Hair (hats yes)`) | One layer with two groups. A token gets one trait from the layer. |
| A group called `no <layer>` | Adds a rule that keeps the group away from that layer. |
| `Body Alien` and `Body Human` at the same level | One body layer with groups, written to metadata as `Body type`. |
| Sub-folders inside a layer folder | Groups of that layer. |
| `name#5.png` | Weight 5. The trait shows up five times as often as a trait with weight 1. |
| Loose files such as `hair_mohawk.png` | Sorted by the first word. Anything unmatched waits in **Unsorted**. |
| `traitstack.json` in the ZIP, or dropped with it | Loads rules, weights, layer percentages and trait names. See below. |

Export every PNG at the same canvas size with a transparent background so the layers line up.

## Settings file

Rules, weights and percentages are lost when you close the page unless you save them. Press **Save settings** under Rules to write `traitstack.json`, then put that file next to your folders (or inside the ZIP). It loads automatically whenever you drop the art. You can also drop `traitstack.json` on its own to apply it to art that is already loaded.

```json
{
  "traitstack": 1,
  "layersBackToFront": [
    { "name": "Hats", "percentOfTokens": 30, "traits": [ { "name": "Angel", "weight": 0 } ] }
  ],
  "rules": [
    { "never": "Hats / Mushroom", "with": "Facial hair (over mouth) / Santa beard" },
    { "when": "Hats / Angel", "hide": "Mouth" }
  ]
}
```

- A rule side is `Layer`, `Layer / Trait` or `Layer / group Name`. Rules from the file are added to the ones found from folder names.
- `never` / `with` keeps two traits off the same token. `when` / `hide` leaves the hidden trait out whenever the first one is there, so a hat that covers the mouth does not list a mouth nobody can see.
- Anything the file mentions that is not in the art is skipped and listed under the Layers heading, so a typo does not break the import.
- The `collection.json` from an export has the same format, so it works too.
- `name`, `tokens` and `seed` at the top level fill in the collection form, so a ZIP can open ready to generate the same set every time.

## In the app

- **Layers**: restack by dragging or with the arrows, rename layers and traits, set how often each layer appears, and give traits weights. The share of tokens each trait will get is shown next to its weight.
- **Rules**: *never with* keeps two layers, groups or single traits apart. *Hides* drops the covered trait from the token when the covering one is there. Hides rules run first, in the order listed.
- **Preview**: click any trait to see it stacked, or shuffle.
- **Collection**: name, size, image width, seed. The same art, order and seed always give the same collection.
- **Every trait gets used**: when the collection is large enough, each trait appears at least once. The summary line says so, or says how many are left out when the collection is too small.

## What you download

```
my-collection.zip
├── images/1.png … 100.png
├── metadata/1.json … 100.json
├── metadata/_metadata.json
├── rarity.csv
└── collection.json
```

- Images are composited at the source resolution and saved as lossless PNG. Pixels that no layer blends are identical to the source files, and the gamma or profile tags in the source PNGs are copied into every token.
- Metadata follows the OpenSea standard: `name`, `description`, `image`, `attributes`.
- After uploading the images folder to IPFS, paste its link into **Image link prefix** and use **Metadata only** to rebuild the JSON without re-rendering.
- Exports over about 1.5 GB are split into numbered ZIPs.

## Positioning

- **For**: artists and small teams who have layered PNG art and want a finished collection without setting up a code engine.
- **Promise**: drop the ZIP you already have and download a full collection.
- **Why this one**: it reads the folder naming artists already use, keeps output identical to the source art, shows rarity as plain percentages before generating, and never uploads the art.
