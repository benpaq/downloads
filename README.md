# downloads.armeniabot.com

The download page for armeniabot's apps, served by GitHub Pages.

- `apps.json` lists the apps. Each entry points at a GitHub repo whose releases carry the file; the button links to
  `https://github.com/<repo>/releases/latest/download/<file>`, so it always gets the newest build.
- An entry can have `"full": { "file", "label" }`: a second, smaller link under the button for another file in the
  same release (armeniabot Activities: the button is the small web installer, this is the whole app in one file). It
  only shows once the newest release has that file.
- An entry can have `"linux": { "file", "label", "platform", "tagline", "link" }`: on a Linux browser (a Steam Deck in
  Desktop Mode says plain Linux) the button gets that file from the same newest release, with Steam Deck install
  steps; everywhere else it's a small link under the button once the newest release has it.
- `CNAME` tells GitHub Pages to answer on downloads.armeniabot.com.

To add an app, add an entry to `apps.json`. Its repo needs a workflow that publishes releases, and it must be public
for downloads to work without a GitHub sign-in.
