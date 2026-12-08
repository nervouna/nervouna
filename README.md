# Damao (大毛)

I'm Xiaoyu Guan. By day I'm a product manager working on Android tablets. After hours I make small apps for my own Mac and iPhone, and publish the ones worth sharing.

I write very little of the code in these repositories. I write the issues. Each issue is a spec; coding agents, mostly Claude Code, deliver one pull request per issue; an orchestrator agent reviews it, re-runs the acceptance checks and merges. My part is deciding what to build, what to cut, and whether it holds up when I use it.

## Things I use every day

- <img src="assets/icons/inkflow.png" width="20" height="20" alt="" align="absmiddle"> **[InkFlow 墨流](https://damao.io/en/inkflow/)**: an offline pinyin input method for macOS, built on Rime. Mixed Chinese and English typing, on-device dictation, AI only if you turn it on. Ranking changes ship only when they win on my own typing logs.
- <img src="assets/icons/drip.png" width="20" height="20" alt="" align="absmiddle"> **[Drip 点滴记账](https://apps.apple.com/app/id6819748641)**: an expense tracker for iPhone. Two taps per entry, no account, no ads.
- <img src="assets/icons/piccolo.png" width="20" height="20" alt="" align="absmiddle"> **[Piccolo](https://piccolo.damao.io/)**: moves, resizes and arranges windows from the keyboard. Built so I could stop paying for Raycast.
- <img src="assets/icons/appfinder.png" width="20" height="20" alt="" align="absmiddle"> **[AppFinder](https://github.com/nervouna/appfinder)**: a launcher that switches to ABC while you search, so a Chinese input method never eats your query.
- <img src="assets/icons/macchiato.png" width="20" height="20" alt="" align="absmiddle"> **[Macchiato](https://github.com/nervouna/macchiato)**: a new light and dark 4K wallpaper every day, in the colors of the 24 solar terms.
- <img src="assets/icons/clickclick.png" width="20" height="20" alt="" align="absmiddle"> **[ClickClick](https://github.com/nervouna/clickclick)**: counts key presses on each keyboard. Never records what you type.
- <img src="assets/icons/dayscounter.png" width="20" height="20" alt="" align="absmiddle"> **[DaysCounter](https://github.com/nervouna/dayscounter)**: widgets that count down to your next all-day calendar event.
- <img src="assets/icons/alfred.png" width="20" height="20" alt="" align="absmiddle"> **[Alfred](https://github.com/nervouna/alfred)**: my research assistant, built on the Claude Agent SDK, with its own iPhone app.

## Agent tooling

- **[orchestrate](https://github.com/nervouna/orchestrate)**: the skill that runs the issue, PR, review and merge loop above. Works in Claude Code, Codex, Antigravity and Pi.
- **[agent-instructions](https://github.com/nervouna/agent-instructions)**: the global rules I give every AI client and coding agent, kept as code and linted.
- **[agent-workflows](https://github.com/nervouna/agent-workflows)** and **[codex-plugins](https://github.com/nervouna/codex-plugins)**: workflow skills and session stats for Codex.
- **[Quota](https://github.com/nervouna/hard-viber)**: a menu bar app that shows how much of each AI subscription's quota is left. Its share image reads "Somebody vibed too hard."
- **[Claude Pet](https://github.com/nervouna/claude-pet)**: a voxel Claude Code mascot that lives on the desktop and acts out what Claude is doing.

## Experiments

Projects where the agents get more of the wheel.

- **[Omarchy on Xiaomi Pad 9 Pro](https://github.com/nervouna/omarchy-on-xiaomi-pad-9-pro)**: Arch Linux ARM and Hyprland running natively on the tablet, with no Android framework underneath. An agent on scheduled tasks keeps it close to upstream Omarchy.
- **[Shanhe 山河](https://github.com/nervouna/shanhe)**: a turn-based 4X strategy game on the real terrain of East Asia. Claude writes the design and the code; I make the product calls.
- **[Chu–Han Contention 楚漢爭鋒](https://nervouna.github.io/fable-chess/)**: xiangqi staged as a 3D battle, with a cinematic for every capture. Plays in the browser.
- **[Durian Slug](https://nervouna.github.io/TheDurianGame/)**: a Metal Slug–style run-and-gun set in Penang. Also plays in the browser.

## Elsewhere

- Blog: [Ignore the Blueprint](https://zhangdamao.com)
- X: [@nervouna](https://x.com/nervouna)
- Apps: [damao.io](https://damao.io/en/)

Many of my projects are named after coffee drinks. The menu is getting short.
