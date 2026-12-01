<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./logos/logo_dark.png">
    <source media="(prefers-color-scheme: light)" srcset="./logos/logo_light.png">
    <img alt="Tennisdle logo" src="./logos/logo_dark.png" height="75">
  </picture>
</div>

# [Tennisdle](https://tennisdle.pivi.dev/)

A daily guessing game for tennis fans: find the ATP or WTA player of the day
from clues about age, height, titles, and playing style. It is a Vue 3 web app
built with TypeScript and Vite, with a Python script that builds the player
database from Wikipedia.

![Vue.js](https://img.shields.io/badge/vue.js-%2335495e.svg?style=for-the-badge&logo=vuedotjs&logoColor=%234FC08D) ![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white) ![Vue Router](https://img.shields.io/badge/vue_router-4FC08D.svg?style=for-the-badge&logo=vuedotjs&logoColor=white) ![Vue I18n](https://img.shields.io/badge/vue_i18n-41B883.svg?style=for-the-badge&logo=vuedotjs&logoColor=white) ![Redux Toolkit](https://img.shields.io/badge/redux_toolkit-%23593d88.svg?style=for-the-badge&logo=redux&logoColor=white) ![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white) ![Sass](https://img.shields.io/badge/sass-CC6699.svg?style=for-the-badge&logo=sass&logoColor=white) ![Python](https://img.shields.io/badge/python-3670A0.svg?style=for-the-badge&logo=python&logoColor=ffdd54) ![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white) ![ESLint](https://img.shields.io/badge/eslint-4B3263.svg?style=for-the-badge&logo=eslint&logoColor=white) ![Prettier](https://img.shields.io/badge/prettier-F7B93E.svg?style=for-the-badge&logo=prettier&logoColor=black) ![Husky](https://img.shields.io/badge/husky-42B983.svg?style=for-the-badge) ![pnpm](https://img.shields.io/badge/pnpm-%23F69220.svg?style=for-the-badge&logo=pnpm&logoColor=white) ![Node.js](https://img.shields.io/badge/node.js-6DA55F.svg?style=for-the-badge&logo=node.js&logoColor=white) ![GitHub Pages](https://img.shields.io/badge/github_pages-222222.svg?style=for-the-badge&logo=github&logoColor=white) ![AI-generated](https://img.shields.io/badge/ai--generated-FF69B4.svg?style=for-the-badge) ![Deprecated](https://img.shields.io/badge/deprecated-6E7681.svg?style=for-the-badge)

The game is live at <https://tennisdle.pivi.dev/>.

> [!WARNING]
> Tennisdle is deprecated and will no longer be updated.

## Tech Stack

- **App**: Vue 3, TypeScript, Vue Router, and vue-i18n.
- **State**: Redux Toolkit with redux-persist, so the daily progress and the
  streak survive a reload.
- **Interface**: Sass, floating-vue tooltips, Fuse.js player search, and
  vue-confetti-explosion.
- **Data**: a Python script with Requests, Beautiful Soup, and pandas.
- **Build and hosting**: Vite, pnpm, and GitHub Pages.
- **Quality**: ESLint, Prettier, Husky, and lint-staged.

## Features

- A new ATP and a new WTA player to guess every day.
- Clues for country, age, height, dominant hand, backhand type, and titles:
  Grand Slams, Olympics, and the Finals.
- Fuzzy search over every player in the database.
- A daily streak, saved in the browser.
- A page that lists every ATP and WTA player.
- English and Italian interfaces.

## How it works

```mermaid
flowchart LR
    Wikipedia["Wikipedia"] --> Generator["Tennisdle DB Generator (Python)"]
    Generator --> Json[("Player and schedule JSON")]
    Json --> App["Vue web app"]
    App --> Pages["GitHub Pages"]
    App --> Browser[("Progress in localStorage")]
```

1. The [DB generator](./scripts/tennisdle-db-generator/README.md) scrapes
   player data from Wikipedia and writes the ATP and WTA player files and the
   daily schedule.
2. The JSON files are bundled into the web app under
   `tennisdle/src/assets/db/`.
3. The app picks the player of the day from the schedule and keeps your
   guesses and streak in the browser. There is no backend.

## Getting Started

```bash
git clone https://github.com/thisispivi/Tennisdle.git
cd Tennisdle/tennisdle
pnpm install
pnpm dev
```

### Commands

Run them from the `tennisdle` folder.

| Command         | What it does                                 |
| --------------- | -------------------------------------------- |
| `pnpm dev`      | Starts the development server                |
| `pnpm build`    | Type checks with vue-tsc and builds the site |
| `pnpm preview`  | Serves the production build                  |
| `pnpm lint`     | ESLint                                       |
| `pnpm lint:fix` | Fixes lint errors                            |
| `pnpm deploygh` | Builds and publishes to GitHub Pages         |

To rebuild the player database, follow the
[DB generator guide](./scripts/tennisdle-db-generator/README.md).

## Development checks

Husky runs a TypeScript check and lint-staged on commit: Prettier and ESLint fix
the staged files.
Run `pnpm build` before deploying, since it also type checks the app.

## Deployment

```bash
cd tennisdle
pnpm deploygh
```

`pnpm deploygh` builds the app and pushes `dist/` to the `gh-pages` branch.
GitHub Pages serves it at the custom domain in `tennisdle/public/CNAME`.

## Project Structure

```text
.
├── logos/                          Logos used in the README
├── scripts/
│   └── tennisdle-db-generator/     Python scraper that builds the player database
└── tennisdle/                      The Vue 3 web app
    ├── public/                     Icons, covers, and the CNAME
    └── src/
        ├── assets/                 Player database, flags, and icons
        ├── components/             Atoms, molecules, organisms, templates, and pages
        ├── i18n/                   English and Italian copy
        ├── redux/                  Store and persisted state
        └── styles/                 Sass styles
```

## Credits

- Player data is scraped from [Wikipedia](https://www.wikipedia.org/), licensed
  under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- Player photos are loaded from Wikimedia Commons and other sites. Each photo
  remains the property of its author and keeps its original license.
- Country flags are served by [Flags API](https://flagsapi.com/).
- The font is [Lexend](https://fonts.google.com/specimen/Lexend), served by
  Google Fonts under the [SIL Open Font License](https://openfontlicense.org/).
- The confetti comes from
  [vue-confetti-explosion](https://github.com/valgeirb/vue-confetti-explosion)
  (MIT).
- The ATP, WTA, Grand Slam, Olympic, and Finals names and logos are trademarks
  of their owners. This project is independent and is not affiliated with or
  endorsed by any of them.

## License

[MIT](./LICENSE)
