# A strategy to revive PIVX: an open proposal

**Scarcity, AI-accelerated development and actual utility: a real privacy pool, higher throughput, bridges, apps and payments for AI agents.**

This is a personal proposal by one masternode operator. It is not affiliated with PIVX-Project and is not endorsed by it.

```
Status:      open proposal, published as an open contribution
On chain:    no. It is not a governance proposal yet, and nobody is asked to vote now
Vote:        later, if the emission vote passes, as its own proposal (working name REVIVAL-PLAN-2027)
Asks for:    agreement on strategy and direction; no budget
From:        the proposer of EMISSION-1-1.5-0.5
Published:   12 December 2026
Figures:     read that day, at block 5,708,785 unless stated otherwise
```

## Summary

PIVX is close to dead. Its last stable release is from February 2024. Its price has fallen 87% in a year. It trades on two exchange order books. Its chain carries about 120 transactions a day apart from block rewards. It still creates up to 9.4% more coins every year.

This is an open proposal for a strategy to revive it. It asks for no budget. It seeks agreement on a strategy and a direction.

**What this is.** An open contribution. I publish it for anyone to read, criticise, improve or take up, in whole or in part, and anyone may copy and reuse the text. It is not on chain, and nobody is asked to vote on it now.

**The strategy rests on three things.**

1. **Scarcity.** Cut new coins from at most 20 PIV a block to at most 3. This is proposal EMISSION-1-1.5-0.5, on chain since 5 December 2026.
2. **AI-accelerated development.** Build what PIVX is missing with the most advanced AI models available, including Daybreak and Astra, Fable and Opus, and Gemini. They write and test the code, cross-check each other's work, and run the security review and the upgrade work, so that this work does not wait for a budget PIVX does not have.
3. **Actual utility.** Give PIV real things to be used for: actual privacy from a real privacy pool, higher throughput, and private payments for AI agents. Scarcity makes a coin rarer, and use is what gives people a reason to hold it.

**What makes it possible.** A revival is possible if the price of PIV rises through scarcity, the missing work is delivered through AI-accelerated development, and what is built gives PIV actual use. This proposal is built on all three. I promise no price.

**The direction.** Five changes: lower emission, a real privacy pool, bridges, apps and utility, on a network with final blocks and higher throughput. PIVX keeps its name and its ticker.

**The order.** Scarcity comes first, and everything else depends on it. The rest goes ahead only if the cut is adopted, which means a PIVX Core release that sets an activation height for it.

**The vote.** Later. If the emission vote passes, I put this to the masternodes as its own proposal. A yes will say that they want PIVX taken in this direction. It will change no code and approve no spending beyond 10 PIV, the least a proposal can ask, which I will burn.

## PIVX today

The chain still runs. Blocks arrive about every minute, and 3,257 masternodes are online. The project and the market around it are close to dead.

- **Releases.** The newest stable release of PIVX Core is v5.6.1, of 21 February 2024. Version 6.0 has been an open milestone since July 2021. From late August 2025 to mid-June 2026, almost ten months, the main branch received no commits. An alpha for testnet followed on 18 November 2026, and 6.0 has no activation height on mainnet.
- **Price.** A PIV costs about two cents ($0.0209). That is 87% less than a year ago and 99.8% below its high of January 2018. All PIV in existence are worth about $2.3 million.
- **Markets.** CoinGecko lists two markets for PIV, MEXC and NonKYC, with about $78,000 traded in a day between them. Binance ended PIV spot trading on 17 August 2026. A US Treasury order of 6 November 2026 prohibits US financial institutions from making certain transfers of funds that involve MEXC. Its effective date is 9 January 2027.
- **Use.** In the 4,320 blocks to 12 December 2026, about three days, the chain carried 366 transactions other than block rewards: about 120 a day. About 97% of those blocks carried nothing but the reward.
- **Supply.** About 109 million PIV exist. Up to 20 new PIV come with every block: up to 10.3 million a year, 9.4% of the supply, with no end.
- **Privacy.** PIVX has had a shielded pool since January 2021, and 1.8% of the supply is in it. A shielded transaction pays 100 times the fee rate of a transparent one, wallets default to transparent addresses, and shielded coins cannot stake.
- **Reach.** One small bridge to another chain exists. It holds the PIV itself and has issued about 52,000 wrapped PIV (PIV issued on another chain against locked PIV) on BNB Smart Chain, held by 11 addresses. Its one liquidity pool on a decentralized exchange was created on 19 November 2026 and holds about $1,300. I have not reviewed the bridge. About twenty other tokens on other chains carry the PIVX name, and none that I checked names an issuer or a bridge. I found one phone wallet with shielding.
- **Money.** The treasury can pay at most 432,000 PIV a cycle, which is about 30 days. At today's price that is about $9,000 for everything the network funds.

## The strategy

### 1. Scarcity

Emission is the part of supply that PIVX's own rules control. EMISSION-1-1.5-0.5 cuts it in a single step, at a network upgrade.

| Per block | Today | After the cut |
| --- | --: | --: |
| Stakers | 4 PIV | 1 PIV |
| Masternodes | 6 PIV | 1.5 PIV |
| Treasury, at most | 10 PIV (432,000 a cycle) | 0.5 PIV (21,600 a cycle) |
| **Total, at most** | **20 PIV** | **3 PIV** |
| New coins a year, at most | About 10.3 million PIV, 9.4% of the supply | About 1.5 million PIV, 1.4% |

Counted from the supply of 5 December 2026, the supply after ten years is at most 124.1 million PIV. Under today's rules it could reach 211.3 million.

**Where it stands.** The emission proposal has been on chain since 5 December 2026 and stands at 836 yes and 232 no. It passes when its yes votes exceed its no votes by more than a tenth of the enabled masternodes: more than 325 today. 810 of the yes votes are mine. Its superblock, the monthly block that pays the proposals that passed, is block 5,745,600, about 7 January 2027. The code is written and tested, and it is public on my fork. I offered it as pull request [#2993](https://github.com/PIVX-Project/PIVX/pull/2993), which was closed unmerged on 6 December 2026 after three NACK (reject) reviews. A vote changes no code: the cut takes effect only when a PIVX Core release sets an activation height for it.

**Why it comes first.** At two cents a coin the treasury can pay at most about $9,000 a cycle, and PIVX cannot pay for its own recovery. A revival needs the price to rise, the work to be done and the coin to be used. The network does not control the price. It controls how many new coins it makes. I promise no price.

### 2. AI-accelerated development

PIVX cannot hire the engineers this work would need. AI models can now do much of it. I will use the most advanced models available, including Daybreak and Astra, Fable and Opus, and Gemini. They write the code and test it, cross-check each other's work, and run the security review and the upgrade work. People still decide what is built, review it and release it.

**What exists so far.** The emission change and its tests. An unpublished branch of preparatory work on the 6.0 alpha, with no consensus change on mainnet. Designs on paper for the app, for the bridge, for an upgrade that makes blocks final and for faster blocks. The bridge design needs rework, and I have written no app or bridge code. The code written so far was written and checked by AI models, and no human review has approved any of it yet.

**What AI does not replace.** Review by people, an independent audit of consensus code, and the maintainers' release. The rules are under [How the work is done](#how-the-work-is-done).

### 3. Actual utility

Scarcity makes PIV rarer. It does not make it used. Over the last three days the whole chain carried about 120 transactions a day other than block rewards, and a coin that nobody uses stays close to dead however few new coins are made. The third part of the strategy is to give PIV real things to be used for.

**Actual privacy: a real privacy pool.** PIVX has had a shielded pool since 2021, and 1.8% of its coins are in it. Shielding costs 100 times the normal fee rate, is off by default and takes coins out of staking, so it goes unused, and a pool that small hides little. The direction is a pool that is the normal place to hold PIV: shielded by default, with the fee penalty brought down, able to stake, and large enough to hide in. It is set out under [Change 2](#change-2-a-real-privacy-pool).

**Higher throughput.** Today a payment waits about a minute for its first block, and no block is ever final. By the size limits in the code, a block carries about 300 shielded payments, which is about five a second. The chain is far from full, so the first need is speed and certainty. The ceiling matters once payments arrive in number. The direction has two steps. First, final blocks: once a masternode quorum has signed a block, a payment in it is settled for good. Second, faster blocks: a design in which masternode committees make a block every 2 seconds that is final in seconds, with a target of 300 to 500 transactions a second. Both are set out under [the network upgrade](#underneath-final-blocks-and-higher-throughput).

**Agent utility.** Open standards such as x402 let AI agents pay for web services themselves. Today they pay on public chains, where anyone can see whom an agent pays, how much and how often, and that shows what its operator is building and buying. An agent may also make many small payments, which is where privacy and throughput meet. The direction is to make PIVX a place where an agent pays privately: from the shielded pool, within a budget its operator sets. It is set out under [Change 5](#change-5-utility).

Bridges and the app, Changes 3 and 4, are how people and agents reach all of this.

## The direction: five changes

PIVX keeps its name and its ticker: no rename and no new coin. Privacy stays optional.

| Change | Today | Direction |
| --- | --- | --- |
| **1. Lower emission** | Up to 20 new PIV a block, 9.4% a year | At most 3 PIV a block, 1.4% a year |
| **2. A real privacy pool** | 1.8% of PIV is shielded. Privacy costs 100 times the normal fee rate, wallets default to transparent, and shielded coins cannot stake | Shielded becomes the normal way to hold PIV, the fee penalty comes down, and shielded coins can stake. Later, a second shielded pool of a newer design |
| **3. Bridges** | Two exchange order books. One small bridge that holds the PIV itself, with about 52,000 wrapped PIV issued | Swaps that need no exchange, then a capped bridge with a liquidity pool beside it |
| **4. Apps** | A desktop wallet, a web wallet and one independent Android wallet | One app for phone and desktop that is private by default |
| **5. Utility** | PIV is held, staked and locked as collateral | Private payments for people and for AI agents. Later, other assets held shielded |
| **Underneath: the network** | A block a minute, never final | Final blocks, then faster blocks and higher throughput |

Change 1 is set out under [Scarcity](#1-scarcity).

### Change 2: A real privacy pool

A shielded pool hides a payment among the coins and users inside it, so a pool that holds 1.8% of the supply hides little. The direction is to fill it.

- **Shielded by default.** The app of Change 4 holds funds shielded unless the user chooses otherwise, and marks any public balance.
- **Privacy stops costing 100 times more.** The fee rate comes down in three steps. First, the 100-times multiplier, which is fixed in the code today, becomes a node setting. Second, each block gets a low-fee lane for shielded data. Third, the default comes down.
- **Staking without exposure.** Shielded coins could stake, and masternode collateral could be shielded. Both are upstream pull requests, [#2836](https://github.com/PIVX-Project/PIVX/pull/2836) and [#2876](https://github.com/PIVX-Project/PIVX/pull/2876), open since 2023 and not merged. I support them. The maintainers review and release them.
- **A second shielded pool.** Today's pool rests on a trusted setup: a one-time ceremony whose secret inputs all had to be destroyed. A new pool on the current generation of Zcash's shielded design needs none. Coins then migrate out of the old pool.

The measure is the share of the supply that is shielded: 1.8% today. The targets are 5%, then 20%, then more than half.

### Change 3: Bridges

PIV needs ways in and out that do not depend on two exchanges.

- **Swaps without an exchange.** Offers kept open on BasicSwap, an atomic-swap network where PIV is already listed, so that PIV can be swapped for bitcoin or litecoin with no middleman.
- **A capped bridge.** The one bridge that exists is small and holds the PIV itself. The direction is wrapped PIV on a large smart-contract chain, issued one for one against PIV locked on PIVX, where independent signers hold the locked PIV and a hard cap in the contract rises in steps. Beside it, a liquidity pool on a decentralized exchange, which needs no exchange listing.
- **A bridge that checks finality.** Once PIVX has final blocks, which cannot be reversed, the other chain verifies them itself, in place of trusting the signers.

### Change 4: Apps

One app for phone and desktop, private by default, for holding, staking, swapping and voting. Keys stay on the user's device. It is built new or on the Android wallet that already exists.

### Change 5: Utility

- **Private payments for AI agents.** Open standards such as x402 let AI agents pay for web services themselves. Today they pay in dollar stablecoins on public chains, where every payment shows whom the agent pays, how much and how often. The direction: an agent on PIVX pays from the shielded pool, within a budget its operator sets. PIVX Labs, the group behind the PIVX web wallet, already publishes an agent kit in an early version, and this builds on it. No x402 integration is designed yet.
- **Payments for people.** Payment requests with an encrypted memo as the receipt, simple merchant tools on PIVX Labs' merchant kit, and gift codes in the app.
- **Other assets held shielded.** Later: stablecoins and other assets brought across the bridge and held in the second shielded pool.

### Underneath: final blocks and higher throughput

Underneath sits a network upgrade that is not mine: PIVX 6.0. It brings masternodes registered on chain and, later, ChainLocks, which make a block final once a masternode quorum has signed it. The bridge and fast payments need that finality.

One change has to come first. The 6.0 code accepts a registered masternode only at an IPv4 address, and 3,045 of the 3,257 masternodes run on IPv6 or Tor. The direction is support for all three address types before any finality upgrade.

Higher throughput comes after final blocks. Today a block comes about every 60 seconds and may carry at most 750,000 bytes of shielded transactions. The design for the next step has masternode committees make a block every 2 seconds that is final in seconds, with a target of 300 to 500 transactions a second. It is a design: nothing of it is built or measured yet, and it would be its own proposal and vote.

## Roadmap

Phase 0 has dates, because the chain sets them. Phases 1 and 2 are counted from adoption of the cut, in cycles of 43,200 blocks, about 30 days. Phase 3 waits for a PIVX 6.0 release, and Phase 4 for its own vote. The order is the plan. The cycle numbers are targets, not promises.

| Phase | Target | What happens |
| --- | --- | --- |
| **0. Scarcity** | Now to adoption | The emission vote: the budget is finalized, which fixes what is paid, from block 5,742,720 (about 5 January 2027), and superblock 5,745,600 (about 7 January) pays what passed. If it passes, this open proposal is put to a vote after that: the earliest superblock it can reach is 5,788,800 (about 6 February). Then the cut in a PIVX Core release with an activation height |
| **1. A working base** | Cycles 1 to 2 | The preparatory work published for review: tests, tools and a census of the network's masternodes. One test swap of PIV made without an exchange |
| **2. Privacy and access** | Cycles 2 to 6 | The shielded fee setting and the low-fee lane offered to PIVX Core. Payment tools for AI agents. Swap offers kept open. The bridge running on test networks. The app in beta, shielded by default |
| **3. Final blocks and bridges** | After PIVX 6.0 is released | Registered masternodes on IPv4, IPv6 and Tor, then final blocks, on mainnet. The capped bridge and its liquidity pool. App version 1, with staking and voting |
| **4. The next generation** | Its own proposal and vote | The second shielded pool. Other assets held shielded. Faster blocks, final in seconds, for higher throughput |

Only the heights are exact. The dates assume about 61.5 seconds a block, the pace of the past year.

## How the work is done

| Who | Does what |
| --- | --- |
| Masternodes | Vote on the direction, when this proposal is put to them |
| Me, the proposer | I run the AI development on the most advanced models available and publish what is built |
| The maintainers of PIVX Core | Decide what PIVX Core reviews, merges and releases, and set every activation height |
| Everyone who runs a node | Upgrades before an activation height |

The models named under [AI-accelerated development](#2-ai-accelerated-development) come from different vendors. They write the code and cross-check each other's work, security included. People decide what is built, answer for it and hold every key.

These rules are for the work after the emission change. That change was written before them, and its review and release are the maintainers'.

1. **No consensus change ships without a PIVX Core release.** The maintainers review, release and set every activation height.
2. **AI work is labelled, and a person answers for it.**
3. **People review consensus code, and it is audited independently, before it activates.** Neither the reviewers nor the audit is in place yet.
4. **Tests decide.** The full unit and functional suites must pass, and every fix has a test that fails without it.
5. **Security problems are reported in private first.** Fixes ship before details.
6. **No signing keys or wallet keys go to a model.**
7. **Everything is published as open source.** New code is under the MIT licence of PIVX Core. Code built on GPLv3 software, such as the existing Android wallet, keeps that licence. I open no pull requests, issues or comments on the PIVX-Project repository unless invited.

## What it costs

**Nothing now.** An open proposal asks for nothing.

**When it is put to a vote: 10 PIV from the treasury, once, and I will burn them.** It will ask for a payment only because PIVX holds a vote only on a budget proposal. Submitting it will cost a fee of 50 PIV, which the network burns, and I will pay it.

**Every other cost is speculative today**, so this proposal names no figures and sets no budget. A yes will approve no spending beyond the 10 PIV. Any later request for treasury money would be its own proposal and its own vote.

## The vote, later

This proposal is not on chain. I publish it first as an open contribution, so that it can be read and criticised before anyone is asked to vote.

If the emission vote passes, I put it to the masternodes as its own budget proposal, under the working name `REVIVAL-PLAN-2027`. The earliest superblock it can reach is 5,788,800, about 6 February 2027.

- A yes will say: take PIVX in this direction.
- A no will say: do not.

A yes will be agreement on strategy and direction. It will change no code, set no activation height, approve no spending beyond the 10 PIV and bind no one. The proposal will pass if its yes votes exceed its no votes by more than a tenth of the enabled masternodes: more than 325 today, with 3,257 enabled.

Until it is submitted this page may change, and the commit history shows every change. When it is submitted, its link and hash are added here and the text is frozen. Later corrections are posted as dated notes.

## Disclosure

I run 810 masternodes, about a quarter of the 3,257 enabled, and I voted yes on EMISSION-1-1.5-0.5 with all of them. The cut reduces every masternode's reward by 75%, mine included. I hold PIV, so I gain if its price rises.

This proposal was drafted with AI assistance. I am responsible for it.

## Sources

- **The emission proposal:** on chain as `EMISSION-1-1.5-0.5`, hash `f2cee54fbf58604a1d72e3d456f6c62b28cfa647ffdbd8d73170124e43d23dd4`. Its text and code are in pull request [#2993](https://github.com/PIVX-Project/PIVX/pull/2993) (closed) and on the branch [`emission-cut`](https://github.com/Sovelo-dev/PIVX/tree/emission-cut) of my fork. The supply after ten years is from the table in its text.
- **Votes and masternodes:** `getbudgetinfo` and `getmasternodecount` on PIVX Labs' public node, [rpc.pivxla.bz](https://rpc.pivxla.bz/mainnet/getmasternodecount), at block 5,708,785.
- **Supply and the shielded share:** the PIVX Labs explorer, [explorer.pivxla.bz/api/v2](https://explorer.pivxla.bz/api/v2), at the same block.
- **Use and capacity:** the block list of the PIVX Labs explorer, [explorer.pivxla.bz/blocks](https://explorer.pivxla.bz/blocks), blocks 5,704,509 to 5,708,828, counted on 12 December 2026. Every block has two reward transactions, and the rest were counted. The size limits are in `src/consensus/consensus.h` and `src/sapling/sapling_transaction.h`: a shielded payment with one input and two outputs is about 2,400 bytes. The design target for faster blocks is from my own design, which is not published.
- **PIVX Core:** its [releases](https://github.com/PIVX-Project/PIVX/releases), the [6.0.0 milestone](https://github.com/PIVX-Project/PIVX/milestone/34), the commit history of its master branch and pull requests #2836 and #2876, read on 12 December 2026. The IPv4 rule is in `src/evo/specialtx_validation.cpp`.
- **Price and markets:** [CoinGecko](https://www.coingecko.com/en/coins/pivx), 12 December 2026, 00:50 UTC.
- **Exchanges:** Binance's [delisting notice](https://www.binance.com/en/support/announcement/detail/64cf7544b98e4f2ca7f54ba11fd72d9d); the US Treasury's [order on MEXC](https://home.treasury.gov/news/press-releases/sb0685) and FinCEN's [new effective date](https://www.fincen.gov/news/news-releases/fincen-extends-effective-date-order-prohibiting-certain-transmittals-funds-involving-mexc-global).
- **Wallets and kits:** [PIVX Labs' repositories](https://github.com/orgs/PIVX-Labs/repositories).
- **Swaps, bridges and agent payments:** [BasicSwap](https://basicswapdex.com/) and [x402](https://www.x402.org/). The bridge describes itself at `defi-bridge.pivxie.me`. Its token, holders and pool, and the other tokens that carry the PIVX name, were read from [GeckoTerminal](https://www.geckoterminal.com/) on 12 December 2026.
