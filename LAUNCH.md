# Before advertising this site

Things that are deliberately unfinished while the app is unreleased, and that
have to be done before anyone is driven here.

## Must do

- **The App Store link.** `index.html` has `href="APP_STORE_URL"` in three
  places: the header button, the hero button and the closing call to action.
  All three 404 today. Replace them with the real App Store URL once the app
  is live. Nothing else on the page is broken, so this is the one blocker.

- **The paywall's legal links.** `src/features/paywall/plans.ts` still has
  `TERMS_URL` and `PRIVACY_URL` pointing at aparetti3.github.io/anew-legal.
  Those pages stay published so the shipped build keeps working, but the next
  build should point them at https://getanew.app/terms and
  https://getanew.app/privacy. The App Store description and the privacy
  policy URL in App Store Connect already use the new addresses.

## Worth doing

- **The share control.** Both phone mockups leave the Share icon out of the
  bottom bar, because the app ships without it: share is built but deferred,
  and `app/index.tsx` does not pass `onShare`. When share lands, the icon goes
  back into the middle group, beside the heart, in the theme's muted colour.

- **The social card.** `og:image` points at `icon.png`, the app icon. A proper
  1200 by 630 card would look better when the link is pasted into a message or
  a post.

## Keep in step with the app

The phone mockups are drawn in CSS from the real values in the app's
`docs/DESIGN.md` and its screens, not exported from screenshots. If a theme
colour, a category name or a screen's layout changes in the app, these change
here too. The themes are carried as custom properties on each phone, so a
palette change is four hex values.
