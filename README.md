# America Nigeria Music Challenge

A five-level music guessing game for America-Nigeria Music Group, by Koral Image LLC. Players listen to distorted audio clips and guess the artist and song title.

Web address: https://challenge.koralimage.com/

## Files

- `index.html`: the complete game, including styles and JavaScript.
- `audio/level1.mp3` through `audio/level5.mp3`: the five audio clips.
- `preview.png`: 1200 × 630 social sharing image.
- `CNAME` and `.nojekyll`: GitHub Pages configuration.

## Run locally

No build step or dependencies are required.

```sh
python3 -m http.server 8000
```

Open http://localhost:8000/.

## Hosting and Facebook Instant Games

GitHub Pages serves the root of the `main` branch. All game asset paths are relative.

For a Meta Instant Games build, copy `index.html`, the `audio/` folder, and `preview.png` into a separate bundle, add the FBInstant SDK integration, and zip the bundle with `index.html` at the root. Keep the web version's `CNAME` file out of that bundle.

## Music credits

| Level | Artist | Song | Source | License |
|---|---|---|---|---|
| 1 | Bessie Smith & Louis Armstrong | St. Louis Blues (1925) | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Bessie_Smith_and_Louis_Armstrong_-_The_St._Louis_Blues_(1925).mp3) | Public domain in the US |
| 2 | Gene Austin & Billy "Uke" Carpenter | Yes Sir, That's My Baby (1925) | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Yes_sir,_that%27s_my_baby-Victor_19656-Gene_Austin_and_Billy_%22Uke%22_Carpenter.mp3) | Public domain in the US |
| 3 | Marian Anderson | Go Down, Moses (1924) | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Go_down_Moses-Victor_19370-Marian_Anderson.mp3) | Public domain in the US |
| 4 | Modext | Ko Kan Mi (2017) | [Internet Archive](https://archive.org/details/ModextKoKanMiVid) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 5 | Boss Naija | Who I Offend (2020) | [Internet Archive](https://archive.org/details/whoioffendnaijapals) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

All clips were shortened, loudness-normalized, and modified for gameplay.
