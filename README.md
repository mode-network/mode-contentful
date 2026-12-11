# mode-contentful

Static JSON content for Mode's web apps, served at `https://mode-contentful.vercel.app/<file>.json`.

Until December 2026 these files were generated from Contentful on every publish. They are now a
snapshot of the last sync, edited by hand in this repository. Contentful is no longer used.

## Layout

| Path                          | Content                                                                         |
| ----------------------------- | ------------------------------------------------------------------------------- |
| `<file>.json`                 | An array of the entries of one content type, as the Contentful JS SDK returned. |
| `assets/<assetId>/<fileName>` | The images, which used to be served from `images.ctfassets.net`.                |

Linked entries and assets are nested in full inside the entry that links them, not written as
`{"sys": {"type": "Link"}}` references.

In `ecosystemPage`, `governanceCalendar`, `localizedStrings`, `news` and `seasonalBanners`, every
field is keyed by locale (`en-US`, and `uk-UA` in `localizedStrings`).

`aiTerminalWhitelistedWallets.json` is an empty list on purpose: the wallet list is not published in
this repository.

## Editing

- Edit the JSON by hand and keep the shape of the entries (`sys`, `fields`, linked entries nested).
- Image URLs are protocol-relative, `//mode-contentful.vercel.app/assets/<assetId>/<fileName>`: the
  apps prefix them with `https:`. Put a new image under `assets/` and reference it the same way.
- A push to `main` deploys to Vercel. `vercel.json` turns the install and build steps into no-ops,
  so the repository root is served as it is. Browsers cache `assets/` for a day: give a changed
  image a new file name rather than overwriting it.
