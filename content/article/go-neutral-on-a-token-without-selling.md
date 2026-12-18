---
title: Go Neutral on a Token Without Selling
slug: go-neutral-on-a-token-without-selling
tags:
  - blockchain
  - Tokenization
  - mcp
  - "#Howto"
url: ""
image: https://ucarecdn.com/af62ee19-fb82-4990-9505-6dfc2926b403/
image_text: ""
---

**To take a token's price risk off without selling, an AI agent chains three Alphagrowth MCP calls: goal\_options for the user's choices, project\_metrics for how much the market can absorb, and perp\_markets for the hedge. On $1M of ONDO on 5 December 2026, a Hyperliquid short received 10.95% a year, and Hyperliquid was the only venue large enough.**

This is one of our MCP strategies: a recipe any AI agent can follow with the [Alphagrowth MCP server](https://alphagrowth.io/mcp-server). Swap ONDO for any token with a perp market.

## When should an agent use this strategy?

When a user wants out of the price but not out of the token. They say things like:

*   "I hold ONDO and want to go neutral for now."
    
*   "How do I hedge without selling?"
    
*   "I'm nervous about a drop but want to keep my tokens."
    

## The strategy, step by step

### Step 1: turn the goal into options

Call: goal\_options(goal: "I hold ONDO and want to go neutral for now", category: "go\_neutral", token: "ONDO", amount\_usd: 1000000)

Read: open\_questions (can the user trade perps where they live, do they want to keep the tokens, for how long), then each option's means, facts and check\_with. Here: hold, sell, or keep the tokens and short a perp.

Pass on: ask the open questions first. Then follow each option's check\_with call.

### Step 2: size a sale against the market

Call: project\_metrics(slug: "ondo-finance")

Read: price\_usd, market\_cap\_usd, volume\_24h\_usd. Here: $0.2211, $1.08B and $158.7M, so $1M was 0.63% of a day's volume (1.79% on 2 December, before the sell-off).

Pass on: whether a sale would move the price.

### Step 3: price the hedge

Call: perp\_markets(symbol: "ONDO")

Read: funding\_annualized\_pct and open\_interest\_usd per venue.

Pass on: the venue whose open interest can hold the short.

## What did it return for $1M of ONDO?

  
![](https://ucarecdn.com/b25786b0-3050-4665-b574-f936b7087db4/)

As of 5 Dec 2026, 03:21 UTC. Sources: [ONDO on Alphagrowth](https://alphagrowth.io/ondo-finance), [Alphagrowth perp data](https://market.alphagrowth.io/tokens/ONDO). If the user sells instead, goal\_options listed stablecoin pools for the proceeds at 2.93% to 5.13% APY.

## How should an agent read the result?

1.  **Pick the venue by size, not by rate.** The best rate, 11.39% on Extended, sits on $174,302 of open interest. A $1M short there would be the market. Only Hyperliquid can hold it.
    
2.  **10.95% is a default.** Hyperliquid builds 0.01% every eight hours into funding, per [Hyperliquid's funding docs](https://hyperliquid.gitbook.io/hyperliquid-docs/trading/funding). It says little about anyone's view on ONDO.
    
3.  **Funding is rent, not yield.** Lighter's ONDO funding read 10.51% on 2 December and -9.64% on 5 December. Quote a year at one rate as a yardstick, never a forecast.
    
4.  **Name the risks.** The short needs margin and is liquidated if ONDO rises far enough. Some venues are closed to some countries. Hold is always an option.
    

## How do you adapt it to other agendas?

*   **Protect before an unlock:** the same calls with category protect\_before\_unlock, plus token\_unlocks. See our unlock strategy.
    
*   **Borrow instead:** category borrow, then borrow\_markets, turns the tokens into cash without selling.
    
*   **Park proceeds:** category deposit with the stablecoin and amount returns pools sized against the deposit.
    
*   **A team, not a holder:** category grow\_tvl is for chains and protocols that want more deposits.
    

The MCP also serves a skill, defi-goals, that teaches an agent this whole flow. Agents that support MCP skills load it with skills/list.

## How do you connect the Alphagrowth MCP?

Add the server at [https://alphagrowth.io/mcp](https://alphagrowth.io/mcp) to any MCP client: Claude, ChatGPT, Cursor or your own agent. It is free, needs no key, and every answer carries its source and date. One-click setup is on the [Alphagrowth MCP server](https://alphagrowth.io/mcp-server) page. Every tool is also a REST endpoint under /api/v1.

## FAQ

### Is a perp hedge the same as selling?

No. You keep the tokens and whatever they earn or vote with. You take on funding, margin and liquidation risk on the short.

### What does delta neutral mean?

A position whose value barely moves with the token's price, because a long and a short of the same size cancel out.

### Does the MCP place the trade?

No. It returns options with dated figures. Nothing in it builds or signs a transaction.

### What is open interest?

The total value of open positions in a perp market. It shows how large a position the market can take without moving.

A hedge rents protection. A loan against the tokens turns them into cash without selling them. [Ask our private lending desk about ONDO.](https://alphagrowth.io/private-lending?ask_asset=ONDO&ask_interest=borrow&ask_service=private_lending&ask_tool=blog_strategy&utm_source=blog&utm_medium=web&utm_campaign=strategies&utm_content=mcp-strategy-go-neutral-without-selling)

_Market data, not a quote, an offer of credit or advice. Rates, funding and liquidity change by the hour. Alphagrowth built the MCP server and the data used here._
