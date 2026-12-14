# Firebase Hosting for the Murad sites

One command deploys a folder of static files to Firebase Hosting:

```bash
fbhost <folder>            # -> https://murad-hosting.web.app
fbhost <folder> my-site    # -> https://my-site.web.app
```

- **Project id:** `murad-hosting`
- **Default site:** https://murad-hosting.web.app
- **Plan:** Spark (free). No billing account is linked, so nothing can charge.

## From a fresh box

```bash
git clone https://github.com/muradpasha2003/firebase-hosting.git
cd firebase-hosting
chmod +x fbhost                     # the web upload does not keep the executable bit
npm install firebase-tools --prefix ~/fbtool
export FIREBASE=~/fbtool/node_modules/.bin/firebase
"$FIREBASE" login --no-localhost    # the one step that needs a person, see below
./fbhost /path/to/site
```

Everything above is unattended except `firebase login`. That step opens a browser (or prints a
URL to open on another device), asks you to pick the Google account that owns `murad-hosting`
and approve the Firebase CLI, and ends with an authorization code. On a headless box:

```bash
firebase login --no-localhost
# open the printed URL on a device signed in to that Google account
firebase login <authorization-code>
```

The login is stored in `~/.config/configstore/firebase-tools.json`. That file is a credential:
never commit it, never paste it, and delete it when the box goes away. A fresh box needs this
step once, then `./fbhost <folder>` works until the box is rebuilt.

## How the script works

`fbhost` builds a temporary `firebase.json` that points `public` at the folder you named, runs
`firebase deploy --only hosting --project murad-hosting`, and prints the live URL. It does not
modify your folder and keeps no state, so the same command works from anywhere.

`firebase.json` in this repo is the config it generates, for reference. `public` is the folder
that becomes the site root; `ignore` keeps the config itself and dotfiles out of the upload.

The script uses `$FIREBASE` if it is set, and otherwise falls back to `firebase` on `PATH`.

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

No credential of any kind: no CLI login, no service account key, no token, no account email.
The deploy works only after the one-time `firebase login` above, on a machine signed in as an
account with access to `murad-hosting`.
