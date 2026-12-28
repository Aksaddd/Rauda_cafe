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
- Catering orders: the `CATER` settings in the script (phone, notice period, hours, items without a price). Prices come from the `M` list
- Background video: `garden` (wide screens) and `garden-tall` (phones), each as a small AV1 file with an H.264 fallback

## Confirm before launch

- License for the background recording, which carries a third-party watermark
- The café's approval to use its Instagram clips and photos
- Names and prices of items that are not on the printed menu
- Catering: minimum notice, delivery area, and that the café's number receives text messages

## Catering orders

With `CATER.endpoint` empty, the finished order opens as a text message to the café, and can also be copied. Set `endpoint` to a form or order service address to have orders sent there as JSON instead.

## Keeping hosting costs low

- Browsers keep photos and videos for 30 days (set in `vercel.json`). When you replace a photo or video, give it a new file name so returning visitors see it
- Clips and photos load only as visitors reach them
- Visitors who ask their device for less motion or data get still photos, with no background film download
- Each photo has a small version (`-s`) for the page and a large one (`-l`) for sharp screens and the photo viewer; add both
- Keep any new background video under 2 MB
