# Aptilo pages

Support, privacy policy, terms of use and account deletion pages for the
Aptilo app, served with GitHub Pages at `https://i-am-sarath.github.io/aptilo/`.

The support email (hello@aptilo.app) is in the pages. `[DEVELOPER_NAME]` is
filled in by the `Publish pages` workflow from the `DEVELOPER_NAME` repository
variable, and the workflow refuses to publish while any placeholder is left.

Edit the pages in the app repo (`site/`) and copy them here.

## Live updates

`live/` holds the levels and settings the app downloads, so they can change
without a store release. Don't edit these files by hand: run
`tool/publish_live.py` in the app repo and commit the result here.
