# Daily Basket

An Expo shopping interface that helps customers browse product categories and see cart totals while they shop. Products, prices and images are sample catalog data.

- Browse categories in a mobile strip or a desktop sidebar.
- Jump to a product section and follow the active category while scrolling.
- Add or remove products and see a running item count and total.

[Live demo](https://category-neon.vercel.app/) · The browser cart add/remove workflow was verified.

![Daily Basket shopping interface](daily-basket-demo.jpg)

## Run locally

Use Node.js 20.19+ and npm.

```sh
npm ci
npm run web
```

Use `npm run android` or `npm run ios` for native previews with a configured emulator or simulator. Run `npm run build` to export static web files to `dist`. A clean install and web export were verified. Native builds were not tested.

## Implementation

React Native and Expo render the interface. React Context and a reducer manage cart state. Layout measurements link the category navigator to the scroll position.

Vercel can build the web app with the included `vercel.json`, which runs `npm run build` and serves `dist`.
