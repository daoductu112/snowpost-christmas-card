# Snowpost

A mobile-first Christmas card journey built as a static site. The recipient follows a snowy village map through five stops: a welcome letter, a treat choice, a tiny matching game, a new-year wish, and a final greeting card. The card supports Vietnamese and English, three relationship tones, custom text, and an optional photo.

## Pages

- `index.html` is the recipient experience. A personalized gift link opens directly to the card and its five interactive stops.
- `create.html` is the sender studio. Set the recipient and sender names, choose a relationship tone and language, edit the title and message at every stop, then create and copy the gift link. Local photos are compacted and embedded in the URL, which can still be too long for Messenger. For a shorter photo link, paste an HTTPS URL to a publicly accessible image hosted elsewhere. The studio also creates text-only links as a fallback.
- `card-copy.js` contains the suggested copy shared by both pages.

Each generated card link has its own progress key. A new card starts with only the first stop open; visited stops remain saved when the recipient reopens that same link in the same browser. Existing personalized links also get an independent key based on their content.

## Run locally

Open `create.html` in a browser to write a card. The generated link points to the local `index.html` until the site is published. Once published, create the recipient link on the published `/create.html` page so it points to the public site.

## Publish

Publish this folder as a static site, for example with GitHub Pages. The recipient link stores its card text and unique progress ID in the URL fragment, so the recipient opens only the card page. A local photo is also embedded in that URL; using a hosted image URL keeps the card link shorter but requires an image hosting service.
