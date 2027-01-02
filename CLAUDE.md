# rosehomesoftware.com

The website of Rose Home Software: a page, a privacy policy and a support page for each app.

- **Start here:** `index.html`. Plain HTML, CSS and JavaScript, no framework.
- **Run and test:** `bash scripts/build-site.sh /tmp/site-check` collects what is published into a new folder (a second); then
  `python3 -m http.server -d /tmp/site-check` shows it. A file that must not be published goes into the skip list in that script.
- **Goes out by:** a push to `main` publishes within minutes. A pull request gets a preview of its own.
- **Keep in step:** each app's privacy policy must say the same here, in the app and in App Store Connect.
- **Passkeys:** `.well-known/apple-app-site-association` names the apps that may use passkeys here. Each app uses its own address
  of this same site (Stenobook: `stenobook.rosehomesoftware.com`). Never remove an app or an address from it: people could no
  longer sign in with their passkeys.
- **Links shared from DriftTV** lead to `drifttv/open/`; the same file's `applinks` makes them open the app. People keep those
  links: never move the page or remove that entry. The link's part after the `#` holds someone's server: no script on that page.
- **Never:** put anything private in this repository, it is public: no keys, no addresses, no personal details that aren't on the site already.

## How work is run
Follow the instructions you were started with; if there are none, just help.
