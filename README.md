# PixieMom site

A three-page static site. It exists to unblock two things at once:

1. **Commission Factory's traffic source form wants a URL.** The network expects
   a live, public promotional channel, and PixieMom has no App Store listing
   yet. `index.html` is that URL — it says plainly what the app is, who it's
   for, and that it earns affiliate commission, which is what a reviewer is
   looking for.
2. **App Store Connect requires a hosted Privacy Policy URL.** An in-app route
   does not satisfy it. `privacy.html` is that URL.

No build step, no dependencies. Edit the HTML.

---

## It is a separate deploy root, on purpose

This folder has its own `firebase.json` and `.firebaserc`, and the app folder's
`firebase.json` deliberately contains **no hosting block at all**.

That is not tidiness. The Firebase project `picklyai-80c0e` is shared with
PixieFits, and `hosting` is per-project:

- Deploying hosting to the project's **default site would replace the PixieFits
  website.** So this site must go to a *second*, named Hosting site, and the
  config here targets one rather than the default.
- Because hosting lives only here and functions live only in the app folder,
  a `firebase deploy` run in either place cannot reach the other. There is no
  flag to forget.

### First-time setup

**Every command below is safe to paste whole, and contains no placeholder you
could paste by accident.** Two things bite in an interactive zsh:

- `#` is **not** a comment, so a trailing comment becomes extra arguments and
  you get "Too many arguments".
- `<` and `>` are redirections, so a placeholder written as `<site-id>` is a
  parse error (`zsh: parse error near newline`).

So there are no comments inside the blocks, and where you have to substitute
something it is spelled `SITE_ID_HERE` — plain letters, no brackets. Replace the
whole word, brackets never enter the picture.

**Steps 1 and 2 are already done.** The Hosting site `pixiemom-app` exists in
`picklyai-80c0e`, and `.firebaserc` in this folder already maps the
`pixiemom-site` target to it. There is nothing to substitute.

**To deploy**, from inside this `site/` folder:

```bash
firebase deploy --only hosting:pixiemom-site
```

From the app folder, `npm run site:deploy` does the same thing.

The site is served at **https://pixiemom-app.web.app**. Use that URL in the
Commission Factory traffic source form, and
**https://pixiemom-app.web.app/privacy.html** as the Privacy Policy URL in App
Store Connect. A custom domain can be attached later in the Firebase console
without changing anything in this folder.

### If you ever need a different site

```bash
firebase hosting:sites:create ANOTHER_ID_HERE --project picklyai-80c0e
```

then, from this folder, replace `ANOTHER_ID_HERE` with what that created:

```bash
firebase target:apply hosting pixiemom-site ANOTHER_ID_HERE
```

That rewrites `.firebaserc` for you. Site ids are globally unique across all of
Firebase, so a plain name like `pixiemom` is usually taken; `firebase
hosting:sites:list --project picklyai-80c0e` shows what you actually have.

### If a command fails

- **"Too many arguments"** on `hosting:sites:create` — a `#` comment or extra
  words came through with the paste. Paste the command alone.
- **"No targets in firebase.json match"** on deploy — you are in the wrong
  folder. The hosting config lives only in `site/`; the app folder has none, on
  purpose. `cd` into `site/` first.
- **"no such file or directory: site"** — this folder is not where you are.
  `cd` to `pixiemom` first, then `cd site`.
- **"parse error near newline"** — a `<...>` placeholder was pasted literally.
  zsh read `<` as a redirection. Substitute the real value; there are no angle
  brackets in any command in this file.
- **"HTTP Error: 400 ... is not a valid site name"** or an id-taken error on
  `hosting:sites:create` — pick a different id. Creating the site in the
  Firebase console instead shows you whether an id is free before you commit.

---

## The policy text exists twice

`site/privacy.html` and `src/pages/legal/Privacy.tsx` carry the same policy, and
so do the two Terms. That duplication is forced — the app needs it in-app, the
App Store needs it hosted.

Two copies drift, and this is the pair where drift matters, because a reviewer
or a regulator compares them. So:

```bash
npm run check:legal
```

fails when the two copies no longer have the same sections in the same order.
It does not diff the prose, which would be noise; it catches the failure that
actually happens, which is a section added or removed in one place only.

**When you change a policy, change both.** And if a screen starts collecting
something new, both copies are wrong until they are updated.
