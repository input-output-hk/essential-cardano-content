---
title: "MON unlocks are coming: how to keep earning on your MON"
slug: mon-unlocks-are-coming-how-to-keep-earning-on-your-mon
tags:
  - blockchain
  - Monad
  - Tokenization
  - TokenUnlock
url: ""
image: https://ucarecdn.com/360a67d7-41ab-40ea-b724-120ac2d2084f/
image_text: ""
---

On November 24, [Monad](https://www.monad.xyz) turns one. The same day, the one-year lock on team and investor MON ends.

If you hold MON that is about to unlock, you have three moves. Sell it. Leave it idle. Or put it to work.

We built two shMON vaults on Monad for the third move. One keeps your MON exposure and adds yield. The other hedges your price exposure and pays you in dollars. Both come with an exit desk, because on Monad the hard part has never been getting into staked MON. It's getting out.

## A cliff, then a steady drip

On November 24, 16.6 billion MON unlock in a single cliff, according to AlphaGrowth's token unlock data: 10.7 billion for the team, 4.93 billion for investors and 988 million for the Category Labs treasury. At $0.0122 per MON, that's about $202 million, or 140% of the MON in circulation.

It doesn't stop there. Team tokens then vest at about 104 million MON a week through November 2029. On December 24, another 493 million unlock for investors and the treasury, and the same happens every month after that.

Treat the team figure as an upper bound for day one. Monad published percentages, not a dated schedule, and team tokens vest per person. Tokenomist models only 750 million team MON on the day, for 6.66 billion in total.

So this isn't a one-day decision. Everyone receiving MON will face the same question every month: what do I do with it?

Data: [Alphagrowth](https://alphagrowth.io/monad), as of November 23, 2026. Tokenomist's model via [TrustSwap](https://trustswap.com/blog/monads-unlock-is-18-days-away-nobody-can-agree-whether-its-6-7-billion-tokens-or-17-billion).

## Sink, don't sell: two vaults for unlocked MON

We say it to every founder we work with: the more places a token can go, the less of it gets dumped. Unlocked MON is no different.

The first place is staking. shMON is [Fastlane](https://www.fastlane.xyz)'s liquid staking token for MON. It earns staking rewards plus MEV, boosted through Chainlink SVR, and stays liquid. Our vaults at [monad.structures.gg](http://monad.structures.gg) take that shMON one step further.

Each vault runs the same loop:

1.  It supplies your shMON as collateral and borrows a stablecoin against it, on [Neverland](https://neverland.money) and on an [Euler](https://www.euler.finance) lending cluster.
    
2.  It buys more shMON with the loan, up to a 43% loan-to-value (LTV) target.
    
3.  It holds a short on Hyperliquid, sized to keep the vault at a fixed exposure to MON's price.
    

[Chainlink](https://chain.link) price feeds price every vault in our Euler cluster.

The vault earns shMON's staking yield on the larger position, plus the funding paid to shorts, minus the borrowing cost. The only difference between the two vaults is how much price exposure you keep.

![](https://ucarecdn.com/4601cdea-767e-4afa-8d6d-c2a214b68a0c/)

You can move between them. Hedge with Delta Neutral while the unlock settles. Move to Delta One when you want the exposure back.

Live returns for both vaults are on the site, shown as trailing 7-day APR. They move with staking rewards, Hyperliquid funding and borrow rates, so check them on the day you deposit.

  
![](https://ucarecdn.com/72284b8c-0ec3-4d69-a692-bfd207c24f0a/)

## Getting out is the hard part, so we built an exit desk

Staking MON is easy. Leaving shMON in size is not. Today there are three ways out:

  
![](https://ucarecdn.com/645aa80e-7584-4a7f-a944-c3bfe126f348/)

Read on chain, November 18–19, 2026. An aggregator like Kyberswap quotes 2.4% slippage to sell $86K of shMON for WMON.

For a person, a day-long wait is an inconvenience. For a levered vault, it's a liquidation risk: MON can move a lot in 20 hours. And in a selloff it gets worse: pools fill up with shMON, the instant redemption pool drains, and every leaver pays taker slippage. That has kept serious leverage off shMON.

Our exit desk closes that gap. Each vault has one, and it works like this:

1.  It parks the shMON in an unstaking vault (ushMON) on our Euler cluster and starts the slow unstake.
    
2.  It borrows wrapped MON (WMON) against that position, at up to 93% of its value. WMON lenders earn 20–30% APR for this one-day line of credit.
    
3.  It sells the WMON for USDC through its own Uniswap v4 pool, resting small maker orders one tick off the market, so it never pays taker slippage. A keeper fills them from the MON/USDC flow on other venues.
    
4.  A day later the unstake pays out, and the desk repays the WMON loan.
    

The person leaving is paid in stablecoin at shMON's rate, less a 0.30% fee that goes back to the vault. A replay of 30 days of Monad trading sold $200,000 this way in 13.5–35.5 hours, depending on how much of the passing flow the keeper won. The limit is no longer how much shMON the pools can absorb, but how much WMON the market trades for USDC each hour.

The desk also runs a public pool that buys anyone's shMON at 0.30% under shMonad's live rate. Fastlane's instant exit charged 0.41–0.73% in 8 of 10 hours over the last 30 days. Any router on Monad can reach the pool whenever the vault isn't processing its own exits, so it adds depth for every shMON holder, not just our depositors.

## What can go wrong

There is no free money. Here is what you take on:

*   **Leverage.** The vaults borrow against your shMON. A sharp MON move pushes the loan up. The bot pays down, unwinds and, at worst, sells at a loss to protect the vault.
    
*   **Funding can turn.** Hyperliquid funding is part of the return. When shorts pay instead of earn, the carry shrinks.
    
*   **shMonad risk.** If shMonad pauses unstaking or its rate drops (for example from slashing), the exit desk slows and its loans come under pressure.
    
*   **Smart contract risk.** ushMON was reviewed in-house, and every issue found is fixed and logged on GitHub. [The code is public](https://github.com/rootdraws/ushMON), and we welcome anyone to examine it. Reviews reduce risk. They don't remove it.
    
*   **Close to neutral, not exactly.** Delta Neutral rebalances toward zero exposure, so it drifts between rebalances.
    

Fees: Alphagrowth, as vault curator, takes 10% of performance gains. The 0.30% fee on shMON exits goes to the vault.

## Built with

*   [Monad](https://www.monad.xyz): the chain the vaults run on.
    
*   [Fastlane](https://www.fastlane.xyz): shMON, the liquid staking token every vault holds.
    
*   [Euler](https://www.euler.finance): the lending cluster and EulerSwap behind the exit desk.
    
*   [Neverland](https://neverland.money): lends stablecoins against the vaults' shMON.
    
*   [Chainlink](https://chain.link): price feeds for every vault in our Euler cluster.
    

## Before you decide what to do with your unlock

Selling is one option. Holding idle is another. We think putting MON to work, with a way out that doesn't cost you 1% or a day of risk, deserves a look.

See both vaults and their live numbers at [monad.structures.gg](http://monad.structures.gg). If you're receiving a large unlock and want to talk through Delta One versus Delta Neutral, [book a call with our team](https://calendar.app.google/JjkrVwr5nar8YLNQ7).

_Disclosure: AlphaGrowth built and operates these vaults and earns the performance fee described above. This post explains how the product works. It isn't investment advice._
