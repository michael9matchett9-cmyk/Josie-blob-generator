# Josie blob generator

The Mitosis Generation Tool: a browser playground for Josie's cell-division animation. Tune the blobs, then export them or copy the settings into Framer.

## What it does

- Controls for cell count, speed, movement and colour
- Exports MP4, transparent WebM, animated GIF, PNG stills and PNG sequences
- Copies ready-to-paste Framer component code with the current settings built in

MP4 and WebM export work best in Chrome or Edge.

## Running it

It is a single static page, `index.html`, with no build step. Open it in a browser, or serve the folder:

```
npx serve .
```

p5.js and the export libraries load from the jsDelivr CDN, so it needs an internet connection.

## Deploying

Hosted on Vercel as a static site.
