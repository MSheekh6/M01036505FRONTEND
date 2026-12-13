# M01036505 Frontend

Vue 3 frontend application built with Vite.

## Getting started

```sh
npm install
npm run dev
```

## Production build

```sh
npm run build
```


## GitHub Pages deployment

The `main` branch is deployed to GitHub Pages by the workflow in
`.github/workflows/deploy.yml`. In the repository settings, set Pages' build
source to **GitHub Actions**. The Vite base path is generated from the GitHub
repository name during the Actions build.