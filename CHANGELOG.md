# Changelog

## 2.0 - Ultimate Edition (this version)
New
- Black-and-gold menu with sidebar, search, scrolling, sliders, colour picker, opening animation; opens with `\`.
- **TikTok LIVE** from inside the game: username field + Connect / Disconnect, real status, auto-reconnect.
  Chat, gifts, follows, shares, likes and viewers. Viewer commands (!sky !swords !donuts !hearts !confetti !fireworks).
- **Giveaway** with `!join` (custom word), duplicate protection, remove participant, 1-5 winners, history.
- Universal `!join` for every open lobby. New games: Giveaway, Coinflip vote, Reaction game, Chat poll.
- **Pay Confirm** for your own /pay command, with double-payment protection and history.
- **Skies**: 15 presets (was 7), only in the overworld above ground, auto-cycle, plus a built-in resource pack with a donut sun and neon moons.
- Draggable HUD panels, profit graph, top-payers board, opacity, compact mode, profit goal and milestone celebrations.
- Profiles (3 slots), automatic backups, session and giveaway history, Feature Lab, dashboard.
- Money chat log in the menu and in `config/donuthud-chatlog.txt` to debug payment detection.
Changed
- Payment patterns now allow `[tags]` and symbols in front of a line (still no chat spoofing).
- Mod renamed to TheSpearMace's Donutmod - Ultimate Edition 2.0 (mod id stays `donuthud`, so old settings carry over).
- Old pattern settings are reset once to the new defaults.
Fixed
- `afterBackground` event signature (build error in 1.0).
Removed
- The separate `tiktok-bridge` folder: the mod now installs and starts the bridge itself.

## 1.0
First version: profit HUD, alerts, sky overlays, wheel, horse race, raffle.
