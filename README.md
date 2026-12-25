# PadLock - PasswordKeeper

![PadLock banner](docs/banner.png)

PadLock is a small password keeper built with React. Add a credential (email, password, username, application or tool name), search your saved logins and load them when you need them. Saved data stays in your own browser.

## Status

The old GitHub Pages link (`/passwordlocker/`) does not load, so it is not set as the homepage. This `gh-pages` branch holds the built Create React App site, which expects to be served from the `/passwordlocker/` path.

## Screenshots

![PadLock home](docs/screenshots/01-home.jpg)

## Run locally

```bash
mkdir -p passwordlocker
cp -r ./* passwordlocker/
python3 -m http.server 8080
```

Then open http://localhost:8080/passwordlocker/.

## Stack

React, Create React App, browser storage.

## License

MIT
