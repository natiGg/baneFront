# bane

This template should help get you started developing with Vue 3 in Vite.

## Recommended IDE Setup

[VS Code](https://code.visualstudio.com/) + [Vue (Official)](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur).

## Recommended Browser Setup

- Chromium-based browsers (Chrome, Edge, Brave, etc.):
  - [Vue.js devtools](https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd) 
  - [Turn on Custom Object Formatter in Chrome DevTools](http://bit.ly/object-formatters)
- Firefox:
  - [Vue.js devtools](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/)
  - [Turn on Custom Object Formatter in Firefox DevTools](https://fxdx.dev/firefox-devtools-custom-object-formatters/)

## Customize configuration

See [Vite Configuration Reference](https://vite.dev/config/).

## Project Setup

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```



 Open the application in a browser: `http://localhost:5173`

## Features

- Display legacy clients in a Vuetify data table.
- Display migrated clients in a separate table.
- Migrate a client with a single click.
- Show snackbar notifications for success or already migrated messages from the backend.
- Migrated clients are automatically removed from the legacy table and added to the migrated table.
- Simple, clean, responsive UI using Vuetify components.


## Usage

1. Open the application in a browser.
2. Click the Migrate button for a legacy client.
3. The backend will return a message, which is displayed in the snackbar.
4. The legacy table updates automatically



### Compile and Minify for Production

```sh
npm run build
```
