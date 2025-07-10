## SVG group width:
- Full: 512px
- Small: 256px
- Socials: 400px

## Next.js structure:
- app/
  - apple-icon.png
    - 180x180
    - Small
    - White background
  - favicon.ico
    - 32x32
    - Full
  - icon0.svg
    - Full
  - 96x96 icon1.png
    - 96x96
    - Full
  - manifest.json
- public/
  - web-app-manifest-192x192.png
    - 192x192
    - Small
    - White background
  - web-app-manifest-512x512.png
    - 512x512
    - Small
    - White background

## Metadata for layout.tsx:

```html
<meta name="apple-mobile-web-app-title" content="mortis.icu" />
```

## Favicon command

```sh
magick icon-16.png icon-32.png icon-48.png icon-64.png icon-128.png icon-256.png favicon.ico
```