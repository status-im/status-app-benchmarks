# Android — navigation response time

How quickly the Android app reacts when you tap to switch screens — for example,
tap **Wallet** and time until the Wallet screen is drawn. Tracked across builds so we
can see whether performance improves or regresses.

- **Lower is better.** Most points are the **median of 6 runs** on a **fresh account**
  (Samsung A36); charts that work differently (single cold samples, screens that are
  already there at the first screenshot) say so in their footnotes.
- Measured with a screenshot/pixel timer that reads the screen directly — the Qt UI's
  accessibility tree is unreliable for timing, so we don't rely on it.
- The timer takes screenshots one after another, so a reading moves in steps of one
  screenshot: the timer has about **0.55 s** resolution on the Samsung A36 (about
  0.45 s on the Redmi A5). A change smaller than one step is not a real signal. A
  screen that is already there at the first screenshot reads about 0.1 s whatever its
  real time, so read those values as "too fast to time", not as a precise time.
- Charts show the most recent builds; the x-axis is labelled by build
  (date · version/rc · short hash). Full history lives in
  [`data/android/`](../../data/android/).

## Navigation tabs

![Wallet navigation response time](./android_wallet_response_time.png)
![Settings navigation response time](./android_settings_response_time.png)
![Messages navigation response time](./android_messages_response_time.png)

> **Messages and Settings navigation are not a reliable trend yet.** Their timing is
> bimodal — most runs land near ~0.5 s, but some register the change on the very first
> screenshot (about 0.1 s), so a single build's summary can swing between the two (the
> Messages chart, plotted as the fastest of 6, jumps when a build happens to produce no
> sub-frame sample). The measurement is being made deterministic; until then read these
> two as indicative, not as a regression signal. The banded Wallet/Market charts are the
> trustworthy headline.

![Market navigation response time](./android_market_response_time.png)
![Communities navigation response time](./android_communities_response_time.png)

## First open

The session's *first* open of a screen includes one-time content construction, so it
is tracked separately from the warm navigation trend above. Each point is a
**single cold sample** — a session only has one first open. (It is not always slower
than warm navigation; Wallet's first open lands close to its warm time.)

![Wallet first open](./android_wallet_first_open.png)
![Messages first open](./android_messages_first_open.png)
![Settings first open](./android_settings_first_open.png)
![Market first open](./android_market_first_open.png)
![Communities first open](./android_communities_first_open.png)

## Settings sub-screens

Time from tapping an entry inside Settings until that screen is drawn. Every entry
on the Settings list is covered except **Wallet** (its measurement fails
consistently and is being investigated separately), **Sign out & Quit**
(destructive) and the backup banner (an action, not a screen).

> From the 2.38.0-rc.8 build onward these measurements confirm the *identity* of the
> arrived screen against a calibrated title region. Earlier points timed arrival
> correctly but used a weaker check that could not distinguish one sub-screen from
> another.

![Settings Profile response time](./android_settings_profile_response_time.png)
![Settings Password response time](./android_settings_password_response_time.png)
![Settings Messaging response time](./android_settings_messaging_response_time.png)
![Settings ENS usernames response time](./android_settings_ens_response_time.png)
![Settings Appearance response time](./android_settings_appearance_response_time.png)
![Settings Language & Currency response time](./android_settings_language_response_time.png)
![Settings Notifications response time](./android_settings_notifications_response_time.png)
![Settings Syncing response time](./android_settings_syncing_response_time.png)
![Settings Browser response time](./android_settings_browser_response_time.png)
![Settings Advanced response time](./android_settings_advanced_response_time.png)
![Settings About response time](./android_settings_about_response_time.png)
![Settings Communities response time](./android_settings_communities_response_time.png)
![Settings Keycard response time](./android_settings_keycard_response_time.png)
![Settings Privacy and security response time](./android_settings_privacy_response_time.png)
![Settings On-device backup response time](./android_settings_backup_response_time.png)

## Wallet actions

Time from tapping an action in the account view until its sheet/flow is drawn. The
action is opened once unmeasured first, so the samples reflect steady-state use.

![Wallet Receive response time](./android_wallet_receive_response_time.png)
![Wallet Send response time](./android_wallet_send_response_time.png)
![Wallet Swap response time](./android_wallet_swap_response_time.png)
![Wallet Buy response time](./android_wallet_buy_response_time.png)

> Receive and Buy are already there at the first screenshot, so their charts show the
> **fastest of 6**. Read them as "too fast to time", not as a precise time.

## Wallet accounts

Opening an account is measured as a **single cold sample** (repeat opens hit the
cached view and are there at the first screenshot); adding an account is a normal
6-run mean.

![Wallet account open response time](./android_wallet_account_open_response_time.png)
![Wallet Add account response time](./android_wallet_add_account_response_time.png)

## Cold opens

The app process is force-stopped and logged back in before **every** sample, so
each open pays full page construction (the same cold model Android's own
Macrobenchmark uses). Same fully-drawn criterion as the warm charts above, so
cold and warm are directly comparable: a gap between them is cache benefit, a
match means the screen is transition-dominated.

![Settings cold open](./android_settings_cold_open.png)
![Settings Appearance cold open](./android_settings_appearance_cold_open.png)

> Only the Settings cold opens are shown here. The nav-tab cold opens (Wallet,
> Messages, Market, Communities) were captured only on a pre-final build that has
> since been dropped from the dashboard, so they are pending re-measure on a
> current build.

## Communities directory (networked)

Time from arriving on Discover Communities until real card content replaces
the loading skeletons, and time to open the featured community from it. These
fetch live data from the community directory, so they vary with network and
backend state — expect more spread than the local-render charts.

![Communities directory content load](./android_communities_directory_load.png)
![Featured community open](./android_featured_community_open.png)

---

Generated by `scripts/benchmark.py` (the mobile chart path) from `data/android/`,
refreshed per release-candidate build. The desktop benchmarks and their charts are
unchanged — see the [repository README](../../README.md).

## Method changes

- **2026-12-11 — the phone lanes measure the profile the app creates by itself.**
  Since status-app `cbf5bf16` (2026-12-09) a first start on a fresh install opens the
  app on a profile without a password ("zero onboarding"); there is no Welcome screen.
  From this date every lane measures that profile. Earlier points used a profile created
  through onboarding with a password. The new profile shows a "Set password" banner and
  hides the full address of the user's own accounts. A new profile also opens on Messages,
  not Wallet (status-app `dc7e8ba4`, 2026-12-05). No lane published between 2026-12-05
  and this date. Readings before and after this date are not directly comparable. The
  cutover is also recorded in [`data/android/method_changes.csv`](../../data/android/method_changes.csv).

- **2026-10-02 — the scorecard reads no finer than the timer.**
  - Every row now comes from one build, named at the top of the card. A surface that
    build did not measure says "not measured on this build". It never shows a value
    from another build.
  - A change against the last release is shown only when it is at least one timer
    step (about 0.55 s on the A36). Smaller changes read "no measurable change". The
    old parity margins (5–8 %) were much finer than the timer can measure.
  - "Too fast to time" means the screen was ready at the first screenshot (under
    0.2 s) on every build in the last 14 days, and in the last release too. The row
    stays on the card.
  - The baseline is chosen automatically: the newest shipped release on GitHub that the
    A36 has measured on its current firmware (the phone's exact software build, because a
    firmware update changes the numbers by itself). Before, it was set by hand.

- **2026-08-10 — the measured screen region is now scaled to the phone.** The regions
  these timings are read from were defined in Samsung A36 pixels. On a smaller screen a
  region could run past the screen edge (the overflow was filled with black, diluting the
  change being detected) and in any case covered a different part of the layout, because
  the same pixel row sits further down a shorter screen. Regions are now scaled to
  whichever phone is measured. **The A36 is unaffected — it is the reference, so its
  regions are unchanged and its trend continues.** On the low-end phone (Redmi A5, charts
  in [`lowend/`](./lowend/)) this is a re-baseline: readings before and after this date are
  not directly comparable, and it is what makes the three in-Wallet tabs (Assets,
  Collectibles, History) measurable there at all — they had failed every run.

- **2026-06-17 — summary statistic switched from mean to median.** Each build is
  now summarised by the median of its runs (screens that are there at the first
  screenshot keep "fastest of"). Median is robust to one-off slow runs, so the trend reflects the
  app, not measurement noise. Recomputed from stored raw runs — not a
  re-measurement. A small downward step on a few earlier points is this change,
  not an app change.
