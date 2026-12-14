# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.

## Hosting on GitHub Pages

The website is published automatically by `.github/workflows/deploy.yml` every time you push to `main`.

1. Repo **Settings > Pages > Source**: choose **GitHub Actions**. (The repo must be public on a free account.)
2. Repo **Settings > Secrets and variables > Actions > Variables**: add `VITE_API_URL` = your backend address ending in `/api`, for example `https://shengafresh-api.onrender.com/api`. It must start with `https`.
3. Push to `main`. Watch the **Actions** tab; when it is green the site is at `https://<github-name>.github.io/shengafresh/`.

The site is built for the `/shengafresh/` address (`base` in `vite.config.js`). If you rename the repo, change `base` to match.

`npm run build` also copies `index.html` to `404.html`, so refreshing the page or opening a wrong address still loads the app.

### Backend
GitHub Pages hosts only the website. The backend in `server/` must run on a server host (for example Render) with the same `DB_*` settings as your `server/.env`.
Without `VITE_API_URL`, the site falls back to `http://localhost:5000/api`, which only works on your own laptop.

### Running locally
- Website: `npm install` then `npm run dev`, and open http://localhost:5173/shengafresh/
- Backend: `cd server`, `npm install`, `npm start` (or `node index.js`)
