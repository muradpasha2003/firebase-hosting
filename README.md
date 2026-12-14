# Firebase Hosting for the Murad sites

One command deploys a folder of static files to Firebase Hosting:

```bash
fbhost <folder>            # -> https://murad-hosting.web.app
fbhost <folder> my-site    # -> https://my-site.web.app
```

- **Project id:** `murad-hosting`
- **Default site:** https://murad-hosting.web.app
- **Plan:** Spark (free). No billing account is linked, so nothing can charge.

## What you need once

1. **Node and npm.** The Firebase CLI is a Node package.
2. **The Firebase CLI.** Install it somewhere you can write:

   ```bash
   mkdir -p ~/fbtool && cd ~/fbtool && npm install firebase-tools
   ```

   Then point the script at it, or put it on PATH:

   ```bash
   export FIREBASE=~/fbtool/node_modules/.bin/firebase
   ```

   The script looks at `$FIREBASE` first and falls back to `firebase` on PATH.
3. **Sign in to the Google account that owns the project.** This is the only step that needs a
   person: it opens a browser, asks you to pick that Google account and approve the Firebase CLI,
   and ends with an authorization code you paste back.

   ```bash
   firebase login --no-localhost     # on a machine with no browser, prints a URL to open elsewhere
   firebase login                    # on a machine with a browser
   ```

   On a headless box, run `firebase login --no-localhost`, open the printed URL on any device
   signed in to that Google account, then run `firebase login <authorization-code>`.

   The login lands in `~/.config/configstore/firebase-tools.json`. That file is a credential:
   never commit it, never paste it, and delete it when the box goes away.

## Deploy

```bash
./fbhost /path/to/site
```

The script builds a temporary `firebase.json` that points at the folder you named, deploys to
`murad-hosting`, and prints the live URL. It does not modify your folder and does not keep
state, so the same command works from anywhere.

`firebase.json` in this repo is the config the script generates, for reference: `public` is the
folder that becomes the site root, and `ignore` keeps the config itself and dotfiles out of the
upload.

## Extra sites in the same project

A project can hold up to 36 sites, and Spark quota is per project, so they share the limits.

```bash
firebase hosting:sites:create my-site --project murad-hosting
./fbhost /path/to/site my-site      # -> https://my-site.web.app
```

## Spark limits that matter

- 10 GB stored, about 10 GB/month transfer (the pricing page also states 360 MB/day)
- Past the transfer quota a Spark site is disabled until the start of the next month
- Largest single file 2 GB, custom domain and SSL included
- No payment method is needed and none is attached to the project

## What this repo does not contain

No credential of any kind: no CLI login, no service account key, no token. The deploy works only
after the one-time `firebase login` above, on a machine signed in as an account with access to
`murad-hosting`.
