# Plan: support and privacy pages on jsvk.co.uk subdomains

**Status (tidied 2026-12-11):** agreed 2026-12-09. Part 1 (addresses) **done for all 8 apps 2026-12-10**. Part 2 (store and in-app links) **done for 6 apps, live on both stores 2026-12-11**. Left: **Restaurant Pick** (1.0.3 (22) waiting for App Store approval; Play done) and **Pay Clock** (iPhone 1.0.2 (16) waits for App Store 1.0.0 approval; Play done). Once those two are live, mark them below and set this status to complete.

> **Trip Spending is excluded from this plan** (agreed 2026-12-10). Its move to `trip.jsvk.co.uk` follows only its
> own plan, `trip-spending` repo `docs/plans/domain-move.md` (zero-gap version, release 1.5.1). Nothing here applies
> to it: never set a custom domain on `trip-spending-app` (it keeps `trip.sycheng.com` for good and becomes the
> frozen old site; the new repo `trip-spending-pages` takes `trip.jsvk.co.uk`), don't add a `trip` DNS record or
> change Trip Spending's store, in-app or `apps.html` links from this plan, and don't change that plan to fit this one.

## Why

Every app's support and privacy pages are served from `https://sycheng0924.github.io/<app>-app/`, which shows a
personal name in store listings. Goal: show only the company domain, e.g. `https://mealtracker.jsvk.co.uk/` and
`…/privacy.html`. Same rule as "avoid showing sycheng.com" in the global instructions.

## Approach

Keep each app's public pages repo as it is (`<app>-app`, GitHub Pages) and give it a **custom domain**, a
subdomain of jsvk.co.uk. GitHub then redirects the old `sycheng0924.github.io/<app>-app/` address to the new one, so
existing store links, in-app links and QR codes keep working. Trip Spending already works this way
(`trip.sycheng.com`).

Not chosen: moving all pages into `jsvk-site` (`jsvk.co.uk/<app>/`). It merges nine repos into one, and the old
github.io addresses would need hand-made redirect pages.

## Once only

1. **Done 2026-12-09.** Verify **jsvk.co.uk** in GitHub (account Settings → Pages → Add a domain → TXT record in Cloudflare DNS →
   Verify). This stops anyone else claiming an unused `*.jsvk.co.uk` on GitHub Pages. Cloudflare TXT record
   `_github-pages-challenge-sycheng0924` must stay: GitHub re-checks it.
2. Subdomain names (confirmed by the user 2026-12-09):

   | Pages repo | Subdomain |
   | --- | --- |
   | `meal-tracker-app` | `mealtracker.jsvk.co.uk` |
   | `hsi-trend-app` | `hsitrend.jsvk.co.uk` |
   | `restaurant-pick-app` | `restaurantpick.jsvk.co.uk` |
   | `before-you-land-app` | `beforeyouland.jsvk.co.uk` |
   | `albumatic-app` | `albumatic.jsvk.co.uk` |
   | `stock-profile-app` | `stocks.jsvk.co.uk` |
   | `pay-clock-app` | `payclock.jsvk.co.uk` |
   | `tw-entry-permit-app` | `twpermit.jsvk.co.uk` |
   | Trip Spending | **Excluded** (see the note at the top): new repo `trip-spending-pages` on `trip.jsvk.co.uk`; `trip-spending-app` stays on `trip.sycheng.com`. **Done by its own plan** with 1.5.1 (36), live on both stores 2026-12-11 |

## Per app, part 1: the address (any time, no release needed, about 10 minutes)

3. Cloudflare → jsvk.co.uk → DNS: add `CNAME <sub>` → `sycheng0924.github.io`, **DNS only** (grey cloud).
4. Pages repo → Settings → Pages → Custom domain `<sub>.jsvk.co.uk` → Save (GitHub commits a `CNAME` file; pull it).
   Wait for the certificate, then tick **Enforce HTTPS**.
5. Check: the new address and `/privacy.html` load over HTTPS, and the old github.io address redirects to them.
6. `jsvk-site` `apps.html`: change that app's support link to the new address (new site version + CHANGELOG).

## Per app, part 2: published links (with the app's next release)

7. Google Play: Store settings → Store listing contact details → Website (publishes at once, no review); App content →
   Privacy policy (needs review). **Order (agreed 2026-12-11):** Website first (Save and publish), then create the
   Production release with the new build, then change the Privacy policy, and send both in **one** "Send 2 changes
   for review" on Publishing overview. No need to wait for the privacy change to clear first (Before You Land and
   Taiwan Entry Permit did it in two rounds; that wait was only caution: the page is the same, just a new address).
8. App Store: Privacy Policy URL and **Support URL** only with a new version (App Privacy says so; checked 2026-12-10, Before You Land). So each app needs a new App Store build for this; a
   version bump with no other change is enough (Before You Land 1.1.3 (17)). Marketing URL
   optional: `https://jsvk.co.uk/apps.html`.
9. App code: any in-app link to the support or privacy page → new address. Repo `docs/play/listing.md` and
   `docs/app-store/listing.md` → new addresses.
10. Global instructions (`~/.claude/CLAUDE.md`, "Store links: one style"): **done 2026-12-11**, the rule is now
    `https://<sub>.jsvk.co.uk/` (new apps start there), with Trip Spending still its own exception (its own plan).

## Risks

- All pages depend on jsvk.co.uk staying registered: keep Cloudflare auto-renew on.
- A DNS record left pointing at GitHub with no repo claiming it could be taken over; step 1 prevents that. If an
  app's pages are ever retired, delete its CNAME record too.
- The github.io address still exists behind the redirect; only the addresses we publish change.

## Progress

| App | Address live (1–6) | Store links (7–10) |
| --- | --- | --- |
| Meal Tracker | done 2026-12-10 | **Done 2026-12-11**: Play website 2026-12-11; 1.1.3 (18) (in-app privacy link changed too) with Play privacy + App Store links live on both stores (Play 2026-12-11, App Store approved 2026-12-11) |
| HSI Trend | done 2026-12-10 | **Done 2026-12-11**: Play website 2026-12-11; 1.0.2 (13) (version bump only) with Play privacy + App Store links live on both stores (Play 2026-12-11, App Store approved 2026-12-11) |
| Restaurant Pick | done 2026-12-10 | **Left: App Store approval.** Play website done 2026-12-11; 1.0.3 (22) with Play privacy + App Store links submitted to both stores 2026-12-11 (version bump only); live on Play 2026-12-11 (privacy change approved too), App Store pending |
| Before You Land | done 2026-12-10 | **Done 2026-12-11**: Play links 2026-12-10; 1.1.3 (17) with the App Store links live on both stores (Play 2026-12-11, App Store approved 2026-12-11) |
| Albumatic | done 2026-12-10 | **Done 2026-12-11**: Play website 2026-12-11; 1.0.7 (12) (version bump only) with Play privacy + App Store links live on both stores (Play 2026-12-11, App Store approved 2026-12-11) |
| Stocks: Gain & Loss | done 2026-12-10 | **Done 2026-12-11**: Play website 2026-12-11; 1.1.2 (13) (version bump only) with Play privacy + App Store links live on both stores (Play 2026-12-11, App Store approved 2026-12-11) |
| Pay Clock | done 2026-12-10 | **Left: iPhone 1.0.2 (16).** Play website done 2026-12-11; Android 1.0.2 (16) with Play privacy live on Play 2026-12-11 (version bump only); App Store links with iPhone 1.0.2 (16) after 1.0.0 is approved |
| Taiwan Entry Permit Helper | done 2026-12-10 | **Done 2026-12-11**: Play website + privacy 2026-12-11; 1.0.3 (17) with the App Store links live on both stores 2026-12-11 |
