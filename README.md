# talrubin.github.io

Static hosting for the [Yaniv](https://github.com/talrubin/Yaniv) card game's share links. Generated
— don't hand-edit; the sources live in the Yaniv repo under `web/`.

| Path | Source | Why it must be here |
|---|---|---|
| `/.well-known/assetlinks.json` | `web/host-root/` (built by **Yaniv ▸ Build ▸ Write assetlinks.json**) | Android fetches the Digital Asset Links statement from the **host root** and nowhere else. It names the app's package and signing-certificate SHA-256; without it the app's `autoVerify` intent-filter silently fails and a shared link opens in Chrome with the app never offered. |
| `/Yaniv/r/index.html` | `web/link/index.html` | The page a share link points at, for anyone who doesn't have the app — or isn't on Android. The room code rides in the URL **fragment**, which browsers never send to a server, so no room code or password ever reaches these access logs. |
| `/.nojekyll` | — | GitHub Pages runs Jekyll by default and **Jekyll skips directories whose names start with a dot**. Without this marker `/.well-known/` is never published at all, and verification fails with no diagnostic anywhere. |

## Why the landing page is here and not in the Yaniv repo

`talrubin/Yaniv` is private, and GitHub Pages on a private repo needs a paid plan. A *user* site
serves the whole domain, so `/Yaniv/r/` works from here with no code change — `RoomLink.Host` and
`RoomLink.Path` already point at exactly this.

**If `talrubin/Yaniv` ever enables its own Pages site, it takes over `/Yaniv/*` and shadows this
copy.** Move the landing page there at that point, or the two will disagree.

## Checking it

```sh
curl -sS https://talrubin.github.io/.well-known/assetlinks.json
curl -sSI https://talrubin.github.io/Yaniv/r/ | head -1
adb shell pm get-app-links com.talrubin.yaniv          # → verified
```

## Candy Factory

| Path | Source |
|---|---|
| `/candy-factory/privacy.html` | `site/privacy.html` in [talrubin/candy-factory](https://github.com/talrubin/candy-factory) (private), copied here by hand |
| `/candy-factory/licenses.html` | `site/licenses.html` in the same repo, made by its `tools/licenses_page.sh` from the in-game Licenses popup, copied here by hand |

The game's Settings opens this page, and its Play listing names it as the privacy policy. Yaniv's
`tools/publish-site.ps1` only adds and overwrites Yaniv's own files, so it leaves this folder alone.
After changing the source, copy it here again and push.

```sh
curl -sSI https://talrubin.github.io/candy-factory/privacy.html | head -1
```

## ECHOBORN

| Path | Source |
|---|---|
| `/echoborn/privacy.html` | `docs/privacy-policy-draft.md` in [Wuldi1/EchoBorn](https://github.com/Wuldi1/EchoBorn) (private), written here by hand |
| `/echoborn/licenses.html` | `docs/licenses.html` in the same repo, made by its `tools/licenses_page.py`, copied here by hand. Settings links it (`UsageAnalytics.LICENSES_URL`) |

The game's usage-data question and Settings will link this page (`UsageAnalytics.PRIVACY_URL`), and
its Play listing names it as the privacy policy. After changing it, update the date at the top and push.

```sh
curl -sSI https://talrubin.github.io/echoborn/privacy.html | head -1
```

## The Crown Beyond the Hills

| Path | Source |
|---|---|
| `/crown-beyond-the-hills/privacy.html` | `docs/release/privacy.html` in [talrubin/the-last-kingdom](https://github.com/talrubin/the-last-kingdom) (private), copied here by hand |
| `/crown-beyond-the-hills/licenses.html` | `docs/release/licenses.html` in the same repo, copied here by hand. The game's Settings card links it (`TitleScreen.LicensesUrl`) |

The game's Settings (`TitleScreen.PrivacyUrl`) and its Play listing link this page. The old address,
`apps.talrubin.com/apps/last-kingdom/privacy.html`, forwards here once a web build carries the forward.
After changing the source, copy it here again, update the date and push.

```sh
curl -sSI https://talrubin.github.io/crown-beyond-the-hills/privacy.html | head -1
```

