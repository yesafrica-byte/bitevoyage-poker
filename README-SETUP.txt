BiteVoyage Poker v1.0 — Texas Hold'em practice

1. GitHub: create a NEW public repository under yesafrica-byte named bitevoyage-poker.
2. Extract ZIP. Upload all files/folders at repository ROOT (index.html and icons/ at same level). Commit to main.
3. Settings > Pages > Deploy from a branch > main > /(root) > Save.
4. Verify https://yesafrica-byte.github.io/bitevoyage-poker/index.html and install.html.
5. Blogger: NEW post, HTML mode, paste entire BiteVoyage_Poker_V1_0_Blogger_FULL.txt. Set title and search description. Do not replace any existing game article. The post loads engine.js and ui.js from GitHub Pages; publish GitHub first. If using another account/repo replace both script URLs and install URL.
6. Test 2/4/6 seats, sound, fold/call/raise, all-in, pause/resume, reload, and installation on actual Android/iPhone/PC. The installed app runs the standalone GitHub game, not the Blogger article. Storage is separate by origin; no account/cloud sync.
7. Ads: no live ad code included. Google recommends at least 150px from game and avoiding accidental clicks; review current publisher policies and page eligibility first. Exclude the game URL from Auto ads if placements intrude into controls. Optional ad template is supplied separately, not active. No ads in the PWA. Measure Active View, RPM and valid traffic; do not encourage clicks, auto-refresh ads or tie game rewards to ads. No revenue guarantee.
8. All chips are free practice tokens. No purchases, withdrawals, transfers, prizes, or real money. Adult practice only. Local AI Monte Carlo approximation, not a professionally benchmarked opponent; no multiplayer server.
9. Update engine/style/ui files, then bump CACHE in sw.js and v= query on Blogger to prevent stale assets. Keep backup.

Test: node test-engine.js (optional, kept outside public deployment). 1963 random hands / 12217 actions in one run, chip conservation, card uniqueness, terminal payout and state restore checks. Chromium injected HTML at 320/375/768/1280 widths with mocked localStorage; hand completion, no horizontal overflow, no page errors. Actual GitHub HTTPS, service-worker registration, native app installation and real Blogger rendering not verified in this environment.
