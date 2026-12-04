![Aqevu 1-Minute Price-Level Architecture](./aqevu_1min_prediction_architecture.svg)

# Aqevu: 1-Minute Price-Level Predictions & Non-Custodial Ask-Your-AI Handoff on Solana

*By Marco Aurélio Sugamele ([`@Royalmmac`](https://x.com/Royalmmac)) • Promotional entry for the [`@aqevu1`](https://x.com/aqevu1) Superteam Competition*

- **6-Part X Explainer Thread (`@Royalmmac` · `@aqevu1`):** [`https://x.com/Royalmmac/status/2128641005440410106`](https://x.com/Royalmmac/status/2128641005440410106)
- **Live Interactive 1-Minute Board & Ask-Your-AI Inspector:** [`https://royalmmac.github.io/bounty-artifacts/aqevu-1min-level-simulator.html`](https://royalmmac.github.io/bounty-artifacts/aqevu-1min-level-simulator.html)
- **Try Aqevu on Solana:** [`https://aqevu.xyz`](https://aqevu.xyz)
- **Official Documentation & Risk Disclosures:** [`https://aqevu.xyz/docs`](https://aqevu.xyz/docs)
- **Machine-Readable Live AI Feed (`AQEVU-SHORT v1`):** [`https://aqevu.xyz/ai`](https://aqevu.xyz/ai)
- **Follow Aqevu:** X [`@aqevu1`](https://x.com/aqevu1) • Instagram [`@aqevu1`](https://www.instagram.com/aqevu1/)

---

## 1. Beyond Up-or-Down: Discrete 1-Minute Price Levels

Most short-timeframe market interfaces force users into a flat up-or-down guess from a single entry line. **Aqevu** ([`https://aqevu.xyz`](https://aqevu.xyz)) replaces that single line with a **multi-level 60-second price grid** settled in `USDC` on Solana:

1. **One Round = One UTC Minute (`60 Seconds`):**
   - **Seconds `00–40`:** Prediction window is open. Contract prices update every second in cents (`5¢` to `95¢` in whole cents; `0.1¢` steps below `5¢` and above `95¢`).
   - **Seconds `40–60`:** New predictions lock. The live market continues moving toward the minute boundary.
   - **Second `60`:** **Only the closing price at second 60 counts.** Price feeds come from **Hyperliquid**, and round outcomes are written on **Solana**.
2. **Two Sides on Every Level (`Reaches` vs. `Doesn't reach`):**
   - Instead of guessing merely "up" or "down", you pick a **specific price level** on the ladder and choose whether the second-60 closing price **`Reaches`** it (goes past that level from where the price was when purchased) or **`Doesn't reach`** it (stays short of it).
   - If the closing price lands **exactly on the level**, it resolves to the side toward the round's start price.
3. **Transparent `$1.00 USDC` Contract Economics:**
   - **1 contract pays `$1.00 USDC`** if its side is right, and **`$0.00`** if its side is wrong.
   - **Purchase fee:** `$0.00` (zero fee when buying, and zero fee if a prediction is wrong).
   - **Settlement fee:** `5%` of profit, paid **only** on winning contracts.
   - **Honest Risk Boundary (`18+`):** Aqevu uses real `USDC`, and you can lose 100% of the contract cost you put in. During the current **Test Launch**, safety caps are set to **up to `$10` per purchase**, **up to `$10` per round on each coin**, and **up to `$100` per session key**.

### Worked Settlement Example (`SOL` Board Snapshot `1796111330`)
Suppose `SOL` starts the UTC minute at `$73.1750` (`level step = 0.01`), and at second `14` you select **5 contracts** of **`Reaches ↑ 73.1850`** priced at **`24¢`** (`$0.24 USDC` per contract):

| Metric | Outcome If `SOL` Closes Past `73.1850` | Outcome If `SOL` Closes Short of `73.1850` |
| :--- | :--- | :--- |
| **Upfront Cost Paid** | `$1.20 USDC` (`5 × $0.24`, `$0` buy fee) | `$1.20 USDC` (`5 × $0.24`, `$0` buy fee) |
| **Gross Settlement** | `$5.00 USDC` (`5 × $1.00`) | `$0.00 USDC` |
| **Gross Profit** | `+$3.80 USDC` | `$0.00 USDC` |
| **Protocol Fee (`5%` of Profit)** | `-$0.19 USDC` | `$0.00 USDC` |
| **Net Payout / Net Result** | **`$4.81 USDC` (`+$3.61` net)** | **`$0.00 USDC` (`-$1.20` loss)** |

---

## 2. Major Assets + Solana Memecoins on the Same Grid

Aqevu runs simultaneous 1-minute boards across major crypto assets and high-velocity memecoins (note that the supported coin lineup can change over time):

| Coin | Observed Round Start (`#29935188`) | Discrete Level Step | Live Board Address |
| :--- | :--- | :--- | :--- |
| **BTC** | `$60,621.9` | `10` | `https://aqevu.xyz/?asset=BTC` |
| **SOL** | `$73.1750` | `0.01` | `https://aqevu.xyz/?asset=SOL` |
| **FARTCOIN** | `$0.08533` | `0.00002` | `https://aqevu.xyz/?asset=FARTCOIN` |
| **PNUT** | `$0.02815` | `0.00001` | `https://aqevu.xyz/?asset=PNUT` |
| **MOODENG** | `$0.029614` | `0.000006` | `https://aqevu.xyz/?asset=MOODENG` |

All boards settle exclusively in **`USDC` on Solana** from your own self-custody wallet (**Phantom**, **Solflare**, or **MetaMask**). Because **Aqevu pays Solana network fees** on board predictions and claims, you **do not need `SOL`** in your wallet to participate.

---

## 3. How `Ask your AI` (`aqevu.xyz/ai`) Works Under the Hood

One of Aqevu's cleanest product innovations is the **Ask your AI** workflow on the main board. Rather than asking users to hand funds or keys over to an opaque bot, Aqevu exposes a zero-JavaScript, plain-HTML / Markdown live feed (`Accept: text/markdown`) at [`https://aqevu.xyz/ai`](https://aqevu.xyz/ai) rebuilt every second:

### Step-by-Step Non-Custodial Handoff
1. **Copy the Prompt on `aqevu.xyz`:** Paste it into **ChatGPT** or **Claude** (or tap the quick-launch buttons). The prompt includes a Unix timestamp (`?t=...`) plus three fresh cache-busting addresses (`&r=1`, `&r=2`, `&r=3`) so follow-up checks in the same chat never read a cached snapshot older than `10` seconds.
2. **AI Reads Live Levels & Checks the `<20s` Cutoff:**
   - If **fewer than `20` seconds** remain before predictions close at second `40`, the assistant outputs **no link** and tells you in how many seconds to ask again when the next round starts.
   - Otherwise, the assistant explains which coin, level, and side it would pick, states the live cent price, payout multiple, and **full-loss risk**, and writes a **prefilled board URL**:
   ```text
   https://aqevu.xyz/?asset=SOL&level=73.1850&dir=up&side=reaches&n=1&max=24&q=1796111330&src=ai
   ```
3. **Built-In Protocol Guardrails Inside Every Prefilled URL:**
   - `n=1`: Strictly capped at **one contract per link** (any larger number is coerced to `1`).
   - `max=24`: Your top acceptable price in cents. When you open the link, if the live contract price has moved above `24¢`, the `Buy` button **waits** instead of filling at a worse price.
   - `q=1796111330` & `dir=up`: Binds the suggestion strictly to that single UTC round and price direction. Once predictions close at second `40`, the suggestion expires and never carries over into the next minute.
4. **You Confirm in Your Own Wallet:**
   - **Opening the link never buys anything.**
   - **The AI never touches your money**, never holds private keys or session keys, and never executes transactions on your behalf. You see the highlighted row alongside the live price and decide whether to tap `Buy` in your own wallet.

---

## 4. Interactive Simulator

Explore all five asset ladders, test the `0–20s` / `21–40s` / `41–60s` UTC round clock, calculate net `USDC` payouts after the `5%` winner-only profit fee, and inspect live `src=ai` prefilled URLs in the companion web app:

- **Launch Simulator:** [`https://royalmmac.github.io/bounty-artifacts/aqevu-1min-level-simulator.html`](https://royalmmac.github.io/bounty-artifacts/aqevu-1min-level-simulator.html)
