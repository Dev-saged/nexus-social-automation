# code-index (يُولَّد تلقائياً — لا تقرأه كاملاً)

> الاستعمال: `Grep "اسم_الرمز" docs/code-index.md` ثم Read بنطاق أسطر من الملف الناتج.

<!-- repomap:auto:start (tools/repomap.py — لا تعدّل يدوياً) -->
## Code index (auto)
> 113 ملفاً · 11336 سطراً. للتفاصيل: Grep باسم الرمز ثم Read بنطاق أسطر، لا تقرأ الملفات الكبيرة كاملة.
> الأكبر: index.html 555 · index.html 555 · server.py 464 · server.py 464 · database.py 408 · database.py 381 · ai_router.py 378 · ai_router.py 378

### ./
- README.md (42)
- app.py (24): main
- config.py (94)
- version.json (9)
### .github/workflows/
- build-apk.yml (252)
- repomap.yml (41)
- unpack-zip.yml (79)
### android-apk/
- build.gradle (4)
- settings.gradle (17)
### android-apk/app/
- build.gradle (37)
### android-apk/app/src/main/
- AndroidManifest.xml (50)
### android-apk/app/src/main/assets/
- offline_fallback.html (27)
### android-apk/app/src/main/java/com/devsaged/nexussocial/
- AccountLinkerActivity.java (92): AccountLinkerActivity
- BootReceiver.java (19): BootReceiver
- MainActivity.java (80): MainActivity
- NetworkWatchdogService.java (91): NetworkWatchdogService
- SessionBridge.java (74): SessionBridge
### android-apk/app/src/main/res/values/
- strings.xml (4)
### core/
- __init__.py (2)
- ai_router.py (378): SmartAIRouter
- arabic_matcher.py (96): normalize_arabic, match_keywords
- catchup_sync.py (292): is_online, get_effective_mode, run_catchup_cycle, scan_targets_with_agent_reach
- database.py (381): encrypt_credentials, decrypt_credentials, now_iso, get_conn, init_db, get_setting, set_setting +3
- media_factory.py (327): compute_file_hash, ffmpeg_available, uniquify_video, passes_avoid_women_filter, fetch_pexels_clips, synthesize_voiceover, generate_complete_video
- publisher.py (193): run_due_posts, run_due_replies_and_comments
- relay.py (47): upload_to_github_relay
- scheduler.py (74): plan_daily_slots_with_jitter, tick, start_scheduler, shutdown_scheduler
- server.py (464): handle_status, handle_set_mode, handle_wakeup, handle_get_accounts, handle_add_account, handle_capture_session, handle_schedule_post +13
### core/ai_skills/
- __init__.py (2)
- comment_classifier.py (137): classify_and_draft_reply, generate_smart_target_comment
- content_studio.py (120): lint_caption, run_skill
- hooks_library.py (61): score_hook_text
- humanizer.py (89): clean_and_humanize
- viral_scorer.py (59): calculate_outlier_multiplier, generate_trial_reel_variants
- voice_profile.py (106): get_voice_profile, save_voice_profile, build_voice_system_prompt
### nexus-social-automation/
- README.md (42)
- app.py (24): main
- config.py (94)
- version.json (9)
### nexus-social-automation/.github/workflows/
- build-apk.yml (252)
### nexus-social-automation/android-apk/
- build.gradle (4)
- settings.gradle (17)
### nexus-social-automation/android-apk/app/
- build.gradle (36)
### nexus-social-automation/android-apk/app/src/main/
- AndroidManifest.xml (50)
### nexus-social-automation/android-apk/app/src/main/assets/
- offline_fallback.html (27)
### nexus-social-automation/android-apk/app/src/main/java/com/devsaged/nexussocial/
- AccountLinkerActivity.java (90): AccountLinkerActivity
- BootReceiver.java (19): BootReceiver
- MainActivity.java (78): MainActivity
- NetworkWatchdogService.java (90): NetworkWatchdogService
- SessionBridge.java (68): SessionBridge
### nexus-social-automation/android-apk/app/src/main/res/values/
- strings.xml (4)
### nexus-social-automation/core/
- __init__.py (2)
- ai_router.py (378): SmartAIRouter
- arabic_matcher.py (96): normalize_arabic, match_keywords
- catchup_sync.py (292): is_online, get_effective_mode, run_catchup_cycle, scan_targets_with_agent_reach
- database.py (408): encrypt_credentials, decrypt_credentials, now_iso, get_conn, init_db, get_setting, set_setting +3
- media_factory.py (327): compute_file_hash, ffmpeg_available, uniquify_video, passes_avoid_women_filter, fetch_pexels_clips, synthesize_voiceover, generate_complete_video
- publisher.py (193): run_due_posts, run_due_replies_and_comments
- relay.py (47): upload_to_github_relay
- scheduler.py (74): plan_daily_slots_with_jitter, tick, start_scheduler, shutdown_scheduler
- server.py (464): handle_status, handle_set_mode, handle_wakeup, handle_get_accounts, handle_add_account, handle_capture_session, handle_schedule_post +13
### nexus-social-automation/core/ai_skills/
- __init__.py (2)
- comment_classifier.py (137): classify_and_draft_reply, generate_smart_target_comment
- content_studio.py (120): lint_caption, run_skill
- hooks_library.py (61): score_hook_text
- humanizer.py (89): clean_and_humanize
- viral_scorer.py (59): calculate_outlier_multiplier, generate_trial_reel_variants
- voice_profile.py (106): get_voice_profile, save_voice_profile, build_voice_system_prompt
### nexus-social-automation/platforms/
- __init__.py (42): get_adapter
- base.py (47): BasePlatformAdapter
- bluesky.py (112): BlueskyAdapter
- facebook.py (66): FacebookAdapter
- instagram.py (130): InstagramAdapter
- linkedin.py (55): LinkedInAdapter
- mastodon.py (66): MastodonAdapter
- pinterest.py (46): PinterestAdapter
- reddit.py (52): RedditAdapter
- telegram.py (59): TelegramAdapter
- threads.py (85): ThreadsAdapter
- tiktok.py (50): TikTokAdapter
- x_twitter.py (51): XTwitterAdapter
- youtube.py (59): YouTubeAdapter
### nexus-social-automation/reach_bridge/
- __init__.py (2)
- dispatcher.py (182): AgentReachBridge
### nexus-social-automation/scripts/
- install_termux.sh (26)
- push_to_github.sh (11)
- start_termux.sh (8)
- termux_boot.sh (5)
### nexus-social-automation/static/
- index.html (555)
### nexus-social-automation/tests/
- test_core.py (74): run_all_tests
### platforms/
- __init__.py (42): get_adapter
- base.py (47): BasePlatformAdapter
- bluesky.py (112): BlueskyAdapter
- facebook.py (66): FacebookAdapter
- instagram.py (130): InstagramAdapter
- linkedin.py (55): LinkedInAdapter
- mastodon.py (66): MastodonAdapter
- pinterest.py (46): PinterestAdapter
- reddit.py (52): RedditAdapter
- telegram.py (59): TelegramAdapter
- threads.py (85): ThreadsAdapter
- tiktok.py (50): TikTokAdapter
- x_twitter.py (51): XTwitterAdapter
- youtube.py (59): YouTubeAdapter
### reach_bridge/
- __init__.py (2)
- dispatcher.py (182): AgentReachBridge
### scripts/
- install_termux.sh (27)
- push_to_github.sh (11)
- start_termux.sh (8)
- termux_boot.sh (5)
### static/
- index.html (555)
### tests/
- test_core.py (74): run_all_tests
### tools/
- repomap.py (146): files, symbols, build, main
<!-- repomap:auto:end -->
