# PadLock

![PadLock banner](docs/banner.png)

PadLock is a small React password keeper: add a credential (email, password, username, app), search it, and load your saved list. It was built in 2020 as a React exercise. Credentials stay in your browser.

Live: https://mohammadharrisbin.github.io/PasswordKeeper-React/

## Screenshots

![PadLock home](docs/screenshots/01-home.jpg)

![Credential saved](docs/screenshots/02-saved.jpg)

## It works again

The live page used to be blank. The built files asked for `/passwordlocker/static/...`, but the site is served from `/PasswordKeeper-React/`, so every script and style returned 404. The fix:

- `index.html`, `asset-manifest.json` and the webpack runtime now point at `/PasswordKeeper-React/`.
- Real page title and description ("PadLock · Password Keeper") and an inline SVG lock favicon. The old favicon file (`me.png`) was never in the repo.
- The web app manifest now says PadLock.

Tested by adding a credential: the app shows "Data Inserted Successfully" and "Data Loaded Successfully".

## Note on this repo

This branch holds the built site only (Create React App output). The original source was not kept, so the fixes above are applied to the build files directly.

## Run locally

Serve the folder under the same path name, for example:

```bash
mkdir -p site/PasswordKeeper-React && cp -r . site/PasswordKeeper-React
python3 -m http.server -d site 8000
```

Open http://localhost:8000/PasswordKeeper-React/.

## Stack

React (Create React App build), plain CSS, localStorage. Hosted on GitHub Pages.

## License

MIT
