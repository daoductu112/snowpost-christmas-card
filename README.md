# Snowpost

A mobile-first Christmas card journey built as a static site. The recipient follows a snowy village map through five stops: a welcome letter, a treat choice, a tiny matching game, a new-year wish, and a final greeting card. The card supports Vietnamese and English, three relationship tones, custom text, and an optional photo.

## Pages

- `index.html` is the recipient experience. A personalized gift link opens directly to the card and its five interactive stops.
- `gift-box.html` is the new recipient experience. A 3D gift box unfolds into five layers; each next layer stays locked until the previous stop is complete.
- `create.html` is the sender studio. Set the recipient and sender names, choose a relationship tone, language, and recipient experience, edit the title and message at every stop, then create and copy the gift link. The original snowy village remains available in `index.html`. For photos, choose a compression level and download the compressed file. Upload it to the public GitHub repository with the studio's upload link, commit it to `main`, then copy the matching Raw URL into the photo field. This keeps the gift link short enough for messaging apps. Local photos can still be embedded directly in the gift link as a fallback, and the studio also creates text-only links.
- `card-copy.js` contains the suggested copy shared by both pages.

Each generated card link has its own progress key. A new card starts with only the first stop open; visited stops remain saved when the recipient reopens that same link in the same browser. Existing personalized links also get an independent key based on their content.

## Run locally

Open `create.html` in a browser to write a card. The generated link points to the local `index.html` until the site is published. Once published, create the recipient link on the published `/create.html` page so it points to the public site.

## Publish

Publish this folder as a static site, for example with GitHub Pages. The recipient link stores its card text and unique progress ID in the URL fragment, so the recipient opens only the card page. A photo uploaded to the public GitHub repository can be referenced by its Raw URL to keep the link short.
