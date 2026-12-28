# Rauda Café

Demo website for Rauda Café, 180-14 Hillside Ave, Jamaica, NY 11432.

One static page with no build step: `index.html` plus the photos and videos beside it.

## Run it

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. Any static host can serve the folder as it is.

## Where things are

- Menu and prices: the `M` list in the script at the bottom of `index.html`
- Photo grids (image, name, price, description): the `G` list just above it
- Grid tiles that play a clip: the `V` list
- Sizing: one rule on `html` sets the root size, which grows with the monitor; phone, tablet and sideways-phone rules are at the end of the styles
- Background video: `garden.mp4` (wide screens) and `garden-tall.mp4` (phones)

## Confirm before launch

- License for the background recording, which carries a third-party watermark
- The café's approval to use its Instagram clips and photos
- Names and prices of items that are not on the printed menu
