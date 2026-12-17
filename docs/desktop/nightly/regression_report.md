# Desktop benchmark flags

Generated: 2026-12-17 01:35

**Total flags:** 56

## Regression

| Test | Variant | Value | Commit | Date | Detail | Ticket |
|------|---------|-------|--------|------|--------|--------|
| test_wallet_send_first_open_time_wallet_load | wallet_load_user | 2.326s | `53d3e81` | 2026-12-17 01:34 | 3 consecutive builds each >=15% above previous (1.122s -> 2.326s) | — |

## Slow builds

| Test | Variant | Value | Commit | Date | Detail | Ticket |
|------|---------|-------|--------|------|--------|--------|
| test_wallet_swap_first_open_time_wallet_load_alex | wallet_load_alex_user | 1.145s | `53d3e81` | 2026-12-17 01:34 | Latest value 1.145s exceeds 1.0s slow threshold | — |
| test_wallet_receive_first_open_time_wallet_load_alex | wallet_load_alex_user | 1.001s | `53d3e81` | 2026-12-17 01:34 | Latest value 1.001s exceeds 1.0s slow threshold | — |

## Backlog candidates

| Test | Variant | Value | Commit | Date | Detail | Ticket |
|------|---------|-------|--------|------|--------|--------|
| test_community_general_album_delivered_time | default | 9.349s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_burst_delivered_time | default | 8.036s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_gif_delivered_time | default | 7.252s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_plain_text_delivered_time | default | 5.505s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_album_sent_time | default | 5.124s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_album_delivered_time | default | 4.902s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_album_delivered_time | default | 4.571s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_status_community_first_open_loading_time_member | user_data0-user_account0 | 4.309s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_album_sent_time | default | 4.227s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_album_sent_time | default | 3.863s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_burst_delivered_time | default | 3.367s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_gif_delivered_time | default | 3.265s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_burst_sent_time | default | 3.247s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_first_open_time_wallet_load | wallet_load_user | 3.210s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_gif_sent_time | default | 3.198s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_album_visible_time | default | 3.138s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_plain_text_delivered_time | default | 3.094s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_first_open_time_fresh | fresh_user | 3.039s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 4 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_burst_delivered_time | default | 2.974s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_album_visible_time | default | 2.931s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_gif_sent_time | default | 2.786s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_send_first_open_time_wallet_load_alex | wallet_load_alex_user | 2.750s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_plain_text_delivered_time | default | 2.748s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_gif_delivered_time | default | 2.731s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_album_visible_time | default | 2.722s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_status_community_second_open_loading_time_member | user_data0-user_account0 | 2.685s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_burst_sent_time | default | 2.646s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_first_open_time_wallet_load_alex | wallet_load_alex_user | 2.631s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 3 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_send_first_open_time_fresh | fresh_user | 2.576s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_collectibles_tab_first_open_time_wallet_load_alex | wallet_load_alex_user | 2.428s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_send_first_open_time_wallet_load | wallet_load_user | 2.326s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 4 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_burst_sent_time | default | 2.323s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_plain_text_sent_time | default | 2.280s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_gif_sent_time | default | 2.248s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_plain_text_sent_time | default | 2.128s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_plain_text_sent_time | default | 2.112s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_collectibles_tab_time_wallet_load_alex | wallet_load_alex_user | 1.970s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_assets_tab_time_wallet_load_alex | wallet_load_alex_user | 1.799s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_burst_visible_time | default | 1.775s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_collectibles_tab_first_open_time_wallet_load | wallet_load_user | 1.670s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_assets_tab_first_open_time_wallet_load_alex | wallet_load_alex_user | 1.603s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 4 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_gif_visible_time | default | 1.471s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 4 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_burst_visible_time | default | 1.441s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 4 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_assets_tab_time_wallet_load | wallet_load_user | 1.384s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_plain_text_visible_time | default | 1.308s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_burst_visible_time | default | 1.294s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 4 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_account_first_open_time_wallet_load_alex | wallet_load_alex_user | 1.282s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 4 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_add_account_first_open_time_wallet_load_alex | wallet_load_alex_user | 1.256s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 4 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_plain_text_visible_time | default | 1.194s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 4 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_gif_visible_time | default | 1.183s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 4 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_plain_text_visible_time | default | 1.178s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 4 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_gif_visible_time | default | 1.091s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 3 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_activity_tab_first_open_time_wallet_load_alex | wallet_load_alex_user | 1.020s | `53d3e81` | 2026-12-17 01:34 | Slow (>1.0s) in 3 of last 5 builds -- consider a backlog ticket | — |
