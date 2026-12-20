# Windows — performance benchmarks

Automated test suite performance tracking for the Windows desktop app.
Charts show data from the last 30 days — each point is one nightly run.
Load-time charts plot the average of runs per build. Lower is better.

> **Viewing charts:** Open the linked interactive charts below, or use the
> [dashboard](https://status-im.github.io/status-app-benchmarks/desktop/) on GitHub Pages.

Full CSV history: [`data/`](../../data/).

> **Baseline note:** A full 2.38.0 (`5f66de`) re-baseline is not available — benchmark user profiles are incompatible with the 2.38.0 binary, and wallet tab tests now wait for tab content. Nightly trend continues; non-tab scenarios still compare to 2.38.0 where valid. When **2.39.0** ships, **2.38.2** becomes the new baseline — see [`BASELINE_2.39.md`](./BASELINE_2.39.md).

**Last run** · Dec 20, 2026 · [`3e6cbee`](https://github.com/status-im/status-app/commit/3e6cbee5d78e231aa346c0bb967399d3d56be20f)

## Send timing

Latest time until the message is **Visible** in the chat, **Sent** (one tick), and **Delivered** (two ticks). Interactive table: [send-timing.html](send-timing.html).

| Scenario | Visible | Sent | Delivered | Commit | Date |
|----------|---------|------|-----------|--------|------|
| 1000-character text in a 3-person group | 1.165s | 1.974s | 3.199s | 3e6cbee | 2026-12-20 |
| a 5-image album in a 3-person group | 2.234s | 3.431s | 4.062s | 3e6cbee | 2026-12-20 |
| a GIF in a 3-person group | 0.957s | 2.327s | 2.775s | 3e6cbee | 2026-12-20 |
| 10 texts with 0.5s delay in a 3-person group | 1.184s | 2.075s | 2.984s | 3e6cbee | 2026-12-20 |
| 1000-character text in a 1-on-1 chat | 1.104s | 2.098s | 2.708s | 3e6cbee | 2026-12-20 |
| a 5-image album in a 1-on-1 chat | 2.152s | 3.744s | 4.540s | 3e6cbee | 2026-12-20 |
| a GIF in a 1-on-1 chat | 0.958s | 2.272s | 2.738s | 3e6cbee | 2026-12-20 |
| 10 texts with 0.5s delay in a 1-on-1 chat | 1.202s | 2.135s | 2.941s | 3e6cbee | 2026-12-20 |
| 1000-character text in a community #general channel | 1.152s | 2.021s | 5.219s | 3e6cbee | 2026-12-20 |
| a 5-image album in a community #general channel | 2.428s | 4.621s | 8.649s | 3e6cbee | 2026-12-20 |
| a GIF in a community #general channel | 1.343s | 2.897s | 6.725s | 3e6cbee | 2026-12-20 |
| 10 texts with 0.5s delay in a community #general channel | 1.677s | 3.057s | 7.634s | 3e6cbee | 2026-12-20 |

## Scenario summary

Latest result for every tested scenario. Speed categories:

**<0.5s Fast** · **0.5–0.9s Ok** · **0.9–1.0s Near ok** · **>1.0s Slow**

Reference parity (where shown) means the latest value is within ±15% of 2.38.0. Wallet tab scenarios show **no baseline** because the e2e test now waits for tab content (Jul 2026).

| User profile | Area | Scenario | Load time / Speed | vs 2.38.0 | CPU | RAM | Measured |
|--------------|------|----------|-------------------|-----------|-----|-----|----------|
| New user profile | Wallet | Time to open Wallet for the first time after login | 1.425s · Slow | +1.053s slower | 52.2% | 517.7 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Wallet | Time to reopen Wallet in the same session | 0.683s · Ok | +0.304s slower | 58.0% | 555.3 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Wallet | Time to open a Wallet account for the first time in the session | 0.526s · Ok | +0.369s slower | 46.0% | 576.6 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Wallet | Time to open the Add account modal for the first time in the session | 0.803s · Ok | +0.192s slower | 77.1% | 613.8 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Wallet | Time to reopen the Add account modal in the same session | 0.797s · Ok | +0.383s slower | 62.2% | 623.5 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Wallet | Time to open the Receive modal for the first time in the session | 0.710s · Ok | +0.239s slower | 49.3% | 590.7 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Wallet | Time to reopen the Receive modal in the same session | 0.564s · Ok | +0.262s slower | 61.3% | 601.8 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Wallet | Time to open the Send modal for the first time in the session | 1.156s · Slow | +0.268s slower | 32.0% | 595.2 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Wallet | Time to reopen the Send modal in the same session | 0.726s · Ok | +0.228s slower | 66.9% | 605.6 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Wallet | Time to open the Swap modal for the first time in the session | 0.610s · Ok | -0.949s faster | 50.9% | 598.2 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Wallet | Time to reopen the Swap modal in the same session | 0.572s · Ok | parity | 47.1% | 626.7 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Wallet | Time to open the Assets tab for the first time in the session | 0.592s · Ok | no baseline | 24.9% | 546.8 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Wallet | Time to reopen the Assets tab in the same session | 0.755s · Ok | no baseline | 46.3% | 511.1 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Wallet | Time to open the Collectibles tab for the first time in the session | 0.708s · Ok | no baseline | 54.1% | 612.3 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Wallet | Time to reopen the Collectibles tab in the same session | 0.607s · Ok | no baseline | 44.7% | 623.0 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Wallet | Time to open the History tab for the first time in the session | 0.708s · Ok | no baseline | 51.7% | 613.0 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Wallet | Time to reopen the History tab in the same session | 0.536s · Ok | no baseline | 54.8% | 618.4 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Messenger | Time to Visible after sending 1000-character text in a 3-person group | 1.165s · Slow | no baseline | 52.9% | 662.7 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Messenger | Time to Sent after sending 1000-character text in a 3-person group | 1.974s · Slow | no baseline | 22.6% | 662.7 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Messenger | Time to Delivered after sending 1000-character text in a 3-person group | 3.199s · Slow | no baseline | 26.5% | 662.8 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Messenger | Time to Visible after sending a 5-image album in a 3-person group | 2.234s · Slow | no baseline | 39.7% | 652.2 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Messenger | Time to Sent after sending a 5-image album in a 3-person group | 3.431s · Slow | no baseline | 22.3% | 641.3 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Messenger | Time to Delivered after sending a 5-image album in a 3-person group | 4.062s · Slow | no baseline | 18.8% | 606.8 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Messenger | Time to Visible after sending a GIF in a 3-person group | 0.957s · Near ok | no baseline | 31.5% | 598.5 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Messenger | Time to Sent after sending a GIF in a 3-person group | 2.327s · Slow | no baseline | 22.5% | 598.3 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Messenger | Time to Delivered after sending a GIF in a 3-person group | 2.775s · Slow | no baseline | 23.4% | 599.4 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Messenger | Time to Visible after sending 10 texts with 0.5s delay in a 3-person group | 1.184s · Slow | no baseline | 50.3% | 593.1 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Messenger | Time to Sent after sending 10 texts with 0.5s delay in a 3-person group | 2.075s · Slow | no baseline | 23.6% | 593.3 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Messenger | Time to Delivered after sending 10 texts with 0.5s delay in a 3-person group | 2.984s · Slow | no baseline | 24.9% | 593.6 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Messenger | Time to Visible after sending 1000-character text in a 1-on-1 chat | 1.104s · Slow | no baseline | 56.4% | 644.7 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Messenger | Time to Sent after sending 1000-character text in a 1-on-1 chat | 2.098s · Slow | no baseline | 22.5% | 630.9 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Messenger | Time to Delivered after sending 1000-character text in a 1-on-1 chat | 2.708s · Slow | no baseline | 17.1% | 618.1 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Messenger | Time to Visible after sending a 5-image album in a 1-on-1 chat | 2.152s · Slow | no baseline | 40.9% | 585.0 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Messenger | Time to Sent after sending a 5-image album in a 1-on-1 chat | 3.744s · Slow | no baseline | 20.3% | 566.4 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Messenger | Time to Delivered after sending a 5-image album in a 1-on-1 chat | 4.540s · Slow | no baseline | 15.0% | 563.7 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Messenger | Time to Visible after sending a GIF in a 1-on-1 chat | 0.958s · Near ok | no baseline | 21.9% | 563.9 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Messenger | Time to Sent after sending a GIF in a 1-on-1 chat | 2.272s · Slow | no baseline | 27.9% | 564.0 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Messenger | Time to Delivered after sending a GIF in a 1-on-1 chat | 2.738s · Slow | no baseline | 22.5% | 564.5 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Messenger | Time to Visible after sending 10 texts with 0.5s delay in a 1-on-1 chat | 1.202s · Slow | no baseline | 48.7% | 565.7 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Messenger | Time to Sent after sending 10 texts with 0.5s delay in a 1-on-1 chat | 2.135s · Slow | no baseline | 23.6% | 564.8 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Messenger | Time to Delivered after sending 10 texts with 0.5s delay in a 1-on-1 chat | 2.941s · Slow | no baseline | 23.8% | 564.9 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Communities | Time to Visible after sending 1000-character text in a community #general channel | 1.152s · Slow | no baseline | 60.1% | 587.0 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Communities | Time to Sent after sending 1000-character text in a community #general channel | 2.021s · Slow | no baseline | 22.0% | 587.0 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Communities | Time to Delivered after sending 1000-character text in a community #general channel | 5.219s · Slow | no baseline | 24.4% | 590.0 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Communities | Time to Visible after sending a 5-image album in a community #general channel | 2.428s · Slow | no baseline | 38.5% | 613.4 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Communities | Time to Sent after sending a 5-image album in a community #general channel | 4.621s · Slow | no baseline | 23.0% | 609.2 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Communities | Time to Delivered after sending a 5-image album in a community #general channel | 8.649s · Slow | no baseline | 23.4% | 609.3 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Communities | Time to Visible after sending a GIF in a community #general channel | 1.343s · Slow | no baseline | 29.6% | 610.0 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Communities | Time to Sent after sending a GIF in a community #general channel | 2.897s · Slow | no baseline | 22.8% | 610.1 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Communities | Time to Delivered after sending a GIF in a community #general channel | 6.725s · Slow | no baseline | 21.1% | 611.1 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Communities | Time to Visible after sending 10 texts with 0.5s delay in a community #general channel | 1.677s · Slow | no baseline | 40.8% | 582.3 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Communities | Time to Sent after sending 10 texts with 0.5s delay in a community #general channel | 3.057s · Slow | no baseline | 25.0% | 579.8 MB | 3e6cbee<br>2026-12-20 |
| New user profile | Communities | Time to Delivered after sending 10 texts with 0.5s delay in a community #general channel | 7.634s · Slow | no baseline | 23.9% | 574.7 MB | 3e6cbee<br>2026-12-20 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open Wallet for the first time after login | 1.171s · Slow | +0.687s slower | 56.1% | 463.2 MB | 3e6cbee<br>2026-12-20 |
| Returning user (semi-heavy wallet account) | Wallet | Time to reopen Wallet in the same session | 0.667s · Ok | +0.087s slower | 61.7% | 491.9 MB | 3e6cbee<br>2026-12-20 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open a Wallet account for the first time in the session | 0.591s · Ok | +0.189s slower | 50.8% | 474.2 MB | 3e6cbee<br>2026-12-20 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open the Add account modal for the first time in the session | 0.775s · Ok | parity | 62.2% | 482.0 MB | 3e6cbee<br>2026-12-20 |
| Returning user (semi-heavy wallet account) | Wallet | Time to reopen the Add account modal in the same session | 0.682s · Ok | +0.217s slower | 60.5% | 496.7 MB | 3e6cbee<br>2026-12-20 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open the Receive modal for the first time in the session | 0.591s · Ok | -0.331s faster | 43.5% | 474.2 MB | 3e6cbee<br>2026-12-20 |
| Returning user (semi-heavy wallet account) | Wallet | Time to reopen the Receive modal in the same session | 0.583s · Ok | +0.220s slower | 64.4% | 498.3 MB | 3e6cbee<br>2026-12-20 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open the Send modal for the first time in the session | 1.364s · Slow | -0.426s faster | 52.1% | 469.6 MB | 3e6cbee<br>2026-12-20 |
| Returning user (semi-heavy wallet account) | Wallet | Time to reopen the Send modal in the same session | 0.743s · Ok | parity | 64.5% | 480.8 MB | 3e6cbee<br>2026-12-20 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open the Swap modal for the first time in the session | 0.577s · Ok | -0.790s faster | 45.1% | 468.0 MB | 3e6cbee<br>2026-12-20 |
| Returning user (semi-heavy wallet account) | Wallet | Time to reopen the Swap modal in the same session | 0.787s · Ok | +0.255s slower | 66.4% | 602.8 MB | 3e6cbee<br>2026-12-20 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open the Assets tab for the first time in the session | 0.533s · Ok | no baseline | 22.7% | 477.1 MB | 3e6cbee<br>2026-12-20 |
| Returning user (semi-heavy wallet account) | Wallet | Time to reopen the Assets tab in the same session | 1.490s · Slow | no baseline | 52.9% | 535.3 MB | 3e6cbee<br>2026-12-20 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open the Collectibles tab for the first time in the session | 1.323s · Slow | no baseline | 66.5% | 515.1 MB | 3e6cbee<br>2026-12-20 |
| Returning user (semi-heavy wallet account) | Wallet | Time to reopen the Collectibles tab in the same session | 0.857s · Ok | no baseline | 46.2% | 542.0 MB | 3e6cbee<br>2026-12-20 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open the History tab for the first time in the session | 0.858s · Ok | no baseline | 69.6% | 516.2 MB | 3e6cbee<br>2026-12-20 |
| Returning user (semi-heavy wallet account) | Wallet | Time to reopen the History tab in the same session | 0.817s · Ok | no baseline | 75.1% | 542.9 MB | 3e6cbee<br>2026-12-20 |
| Returning user (heavy account from Alex) | Wallet | Time to open Wallet for the first time after login | 1.279s · Slow | +1.054s slower | 64.9% | 471.3 MB | 3e6cbee<br>2026-12-20 |
| Returning user (heavy account from Alex) | Wallet | Time to reopen Wallet in the same session | 0.736s · Ok | +0.153s slower | 63.3% | 516.0 MB | 3e6cbee<br>2026-12-20 |
| Returning user (heavy account from Alex) | Wallet | Time to open a Wallet account for the first time in the session | 1.355s · Slow | +1.008s slower | 94.1% | 499.1 MB | 3e6cbee<br>2026-12-20 |
| Returning user (heavy account from Alex) | Wallet | Time to open the Add account modal for the first time in the session | 1.222s · Slow | +0.413s slower | 85.8% | 492.5 MB | 3e6cbee<br>2026-12-20 |
| Returning user (heavy account from Alex) | Wallet | Time to reopen the Add account modal in the same session | 0.942s · Near ok | +0.507s slower | 74.3% | 531.6 MB | 3e6cbee<br>2026-12-20 |
| Returning user (heavy account from Alex) | Wallet | Time to open the Receive modal for the first time in the session | 0.828s · Ok | parity | 72.2% | 495.4 MB | 3e6cbee<br>2026-12-20 |
| Returning user (heavy account from Alex) | Wallet | Time to reopen the Receive modal in the same session | 0.729s · Ok | +0.401s slower | 73.9% | 520.9 MB | 3e6cbee<br>2026-12-20 |
| Returning user (heavy account from Alex) | Wallet | Time to open the Send modal for the first time in the session | 1.684s · Slow | parity | 60.7% | 494.8 MB | 3e6cbee<br>2026-12-20 |
| Returning user (heavy account from Alex) | Wallet | Time to reopen the Send modal in the same session | 1.004s · Slow | +0.341s slower | 70.4% | 507.9 MB | 3e6cbee<br>2026-12-20 |
| Returning user (heavy account from Alex) | Wallet | Time to open the Swap modal for the first time in the session | 1.294s · Slow | parity | 90.1% | 505.0 MB | 3e6cbee<br>2026-12-20 |
| Returning user (heavy account from Alex) | Wallet | Time to reopen the Swap modal in the same session | 0.962s · Near ok | +0.448s slower | 72.9% | 619.8 MB | 3e6cbee<br>2026-12-20 |
| Returning user (heavy account from Alex) | Wallet | Time to open the Assets tab for the first time in the session | 1.708s · Slow | no baseline | 83.0% | 527.0 MB | 3e6cbee<br>2026-12-20 |
| Returning user (heavy account from Alex) | Wallet | Time to reopen the Assets tab in the same session | 2.254s · Slow | no baseline | 72.3% | 612.2 MB | 3e6cbee<br>2026-12-20 |
| Returning user (heavy account from Alex) | Wallet | Time to open the Collectibles tab for the first time in the session | 6.676s · Slow | no baseline | 84.5% | 591.9 MB | 3e6cbee<br>2026-12-20 |
| Returning user (heavy account from Alex) | Wallet | Time to reopen the Collectibles tab in the same session | 1.440s · Slow | no baseline | 66.5% | 612.2 MB | 3e6cbee<br>2026-12-20 |
| Returning user (heavy account from Alex) | Wallet | Time to open the History tab for the first time in the session | 0.949s · Near ok | no baseline | 88.5% | 471.6 MB | 3e6cbee<br>2026-12-20 |
| Returning user (heavy account from Alex) | Wallet | Time to reopen the History tab in the same session | 0.940s · Near ok | no baseline | 79.4% | 537.2 MB | 3e6cbee<br>2026-12-20 |
| Returning user (Status community member) | Communities | Time to open Status community for the first time after login | 2.270s · Slow | -1.505s faster | 61.5% | 524.3 MB | 3e6cbee<br>2026-12-20 |
| Returning user (Status community member) | Communities | Time to reopen Status community in the same session | 2.735s · Slow | +0.633s slower | 28.4% | 538.1 MB | 3e6cbee<br>2026-12-20 |

## New user profile

Newly created profiles with no pre-seeded data. Wallet scenarios use one fresh user; messenger send timing uses 1-on-1 and 3-person group chats; community send timing uses one joined community on #general.

### User data profile

- **Stored data:** No pre-seeded data
- **Wallet:** 1 wallet accounts · 0 tokens with balance > 0 · 0 NFTs · 0 transactions
- **Messenger:** 1 1-on-1 chats · 1 group chats
- **Communities:** 1 joined communities · 0 spectated communities

### Wallet

- [Time to open Wallet for the first time after login](charts/wallet_first_open_time_fresh.html)

- [CPU usage while opening Wallet for the first time after login](charts/wallet_first_open_cpu_fresh.html)

- [RAM usage while opening Wallet for the first time after login](charts/wallet_first_open_ram_fresh.html)

- [Time to reopen Wallet in the same session](charts/wallet_repeat_open_time_fresh.html)

- [CPU usage while reopening Wallet in the same session](charts/wallet_repeat_open_cpu_fresh.html)

- [RAM usage while reopening Wallet in the same session](charts/wallet_repeat_open_ram_fresh.html)

- [Time to open a Wallet account for the first time in the session](charts/wallet_account_first_open_time_fresh.html)

- [CPU usage while opening a Wallet account for the first time in the session](charts/wallet_account_first_open_cpu_fresh.html)

- [RAM usage while opening a Wallet account for the first time in the session](charts/wallet_account_first_open_ram_fresh.html)

- [Time to open the Add account modal for the first time in the session](charts/wallet_add_account_first_open_time_fresh.html)

- [CPU usage while opening the Add account modal for the first time in the session](charts/wallet_add_account_first_open_cpu_fresh.html)

- [RAM usage while opening the Add account modal for the first time in the session](charts/wallet_add_account_first_open_ram_fresh.html)

- [Time to reopen the Add account modal in the same session](charts/wallet_add_account_time_fresh.html)

- [CPU usage while reopening the Add account modal in the same session](charts/wallet_add_account_cpu_fresh.html)

- [RAM usage while reopening the Add account modal in the same session](charts/wallet_add_account_ram_fresh.html)

- [Time to open the Receive modal for the first time in the session](charts/wallet_receive_first_open_time_fresh.html)

- [CPU usage while opening the Receive modal for the first time in the session](charts/wallet_receive_first_open_cpu_fresh.html)

- [RAM usage while opening the Receive modal for the first time in the session](charts/wallet_receive_first_open_ram_fresh.html)

- [Time to reopen the Receive modal in the same session](charts/wallet_receive_time_fresh.html)

- [CPU usage while reopening the Receive modal in the same session](charts/wallet_receive_cpu_fresh.html)

- [RAM usage while reopening the Receive modal in the same session](charts/wallet_receive_ram_fresh.html)

- [Time to open the Send modal for the first time in the session](charts/wallet_send_first_open_time_fresh.html)

- [CPU usage while opening the Send modal for the first time in the session](charts/wallet_send_first_open_cpu_fresh.html)

- [RAM usage while opening the Send modal for the first time in the session](charts/wallet_send_first_open_ram_fresh.html)

- [Time to reopen the Send modal in the same session](charts/wallet_send_time_fresh.html)

- [CPU usage while reopening the Send modal in the same session](charts/wallet_send_cpu_fresh.html)

- [RAM usage while reopening the Send modal in the same session](charts/wallet_send_ram_fresh.html)

- [Time to open the Swap modal for the first time in the session](charts/wallet_swap_first_open_time_fresh.html)

- [CPU usage while opening the Swap modal for the first time in the session](charts/wallet_swap_first_open_cpu_fresh.html)

- [RAM usage while opening the Swap modal for the first time in the session](charts/wallet_swap_first_open_ram_fresh.html)

- [Time to reopen the Swap modal in the same session](charts/wallet_swap_time_fresh.html)

- [CPU usage while reopening the Swap modal in the same session](charts/wallet_swap_cpu_fresh.html)

- [RAM usage while reopening the Swap modal in the same session](charts/wallet_swap_ram_fresh.html)

- [Time to open the Assets tab for the first time in the session](charts/wallet_assets_tab_first_open_time_fresh.html)

- [CPU usage while opening the Assets tab for the first time in the session](charts/wallet_assets_tab_first_open_cpu_fresh.html)

- [RAM usage while opening the Assets tab for the first time in the session](charts/wallet_assets_tab_first_open_ram_fresh.html)

- [Time to reopen the Assets tab in the same session](charts/wallet_assets_tab_time_fresh.html)

- [CPU usage while reopening the Assets tab in the same session](charts/wallet_assets_tab_cpu_fresh.html)

- [RAM usage while reopening the Assets tab in the same session](charts/wallet_assets_tab_ram_fresh.html)

- [Time to open the Collectibles tab for the first time in the session](charts/wallet_collectibles_tab_first_open_time_fresh.html)

- [CPU usage while opening the Collectibles tab for the first time in the session](charts/wallet_collectibles_tab_first_open_cpu_fresh.html)

- [RAM usage while opening the Collectibles tab for the first time in the session](charts/wallet_collectibles_tab_first_open_ram_fresh.html)

- [Time to reopen the Collectibles tab in the same session](charts/wallet_collectibles_tab_time_fresh.html)

- [CPU usage while reopening the Collectibles tab in the same session](charts/wallet_collectibles_tab_cpu_fresh.html)

- [RAM usage while reopening the Collectibles tab in the same session](charts/wallet_collectibles_tab_ram_fresh.html)

- [Time to open the History tab for the first time in the session](charts/wallet_activity_tab_first_open_time_fresh.html)

- [CPU usage while opening the History tab for the first time in the session](charts/wallet_activity_tab_first_open_cpu_fresh.html)

- [RAM usage while opening the History tab for the first time in the session](charts/wallet_activity_tab_first_open_ram_fresh.html)

- [Time to reopen the History tab in the same session](charts/wallet_activity_tab_time_fresh.html)

- [CPU usage while reopening the History tab in the same session](charts/wallet_activity_tab_cpu_fresh.html)

- [RAM usage while reopening the History tab in the same session](charts/wallet_activity_tab_ram_fresh.html)

### Messenger

**Visible** is the time from pressing Send until the outgoing message appears in the chat view, before ticks. **Sent** is the time from pressing Send until the outgoing message shows one tick (published to the network). **Delivered** is the time from pressing Send until two ticks (a recipient acknowledged it); this includes time to Sent.

- [Time to Visible after sending 1000-character text in a 3-person group](charts/group_chat_plain_text_visible_time.html)

- [CPU usage while waiting for Visible after sending 1000-character text](charts/group_chat_plain_text_visible_cpu.html)

- [RAM usage while waiting for Visible after sending 1000-character text](charts/group_chat_plain_text_visible_ram.html)

- [Time to Sent after sending 1000-character text in a 3-person group](charts/group_chat_plain_text_sent_time.html)

- [CPU usage while waiting for Sent after sending 1000-character text](charts/group_chat_plain_text_sent_cpu.html)

- [RAM usage while waiting for Sent after sending 1000-character text](charts/group_chat_plain_text_sent_ram.html)

- [Time to Delivered after sending 1000-character text in a 3-person group](charts/group_chat_plain_text_delivered_time.html)

- [CPU usage while waiting for Delivered after sending 1000-character text](charts/group_chat_plain_text_delivered_cpu.html)

- [RAM usage while waiting for Delivered after sending 1000-character text](charts/group_chat_plain_text_delivered_ram.html)

- [Time to Visible after sending a 5-image album in a 3-person group](charts/group_chat_album_visible_time.html)

- [CPU usage while waiting for Visible after sending a 5-image album](charts/group_chat_album_visible_cpu.html)

- [RAM usage while waiting for Visible after sending a 5-image album](charts/group_chat_album_visible_ram.html)

- [Time to Sent after sending a 5-image album in a 3-person group](charts/group_chat_album_sent_time.html)

- [CPU usage while waiting for Sent after sending a 5-image album](charts/group_chat_album_sent_cpu.html)

- [RAM usage while waiting for Sent after sending a 5-image album](charts/group_chat_album_sent_ram.html)

- [Time to Delivered after sending a 5-image album in a 3-person group](charts/group_chat_album_delivered_time.html)

- [CPU usage while waiting for Delivered after sending a 5-image album](charts/group_chat_album_delivered_cpu.html)

- [RAM usage while waiting for Delivered after sending a 5-image album](charts/group_chat_album_delivered_ram.html)

- [Time to Visible after sending a GIF in a 3-person group](charts/group_chat_gif_visible_time.html)

- [CPU usage while waiting for Visible after sending a GIF](charts/group_chat_gif_visible_cpu.html)

- [RAM usage while waiting for Visible after sending a GIF](charts/group_chat_gif_visible_ram.html)

- [Time to Sent after sending a GIF in a 3-person group](charts/group_chat_gif_sent_time.html)

- [CPU usage while waiting for Sent after sending a GIF](charts/group_chat_gif_sent_cpu.html)

- [RAM usage while waiting for Sent after sending a GIF](charts/group_chat_gif_sent_ram.html)

- [Time to Delivered after sending a GIF in a 3-person group](charts/group_chat_gif_delivered_time.html)

- [CPU usage while waiting for Delivered after sending a GIF](charts/group_chat_gif_delivered_cpu.html)

- [RAM usage while waiting for Delivered after sending a GIF](charts/group_chat_gif_delivered_ram.html)

- [Time to Visible after sending 10 texts with 0.5s delay in a 3-person group](charts/group_chat_burst_visible_time.html)

- [CPU usage while waiting for Visible after sending 10 texts with 0.5s delay](charts/group_chat_burst_visible_cpu.html)

- [RAM usage while waiting for Visible after sending 10 texts with 0.5s delay](charts/group_chat_burst_visible_ram.html)

- [Time to Sent after sending 10 texts with 0.5s delay in a 3-person group](charts/group_chat_burst_sent_time.html)

- [CPU usage while waiting for Sent after sending 10 texts with 0.5s delay](charts/group_chat_burst_sent_cpu.html)

- [RAM usage while waiting for Sent after sending 10 texts with 0.5s delay](charts/group_chat_burst_sent_ram.html)

- [Time to Delivered after sending 10 texts with 0.5s delay in a 3-person group](charts/group_chat_burst_delivered_time.html)

- [CPU usage while waiting for Delivered after sending 10 texts with 0.5s delay](charts/group_chat_burst_delivered_cpu.html)

- [RAM usage while waiting for Delivered after sending 10 texts with 0.5s delay](charts/group_chat_burst_delivered_ram.html)

- [Time to Visible after sending 1000-character text in a 1-on-1 chat](charts/direct_chat_plain_text_visible_time.html)

- [CPU usage while waiting for Visible after sending 1000-character text](charts/direct_chat_plain_text_visible_cpu.html)

- [RAM usage while waiting for Visible after sending 1000-character text](charts/direct_chat_plain_text_visible_ram.html)

- [Time to Sent after sending 1000-character text in a 1-on-1 chat](charts/direct_chat_plain_text_sent_time.html)

- [CPU usage while waiting for Sent after sending 1000-character text](charts/direct_chat_plain_text_sent_cpu.html)

- [RAM usage while waiting for Sent after sending 1000-character text](charts/direct_chat_plain_text_sent_ram.html)

- [Time to Delivered after sending 1000-character text in a 1-on-1 chat](charts/direct_chat_plain_text_delivered_time.html)

- [CPU usage while waiting for Delivered after sending 1000-character text](charts/direct_chat_plain_text_delivered_cpu.html)

- [RAM usage while waiting for Delivered after sending 1000-character text](charts/direct_chat_plain_text_delivered_ram.html)

- [Time to Visible after sending a 5-image album in a 1-on-1 chat](charts/direct_chat_album_visible_time.html)

- [CPU usage while waiting for Visible after sending a 5-image album](charts/direct_chat_album_visible_cpu.html)

- [RAM usage while waiting for Visible after sending a 5-image album](charts/direct_chat_album_visible_ram.html)

- [Time to Sent after sending a 5-image album in a 1-on-1 chat](charts/direct_chat_album_sent_time.html)

- [CPU usage while waiting for Sent after sending a 5-image album](charts/direct_chat_album_sent_cpu.html)

- [RAM usage while waiting for Sent after sending a 5-image album](charts/direct_chat_album_sent_ram.html)

- [Time to Delivered after sending a 5-image album in a 1-on-1 chat](charts/direct_chat_album_delivered_time.html)

- [CPU usage while waiting for Delivered after sending a 5-image album](charts/direct_chat_album_delivered_cpu.html)

- [RAM usage while waiting for Delivered after sending a 5-image album](charts/direct_chat_album_delivered_ram.html)

- [Time to Visible after sending a GIF in a 1-on-1 chat](charts/direct_chat_gif_visible_time.html)

- [CPU usage while waiting for Visible after sending a GIF](charts/direct_chat_gif_visible_cpu.html)

- [RAM usage while waiting for Visible after sending a GIF](charts/direct_chat_gif_visible_ram.html)

- [Time to Sent after sending a GIF in a 1-on-1 chat](charts/direct_chat_gif_sent_time.html)

- [CPU usage while waiting for Sent after sending a GIF](charts/direct_chat_gif_sent_cpu.html)

- [RAM usage while waiting for Sent after sending a GIF](charts/direct_chat_gif_sent_ram.html)

- [Time to Delivered after sending a GIF in a 1-on-1 chat](charts/direct_chat_gif_delivered_time.html)

- [CPU usage while waiting for Delivered after sending a GIF](charts/direct_chat_gif_delivered_cpu.html)

- [RAM usage while waiting for Delivered after sending a GIF](charts/direct_chat_gif_delivered_ram.html)

- [Time to Visible after sending 10 texts with 0.5s delay in a 1-on-1 chat](charts/direct_chat_burst_visible_time.html)

- [CPU usage while waiting for Visible after sending 10 texts with 0.5s delay](charts/direct_chat_burst_visible_cpu.html)

- [RAM usage while waiting for Visible after sending 10 texts with 0.5s delay](charts/direct_chat_burst_visible_ram.html)

- [Time to Sent after sending 10 texts with 0.5s delay in a 1-on-1 chat](charts/direct_chat_burst_sent_time.html)

- [CPU usage while waiting for Sent after sending 10 texts with 0.5s delay](charts/direct_chat_burst_sent_cpu.html)

- [RAM usage while waiting for Sent after sending 10 texts with 0.5s delay](charts/direct_chat_burst_sent_ram.html)

- [Time to Delivered after sending 10 texts with 0.5s delay in a 1-on-1 chat](charts/direct_chat_burst_delivered_time.html)

- [CPU usage while waiting for Delivered after sending 10 texts with 0.5s delay](charts/direct_chat_burst_delivered_cpu.html)

- [RAM usage while waiting for Delivered after sending 10 texts with 0.5s delay](charts/direct_chat_burst_delivered_ram.html)

### Communities

**Visible** is the time from pressing Send until the outgoing message appears in the chat view, before ticks. **Sent** is the time from pressing Send until the outgoing message shows one tick (published to the network). **Delivered** is the time from pressing Send until two ticks (a recipient acknowledged it); this includes time to Sent.

- [Time to Visible after sending 1000-character text in a community #general channel](charts/community_general_plain_text_visible_time.html)

- [CPU usage while waiting for Visible after sending 1000-character text](charts/community_general_plain_text_visible_cpu.html)

- [RAM usage while waiting for Visible after sending 1000-character text](charts/community_general_plain_text_visible_ram.html)

- [Time to Sent after sending 1000-character text in a community #general channel](charts/community_general_plain_text_sent_time.html)

- [CPU usage while waiting for Sent after sending 1000-character text](charts/community_general_plain_text_sent_cpu.html)

- [RAM usage while waiting for Sent after sending 1000-character text](charts/community_general_plain_text_sent_ram.html)

- [Time to Delivered after sending 1000-character text in a community #general channel](charts/community_general_plain_text_delivered_time.html)

- [CPU usage while waiting for Delivered after sending 1000-character text](charts/community_general_plain_text_delivered_cpu.html)

- [RAM usage while waiting for Delivered after sending 1000-character text](charts/community_general_plain_text_delivered_ram.html)

- [Time to Visible after sending a 5-image album in a community #general channel](charts/community_general_album_visible_time.html)

- [CPU usage while waiting for Visible after sending a 5-image album](charts/community_general_album_visible_cpu.html)

- [RAM usage while waiting for Visible after sending a 5-image album](charts/community_general_album_visible_ram.html)

- [Time to Sent after sending a 5-image album in a community #general channel](charts/community_general_album_sent_time.html)

- [CPU usage while waiting for Sent after sending a 5-image album](charts/community_general_album_sent_cpu.html)

- [RAM usage while waiting for Sent after sending a 5-image album](charts/community_general_album_sent_ram.html)

- [Time to Delivered after sending a 5-image album in a community #general channel](charts/community_general_album_delivered_time.html)

- [CPU usage while waiting for Delivered after sending a 5-image album](charts/community_general_album_delivered_cpu.html)

- [RAM usage while waiting for Delivered after sending a 5-image album](charts/community_general_album_delivered_ram.html)

- [Time to Visible after sending a GIF in a community #general channel](charts/community_general_gif_visible_time.html)

- [CPU usage while waiting for Visible after sending a GIF](charts/community_general_gif_visible_cpu.html)

- [RAM usage while waiting for Visible after sending a GIF](charts/community_general_gif_visible_ram.html)

- [Time to Sent after sending a GIF in a community #general channel](charts/community_general_gif_sent_time.html)

- [CPU usage while waiting for Sent after sending a GIF](charts/community_general_gif_sent_cpu.html)

- [RAM usage while waiting for Sent after sending a GIF](charts/community_general_gif_sent_ram.html)

- [Time to Delivered after sending a GIF in a community #general channel](charts/community_general_gif_delivered_time.html)

- [CPU usage while waiting for Delivered after sending a GIF](charts/community_general_gif_delivered_cpu.html)

- [RAM usage while waiting for Delivered after sending a GIF](charts/community_general_gif_delivered_ram.html)

- [Time to Visible after sending 10 texts with 0.5s delay in a community #general channel](charts/community_general_burst_visible_time.html)

- [CPU usage while waiting for Visible after sending 10 texts with 0.5s delay](charts/community_general_burst_visible_cpu.html)

- [RAM usage while waiting for Visible after sending 10 texts with 0.5s delay](charts/community_general_burst_visible_ram.html)

- [Time to Sent after sending 10 texts with 0.5s delay in a community #general channel](charts/community_general_burst_sent_time.html)

- [CPU usage while waiting for Sent after sending 10 texts with 0.5s delay](charts/community_general_burst_sent_cpu.html)

- [RAM usage while waiting for Sent after sending 10 texts with 0.5s delay](charts/community_general_burst_sent_ram.html)

- [Time to Delivered after sending 10 texts with 0.5s delay in a community #general channel](charts/community_general_burst_delivered_time.html)

- [CPU usage while waiting for Delivered after sending 10 texts with 0.5s delay](charts/community_general_burst_delivered_cpu.html)

- [RAM usage while waiting for Delivered after sending 10 texts with 0.5s delay](charts/community_general_burst_delivered_ram.html)

## Returning user (semi-heavy wallet account)

Returning user with semi-heavy wallet account (~34 MB user data).

### User data profile

- **Stored data:** ~34 MB
- **Wallet:** 3 wallet accounts · 83 tokens with balance > 0 · 166 NFTs · 736 transactions
- **Messenger:** 0 1-on-1 chats · 0 group chats
- **Communities:** 0 joined communities · 0 spectated communities

### Wallet

- [Time to open Wallet for the first time after login](charts/wallet_first_open_time_wallet_load.html)

- [CPU usage while opening Wallet for the first time after login](charts/wallet_first_open_cpu_wallet_load.html)

- [RAM usage while opening Wallet for the first time after login](charts/wallet_first_open_ram_wallet_load.html)

- [Time to reopen Wallet in the same session](charts/wallet_repeat_open_time_wallet_load.html)

- [CPU usage while reopening Wallet in the same session](charts/wallet_repeat_open_cpu_wallet_load.html)

- [RAM usage while reopening Wallet in the same session](charts/wallet_repeat_open_ram_wallet_load.html)

- [Time to open a Wallet account for the first time in the session](charts/wallet_account_first_open_time_wallet_load.html)

- [CPU usage while opening a Wallet account for the first time in the session](charts/wallet_account_first_open_cpu_wallet_load.html)

- [RAM usage while opening a Wallet account for the first time in the session](charts/wallet_account_first_open_ram_wallet_load.html)

- [Time to open the Add account modal for the first time in the session](charts/wallet_add_account_first_open_time_wallet_load.html)

- [CPU usage while opening the Add account modal for the first time in the session](charts/wallet_add_account_first_open_cpu_wallet_load.html)

- [RAM usage while opening the Add account modal for the first time in the session](charts/wallet_add_account_first_open_ram_wallet_load.html)

- [Time to reopen the Add account modal in the same session](charts/wallet_add_account_time_wallet_load.html)

- [CPU usage while reopening the Add account modal in the same session](charts/wallet_add_account_cpu_wallet_load.html)

- [RAM usage while reopening the Add account modal in the same session](charts/wallet_add_account_ram_wallet_load.html)

- [Time to open the Receive modal for the first time in the session](charts/wallet_receive_first_open_time_wallet_load.html)

- [CPU usage while opening the Receive modal for the first time in the session](charts/wallet_receive_first_open_cpu_wallet_load.html)

- [RAM usage while opening the Receive modal for the first time in the session](charts/wallet_receive_first_open_ram_wallet_load.html)

- [Time to reopen the Receive modal in the same session](charts/wallet_receive_time_wallet_load.html)

- [CPU usage while reopening the Receive modal in the same session](charts/wallet_receive_cpu_wallet_load.html)

- [RAM usage while reopening the Receive modal in the same session](charts/wallet_receive_ram_wallet_load.html)

- [Time to open the Send modal for the first time in the session](charts/wallet_send_first_open_time_wallet_load.html)

- [CPU usage while opening the Send modal for the first time in the session](charts/wallet_send_first_open_cpu_wallet_load.html)

- [RAM usage while opening the Send modal for the first time in the session](charts/wallet_send_first_open_ram_wallet_load.html)

- [Time to reopen the Send modal in the same session](charts/wallet_send_time_wallet_load.html)

- [CPU usage while reopening the Send modal in the same session](charts/wallet_send_cpu_wallet_load.html)

- [RAM usage while reopening the Send modal in the same session](charts/wallet_send_ram_wallet_load.html)

- [Time to open the Swap modal for the first time in the session](charts/wallet_swap_first_open_time_wallet_load.html)

- [CPU usage while opening the Swap modal for the first time in the session](charts/wallet_swap_first_open_cpu_wallet_load.html)

- [RAM usage while opening the Swap modal for the first time in the session](charts/wallet_swap_first_open_ram_wallet_load.html)

- [Time to reopen the Swap modal in the same session](charts/wallet_swap_time_wallet_load.html)

- [CPU usage while reopening the Swap modal in the same session](charts/wallet_swap_cpu_wallet_load.html)

- [RAM usage while reopening the Swap modal in the same session](charts/wallet_swap_ram_wallet_load.html)

- [Time to open the Assets tab for the first time in the session](charts/wallet_assets_tab_first_open_time_wallet_load.html)

- [CPU usage while opening the Assets tab for the first time in the session](charts/wallet_assets_tab_first_open_cpu_wallet_load.html)

- [RAM usage while opening the Assets tab for the first time in the session](charts/wallet_assets_tab_first_open_ram_wallet_load.html)

- [Time to reopen the Assets tab in the same session](charts/wallet_assets_tab_time_wallet_load.html)

- [CPU usage while reopening the Assets tab in the same session](charts/wallet_assets_tab_cpu_wallet_load.html)

- [RAM usage while reopening the Assets tab in the same session](charts/wallet_assets_tab_ram_wallet_load.html)

- [Time to open the Collectibles tab for the first time in the session](charts/wallet_collectibles_tab_first_open_time_wallet_load.html)

- [CPU usage while opening the Collectibles tab for the first time in the session](charts/wallet_collectibles_tab_first_open_cpu_wallet_load.html)

- [RAM usage while opening the Collectibles tab for the first time in the session](charts/wallet_collectibles_tab_first_open_ram_wallet_load.html)

- [Time to reopen the Collectibles tab in the same session](charts/wallet_collectibles_tab_time_wallet_load.html)

- [CPU usage while reopening the Collectibles tab in the same session](charts/wallet_collectibles_tab_cpu_wallet_load.html)

- [RAM usage while reopening the Collectibles tab in the same session](charts/wallet_collectibles_tab_ram_wallet_load.html)

- [Time to open the History tab for the first time in the session](charts/wallet_activity_tab_first_open_time_wallet_load.html)

- [CPU usage while opening the History tab for the first time in the session](charts/wallet_activity_tab_first_open_cpu_wallet_load.html)

- [RAM usage while opening the History tab for the first time in the session](charts/wallet_activity_tab_first_open_ram_wallet_load.html)

- [Time to reopen the History tab in the same session](charts/wallet_activity_tab_time_wallet_load.html)

- [CPU usage while reopening the History tab in the same session](charts/wallet_activity_tab_cpu_wallet_load.html)

- [RAM usage while reopening the History tab in the same session](charts/wallet_activity_tab_ram_wallet_load.html)

## Returning user (heavy account from Alex)

Returning user with heavy account from Alex (~35 MB user data).

### User data profile

- **Stored data:** ~35 MB
- **Wallet:** 4 wallet accounts · 144 tokens with balance > 0 · 773 NFTs · 5239 transactions
- **Messenger:** 0 1-on-1 chats · 0 group chats
- **Communities:** 0 joined communities · 0 spectated communities

### Wallet

- [Time to open Wallet for the first time after login](charts/wallet_first_open_time_wallet_load_alex.html)

- [CPU usage while opening Wallet for the first time after login](charts/wallet_first_open_cpu_wallet_load_alex.html)

- [RAM usage while opening Wallet for the first time after login](charts/wallet_first_open_ram_wallet_load_alex.html)

- [Time to reopen Wallet in the same session](charts/wallet_repeat_open_time_wallet_load_alex.html)

- [CPU usage while reopening Wallet in the same session](charts/wallet_repeat_open_cpu_wallet_load_alex.html)

- [RAM usage while reopening Wallet in the same session](charts/wallet_repeat_open_ram_wallet_load_alex.html)

- [Time to open a Wallet account for the first time in the session](charts/wallet_account_first_open_time_wallet_load_alex.html)

- [CPU usage while opening a Wallet account for the first time in the session](charts/wallet_account_first_open_cpu_wallet_load_alex.html)

- [RAM usage while opening a Wallet account for the first time in the session](charts/wallet_account_first_open_ram_wallet_load_alex.html)

- [Time to open the Add account modal for the first time in the session](charts/wallet_add_account_first_open_time_wallet_load_alex.html)

- [CPU usage while opening the Add account modal for the first time in the session](charts/wallet_add_account_first_open_cpu_wallet_load_alex.html)

- [RAM usage while opening the Add account modal for the first time in the session](charts/wallet_add_account_first_open_ram_wallet_load_alex.html)

- [Time to reopen the Add account modal in the same session](charts/wallet_add_account_time_wallet_load_alex.html)

- [CPU usage while reopening the Add account modal in the same session](charts/wallet_add_account_cpu_wallet_load_alex.html)

- [RAM usage while reopening the Add account modal in the same session](charts/wallet_add_account_ram_wallet_load_alex.html)

- [Time to open the Receive modal for the first time in the session](charts/wallet_receive_first_open_time_wallet_load_alex.html)

- [CPU usage while opening the Receive modal for the first time in the session](charts/wallet_receive_first_open_cpu_wallet_load_alex.html)

- [RAM usage while opening the Receive modal for the first time in the session](charts/wallet_receive_first_open_ram_wallet_load_alex.html)

- [Time to reopen the Receive modal in the same session](charts/wallet_receive_time_wallet_load_alex.html)

- [CPU usage while reopening the Receive modal in the same session](charts/wallet_receive_cpu_wallet_load_alex.html)

- [RAM usage while reopening the Receive modal in the same session](charts/wallet_receive_ram_wallet_load_alex.html)

- [Time to open the Send modal for the first time in the session](charts/wallet_send_first_open_time_wallet_load_alex.html)

- [CPU usage while opening the Send modal for the first time in the session](charts/wallet_send_first_open_cpu_wallet_load_alex.html)

- [RAM usage while opening the Send modal for the first time in the session](charts/wallet_send_first_open_ram_wallet_load_alex.html)

- [Time to reopen the Send modal in the same session](charts/wallet_send_time_wallet_load_alex.html)

- [CPU usage while reopening the Send modal in the same session](charts/wallet_send_cpu_wallet_load_alex.html)

- [RAM usage while reopening the Send modal in the same session](charts/wallet_send_ram_wallet_load_alex.html)

- [Time to open the Swap modal for the first time in the session](charts/wallet_swap_first_open_time_wallet_load_alex.html)

- [CPU usage while opening the Swap modal for the first time in the session](charts/wallet_swap_first_open_cpu_wallet_load_alex.html)

- [RAM usage while opening the Swap modal for the first time in the session](charts/wallet_swap_first_open_ram_wallet_load_alex.html)

- [Time to reopen the Swap modal in the same session](charts/wallet_swap_time_wallet_load_alex.html)

- [CPU usage while reopening the Swap modal in the same session](charts/wallet_swap_cpu_wallet_load_alex.html)

- [RAM usage while reopening the Swap modal in the same session](charts/wallet_swap_ram_wallet_load_alex.html)

- [Time to open the Assets tab for the first time in the session](charts/wallet_assets_tab_first_open_time_wallet_load_alex.html)

- [CPU usage while opening the Assets tab for the first time in the session](charts/wallet_assets_tab_first_open_cpu_wallet_load_alex.html)

- [RAM usage while opening the Assets tab for the first time in the session](charts/wallet_assets_tab_first_open_ram_wallet_load_alex.html)

- [Time to reopen the Assets tab in the same session](charts/wallet_assets_tab_time_wallet_load_alex.html)

- [CPU usage while reopening the Assets tab in the same session](charts/wallet_assets_tab_cpu_wallet_load_alex.html)

- [RAM usage while reopening the Assets tab in the same session](charts/wallet_assets_tab_ram_wallet_load_alex.html)

- [Time to open the Collectibles tab for the first time in the session](charts/wallet_collectibles_tab_first_open_time_wallet_load_alex.html)

- [CPU usage while opening the Collectibles tab for the first time in the session](charts/wallet_collectibles_tab_first_open_cpu_wallet_load_alex.html)

- [RAM usage while opening the Collectibles tab for the first time in the session](charts/wallet_collectibles_tab_first_open_ram_wallet_load_alex.html)

- [Time to reopen the Collectibles tab in the same session](charts/wallet_collectibles_tab_time_wallet_load_alex.html)

- [CPU usage while reopening the Collectibles tab in the same session](charts/wallet_collectibles_tab_cpu_wallet_load_alex.html)

- [RAM usage while reopening the Collectibles tab in the same session](charts/wallet_collectibles_tab_ram_wallet_load_alex.html)

- [Time to open the History tab for the first time in the session](charts/wallet_activity_tab_first_open_time_wallet_load_alex.html)

- [CPU usage while opening the History tab for the first time in the session](charts/wallet_activity_tab_first_open_cpu_wallet_load_alex.html)

- [RAM usage while opening the History tab for the first time in the session](charts/wallet_activity_tab_first_open_ram_wallet_load_alex.html)

- [Time to reopen the History tab in the same session](charts/wallet_activity_tab_time_wallet_load_alex.html)

- [CPU usage while reopening the History tab in the same session](charts/wallet_activity_tab_cpu_wallet_load_alex.html)

- [RAM usage while reopening the History tab in the same session](charts/wallet_activity_tab_ram_wallet_load_alex.html)

## Returning user (Status community member)

Returning user with Status community already joined.

### User data profile

- **Stored data:** TBD
- **Wallet:** 1 wallet accounts · 0 tokens with balance > 0 · 0 NFTs · 0 transactions
- **Messenger:** 0 1-on-1 chats · 0 group chats
- **Communities:** 1 joined communities · 0 spectated communities

### Communities

- [Time to open Status community for the first time after login](charts/community_first_open_loading_time_member.html)

- [Time to reopen Status community in the same session](charts/community_second_open_loading_time_member.html)

- [CPU usage while opening Status community for the first time after login](charts/community_first_open_cpu_member.html)

- [CPU usage while reopening Status community in the same session](charts/community_second_open_cpu_member.html)

- [RAM usage while opening Status community for the first time after login](charts/community_first_open_ram_member.html)

- [RAM usage while reopening Status community in the same session](charts/community_second_open_ram_member.html)

---

Generated by `scripts/benchmark.py graphs` from `data/`. Refreshed nightly by Jenkins.
