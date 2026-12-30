# Radzima landing page

## Run the site locally

Use Node.js 24 and Yarn Classic 1.22.22. Run the commands from the repository root.
If you use nvm, run `nvm use` to select the version in `.nvmrc`.

```sh
yarn install --frozen-lockfile
yarn run dev
```

Open the local URL that Eleventy prints. The server watches the pages and assets.
You can start without a `.env` file. A clean checkout shows no store reviews.

## Build the site

Run one command for the target site. Both commands replace `dist/` and
`src/compiled-assets/`. They build the assets first, then generate the pages in
`dist/`.

| Site | Command | Domain in the generated pages |
| --- | --- | --- |
| Dev | `ENV=dev yarn run prod` | `landing-dev.radzima.app` |
| Prod | `ENV=prod yarn run prod` | `landing.radzima.app` |

Run `yarn run serve:prod` to preview `dist/`. The `yarn run build` command
only starts webpack in watch mode.

## Store reviews

To fetch reviews, copy `.env.example` to `.env` and set the variables for each
store. Keep `.env` private.

- App Store uses `APP_ID`, `PRIVATE_KEY`, `API_KEY` and `ISSUE_ID`.
- Google Play uses `BUCKET`, `PACKAGE_NAME` and `GOOGLE_CREDENTIALS`.
  Use the credentials JSON. Leave `GOOGLE_CREDENTIALS` empty to skip Google Play.
  The value `{}` starts authentication and fails.

To preview a review without credentials, create
`src/_data/_cache/feedbacks.json` with this content before you start `yarn run dev`.

```json
[
  {
    "author": "Alex",
    "source": "app store",
    "rate": 5,
    "body": "The map helped me plan my trip.",
    "image": "<svg width='48' height='48'><circle cx='24' cy='24' r='24' fill='green'/></svg>"
  }
]
```

The development server uses this file if it exists. A normal `yarn run prod`
build replaces the file with the reviews it fetches, or with `[]` if you
supply no credentials.
