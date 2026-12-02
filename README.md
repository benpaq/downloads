# downloads.armeniabot.com

The download page for armeniabot's apps, served by GitHub Pages.

- `apps.json` lists the apps. Each entry points at a GitHub repo whose releases carry the file; the button links to
  `https://github.com/<repo>/releases/latest/download/<file>`, so it always gets the newest build.
- `CNAME` tells GitHub Pages to answer on downloads.armeniabot.com.

To add an app, add an entry to `apps.json`. Its repo needs a workflow that publishes releases, and it must be public
for downloads to work without a GitHub sign-in.
