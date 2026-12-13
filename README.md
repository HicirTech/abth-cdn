# ABTH CDN

Chart pictures and note counts for [A Better Taiko Hiroba](https://github.com/HicirTech/A-Better-Taiko-Hiroba), drawn ahead of time from the charts of [ESE](https://ese.tjadataba.se/ESE/ESE), and the chart constants of [FumenDB](https://fumen-database.com/) for the charts OurTaiko's V1 rating data lacks, published on GitHub Pages at <https://hicirtech.github.io/abth-cdn/>. The app reads the pictures as its default chart source, so a song's charts show even while ESE is slow to answer, and the constants to rate the charts OurTaiko has yet to publish.

## What it holds

- `charts/<song>/<difficulty>.webp`: each chart as the app draws it with TJA Renderer, every branch stacked, kept as a near-lossless WebP. `<song>` is the song's number on Donder Hiroba, and `<difficulty>` one of `easy`, `normal`, `hard`, `oni` and `ura`.
- `densities/<song>.json`: each chart's notes per second, in the shape the app keeps them.
- `ourtaiko-v1-supplement.json`: FumenDB's constants and measurements of the Oni and Ura charts that OurTaiko's V1 data lacks, in that data's shape, which the app fills it in with.
- `manifest.json`: ESE's commit the charts were drawn from, when, how many, and any drawing left out.

No chart file is kept here, and none is published: the build reads ESE's charts, draws and counts them, and deletes its copy.

## How it is built

[`.github/workflows/build.yml`](.github/workflows/build.yml) runs every three hours. It asks ESE whether its `master` branch moved, then runs the app's [`gui/scripts/abth-cdn/v1-supplement.ts`](https://github.com/HicirTech/A-Better-Taiko-Hiroba/blob/main/gui/scripts/abth-cdn/v1-supplement.ts), which reads OurTaiko's V1 data and, once a day, FumenDB's difficulty table, then the page of each chart OurTaiko lacks that is new, changed or a month old, one request every five seconds. When ESE moved or those charts changed, it clones ESE without the audio ESE keeps in Git LFS, reads OurTaiko's map of songs to charts (`cdn.ourtaiko.org`), runs the app's own [`gui/scripts/abth-cdn/build.ts`](https://github.com/HicirTech/A-Better-Taiko-Hiroba/blob/main/gui/scripts/abth-cdn/build.ts), deletes the clone and publishes the site. It commits `manifest.json` and `ourtaiko-v1-supplement.json`. Run it by hand from the Actions tab: `force` draws everything again, and `app_ref` names another branch of the app to draw with.

## Credits

The charts are ESE's, by the TJADB community; each picture names it. The drawings are made with [TJA Renderer](https://github.com/jack9966qk/TJARenderer) (MIT), as enhanced by HicirTech. OurTaiko's map ties Donder Hiroba's songs to ESE's files. The constants and measurements in `ourtaiko-v1-supplement.json` are those of [太鼓の達人 譜面とかデータベース](https://fumen-database.com/) (FumenDB), published here by its operator's leave.
