# Desktop benchmark flags

Generated: 2026-12-22 01:37

**Total flags:** 59

## Regression

_No violations._

## Slow builds

| Test | Variant | Value | Commit | Date | Detail | Ticket |
|------|---------|-------|--------|------|--------|--------|
| test_wallet_collectibles_tab_time_wallet_load | wallet_load_user | 1.282s | `915bb45` | 2026-12-22 01:36 | Latest value 1.282s exceeds 1.0s slow threshold | — |
| test_wallet_collectibles_tab_first_open_time_fresh | fresh_user | 1.035s | `915bb45` | 2026-12-22 01:36 | Latest value 1.035s exceeds 1.0s slow threshold | [#21732](https://github.com/status-im/status-app/issues/21732) |

## Backlog candidates

| Test | Variant | Value | Commit | Date | Detail | Ticket |
|------|---------|-------|--------|------|--------|--------|
| test_community_general_album_delivered_time | default | 10.369s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_burst_delivered_time | default | 9.083s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_gif_delivered_time | default | 8.131s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_plain_text_delivered_time | default | 6.273s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_album_sent_time | default | 5.736s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_collectibles_tab_first_open_time_wallet_load_alex | wallet_load_alex_user | 4.673s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_album_delivered_time | default | 4.651s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_album_delivered_time | default | 4.082s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_album_sent_time | default | 3.821s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_burst_delivered_time | default | 3.729s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_gif_sent_time | default | 3.694s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_burst_sent_time | default | 3.693s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_gif_delivered_time | default | 3.519s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_gif_delivered_time | default | 3.385s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_plain_text_delivered_time | default | 3.344s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_album_sent_time | default | 3.330s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_status_community_first_open_loading_time_member | user_data0-user_account0 | 3.322s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_burst_delivered_time | default | 3.137s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_album_visible_time | default | 3.011s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_gif_sent_time | default | 2.992s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_plain_text_delivered_time | default | 2.914s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_burst_sent_time | default | 2.911s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_album_visible_time | default | 2.909s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_gif_sent_time | default | 2.844s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_status_community_second_open_loading_time_member | user_data0-user_account0 | 2.709s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_album_visible_time | default | 2.588s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_plain_text_sent_time | default | 2.574s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_assets_tab_time_wallet_load_alex | wallet_load_alex_user | 2.538s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_plain_text_sent_time | default | 2.525s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_plain_text_sent_time | default | 2.486s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_burst_sent_time | default | 2.471s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_send_first_open_time_wallet_load_alex | wallet_load_alex_user | 2.353s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_burst_visible_time | default | 2.016s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_collectibles_tab_first_open_time_wallet_load | wallet_load_user | 1.954s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_send_first_open_time_wallet_load | wallet_load_user | 1.788s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_assets_tab_first_open_time_wallet_load_alex | wallet_load_alex_user | 1.784s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_burst_visible_time | default | 1.673s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_gif_visible_time | default | 1.670s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 4 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_account_first_open_time_wallet_load_alex | wallet_load_alex_user | 1.653s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 4 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_assets_tab_time_wallet_load | wallet_load_user | 1.618s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_collectibles_tab_time_wallet_load_alex | wallet_load_alex_user | 1.603s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_activity_tab_first_open_time_wallet_load_alex | wallet_load_alex_user | 1.519s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 3 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_plain_text_visible_time | default | 1.500s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_add_account_first_open_time_wallet_load_alex | wallet_load_alex_user | 1.489s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_first_open_time_fresh | fresh_user | 1.477s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 4 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_plain_text_visible_time | default | 1.476s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_burst_visible_time | default | 1.415s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_plain_text_visible_time | default | 1.369s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 4 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_gif_visible_time | default | 1.361s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 3 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_send_first_open_time_fresh | fresh_user | 1.348s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_first_open_time_wallet_load | wallet_load_user | 1.339s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_gif_visible_time | default | 1.324s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 3 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_receive_first_open_time_wallet_load_alex | wallet_load_alex_user | 1.299s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 3 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_add_account_time_wallet_load_alex | wallet_load_alex_user | 1.241s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 3 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_swap_first_open_time_wallet_load_alex | wallet_load_alex_user | 1.221s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 3 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_first_open_time_wallet_load_alex | wallet_load_alex_user | 1.137s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_send_time_wallet_load_alex | wallet_load_alex_user | 1.122s | `915bb45` | 2026-12-22 01:36 | Slow (>1.0s) in 3 of last 5 builds -- consider a backlog ticket | — |
