# Code

- Map Application https://github.com/teikei/teikei 
- Ernte Teilen Website https://github.com/teikei/ernte-teilen.org

## Contribute

- create feature branch from preview branch
- create pull request for preview branch

# Stages

## Staging
|               | URL                           |
| ------------- | ----------------------------- |
| Website       | preview.ernte-teilen.org      |
| Map           | map-preview.ernte-teilen.org  |
| API           | api-preview.ernte-teilen.org  |			

## Production
|               | URL                           |
| ------------- | ----------------------------- |
| Website       | ernte-teilen.org              |
| Map           | map.ernte-teilen.org          |
| API           | api.ernte-teilen.org          |	


# How to embed the map

(Examples below are for staging, change URL accordingly for production)

- Add stylesheet

```
<link rel="stylesheet" media="all" href="https://map-preview.ernte-teilen.org/main.css" />
```
- Add JS bundle

```
<script src="https://map-preview.ernte-teilen.org/main.js"></script>
```

- Add Teikei root div


```
<div id="teikei-app"
data-api-base-url="https://api-preview.ernte-teilen.org" <-- which API to use
data-assets-base-url="https://map-preview.ernte-teilen.org/assets" <-- root url of assets (icons etc.)
data-country="CH" <-- country
data-base-url="/map/#" <-- url of the page in your website where the map is being added. Must include # for hash routing
data-locale="de" <-- locale, subject to change when i18n is finished
></div>
```

## Example embeds for reference:
- https://ernte-teilen.org/karte/#/
- https://www.solawi.ch/vernetzungsplattform/#/
- https://www.solidarische-landwirtschaft.org/solawis-finden/karte/#/

