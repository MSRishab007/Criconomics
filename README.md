# Criconomics



# 🏏 Criconomics: The Ultimate IPL Bidding & Deduction Game

Criconomics is a real-time, multiplayer sports trivia game designed for 2 to 8 players. It breaks away from traditional trivia by blending poker-style bluffing, dynamic market pricing, and resource management with deep Indian Premier League (IPL) data. Players compete not just on cricket knowledge, but on their ability to strategically acquire, withhold, and trade data clues to deduce a hidden "Target Cricketer."

---

## 🛠️ Tech Stack & Architecture

Criconomics operates on a **100% Serverless Architecture**, meaning there is no traditional backend (like Node.js or Python) running the game loops.

* **Frontend:** React (Vite) / SvelteKit
* **Hosting:** Vercel / Netlify
* **Backend & Database:** Supabase (PostgreSQL)
* **Real-time Engine:** Supabase Realtime (WebSockets)
* **State Management:** PostgreSQL Remote Procedure Calls (RPCs) and Database Triggers

### Why Serverless?

The game relies entirely on **Supabase Row Level Security (RLS)** to prevent cheating. Players cannot inspect the network tab to find the hidden cricketer because the database simply refuses to send the data unless the player legally "owns" the stat in the `unlocked_stats` table.

---

## 🔄 Core Game Loop

A standard match consists of multiple rounds (approx. 2–3 minutes each). Each round follows a strict, database-governed state machine:

### 1. Initialization & The "Greyed-Out" Clue

A secret Target Cricketer is selected. All players start with a baseline visual: a greyed-out UI profile. If the profile has empty slots under "Bowling" but full slots under "Batting", players instantly know the target is a pure batter or wicketkeeper.

### 2. The Blind Auction (10 Seconds)

The system generates 4–5 pseudo-random clues (Stats, Visuals, or Power-ups).

* Players use their in-game wallet (e.g., 1000 Coins / ₹10 Crores) to secretly place bids on the items they want.
* **Anti-Cheat Timer:** Bidding is strictly governed by a server-side PostgreSQL timestamp. Bids arriving after the 10-second mark are automatically rejected.

### 3. The Reveal & Secondary Market

The auction closes, and the highest bidders instantly receive their clues.

* **The 1.5x Copy Rule:** If Player A wins a stat for 100 coins, it is locked to their screen. Player B can bypass the auction and buy that exact stat by paying a 1.5x premium (150 coins).
* **The Royalty System:** When Player B copies the stat, Player A (the original owner) receives a 0.5x royalty (50 coins). This creates a massive incentive to bid early and predict what clues the room will want.

### 4. Guessing & Deduction

Players use their acquired clues to submit guesses for the Target Cricketer. The round ends immediately when the correct player is guessed or the clock runs out.

---

## 📊 The Clue Taxonomy (Auction Items)

To make the game dynamic, biddable items go far beyond raw numbers. They test pattern recognition and cricket intuition:

| Clue Tier | Clue Description | Strategic Value |
| --- | --- | --- |
| **Signature Silhouettes** | A looping, greyed-out video of the player's batting stance, bowling action, or iconic celebration. | Highly priced. Rewards hardcore fans who can recognize distinct mechanics (e.g., Bumrah's release). |
| **Smoothed Run Curves** | A visual line graph showing the player's career trajectory (runs/wickets) without exact years. | Identifies player eras (e.g., a massive peak in the middle vs. a young rising star). |
| **Franchise Timelines** | A horizontal bar showing the primary colors of the teams they played for in chronological order. | Perfect for identifying IPL journeymen based on their franchise history. |
| **Binary Prompts** | Strict Yes/No questions (e.g., "Has captained a team?", "Is an overseas player?"). | Instantly halves the potential player pool. |
| **Custom Year Selects** | The winner inputs a specific year to see the target's stats for that single season. | If the player inputs "2010" and gets "Did Not Play," they instantly know it's a modern-era player. |

---

## 🕵️ Guessing Mechanics & The "Ghost Hunt"

Players receive **5 Free Guesses** per round. Subsequent guesses cost coins on an escalating scale.

### The "Matches Together" Consolation

When a player makes an incorrect guess, the game returns a specific hint: **The exact number of IPL matches the guessed player and the target player appeared in together** (either as teammates or opponents).

* *Example:* If the target is Virat Kohli and the guess is MS Dhoni, the hint will show `~200 Matches`, indicating they played in the same era for a long time.

### The Paywall Feed (Anti-Free-Rider System)

To prevent players from hoarding their coins and simply copying the hard work of others, the public guess feed is obfuscated:

* When Player A makes a guess, the exact "Matches Together" number is private to them.
* The rest of the room sees a blurred feed: `Player A made a guess. [Pay 5 Coins to Reveal]` or a generic Hot/Cold emoji (🔥/🧊) based on how close the guess was.

---

## 🎁 Mystery Boxes & Power-Ups

Occasionally, a Mystery Box appears in the blind auction. Winning it grants tactical inventory items that disrupt the economy or information flow:

* **Incognito Mode (Ghost Batter):** The player's next 3 guesses are completely hidden from the public timeline, allowing them to test franchise connections secretly.
* **Right to Match (RTM) Card:** The holder can wait for a blind auction to end, then instantly match the winning bid to steal the clue for themselves.
* **Death Overs Lockout:** Freezes the guessing input boxes of all opponents for 15 seconds, granting exclusive time to deduce the answer.
* **The Short Sell:** If the target seems impossibly obscure, a player can lock themselves out of guessing. If no one in the room guesses the player by the end of the round, the "Shorter" steals the entire point pool.
* **The Bouncer:** A sabotage item that temporarily blurs a selected opponent's screen.

---

## 🗄️ Database Schema Concept (Supabase)

The entire architecture relies on JSONB and relational tables to maintain speed and flexibility:

* **`cricketers`:** Holds the master data. A single `stats` column formatted as JSONB stores everything (e.g., `{"2016_runs": 973, "is_left_handed": false, "teams": ["RCB", "DC"]}`). Client access is strictly forbidden via RLS.
* **`rooms` / `room_players`:** Tracks active sessions, timers, and live coin wallets.
* **`bids`:** Secretly records blind auction entries.
* **`unlocked_stats`:** The central ledger. A player can only view a stat if a row here links their `user_id` to the specific `stat_id` and `room_id`.
