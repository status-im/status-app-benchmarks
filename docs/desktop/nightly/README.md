# Windows — performance benchmarks

Automated test suite performance tracking for the Windows desktop app.
Charts show data from the last 30 days — each point is one nightly run.
Load-time charts plot the average of runs per build. Lower is better.

> **Viewing charts:** Open the linked interactive charts below, or use the
> [dashboard](https://status-im.github.io/status-app-benchmarks/desktop/) on GitHub Pages.

Full CSV history: [`data/`](../../data/).

> **Baseline note:** A full 2.38.0 (`5f66de`) re-baseline is not available — benchmark user profiles are incompatible with the 2.38.0 binary, and wallet tab tests now wait for tab content. Nightly trend continues; non-tab scenarios still compare to 2.38.0 where valid. When **2.39.0** ships, **2.38.2** becomes the new baseline — see [`BASELINE_2.39.md`](./BASELINE_2.39.md).

**Last run** · Dec 23, 2026 · [`1d0ba00`](https://github.com/status-im/status-app/commit/1d0ba0087e3c4babe77386f7a521e0b0ea84837b)

## Send timing

Latest time until the message is **Visible** in the chat, **Sent** (one tick), and **Delivered** (two ticks). Interactive table: [send-timing.html](send-timing.html).

| Scenario | Visible | Sent | Delivered | Commit | Date |
|----------|---------|------|-----------|--------|------|
| 1000-character text in a 3-person group | 1.556s | 2.006s | 2.368s | 1d0ba00 | 2026-12-23 |
| a 5-image album in a 3-person group | 2.806s | 3.597s | 4.305s | 1d0ba00 | 2026-12-23 |
| a GIF in a 3-person group | 1.227s | 2.664s | 3.249s | 1d0ba00 | 2026-12-23 |
| 10 texts with 0.5s delay in a 3-person group | 1.691s | 2.897s | 3.685s | 1d0ba00 | 2026-12-23 |
| 1000-character text in a 1-on-1 chat | 1.291s | 2.336s | 2.759s | 1d0ba00 | 2026-12-23 |
| a 5-image album in a 1-on-1 chat | 2.699s | 3.417s | 4.145s | 1d0ba00 | 2026-12-23 |
| a GIF in a 1-on-1 chat | 1.307s | 2.198s | 2.725s | 1d0ba00 | 2026-12-23 |
| 10 texts with 0.5s delay in a 1-on-1 chat | 1.423s | 2.507s | 3.181s | 1d0ba00 | 2026-12-23 |
| 1000-character text in a community #general channel | 1.471s | 2.525s | 6.269s | 1d0ba00 | 2026-12-23 |
| a 5-image album in a community #general channel | 3.362s | 6.115s | 10.783s | 1d0ba00 | 2026-12-23 |
| a GIF in a community #general channel | 1.684s | 3.691s | 8.064s | 1d0ba00 | 2026-12-23 |
| 10 texts with 0.5s delay in a community #general channel | 2.076s | 3.792s | 9.425s | 1d0ba00 | 2026-12-23 |

## Scenario summary

Latest result for every tested scenario. Speed categories:

**<0.5s Fast** · **0.5–0.9s Ok** · **0.9–1.0s Near ok** · **>1.0s Slow**

Reference parity (where shown) means the latest value is within ±15% of 2.38.0. Wallet tab scenarios show **no baseline** because the e2e test now waits for tab content (Jul 2026).

| User profile | Area | Scenario | Load time / Speed | vs 2.38.0 | CPU | RAM | Measured |
|--------------|------|----------|-------------------|-----------|-----|-----|----------|
| New user profile | Wallet | Time to open Wallet for the first time after login | 1.482s · Slow | +1.110s slower | 38.5% | 576.8 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Wallet | Time to reopen Wallet in the same session | 0.658s · Ok | +0.279s slower | 60.3% | 519.6 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Wallet | Time to open a Wallet account for the first time in the session | 0.658s · Ok | +0.501s slower | 49.8% | 525.4 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Wallet | Time to open the Add account modal for the first time in the session | 0.837s · Ok | +0.226s slower | 53.2% | 538.2 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Wallet | Time to reopen the Add account modal in the same session | 0.826s · Ok | +0.412s slower | 58.0% | 523.1 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Wallet | Time to open the Receive modal for the first time in the session | 0.774s · Ok | +0.303s slower | 40.1% | 602.4 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Wallet | Time to reopen the Receive modal in the same session | 0.644s · Ok | +0.342s slower | 59.5% | 606.7 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Wallet | Time to open the Send modal for the first time in the session | 1.396s · Slow | +0.508s slower | 34.2% | 527.4 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Wallet | Time to reopen the Send modal in the same session | 0.786s · Ok | +0.288s slower | 59.3% | 539.5 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Wallet | Time to open the Swap modal for the first time in the session | 0.749s · Ok | -0.810s faster | 51.1% | 543.2 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Wallet | Time to reopen the Swap modal in the same session | 0.624s · Ok | parity | 59.0% | 620.5 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Wallet | Time to open the Assets tab for the first time in the session | 0.696s · Ok | no baseline | 28.3% | 577.2 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Wallet | Time to reopen the Assets tab in the same session | 0.867s · Ok | no baseline | 48.2% | 587.7 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Wallet | Time to open the Collectibles tab for the first time in the session | 0.799s · Ok | no baseline | 57.2% | 630.5 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Wallet | Time to reopen the Collectibles tab in the same session | 0.631s · Ok | no baseline | 40.7% | 651.7 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Wallet | Time to open the History tab for the first time in the session | 0.874s · Ok | no baseline | 65.8% | 637.7 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Wallet | Time to reopen the History tab in the same session | 0.625s · Ok | no baseline | 63.9% | 651.1 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Messenger | Time to Visible after sending 1000-character text in a 3-person group | 1.556s · Slow | no baseline | 34.2% | 667.2 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Messenger | Time to Sent after sending 1000-character text in a 3-person group | 2.006s · Slow | no baseline | 23.0% | 665.6 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Messenger | Time to Delivered after sending 1000-character text in a 3-person group | 2.368s · Slow | no baseline | 11.7% | 665.9 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Messenger | Time to Visible after sending a 5-image album in a 3-person group | 2.806s · Slow | no baseline | 35.7% | 651.3 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Messenger | Time to Sent after sending a 5-image album in a 3-person group | 3.597s · Slow | no baseline | 23.4% | 628.3 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Messenger | Time to Delivered after sending a 5-image album in a 3-person group | 4.305s · Slow | no baseline | 20.8% | 605.5 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Messenger | Time to Visible after sending a GIF in a 3-person group | 1.227s · Slow | no baseline | 31.0% | 589.7 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Messenger | Time to Sent after sending a GIF in a 3-person group | 2.664s · Slow | no baseline | 24.8% | 583.4 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Messenger | Time to Delivered after sending a GIF in a 3-person group | 3.249s · Slow | no baseline | 20.2% | 583.4 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Messenger | Time to Visible after sending 10 texts with 0.5s delay in a 3-person group | 1.691s · Slow | no baseline | 37.1% | 546.9 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Messenger | Time to Sent after sending 10 texts with 0.5s delay in a 3-person group | 2.897s · Slow | no baseline | 23.9% | 543.7 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Messenger | Time to Delivered after sending 10 texts with 0.5s delay in a 3-person group | 3.685s · Slow | no baseline | 22.7% | 542.5 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Messenger | Time to Visible after sending 1000-character text in a 1-on-1 chat | 1.291s · Slow | no baseline | 48.8% | 525.3 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Messenger | Time to Sent after sending 1000-character text in a 1-on-1 chat | 2.336s · Slow | no baseline | 22.7% | 525.4 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Messenger | Time to Delivered after sending 1000-character text in a 1-on-1 chat | 2.759s · Slow | no baseline | 21.5% | 525.6 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Messenger | Time to Visible after sending a 5-image album in a 1-on-1 chat | 2.699s · Slow | no baseline | 38.3% | 533.5 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Messenger | Time to Sent after sending a 5-image album in a 1-on-1 chat | 3.417s · Slow | no baseline | 21.3% | 538.0 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Messenger | Time to Delivered after sending a 5-image album in a 1-on-1 chat | 4.145s · Slow | no baseline | 16.5% | 538.0 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Messenger | Time to Visible after sending a GIF in a 1-on-1 chat | 1.307s · Slow | no baseline | 30.5% | 538.3 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Messenger | Time to Sent after sending a GIF in a 1-on-1 chat | 2.198s · Slow | no baseline | 23.4% | 538.3 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Messenger | Time to Delivered after sending a GIF in a 1-on-1 chat | 2.725s · Slow | no baseline | 18.6% | 538.3 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Messenger | Time to Visible after sending 10 texts with 0.5s delay in a 1-on-1 chat | 1.423s · Slow | no baseline | 45.6% | 549.9 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Messenger | Time to Sent after sending 10 texts with 0.5s delay in a 1-on-1 chat | 2.507s · Slow | no baseline | 23.7% | 550.2 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Messenger | Time to Delivered after sending 10 texts with 0.5s delay in a 1-on-1 chat | 3.181s · Slow | no baseline | 23.5% | 550.6 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Communities | Time to Visible after sending 1000-character text in a community #general channel | 1.471s · Slow | no baseline | 53.4% | 589.6 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Communities | Time to Sent after sending 1000-character text in a community #general channel | 2.525s · Slow | no baseline | 24.7% | 589.7 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Communities | Time to Delivered after sending 1000-character text in a community #general channel | 6.269s · Slow | no baseline | 20.5% | 590.3 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Communities | Time to Visible after sending a 5-image album in a community #general channel | 3.362s · Slow | no baseline | 33.8% | 610.5 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Communities | Time to Sent after sending a 5-image album in a community #general channel | 6.115s · Slow | no baseline | 22.9% | 610.4 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Communities | Time to Delivered after sending a 5-image album in a community #general channel | 10.783s · Slow | no baseline | 24.3% | 611.5 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Communities | Time to Visible after sending a GIF in a community #general channel | 1.684s · Slow | no baseline | 29.0% | 611.1 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Communities | Time to Sent after sending a GIF in a community #general channel | 3.691s · Slow | no baseline | 27.3% | 594.6 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Communities | Time to Delivered after sending a GIF in a community #general channel | 8.064s · Slow | no baseline | 24.7% | 593.0 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Communities | Time to Visible after sending 10 texts with 0.5s delay in a community #general channel | 2.076s · Slow | no baseline | 37.3% | 530.6 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Communities | Time to Sent after sending 10 texts with 0.5s delay in a community #general channel | 3.792s · Slow | no baseline | 24.8% | 528.5 MB | 1d0ba00<br>2026-12-23 |
| New user profile | Communities | Time to Delivered after sending 10 texts with 0.5s delay in a community #general channel | 9.425s · Slow | no baseline | 24.7% | 518.2 MB | 1d0ba00<br>2026-12-23 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open Wallet for the first time after login | 1.614s · Slow | +1.130s slower | 45.1% | 464.0 MB | 1d0ba00<br>2026-12-23 |
| Returning user (semi-heavy wallet account) | Wallet | Time to reopen Wallet in the same session | 0.755s · Ok | +0.175s slower | 66.9% | 504.9 MB | 1d0ba00<br>2026-12-23 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open a Wallet account for the first time in the session | 0.865s · Ok | +0.463s slower | 61.3% | 465.8 MB | 1d0ba00<br>2026-12-23 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open the Add account modal for the first time in the session | 1.221s · Slow | +0.472s slower | 83.4% | 482.6 MB | 1d0ba00<br>2026-12-23 |
| Returning user (semi-heavy wallet account) | Wallet | Time to reopen the Add account modal in the same session | 1.129s · Slow | +0.664s slower | 87.8% | 489.8 MB | 1d0ba00<br>2026-12-23 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open the Receive modal for the first time in the session | 0.720s · Ok | -0.202s faster | 50.7% | 464.2 MB | 1d0ba00<br>2026-12-23 |
| Returning user (semi-heavy wallet account) | Wallet | Time to reopen the Receive modal in the same session | 0.680s · Ok | +0.317s slower | 62.9% | 493.5 MB | 1d0ba00<br>2026-12-23 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open the Send modal for the first time in the session | 1.796s · Slow | parity | 57.9% | 530.1 MB | 1d0ba00<br>2026-12-23 |
| Returning user (semi-heavy wallet account) | Wallet | Time to reopen the Send modal in the same session | 0.839s · Ok | +0.158s slower | 67.8% | 520.7 MB | 1d0ba00<br>2026-12-23 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open the Swap modal for the first time in the session | 1.031s · Slow | -0.336s faster | 58.1% | 507.8 MB | 1d0ba00<br>2026-12-23 |
| Returning user (semi-heavy wallet account) | Wallet | Time to reopen the Swap modal in the same session | 1.079s · Slow | +0.547s slower | 60.5% | 618.5 MB | 1d0ba00<br>2026-12-23 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open the Assets tab for the first time in the session | 11.523s · Slow | no baseline | 85.0% | 529.7 MB | 1d0ba00<br>2026-12-23 |
| Returning user (semi-heavy wallet account) | Wallet | Time to reopen the Assets tab in the same session | 1.633s · Slow | no baseline | 44.9% | 551.7 MB | 1d0ba00<br>2026-12-23 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open the Collectibles tab for the first time in the session | 2.089s · Slow | no baseline | 79.1% | 542.0 MB | 1d0ba00<br>2026-12-23 |
| Returning user (semi-heavy wallet account) | Wallet | Time to reopen the Collectibles tab in the same session | 1.367s · Slow | no baseline | 61.6% | 554.3 MB | 1d0ba00<br>2026-12-23 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open the History tab for the first time in the session | 1.107s · Slow | no baseline | 90.9% | 519.0 MB | 1d0ba00<br>2026-12-23 |
| Returning user (semi-heavy wallet account) | Wallet | Time to reopen the History tab in the same session | 0.887s · Ok | no baseline | 72.3% | 543.1 MB | 1d0ba00<br>2026-12-23 |
| Returning user (heavy account from Alex) | Wallet | Time to open Wallet for the first time after login | 1.465s · Slow | +1.240s slower | 61.2% | 469.3 MB | 1d0ba00<br>2026-12-23 |
| Returning user (heavy account from Alex) | Wallet | Time to reopen Wallet in the same session | 0.778s · Ok | +0.195s slower | 65.7% | 526.0 MB | 1d0ba00<br>2026-12-23 |
| Returning user (heavy account from Alex) | Wallet | Time to open a Wallet account for the first time in the session | 1.508s · Slow | +1.161s slower | 90.1% | 485.5 MB | 1d0ba00<br>2026-12-23 |
| Returning user (heavy account from Alex) | Wallet | Time to open the Add account modal for the first time in the session | 1.589s · Slow | +0.780s slower | 86.4% | 514.0 MB | 1d0ba00<br>2026-12-23 |
| Returning user (heavy account from Alex) | Wallet | Time to reopen the Add account modal in the same session | 1.268s · Slow | +0.833s slower | 80.1% | 547.7 MB | 1d0ba00<br>2026-12-23 |
| Returning user (heavy account from Alex) | Wallet | Time to open the Receive modal for the first time in the session | 1.207s · Slow | +0.257s slower | 78.9% | 489.5 MB | 1d0ba00<br>2026-12-23 |
| Returning user (heavy account from Alex) | Wallet | Time to reopen the Receive modal in the same session | 0.738s · Ok | +0.410s slower | 68.3% | 507.5 MB | 1d0ba00<br>2026-12-23 |
| Returning user (heavy account from Alex) | Wallet | Time to open the Send modal for the first time in the session | 2.268s · Slow | +0.498s slower | 64.5% | 498.3 MB | 1d0ba00<br>2026-12-23 |
| Returning user (heavy account from Alex) | Wallet | Time to reopen the Send modal in the same session | 1.118s · Slow | +0.455s slower | 68.6% | 531.3 MB | 1d0ba00<br>2026-12-23 |
| Returning user (heavy account from Alex) | Wallet | Time to open the Swap modal for the first time in the session | 1.092s · Slow | -0.206s faster | 80.6% | 491.0 MB | 1d0ba00<br>2026-12-23 |
| Returning user (heavy account from Alex) | Wallet | Time to reopen the Swap modal in the same session | 0.988s · Near ok | +0.474s slower | 73.0% | 654.1 MB | 1d0ba00<br>2026-12-23 |
| Returning user (heavy account from Alex) | Wallet | Time to open the Assets tab for the first time in the session | 3.699s · Slow | no baseline | 93.5% | 537.1 MB | 1d0ba00<br>2026-12-23 |
| Returning user (heavy account from Alex) | Wallet | Time to reopen the Assets tab in the same session | 2.230s · Slow | no baseline | 61.0% | 640.0 MB | 1d0ba00<br>2026-12-23 |
| Returning user (heavy account from Alex) | Wallet | Time to open the Collectibles tab for the first time in the session | 2.655s · Slow | no baseline | 87.7% | 577.5 MB | 1d0ba00<br>2026-12-23 |
| Returning user (heavy account from Alex) | Wallet | Time to reopen the Collectibles tab in the same session | 1.994s · Slow | no baseline | 59.8% | 608.4 MB | 1d0ba00<br>2026-12-23 |
| Returning user (heavy account from Alex) | Wallet | Time to open the History tab for the first time in the session | 1.368s · Slow | no baseline | 85.0% | 498.6 MB | 1d0ba00<br>2026-12-23 |
| Returning user (heavy account from Alex) | Wallet | Time to reopen the History tab in the same session | 0.920s · Near ok | no baseline | 66.7% | 509.9 MB | 1d0ba00<br>2026-12-23 |
| Returning user (Status community member) | Communities | Time to open Status community for the first time after login | 3.100s · Slow | -0.675s faster | 69.1% | 511.8 MB | 1d0ba00<br>2026-12-23 |
| Returning user (Status community member) | Communities | Time to reopen Status community in the same session | 2.840s · Slow | +0.738s slower | 36.6% | 540.0 MB | 1d0ba00<br>2026-12-23 |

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
