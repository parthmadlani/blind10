# Blind Top 10

**▶ Play it: [blind-top10.vercel.app](https://blind-top10.vercel.app)**

Spin, and lock each title into your top 10 before you see what comes next.

- Paste as many movies and series as you like; duplicates are removed and posters are found automatically (Wikipedia and TVmaze).
- Every spin is fair (the browser's crypto random generator) and nothing repeats within a round.
- Placements are final: no moving a title once it's locked.
- Share the result as an image or copy it as text.

Everything runs in the browser. There is no server and no sign-up: each visitor's game is saved in their own browser, so any number of people can play at the same time.

## Run it locally

Open `index.html` through any static web server, for example:

```
python3 -m http.server 8000
```

then visit http://localhost:8000.

## Deploy

Hosted on [Vercel](https://blind-top10.vercel.app). Every push to `main` goes live automatically within a few seconds.

To host your own copy, import this repository in Vercel with **Framework Preset: Other** and no build command. It's a single static `index.html`, so any static host works.
