# UUID Generator

A browser-based tool that generates RFC 9562 UUIDs locally. Version 4 is selected by default.

## Features

- Generates UUID versions 1, 4, and 7.
- Generates between 1 and 100 UUIDs per request.
- Uses `crypto.getRandomValues()` for random bytes.
- Copies generated UUIDs to the clipboard, with a selection-based fallback.
- Performs generation entirely in the browser.
- Includes English and Portuguese UI text.

## Run locally

Serve the static files over HTTP:

```bash
npx serve .
```

The current page is part of the [personal-site](https://github.com/AdrianBatista/personalsite) and references its shared styles and i18n modules from absolute paths. To run the complete interface as shipped:

```bash
git clone --recurse-submodules https://github.com/AdrianBatista/personalsite.git
cd personalsite
npx serve .
```

Then open `/projects/uuid-generator/`.

## Documentation

The in-site UUID guide is available at `article.html` when served through the parent site.

## License

Not yet specified.
