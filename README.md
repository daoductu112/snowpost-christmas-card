# Snowpost

A mobile-first Christmas card journey built as a static site. The recipient opens a nested gift in the winter post office picture-book scene: a letter, a treat choice, a postage-stamp matching game, a guided Christmas star puzzle, and a final greeting card. The card supports Vietnamese and English, three relationship tones, custom text, and an optional photo.

## Pages

- `index.html` is the recipient experience. A personalized gift link opens directly to the card and its five interactive stops.
- `gift-box-explosion.html` is the nested-gift recipient experience. A slow paper-theatre animation unfolds into a pop-up winter village, then each smaller gift leads into the sweet, stamp-matching game, five-point Christmas star connection game, and final note. The star game shows numbered lights, a pulsing next step, a hint button, and a gentle correction for wrong taps. The four `assets/*_christmas.webp` pictures appear in the letter, treat choice, completed-star reveal, and final greeting. Each layer stays hidden until the previous one is complete. The storybook post-office art, featuring a pig courier, is in `storybook-post-office.jpg` and `storybook-post-office-mobile.jpg`.
- `gift-box-3d.html` is the previous 3D recipient experience. It uses an interactive GLB gift model with a separately animated lid, then fans five paper cards out above the box. Keep it available as another design option.
- `gift-box.glb` is the CC0 Christmas gift model from [Grab3D](https://grab3d.com/models/props/gift-box/). Its lid, bow, and tag are a separate model node, so the page animates the real 3D lid opening.
- `gift-box.html` is the previous paper-box experience. Keep it as a rollback option.
- `create.html` is the sender studio. Set the recipient and sender names, choose a relationship tone, language, and one of the four recipient experiences, edit the title and message at every stop, then create and copy the gift link. The original snowy village remains available in `index.html`. For photos, choose a compression level and download the compressed file. Upload it to the public GitHub repository with the studio's upload link, commit it to `main`, then copy the matching Raw URL into the photo field. This keeps the gift link short enough for messaging apps. Local photos can still be embedded directly in the gift link as a fallback, and the studio also creates text-only links.
- `card-copy.js` contains the suggested copy shared by the recipient experiences.

Each time a recipient opens a card link, the experience starts with the first layer ready and the remaining layers locked. Progress stays within that visit, so reopening or refreshing a link starts the gift over from the beginning.

## Run locally

Open `create.html` in a browser to write a card. The generated link points to the local `index.html` until the site is published. Once published, create the recipient link on the published `/create.html` page so it points to the public site.

## Publish

Publish this folder as a static site, for example with GitHub Pages. The recipient link stores its card text in the URL fragment, so the recipient opens only the card page. A photo uploaded to the public GitHub repository can be referenced by its Raw URL to keep the link short.
