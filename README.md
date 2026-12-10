## julvol.github.io

The landing page at https://julvol.github.io/, with links to the projects. Each project is in its own repository and shown below this address by GitHub Pages:

- [discgolfstats](https://github.com/julvol/discgolfstats): https://julvol.github.io/discgolfstats/
- [rezepte](https://github.com/julvol/rezepte): https://julvol.github.io/rezepte/

The page is [index.html](index.html), without scripts. To add a project, add an item to its list, with the project's app icon (it is loaded from the project's own site, e.g. `discgolfstats/assets/icons/icon-192.png`), and add a link to it in [404.html](404.html).

- [404.html](404.html) is shown by GitHub Pages for addresses on julvol.github.io that don't exist, with links to the start page and the projects. Its links are absolute (`/…`), because it is served at the wrong address. discgolfstats and rezepte don't have a 404 page of their own, so GitHub's default one is shown for wrong addresses below them.
- [icons/](icons/) holds the favicon, made from the dreifachpunkt logo ([icons/logo-2000.png](icons/logo-2000.png), a copy of `dreifachpunkt-logo-v2-2000x2000_breitkopffraktur_abgerundet.png`): `favicon.ico` (16, 32 and 48 px), `favicon-32.png` and `apple-touch-icon.png` (180 px, with the yellow in the corners, as iOS rounds them itself).

discgolfstats was in this repository until December 2026 (in `discgolfstats/` and `discgolfstats420/`, the recipes for a short time in `rezepte/`); its history moved along to [julvol/discgolfstats](https://github.com/julvol/discgolfstats). The old commits are still here.

## License

The code in this repository is licensed under the [MIT License](LICENSE).
