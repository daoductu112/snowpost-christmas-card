# Snowpost

A mobile-first Christmas card journey built as a static site. The recipient follows a snowy village map through five stops: a welcome letter, a treat choice, a tiny matching game, a new-year wish, and a final greeting card. The card supports Vietnamese and English, three relationship tones, custom text, and an optional photo.

## Pages

- `index.html` is the recipient experience. A personalized gift link opens directly to the card and its five interactive stops.
- `create.html` is the sender studio. Set the recipient and sender names, choose a relationship tone and language, edit the title and message at every stop, optionally attach a compacted photo, then create and copy the gift link. It can also create a text-only link as a fallback for chat apps that reject long URLs.
- `card-copy.js` contains the suggested copy shared by both pages.

Each generated card link has its own progress key. A new card starts with only the first stop open; visited stops remain saved when the recipient reopens that same link in the same browser. Existing personalized links also get an independent key based on their content.

## Run locally

Open `create.html` in a browser to write a card. The generated link points to the local `index.html` until the site is published. Once published, create the recipient link on the published `/create.html` page so it points to the public site.

## Publish

Publish this folder as a static site, for example with GitHub Pages. No account, backend, or image hosting service is needed. The recipient link stores its card text, unique progress ID, and optional compressed image in the URL fragment, so the recipient opens only the card page. Links that include photos can be longer than links with text only.
