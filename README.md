# Bluefold Games: the studio's public pages

The public website of Bluefold Games, served by GitHub Pages from the root of `main`:
**https://volodymyrmaryniak.github.io/bluefold-games/**

The games' own repos are private. This repo holds the few pages that must be public: each game's privacy policy and
support page, whose URLs go into App Store Connect (and Google Play), and which each game links from its About screen.

It's a plain static site: hand-written HTML and one stylesheet, with no build step, no scripts, no web fonts, no
cookies and no trackers. `.nojekyll` makes Pages serve the files as they are. Keep it that way: a privacy policy that
loads a tracker would contradict itself.

## Layout

Every page exists in English and in Ukrainian. The English page is at the folder's root and the Ukrainian one in its
`uk/` subfolder, and each links to the other in the language switch at the top.

| Path | Page |
|---|---|
| `index.html`, `uk/index.html` | The studio's home page, listing the games |
| `<game>/privacy/`, `<game>/privacy/uk/` | The game's privacy policy |
| `<game>/support/`, `<game>/support/uk/` | The game's support page: what the game is, a short FAQ and the contact |
| `style.css` | The only stylesheet, in Seven-Ten's colours |
| `404.html` | What Pages shows for a missing path |

Links between pages are relative, except in `404.html`, which Pages serves at any missing path.

## Adding a game

1. Copy `seven-ten/` to `<game>/`, where `<game>` is the game's repo name.
2. Rewrite both privacy policies from what the game really does. Check its code and its iOS privacy manifest:
   accounts, network requests, analytics, ads, purchases, crash reporting, what it stores and where. If anything
   leaves the device, say what, why, who receives it and how to get it deleted, and make the App Store privacy label
   match. Set a new effective date.
3. Rewrite both support pages: the game's own description and disclaimer (from its docs), and an FAQ that matches its
   real settings.
4. Add the game to both home pages, `index.html` and `uk/index.html`.
5. Update the `<title>`, `description`, `canonical` and `hreflang` links in every new page.
6. Commit to `main` and push. Pages republishes in a minute or two; check the new URLs load.
7. In the game's repo, put the URLs in one place in `src/data` and link the privacy policy from the About screen in
   the player's language, as Seven-Ten does in `src/data/links.ts`.

When a policy changes, change its effective date, and make the change before the game version it describes ships.

## Keep every page true to the game

The pages describe what each game really does, so they must change whenever the game does. In the same piece of work
as the game change (before the version ships), update the pages in both languages when a game:

- sends anything off the device: network requests, analytics, crash reporting, ads, accounts, cloud saves,
  leaderboards, or a new third-party SDK or Capacitor plugin that does;
- stores something new on the device, or stops storing something the policy names;
- asks for a new permission (notifications, camera, microphone, photos, location, tracking);
- adds in-app purchases or a new store, such as Google Play (the policy names only the App Store today);
- changes anything the support page's FAQ describes: saves, settings, sound and music, languages, the contact.

What else moves with it:
- the policy's effective date, whenever the policy text changes;
- the game's iOS privacy manifest (`ios/App/App/PrivacyInfo.xcprivacy`);
- the store's privacy answers: App Privacy in App Store Connect and, once there's an Android release, Data safety in
  Google Play Console. Only the owner can change those, so tell the owner exactly what to change.

## Contact

The studio's contact address is **gamesbluefold@gmail.com**. It's in the `Contact` section of every game's support
page and privacy policy, and in the game's contact constant in its `src/data` (Seven-Ten: `CONTACT_EMAIL` in
`src/data/links.ts`), which About shows. If it ever changes, change it in all of those at once. Never put a personal
address here: everything in this repo is public, including the commit history.
