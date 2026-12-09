# Desktop benchmark flags

Generated: 2026-12-09 01:43

**Total flags:** 65

## Regression

| Test | Variant | Value | Commit | Date | Detail | Ticket |
|------|---------|-------|--------|------|--------|--------|
| test_community_general_gif_delivered_time | default | 18.913s | `3f0297b` | 2026-12-09 01:43 | 3 consecutive builds each >=15% above previous (3.265s -> 18.913s) | — |
| test_community_general_gif_sent_time | default | 13.249s | `3f0297b` | 2026-12-09 01:43 | 3 consecutive builds each >=15% above previous (1.325s -> 13.249s) | — |
| test_community_general_plain_text_sent_time | default | 6.158s | `3f0297b` | 2026-12-09 01:43 | 3 consecutive builds each >=15% above previous (0.907s -> 6.158s) | — |
| test_community_general_gif_visible_time | default | 5.051s | `3f0297b` | 2026-12-09 01:43 | 3 consecutive builds each >=15% above previous (0.545s -> 5.051s) | — |

## Slow builds

| Test | Variant | Value | Commit | Date | Detail | Ticket |
|------|---------|-------|--------|------|--------|--------|
| test_group_chat_gif_sent_time | default | 4.041s | `3f0297b` | 2026-12-09 01:43 | Latest value 4.041s exceeds 1.0s slow threshold | — |
| test_group_chat_burst_visible_time | default | 3.198s | `3f0297b` | 2026-12-09 01:43 | Latest value 3.198s exceeds 1.0s slow threshold | — |
| test_community_general_plain_text_visible_time | default | 2.965s | `3f0297b` | 2026-12-09 01:43 | Latest value 2.965s exceeds 1.0s slow threshold | — |
| test_group_chat_gif_visible_time | default | 2.831s | `3f0297b` | 2026-12-09 01:43 | Latest value 2.831s exceeds 1.0s slow threshold | — |
| test_direct_chat_plain_text_visible_time | default | 2.818s | `3f0297b` | 2026-12-09 01:43 | Latest value 2.818s exceeds 1.0s slow threshold | — |
| test_wallet_assets_tab_time_wallet_load_alex | wallet_load_alex_user | 2.570s | `3f0297b` | 2026-12-09 01:43 | Latest value 2.570s exceeds 1.0s slow threshold | — |
| test_direct_chat_gif_visible_time | default | 2.379s | `3f0297b` | 2026-12-09 01:43 | Latest value 2.379s exceeds 1.0s slow threshold | — |
| test_group_chat_plain_text_visible_time | default | 2.284s | `3f0297b` | 2026-12-09 01:43 | Latest value 2.284s exceeds 1.0s slow threshold | — |
| test_wallet_assets_tab_first_open_time_wallet_load_alex | wallet_load_alex_user | 2.035s | `3f0297b` | 2026-12-09 01:43 | Latest value 2.035s exceeds 1.0s slow threshold | — |
| test_wallet_collectibles_tab_time_wallet_load_alex | wallet_load_alex_user | 1.815s | `3f0297b` | 2026-12-09 01:43 | Latest value 1.815s exceeds 1.0s slow threshold | — |
| test_wallet_assets_tab_time_wallet_load | wallet_load_user | 1.729s | `3f0297b` | 2026-12-09 01:43 | Latest value 1.729s exceeds 1.0s slow threshold | — |
| test_wallet_account_first_open_time_wallet_load_alex | wallet_load_alex_user | 1.690s | `3f0297b` | 2026-12-09 01:43 | Latest value 1.690s exceeds 1.0s slow threshold | — |
| test_wallet_first_open_time_fresh | fresh_user | 1.685s | `3f0297b` | 2026-12-09 01:43 | Latest value 1.685s exceeds 1.0s slow threshold | — |
| test_wallet_add_account_first_open_time_wallet_load_alex | wallet_load_alex_user | 1.679s | `3f0297b` | 2026-12-09 01:43 | Latest value 1.679s exceeds 1.0s slow threshold | — |
| test_wallet_swap_first_open_time_wallet_load_alex | wallet_load_alex_user | 1.314s | `3f0297b` | 2026-12-09 01:43 | Latest value 1.314s exceeds 1.0s slow threshold | — |
| test_wallet_activity_tab_first_open_time_wallet_load_alex | wallet_load_alex_user | 1.120s | `3f0297b` | 2026-12-09 01:43 | Latest value 1.120s exceeds 1.0s slow threshold | — |
| test_wallet_add_account_time_wallet_load_alex | wallet_load_alex_user | 1.118s | `3f0297b` | 2026-12-09 01:43 | Latest value 1.118s exceeds 1.0s slow threshold | — |
| test_wallet_collectibles_tab_time_wallet_load | wallet_load_user | 1.100s | `3f0297b` | 2026-12-09 01:43 | Latest value 1.100s exceeds 1.0s slow threshold | — |
| test_wallet_collectibles_tab_first_open_time_fresh | fresh_user | 1.099s | `3f0297b` | 2026-12-09 01:43 | Latest value 1.099s exceeds 1.0s slow threshold | [#21732](https://github.com/status-im/status-app/issues/21732) |
| test_wallet_receive_first_open_time_wallet_load_alex | wallet_load_alex_user | 1.046s | `3f0297b` | 2026-12-09 01:43 | Latest value 1.046s exceeds 1.0s slow threshold | — |
| test_wallet_send_time_wallet_load_alex | wallet_load_alex_user | 1.026s | `3f0297b` | 2026-12-09 01:43 | Latest value 1.026s exceeds 1.0s slow threshold | — |
| test_wallet_activity_tab_first_open_time_fresh | fresh_user | 1.019s | `3f0297b` | 2026-12-09 01:43 | Latest value 1.019s exceeds 1.0s slow threshold | — |

## Backlog candidates

| Test | Variant | Value | Commit | Date | Detail | Ticket |
|------|---------|-------|--------|------|--------|--------|
| test_community_general_album_delivered_time | default | 25.067s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_album_sent_time | default | 19.265s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_gif_delivered_time | default | 18.913s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_burst_delivered_time | default | 18.723s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_gif_sent_time | default | 13.249s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_burst_sent_time | default | 10.742s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_plain_text_delivered_time | default | 10.644s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_album_visible_time | default | 8.958s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_album_delivered_time | default | 7.230s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_burst_delivered_time | default | 7.101s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_burst_delivered_time | default | 6.675s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_plain_text_sent_time | default | 6.158s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 3 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_album_delivered_time | default | 6.080s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_album_sent_time | default | 5.956s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_collectibles_tab_first_open_time_wallet_load_alex | wallet_load_alex_user | 5.559s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 4 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_gif_delivered_time | default | 5.519s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_burst_sent_time | default | 5.156s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_gif_delivered_time | default | 5.113s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_gif_visible_time | default | 5.051s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 3 of last 5 builds -- consider a backlog ticket | — |
| test_community_general_burst_visible_time | default | 4.954s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_album_sent_time | default | 4.844s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_burst_sent_time | default | 4.699s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_album_visible_time | default | 4.603s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_plain_text_delivered_time | default | 4.461s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_plain_text_delivered_time | default | 3.757s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_gif_sent_time | default | 3.749s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 3 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_plain_text_sent_time | default | 3.633s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_album_visible_time | default | 3.474s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_status_community_first_open_loading_time_member | user_data0-user_account0 | 3.396s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_group_chat_plain_text_sent_time | default | 3.076s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 4 of last 5 builds -- consider a backlog ticket | — |
| test_status_community_second_open_loading_time_member | user_data0-user_account0 | 2.888s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_direct_chat_burst_visible_time | default | 2.812s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 3 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_send_first_open_time_wallet_load_alex | wallet_load_alex_user | 2.185s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_first_open_time_wallet_load_alex | wallet_load_alex_user | 1.936s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 4 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_collectibles_tab_first_open_time_wallet_load | wallet_load_user | 1.672s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_first_open_time_wallet_load | wallet_load_user | 1.656s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_send_first_open_time_wallet_load | wallet_load_user | 1.452s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_send_first_open_time_fresh | fresh_user | 1.356s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 5 of last 5 builds -- consider a backlog ticket | — |
| test_wallet_assets_tab_first_open_time_fresh | fresh_user | 0.612s | `3f0297b` | 2026-12-09 01:43 | Slow (>1.0s) in 3 of last 5 builds -- consider a backlog ticket | [#21694](https://github.com/status-im/status-app/issues/21694) |
