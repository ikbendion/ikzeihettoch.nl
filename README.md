# ikzeihettoch.nl

Voor als je gelijk had. Eén pagina: een willekeurige "I told you so"-GIF (via GIPHY) met slechte achtergrondmuziek. Tik voor een nieuwe GIF.

## Hoe het werkt

- `.github/workflows/deploy.yml` haalt elke dag (en bij elke push) een lijst met GIF's op bij GIPHY en publiceert de site met die lijst als `gifs.json`.
- De GIPHY-key staat alleen als repository-secret `GIPHY_KEY`. Hij komt nooit in de code of op de site.
- Zonder key of lijst toont de pagina een gefrituurde 😏-meme.

## Key instellen of vervangen

1. Settings → Secrets and variables → Actions → New repository secret
2. Naam `GIPHY_KEY`, waarde: je key van [developers.giphy.com](https://developers.giphy.com/)
3. Actions → "Site bouwen en publiceren" → Run workflow

## Hosting

GitHub Pages met bron "GitHub Actions". Het domein ikzeihettoch.nl staat ingesteld bij Settings → Pages.
