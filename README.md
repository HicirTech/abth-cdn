# ABTH CDN

Chart pictures and note counts for [A Better Taiko Hiroba](https://github.com/HicirTech/A-Better-Taiko-Hiroba), drawn ahead of time from the charts of [ESE](https://ese.tjadataba.se/ESE/ESE), and the chart constants of [FumenDB](https://fumen-database.com/) for the charts OurTaiko's V1 rating data lacks, published on GitHub Pages at <https://hicirtech.github.io/abth-cdn/>. The app reads the pictures as its default chart source, so a song's charts show even while ESE is slow to answer, and the constants to rate the charts OurTaiko has yet to publish.

## What it holds

- `charts/<song>/<difficulty>.webp`: each chart as the app draws it with TJA Renderer, every branch stacked, kept as a near-lossless WebP. `<song>` is the song's number on Donder Hiroba, and `<difficulty>` one of `easy`, `normal`, `hard`, `oni` and `ura`.
- `densities/<song>.json`: each chart's notes per second, in the shape the app keeps them.
- `ourtaiko-v1-supplement.json`: FumenDB's constants and measurements of the Oni and Ura charts that OurTaiko's V1 data lacks, in that data's shape, which the app fills it in with.
- `manifest.json`: ESE's commit the charts were drawn from, when, how many, the SHA-256 of the song list's files it was built from, any chart left undrawn, and where each borrowed picture came from.

Beside the site, this repository keeps the song list, read at <https://raw.githubusercontent.com/HicirTech/abth-cdn/main/songs/songs.json>:

- `songs/songs.json`: every numbered song of the game: its title, names in other languages, artists, genres and tempo, each chart's star level, max combo, length and whether it branches, whether the song has left the game, and which source gave each fact; for a chart ESE lacks, the address its picture is borrowed from.
- `songs/ese-charts.json`: ESE's file for each song: OurTaiko's map, and the files it lacks that have a song's title, star levels and known max combos.
- `songs/pictures/` and `songs/pictures.json`: the pictures borrowed from wikiwiki and taiko.wiki for charts ESE lacks, and where each came from. Each is read once, and goes when ESE has the chart; a two-player chart never stands in for a single-player one.
- `songs/report.json`: how each source answered last, the official titles tied to no song number, the songs whose ESE file is in doubt, and where the sources disagree.
- `songs/sources/`: what each source last gave, so that one that fails loses nothing.

No chart file is kept here, and none is published: the build reads ESE's charts, draws and counts them, and deletes its copy.

## How it is built

[`.github/workflows/build.yml`](.github/workflows/build.yml) runs every three hours. It looks whether ESE's `master` branch, `songs/ese-charts.json` or `songs/pictures.json` moved, then runs the app's [`gui/scripts/abth-cdn/v1-supplement.ts`](https://github.com/HicirTech/A-Better-Taiko-Hiroba/blob/main/gui/scripts/abth-cdn/v1-supplement.ts), which reads OurTaiko's V1 data and, once a day, FumenDB's difficulty table, then the page of each chart OurTaiko lacks that is new, changed or a month old, one request every five seconds. When any of these changed, it clones ESE without the audio ESE keeps in Git LFS, runs the app's own [`gui/scripts/abth-cdn/build.ts`](https://github.com/HicirTech/A-Better-Taiko-Hiroba/blob/main/gui/scripts/abth-cdn/build.ts), deletes the clone and publishes the site. It commits `manifest.json` and `ourtaiko-v1-supplement.json`. Run it by hand from the Actions tab: `force` draws everything again, and `app_ref` names another branch of the app to draw with.

[`.github/workflows/songs.yml`](.github/workflows/songs.yml) runs once a day, whether or not ESE answers. It runs the app's [`gui/scripts/abth-cdn/song-list.ts`](https://github.com/HicirTech/A-Better-Taiko-Hiroba/blob/main/gui/scripts/abth-cdn/song-list.ts), which reads each source but wikiwiki once a day, one request at a time with a long gap and as its `robots.txt` allows, stops at a refusal or a robot check, and commits the list merged from them. wikiwiki, which does not answer a runner, is read by hand, by its operators' leave: `bun gui/scripts/abth-cdn/song-list.ts --dir <this repository>/songs --wikiwiki`, in a checkout of the app, opens a browser window that names this project and loads no advertisement, and reads only the pages where the official list has gained or lost a song. `songs/report.json` says when that is worth doing.

## Credits

The song list is merged from [太鼓の達人 譜面とかWiki](https://wikiwiki.jp/taiko-fumen/) (song numbers and titles), the [official song list](https://taiko.namco-ch.net/taiko/en/songlist/) (star levels and genres), [OurTaiko](https://github.com/OurTaiko/OurTaikoWiki) (the China version's names), ESE (tempos and notes) and [taiko.wiki](https://taiko.wiki/) (names in other languages and artists).

The charts are ESE's, by the TJADB community; each picture names it. The drawings are made with [TJA Renderer](https://github.com/jack9966qk/TJARenderer) (MIT), as enhanced by HicirTech. The pictures of charts ESE lacks are borrowed from 太鼓の達人 譜面とかWiki and taiko.wiki until ESE has them; `songs/pictures.json` names each. OurTaiko's map ties most of Donder Hiroba's songs to ESE's files. The constants and measurements in `ourtaiko-v1-supplement.json` are those of [太鼓の達人 譜面とかデータベース](https://fumen-database.com/) (FumenDB), published here by its operator's leave.
