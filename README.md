# Cookie banner — compiled files

Built files of the Turn cookie banner, served with GitHub Pages. The source is in the private repository `turn-digital/cookie-banner-source`.

Each release lives in its own folder and is never changed after release. A site moves to a new version by changing the URL in its Google Tag Manager tag.

```
https://turn-digital.github.io/cookie-banner/<version>/cookieconsent.js
```

| Version | Changes |
|---|---|
| 1.2 | Keyboard focus is restored when the banner closes: the next Tab starts from the top of the page (or returns to the settings button when the banner was reopened from it). |
| 1.1 | Decline-all button, spacing changes. Same file as the former `vladislavs1.github.io/cookie-banner-script/cookieconsent.js`. |

## Releasing a version

1. In the source repository: `npm run build`.
2. Copy `build/cookiesconsent.js` to `<new version>/cookieconsent.js` here (note the different file name).
3. Add a row to the table above, commit and push.
