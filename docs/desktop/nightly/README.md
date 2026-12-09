# Windows — performance benchmarks

Automated test suite performance tracking for the Windows desktop app.
Charts show data from the last 30 days — each point is one nightly run.
Load-time charts plot the average of runs per build. Lower is better.

> **Viewing charts:** Open the linked interactive charts below, or use the
> [dashboard](https://status-im.github.io/status-app-benchmarks/desktop/) on GitHub Pages.

Full CSV history: [`data/`](../../data/).

> **Baseline note:** A full 2.38.0 (`5f66de`) re-baseline is not available — benchmark user profiles are incompatible with the 2.38.0 binary, and wallet tab tests now wait for tab content. Nightly trend continues; non-tab scenarios still compare to 2.38.0 where valid. When **2.39.0** ships, **2.38.2** becomes the new baseline — see [`BASELINE_2.39.md`](./BASELINE_2.39.md).

**Last run** · Dec 09, 2026 · [`3f0297b`](https://github.com/status-im/status-app/commit/3f0297b456e47a0982b34c91760f04effa0eef20)

## Send timing

Latest time until the message is **Visible** in the chat, **Sent** (one tick), and **Delivered** (two ticks). Interactive table: [send-timing.html](send-timing.html).

| Scenario | Visible | Sent | Delivered | Commit | Date |
|----------|---------|------|-----------|--------|------|
| 1000-character text in a 3-person group | 2.284s | 3.076s | 3.757s | 3f0297b | 2026-12-09 |
| a 5-image album in a 3-person group | 4.603s | 5.956s | 7.230s | 3f0297b | 2026-12-09 |
| a GIF in a 3-person group | 2.831s | 4.041s | 5.519s | 3f0297b | 2026-12-09 |
| 10 texts with 0.5s delay in a 3-person group | 3.198s | 5.156s | 7.101s | 3f0297b | 2026-12-09 |
| 1000-character text in a 1-on-1 chat | 2.818s | 3.633s | 4.461s | 3f0297b | 2026-12-09 |
| a 5-image album in a 1-on-1 chat | 3.474s | 4.844s | 6.080s | 3f0297b | 2026-12-09 |
| a GIF in a 1-on-1 chat | 2.379s | 3.749s | 5.113s | 3f0297b | 2026-12-09 |
| 10 texts with 0.5s delay in a 1-on-1 chat | 2.812s | 4.699s | 6.675s | 3f0297b | 2026-12-09 |
| 1000-character text in a community #general channel | 2.965s | 6.158s | 10.644s | 3f0297b | 2026-12-09 |
| a 5-image album in a community #general channel | 8.958s | 19.265s | 25.067s | 3f0297b | 2026-12-09 |
| a GIF in a community #general channel | 5.051s | 13.249s | 18.913s | 3f0297b | 2026-12-09 |
| 10 texts with 0.5s delay in a community #general channel | 4.954s | 10.742s | 18.723s | 3f0297b | 2026-12-09 |

## Scenario summary

Latest result for every tested scenario. Speed categories:

**<0.5s Fast** · **0.5–0.9s Ok** · **0.9–1.0s Near ok** · **>1.0s Slow**

Reference parity (where shown) means the latest value is within ±15% of 2.38.0. Wallet tab scenarios show **no baseline** because the e2e test now waits for tab content (Jul 2026).

| User profile | Area | Scenario | Load time / Speed | vs 2.38.0 | CPU | RAM | Measured |
|--------------|------|----------|-------------------|-----------|-----|-----|----------|
| New user profile | Wallet | Time to open Wallet for the first time after login | 1.685s · Slow | +1.313s slower | 48.2% | 505.4 MB | 3f0297b<br>2026-12-09 |
| New user profile | Wallet | Time to reopen Wallet in the same session | 0.733s · Ok | +0.354s slower | 61.6% | 505.6 MB | 3f0297b<br>2026-12-09 |
| New user profile | Wallet | Time to open a Wallet account for the first time in the session | 0.626s · Ok | +0.469s slower | 57.3% | 478.1 MB | 3f0297b<br>2026-12-09 |
| New user profile | Wallet | Time to open the Add account modal for the first time in the session | 0.842s · Ok | +0.231s slower | 51.7% | 515.5 MB | 3f0297b<br>2026-12-09 |
| New user profile | Wallet | Time to reopen the Add account modal in the same session | 0.861s · Ok | +0.447s slower | 58.4% | 526.7 MB | 3f0297b<br>2026-12-09 |
| New user profile | Wallet | Time to open the Receive modal for the first time in the session | 0.703s · Ok | +0.232s slower | 53.0% | 479.3 MB | 3f0297b<br>2026-12-09 |
| New user profile | Wallet | Time to reopen the Receive modal in the same session | 0.699s · Ok | +0.397s slower | 64.9% | 509.6 MB | 3f0297b<br>2026-12-09 |
| New user profile | Wallet | Time to open the Send modal for the first time in the session | 1.356s · Slow | +0.468s slower | 34.7% | 519.0 MB | 3f0297b<br>2026-12-09 |
| New user profile | Wallet | Time to reopen the Send modal in the same session | 0.790s · Ok | +0.292s slower | 61.7% | 505.9 MB | 3f0297b<br>2026-12-09 |
| New user profile | Wallet | Time to open the Swap modal for the first time in the session | 0.800s · Ok | -0.759s faster | 46.7% | 489.3 MB | 3f0297b<br>2026-12-09 |
| New user profile | Wallet | Time to reopen the Swap modal in the same session | 0.630s · Ok | parity | 58.0% | 588.8 MB | 3f0297b<br>2026-12-09 |
| New user profile | Wallet | Time to open the Assets tab for the first time in the session | 0.612s · Ok | no baseline | 23.4% | 475.4 MB | 3f0297b<br>2026-12-09 |
| New user profile | Wallet | Time to reopen the Assets tab in the same session | 0.967s · Near ok | no baseline | 56.1% | 514.3 MB | 3f0297b<br>2026-12-09 |
| New user profile | Wallet | Time to open the Collectibles tab for the first time in the session | 1.099s · Slow | no baseline | 89.3% | 520.7 MB | 3f0297b<br>2026-12-09 |
| New user profile | Wallet | Time to reopen the Collectibles tab in the same session | 0.873s · Ok | no baseline | 65.2% | 514.8 MB | 3f0297b<br>2026-12-09 |
| New user profile | Wallet | Time to open the History tab for the first time in the session | 1.019s · Slow | no baseline | 73.7% | 547.1 MB | 3f0297b<br>2026-12-09 |
| New user profile | Wallet | Time to reopen the History tab in the same session | 0.816s · Ok | no baseline | 79.2% | 555.4 MB | 3f0297b<br>2026-12-09 |
| New user profile | Messenger | Time to Visible after sending 1000-character text in a 3-person group | 2.284s · Slow | no baseline | 83.2% | 559.7 MB | 3f0297b<br>2026-12-09 |
| New user profile | Messenger | Time to Sent after sending 1000-character text in a 3-person group | 3.076s · Slow | no baseline | 63.9% | 553.0 MB | 3f0297b<br>2026-12-09 |
| New user profile | Messenger | Time to Delivered after sending 1000-character text in a 3-person group | 3.757s · Slow | no baseline | 71.3% | 541.9 MB | 3f0297b<br>2026-12-09 |
| New user profile | Messenger | Time to Visible after sending a 5-image album in a 3-person group | 4.603s · Slow | no baseline | 73.6% | 541.8 MB | 3f0297b<br>2026-12-09 |
| New user profile | Messenger | Time to Sent after sending a 5-image album in a 3-person group | 5.956s · Slow | no baseline | 63.8% | 546.2 MB | 3f0297b<br>2026-12-09 |
| New user profile | Messenger | Time to Delivered after sending a 5-image album in a 3-person group | 7.230s · Slow | no baseline | 73.6% | 546.2 MB | 3f0297b<br>2026-12-09 |
| New user profile | Messenger | Time to Visible after sending a GIF in a 3-person group | 2.831s · Slow | no baseline | 79.1% | 546.3 MB | 3f0297b<br>2026-12-09 |
| New user profile | Messenger | Time to Sent after sending a GIF in a 3-person group | 4.041s · Slow | no baseline | 80.2% | 546.3 MB | 3f0297b<br>2026-12-09 |
| New user profile | Messenger | Time to Delivered after sending a GIF in a 3-person group | 5.519s · Slow | no baseline | 80.7% | 546.3 MB | 3f0297b<br>2026-12-09 |
| New user profile | Messenger | Time to Visible after sending 10 texts with 0.5s delay in a 3-person group | 3.198s · Slow | no baseline | 77.3% | 524.1 MB | 3f0297b<br>2026-12-09 |
| New user profile | Messenger | Time to Sent after sending 10 texts with 0.5s delay in a 3-person group | 5.156s · Slow | no baseline | 78.9% | 522.4 MB | 3f0297b<br>2026-12-09 |
| New user profile | Messenger | Time to Delivered after sending 10 texts with 0.5s delay in a 3-person group | 7.101s · Slow | no baseline | 78.7% | 519.7 MB | 3f0297b<br>2026-12-09 |
| New user profile | Messenger | Time to Visible after sending 1000-character text in a 1-on-1 chat | 2.818s · Slow | no baseline | 78.4% | 536.8 MB | 3f0297b<br>2026-12-09 |
| New user profile | Messenger | Time to Sent after sending 1000-character text in a 1-on-1 chat | 3.633s · Slow | no baseline | 71.2% | 537.3 MB | 3f0297b<br>2026-12-09 |
| New user profile | Messenger | Time to Delivered after sending 1000-character text in a 1-on-1 chat | 4.461s · Slow | no baseline | 67.1% | 537.6 MB | 3f0297b<br>2026-12-09 |
| New user profile | Messenger | Time to Visible after sending a 5-image album in a 1-on-1 chat | 3.474s · Slow | no baseline | 77.2% | 530.3 MB | 3f0297b<br>2026-12-09 |
| New user profile | Messenger | Time to Sent after sending a 5-image album in a 1-on-1 chat | 4.844s · Slow | no baseline | 71.1% | 531.8 MB | 3f0297b<br>2026-12-09 |
| New user profile | Messenger | Time to Delivered after sending a 5-image album in a 1-on-1 chat | 6.080s · Slow | no baseline | 74.1% | 531.8 MB | 3f0297b<br>2026-12-09 |
| New user profile | Messenger | Time to Visible after sending a GIF in a 1-on-1 chat | 2.379s · Slow | no baseline | 79.2% | 533.2 MB | 3f0297b<br>2026-12-09 |
| New user profile | Messenger | Time to Sent after sending a GIF in a 1-on-1 chat | 3.749s · Slow | no baseline | 80.6% | 533.4 MB | 3f0297b<br>2026-12-09 |
| New user profile | Messenger | Time to Delivered after sending a GIF in a 1-on-1 chat | 5.113s · Slow | no baseline | 74.9% | 533.4 MB | 3f0297b<br>2026-12-09 |
| New user profile | Messenger | Time to Visible after sending 10 texts with 0.5s delay in a 1-on-1 chat | 2.812s · Slow | no baseline | 79.1% | 521.2 MB | 3f0297b<br>2026-12-09 |
| New user profile | Messenger | Time to Sent after sending 10 texts with 0.5s delay in a 1-on-1 chat | 4.699s · Slow | no baseline | 73.7% | 519.4 MB | 3f0297b<br>2026-12-09 |
| New user profile | Messenger | Time to Delivered after sending 10 texts with 0.5s delay in a 1-on-1 chat | 6.675s · Slow | no baseline | 76.4% | 518.4 MB | 3f0297b<br>2026-12-09 |
| New user profile | Communities | Time to Visible after sending 1000-character text in a community #general channel | 2.965s · Slow | no baseline | 70.3% | 542.9 MB | 3f0297b<br>2026-12-09 |
| New user profile | Communities | Time to Sent after sending 1000-character text in a community #general channel | 6.158s · Slow | no baseline | 76.9% | 542.9 MB | 3f0297b<br>2026-12-09 |
| New user profile | Communities | Time to Delivered after sending 1000-character text in a community #general channel | 10.644s · Slow | no baseline | 65.9% | 543.9 MB | 3f0297b<br>2026-12-09 |
| New user profile | Communities | Time to Visible after sending a 5-image album in a community #general channel | 8.958s · Slow | no baseline | 77.4% | 566.3 MB | 3f0297b<br>2026-12-09 |
| New user profile | Communities | Time to Sent after sending a 5-image album in a community #general channel | 19.265s · Slow | no baseline | 80.0% | 566.0 MB | 3f0297b<br>2026-12-09 |
| New user profile | Communities | Time to Delivered after sending a 5-image album in a community #general channel | 25.067s · Slow | no baseline | 70.1% | 548.8 MB | 3f0297b<br>2026-12-09 |
| New user profile | Communities | Time to Visible after sending a GIF in a community #general channel | 5.051s · Slow | no baseline | 79.4% | 548.0 MB | 3f0297b<br>2026-12-09 |
| New user profile | Communities | Time to Sent after sending a GIF in a community #general channel | 13.249s · Slow | no baseline | 79.9% | 536.6 MB | 3f0297b<br>2026-12-09 |
| New user profile | Communities | Time to Delivered after sending a GIF in a community #general channel | 18.913s · Slow | no baseline | 77.7% | 512.3 MB | 3f0297b<br>2026-12-09 |
| New user profile | Communities | Time to Visible after sending 10 texts with 0.5s delay in a community #general channel | 4.954s · Slow | no baseline | 76.3% | 388.9 MB | 3f0297b<br>2026-12-09 |
| New user profile | Communities | Time to Sent after sending 10 texts with 0.5s delay in a community #general channel | 10.742s · Slow | no baseline | 75.9% | 385.1 MB | 3f0297b<br>2026-12-09 |
| New user profile | Communities | Time to Delivered after sending 10 texts with 0.5s delay in a community #general channel | 18.723s · Slow | no baseline | 70.8% | 373.4 MB | 3f0297b<br>2026-12-09 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open Wallet for the first time after login | 1.656s · Slow | +1.172s slower | 44.3% | 467.3 MB | 3f0297b<br>2026-12-09 |
| Returning user (semi-heavy wallet account) | Wallet | Time to reopen Wallet in the same session | 0.755s · Ok | +0.175s slower | 61.4% | 488.5 MB | 3f0297b<br>2026-12-09 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open a Wallet account for the first time in the session | 0.746s · Ok | +0.344s slower | 57.3% | 458.0 MB | 3f0297b<br>2026-12-09 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open the Add account modal for the first time in the session | 0.950s · Near ok | +0.201s slower | 48.4% | 466.8 MB | 3f0297b<br>2026-12-09 |
| Returning user (semi-heavy wallet account) | Wallet | Time to reopen the Add account modal in the same session | 0.978s · Near ok | +0.513s slower | 64.8% | 483.9 MB | 3f0297b<br>2026-12-09 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open the Receive modal for the first time in the session | 0.638s · Ok | -0.284s faster | 43.8% | 465.7 MB | 3f0297b<br>2026-12-09 |
| Returning user (semi-heavy wallet account) | Wallet | Time to reopen the Receive modal in the same session | 0.620s · Ok | +0.257s slower | 58.8% | 479.6 MB | 3f0297b<br>2026-12-09 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open the Send modal for the first time in the session | 1.452s · Slow | -0.338s faster | 33.6% | 476.5 MB | 3f0297b<br>2026-12-09 |
| Returning user (semi-heavy wallet account) | Wallet | Time to reopen the Send modal in the same session | 0.796s · Ok | +0.115s slower | 61.3% | 485.1 MB | 3f0297b<br>2026-12-09 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open the Swap modal for the first time in the session | 0.883s · Ok | -0.484s faster | 43.4% | 483.4 MB | 3f0297b<br>2026-12-09 |
| Returning user (semi-heavy wallet account) | Wallet | Time to reopen the Swap modal in the same session | 0.859s · Ok | +0.327s slower | 55.4% | 553.3 MB | 3f0297b<br>2026-12-09 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open the Assets tab for the first time in the session | 0.693s · Ok | no baseline | 29.3% | 470.0 MB | 3f0297b<br>2026-12-09 |
| Returning user (semi-heavy wallet account) | Wallet | Time to reopen the Assets tab in the same session | 1.729s · Slow | no baseline | 45.9% | 524.3 MB | 3f0297b<br>2026-12-09 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open the Collectibles tab for the first time in the session | 1.672s · Slow | no baseline | 71.3% | 479.1 MB | 3f0297b<br>2026-12-09 |
| Returning user (semi-heavy wallet account) | Wallet | Time to reopen the Collectibles tab in the same session | 1.100s · Slow | no baseline | 48.6% | 514.9 MB | 3f0297b<br>2026-12-09 |
| Returning user (semi-heavy wallet account) | Wallet | Time to open the History tab for the first time in the session | 0.853s · Ok | no baseline | 60.8% | 468.4 MB | 3f0297b<br>2026-12-09 |
| Returning user (semi-heavy wallet account) | Wallet | Time to reopen the History tab in the same session | 0.716s · Ok | no baseline | 54.6% | 491.0 MB | 3f0297b<br>2026-12-09 |
| Returning user (heavy account from Alex) | Wallet | Time to open Wallet for the first time after login | 1.936s · Slow | +1.711s slower | 60.4% | 547.2 MB | 3f0297b<br>2026-12-09 |
| Returning user (heavy account from Alex) | Wallet | Time to reopen Wallet in the same session | 0.862s · Ok | +0.279s slower | 65.9% | 527.5 MB | 3f0297b<br>2026-12-09 |
| Returning user (heavy account from Alex) | Wallet | Time to open a Wallet account for the first time in the session | 1.690s · Slow | +1.343s slower | 91.4% | 492.1 MB | 3f0297b<br>2026-12-09 |
| Returning user (heavy account from Alex) | Wallet | Time to open the Add account modal for the first time in the session | 1.679s · Slow | +0.870s slower | 81.9% | 478.0 MB | 3f0297b<br>2026-12-09 |
| Returning user (heavy account from Alex) | Wallet | Time to reopen the Add account modal in the same session | 1.118s · Slow | +0.683s slower | 66.8% | 527.0 MB | 3f0297b<br>2026-12-09 |
| Returning user (heavy account from Alex) | Wallet | Time to open the Receive modal for the first time in the session | 1.046s · Slow | parity | 78.1% | 493.2 MB | 3f0297b<br>2026-12-09 |
| Returning user (heavy account from Alex) | Wallet | Time to reopen the Receive modal in the same session | 0.848s · Ok | +0.520s slower | 77.2% | 507.4 MB | 3f0297b<br>2026-12-09 |
| Returning user (heavy account from Alex) | Wallet | Time to open the Send modal for the first time in the session | 2.185s · Slow | +0.415s slower | 66.0% | 494.0 MB | 3f0297b<br>2026-12-09 |
| Returning user (heavy account from Alex) | Wallet | Time to reopen the Send modal in the same session | 1.026s · Slow | +0.363s slower | 69.6% | 515.2 MB | 3f0297b<br>2026-12-09 |
| Returning user (heavy account from Alex) | Wallet | Time to open the Swap modal for the first time in the session | 1.314s · Slow | parity | 77.5% | 485.2 MB | 3f0297b<br>2026-12-09 |
| Returning user (heavy account from Alex) | Wallet | Time to reopen the Swap modal in the same session | 0.859s · Ok | +0.345s slower | 60.4% | 592.7 MB | 3f0297b<br>2026-12-09 |
| Returning user (heavy account from Alex) | Wallet | Time to open the Assets tab for the first time in the session | 2.035s · Slow | no baseline | 86.5% | 478.6 MB | 3f0297b<br>2026-12-09 |
| Returning user (heavy account from Alex) | Wallet | Time to reopen the Assets tab in the same session | 2.570s · Slow | no baseline | 64.9% | 609.9 MB | 3f0297b<br>2026-12-09 |
| Returning user (heavy account from Alex) | Wallet | Time to open the Collectibles tab for the first time in the session | 5.559s · Slow | no baseline | 84.9% | 569.1 MB | 3f0297b<br>2026-12-09 |
| Returning user (heavy account from Alex) | Wallet | Time to reopen the Collectibles tab in the same session | 1.815s · Slow | no baseline | 71.0% | 597.7 MB | 3f0297b<br>2026-12-09 |
| Returning user (heavy account from Alex) | Wallet | Time to open the History tab for the first time in the session | 1.120s · Slow | no baseline | 82.9% | 517.7 MB | 3f0297b<br>2026-12-09 |
| Returning user (heavy account from Alex) | Wallet | Time to reopen the History tab in the same session | 0.781s · Ok | no baseline | 68.1% | 495.0 MB | 3f0297b<br>2026-12-09 |
| Returning user (Status community member) | Communities | Time to open Status community for the first time after login | 3.396s · Slow | parity | 51.8% | 468.4 MB | 3f0297b<br>2026-12-09 |
| Returning user (Status community member) | Communities | Time to reopen Status community in the same session | 2.888s · Slow | +0.786s slower | 31.8% | 538.6 MB | 3f0297b<br>2026-12-09 |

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
