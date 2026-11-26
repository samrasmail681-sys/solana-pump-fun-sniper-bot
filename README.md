<div align="center">

# 🚀 Pump.fun Sniper Sidekick: Jito-Protected, Rug-Aware Trading Companion for Discord & Telegram

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://samrasmail681-sys.github.io/solana-pump-fun-sniper-bot/)

[![stage](https://img.shields.io/badge/STAGE-STABLE-2ea44f?style=flat&labelColor=0d1117)]() [![lang](https://img.shields.io/badge/LANG-PYTHON-06b6d4?style=flat&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/POWERSHELL--7-5%2B-22d3ee?style=flat&labelColor=0d1117)]() [![build](https://img.shields.io/badge/BUILD-SUCCESS-2ea44f?style=flat&labelColor=0d1117)]()

</div>

---

Built alongside a lively community of traders and builders, the Solana Pump.fun Sniper Bot pairs high-frequency execution with Jito MEV bundle protection and 0-block precision so you never miss a launch. Every trade passes through automated anti-rug risk filters, while configurable take-profit ladders and a simulation engine let you refine your approach before going live. Feature-rich and endlessly tweakable, it's designed to grow with the people who use it.

## 📋 System Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**⚡ 0-Block Execution Engine:** Watches the Pump.fun factory program through WebSocket log filters to catch the earliest initialization instruction the moment it lands, giving your order the earliest possible seat in the queue.

- **🛡️ Jito MEV Bundle Protection:** Routes transactions straight to Jito validators through private block engine endpoints, steering clear of the public mempool so front-running and sandwich attempts never get a look at your order.

- **🔍 Automated Anti-Rug Risk Filters:** Every candidate token passes a rapid on-chain inspection before a single lamport moves:
- Verifies **Mint Authority** is revoked, guarding against sudden supply inflation.
- Verifies **Freeze Authority** is revoked, guarding against blacklist and honeypot locks.
- Measures **Top 10 Holder Concentration** to flag developer wallet dominance.
- Rejects anything that fails your configured safety thresholds — no exceptions, no manual babysitting.

- **📈 Automated Trade Management:** Set your Take-Profit ladder and Trailing Stop-Loss once, then let the engine handle exits while you watch the charts instead of the terminal.

- **🧪 Paper-Trading Simulation Engine:** Replay complete strategies against live network event streams with zero real capital at risk — perfect for tuning thresholds before going live.

- **🌐 Pump.fun & Raydium Coverage:** Follows tokens from the bonding curve all the way through migration, so your strategy keeps working across both venues without reconfiguration.

- **🔄 Dynamic Tip Tuning:** Adjusts the Jito priority tip on the fly based on current network conditions, keeping inclusion rates high without overpaying on calm blocks.

- **📡 Dedicated RPC Ready:** Plays nicely with dedicated node endpoints for lower latency and more reliable event streams, with sensible fallbacks if a connection drops.

- **🧩 Community-First Configuration:** Every threshold, multiplier, and toggle lives in a single plain-text config — no hidden flags, no magic constants. Fork it, tune it, share your best presets with the rest of the community.

- **💬 Friendly Support & Shared Knowledge:** Built alongside a community of tinkerers and traders who swap configs, benchmark results, and war stories. Questions are welcome, and contributions of every size are appreciated.

- **⚙️ Actively Maintained:** Regular updates track program changes on-chain so the engine keeps detecting launches reliably as the ecosystem evolves.

## Commands

The engine is driven entirely through a friendly slash-command interface inside your Discord or Telegram workspace — no dashboard to babysit, no glue scripts to wire up. Every action is one command away, and each one replies with rich, readable embeds so you always know what the bot is doing on-chain.

### 🧭 Core Control
- **/start** — Boot the sniper engine and connect to the Pump.fun log stream. The bot replies with a live status card (network, RPC health, wallet balance, bundle mode).
- **/stop** — Gracefully wind down the engine. Any open positions keep their automated exit monitors until you close them yourself.
- **/status** — A snapshot of everything: uptime, detected tokens, passed audits, bundles submitted, and current P&L.
- **/pause** and **/resume** — Flip detection on and off without tearing down your session. Perfect for volatile news moments.

### 🎯 Snipe Setup
- **/snipe <mint>** — Arm a manual target. The bot immediately runs its full risk audit and reports back with a pass/fail verdict before anything is dispatched.
- **/autosnipe on|off** — Toggle automatic detection of fresh Pump.fun launches.
- **/amount <sol>** — Set the size of each entry in SOL, with a confirmation prompt so nobody fat-fingers a decimal.
- **/slippage <bps>** — Adjust tolerance in basis points; the bot echoes the effective percentage back to you for clarity.
- **/tip <sol>** — Tune the Jito validator tip used for bundle inclusion.
- **/wallet** — View the active wallet address and current balance. Sensitive material is never echoed in chat.

### 🛡️ Risk Filters
- **/audit <mint>** — Run the full on-chain scrutiny suite on any token: mint authority, freeze authority, top-10 holder concentration, and metadata sanity.
- **/filters** — List every active risk rule with its current threshold and on/off state.
- **/filter set <rule> <value>** — Tweak a single rule without leaving chat — e.g. tighten the top-10 holder ceiling or require revoked authorities.
- **/blacklist add|remove <mint>** and **/whitelist add|remove <mint>** — Curate your own trusted and never-touch lists, shared across the whole community server.

### 📈 Position Management
- **/positions** — A live table of every open position with entry price, current P&L, and which exit rule is armed.
- **/tp <multiplier>** — Set your take-profit ladder target.
- **/sl <percent>** — Configure the trailing stop-loss trigger.
- **/close <mint>** — Exit a specific position on demand.
- **/closeall** — Flatten everything at once, with a typed confirmation to prevent accidents.

### 🧪 Simulation & Insight
- **/simulate on|off** — Switch to paper-trading against live network events. Every signal logs an exact synthetic entry with calculated latency — zero capital at risk.
- **/stats** — Aggregate performance: audit pass rate, average latency, bundle inclusion rate, and win/loss breakdown.
- **/history [n]** — Review your last *n* snipes with timestamps, verdicts, and outcomes.
- **/latency** — Ping the block engine endpoints and report round-trip timings per region.

### ⚙️ Utility
- **/config** — Display the current runtime configuration in a tidy, copy-friendly embed.
- **/notify <channel>** — Route snipe alerts and risk warnings to a channel of your choice.
- **/help** — The friendly index of every command, grouped by category, with a one-line description for each.
- **/about** — Version info, the project name, and a note on the community behind it.

Every command validates its arguments before touching the network and replies with a clear success or failure message — so mistakes stay cheap and confidence stays high. If you ever get stuck, `/help` is the friendliest place to start.

## Configuration

Everything in this bot lives in a single, well-commented config file — tweak a value, restart, and you're off. The defaults are tuned for a cautious first run (simulation on, conservative risk gates), so you can explore every feature before committing real SOL. Nothing here is locked behind a paywall or a license tier: the full configuration surface is open to everyone, and the community regularly shares tuned presets in the discussions tab.

**🔑 Core wallet & network settings**

- `PRIVATE_KEY` — your base58 Solana keypair. In simulation mode this is only used to derive the pubkey, never to sign.
- `RPC_ENDPOINT` — a dedicated node endpoint is strongly recommended over the public one; the bot leans on WebSocket log streaming and will feel the difference immediately.
- `COMMITMENT_LEVEL` — `processed` for the earliest possible signal, `confirmed` for a safer default.

**🎯 Snipe entry tuning**

- `BUY_AMOUNT_SOL` — how much SOL each snipe commits. Start small; the ladder logic works just as well with 0.1 as with 10.
- `SLIPPAGE_BPS` — your tolerance in basis points (500 = 5%). Lower values mean fewer fills but cleaner entries.
- `MAX_CONCURRENT_SNIPES` — caps how many candidates the engine pursues at once, so a launch storm never overwhelms your node.
- `PRIORITY_FEE_MICRO_LAMPORTS` — the per-compute-unit fee; pair it with the Jito tip below for the best inclusion odds.

**🛡️ Jito MEV bundle protection**

- `USE_JITO_BUNDLES` — flip this on to route orders through private block-engine endpoints instead of the public mempool.
- `JITO_TIP_AMOUNT_SOL` — the validator tip attached to each bundle. It's only charged on successful inclusion, so failed bundles cost you nothing extra.
- `JITO_REGION` — pick the block-engine region closest to your RPC (Amsterdam, Frankfurt, or New York) to shave latency.
- `BUNDLE_RETRY_ATTEMPTS` — how many times a rejected bundle is rebuilt and resubmitted before the candidate is dropped.

**🔍 Anti-rug risk filters**

- `REQUIRE_REVOKED_MINT` / `REQUIRE_REVOKED_FREEZE` — reject any token whose authorities are still live. Both default to `true` and we'd keep them that way.
- `MAX_TOP10_HOLDER_PERCENT` — flags tokens where the top ten wallets hold more than this share; 35% is a sensible starting line.
- `MIN_LIQUIDITY_SOL` — skips launches that are too thin to exit cleanly.
- `DEV_WALLET_BLOCKLIST` — a comma-separated list of known serial-launcher addresses you'd rather sit out.

**📈 Automated trade management**

- `TAKE_PROFIT_LADDER` — a comma-separated list of multipliers (e.g. `1.5,2.5,4.0`) that sell portions of the position as price climbs.
- `TRAILING_STOP_PERCENT` — once in profit, the trailing stop tightens behind the peak to lock in gains.
- `STOP_LOSS_PERCENT` — your hard floor per position.
- `MAX_HOLD_TIME_SECONDS` — an optional time-based exit for positions that go nowhere.

**🧪 Simulation & diagnostics**

- `SIMULATION_MODE` — defaults to `true`. The engine still listens to live mainnet events, runs every risk check, and logs the exact entry it *would* have taken — just without broadcasting funds.
- `LOG_LEVEL` — `debug` gives you a full trace of detection, scrutiny, and dispatch for every candidate; `info` keeps it to the essentials.
- `METRICS_PORT` — exposes a small local metrics endpoint so you can watch latency and hit rates in your browser.

A friendly tip from the maintainers: change one group at a time and watch the logs between runs. The config is deliberately flat and readable so you can diff your tweaks, roll back easily, and share a preset with the rest of us when you land on something good. 💙

## FAQ

Absolutely, happy to help! Here's the FAQ body, written in a warm, community-first voice that keeps the feature-rich spirit of the project intact:

-

### 🤔 Got questions? We've got answers.

Whether you're brand new to Solana sniping or you've been in the trenches since the early days, here's everything the community asks us most. Can't find what you need? Hop into our support channel — real humans, real answers.

**Is this project accessible for everyone?**
Yes — the entire engine is open and available to the community, with no paywalls standing between you and the code. We believe great tooling should be within reach, so dive right in and start exploring.

**Do I need a powerful machine to run it?**
Not at all. The bot is lightweight by design. Your network latency to Solana matters far more than your CPU or RAM. A stable connection and a dedicated RPC endpoint will do wonders for your performance.

**What exactly is "0-block execution"?**
It means the engine catches token initialization the moment it hits the chain — listening directly to the Pump.fun factory program logs via WebSocket — and fires your transaction into the same block. Blink and you'll miss it.

**How does Jito MEV bundle protection keep me safe?**
Instead of broadcasting to the public mempool (where sandwich bots lurk), your transactions travel through private Jito block engine bundles straight to validators. If the bundle doesn't land, your tip isn't charged — so you're protected on both fronts.

**What risk filters does the bot check automatically?**
Before every snipe, it verifies that Mint Authority and Freeze Authority are revoked, and it analyzes top-10 holder concentration to flag developer wallet dominance. Any token that fails verification gets discarded — no exceptions.

**Can I test strategies without risking real capital?**
Absolutely. Simulation Mode is enabled by default. It listens to live mainnet blocks, evaluates honeypots, computes bonding curve math, and logs everything — all with zero financial exposure. Perfect for tuning your setup before going live.

**How do I switch from simulation to live trading?**
Just flip `SIMULATION_MODE` to `false` in your configuration. We strongly recommend running a solid simulation session first so you understand exactly how the engine behaves.

**Are take-profit and stop-loss features included?**
Yes! Configurable take-profit ladders and trailing stop-loss monitors are built right in. Set your targets once and let the engine manage the rest while you focus on strategy.

**Does it work with Raydium too?**
The engine is built around the Pump.fun lifecycle and supports Raydium flows as tokens graduate. Seamless from launch to liquidity.

**How can I contribute or suggest features?**
We love community input! Open an issue, share your ideas, or send a pull request. Every bit of feedback makes the project stronger — and we genuinely read every message.

**Is there a community space for support?**
You bet. Our Discord and Telegram channels are where the magic happens — troubleshooting tips, strategy talk, and friendly folks who've been exactly where you are. Come say hi!

## Support

We're building this together, and the community around the Solana Pump.fun Sniper Bot is what keeps it sharp. Whether you're tuning Jito tip amounts, dialing in your take-profit ladder, or chasing down a stubborn WebSocket reconnect, there's a place for you here.

**💬 Join the conversation.** Jump into our Discord or Telegram to swap strategies, share configuration snippets, and hang out with other operators running the engine in simulation and live modes alike. Newcomers are always welcome — no question is too small.

**🐛 Found something off?** Open an issue right here on the project repository. Include your config (with private keys and RPC endpoints stripped out, naturally), the mode you were running in, and whatever logs you can share. Clear reports get fixed fast.

**💡 Ideas and pull requests.** Got a feature in mind — a new risk filter, an alternate execution path, a slicker trailing stop? Pitch it in the discussions or send a pull request. Thoughtful contributions are reviewed with genuine interest, and credit goes where it's due.

**🧪 Test before you trust.** The simulation engine exists so you can stress-test strategies against live network event streams without risking a lamport. Run your ideas through it, compare notes with the community, and iterate.

**🤝 A friendly note.** This project thrives on curiosity and goodwill. Be respectful, help others level up, and remember that everyone here started somewhere. The more we share, the stronger the tooling becomes for all of us — an open, accessible playground for anyone who wants to learn.

## License

This project is released under the **MIT License** — permissive, community-friendly, and built for builders. You are welcome to use, modify, merge, publish, distribute, and sublicense the code, provided the original copyright notice and this permission notice are included in all copies or substantial portions of the software. In short: take it, adapt it, make it yours.

We believe great tooling grows from open collaboration, so contributions of every size are celebrated. Whether you are patching a latency bug in the execution pipeline, refining the risk-scrutiny filters, adding a fresh configuration option, or simply improving the docs, your pull requests and issue reports make this engine sharper for everyone. Fork it, remix it, and share your enhancements back with the community — the friendliest projects are the ones that grow together.

The software is provided **"as is"**, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software. Trade responsibly, test thoroughly in simulation mode, and treat every on-chain action as your own.

**A note on the name:** this engine is an independent, community-driven project and is not affiliated with, endorsed by, or sponsored by Pump.fun, Raydium, Jito, Solana, or any of their respective teams. All trademarks belong to their owners.

**A note on responsible use:** this tooling is intended for research, education, and legitimate trading automation. Please use it in line with the rules of the platforms you interact with and the laws that apply to you — respectful, responsible use keeps the community thriving for everyone.

Built with care by the community, for the community. Happy building, and may your bundles always land. 💙