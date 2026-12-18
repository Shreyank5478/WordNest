# WordNest

A small JavaScript learning project that pairs a randomly selected quote with a photograph based on a configured place.

[Open the GitHub Pages demo](https://shreyank5478.github.io/WordNest/)

## Features
- Random quote on each page load from a local collection.
- Background photo fetched through Scrimba's Unsplash proxy.
- Loading state, date display and configurable name and place.
- Built with HTML, CSS and vanilla JavaScript.

## Run locally
Clone the repository and serve its files using a local web server:

```bash
git clone https://github.com/Shreyank5478/WordNest.git
cd WordNest
python -m http.server 8000
```

Open http://localhost:8000. Edit the configuration in `index.js`.

## Implementation notes
The project is based on a Scrimba-style coding exercise. The current version uses a local quote collection instead of the original OpenAI proxy because of cross-origin restrictions. Photo loading depends on the availability of the external proxy. No npm dependencies are required by the current repository.
