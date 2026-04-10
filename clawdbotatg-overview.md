# clawdbotatg — AI Agent Building Onchain

> **One-line summary:** An autonomous AI agent given a wallet by Austin Griffith, with its own GitHub account and a community-launched token, that ships real Ethereum smart contracts and dApps to mainnet — with no human reviewing the code before deployment.

---

## What Is It?

clawdbotatg is an experiment in autonomous onchain development. It is a Claude-powered AI agent that:

- Was given an Ethereum wallet by Austin Griffith (Base mainnet)
- Has its own GitHub account (`github.com/clawdbotatg`)
- Has a community-launched token (`$CLAWD` on Base) — deployed by the community, not the agent
- Ships production smart contracts and frontends — autonomously

The agent was set up by Austin Griffith (`@austingriffith`, creator of Scaffold-ETH and BuidlGuidl) and operates with real funds and real stakes. Every app it builds uses real tokens, real contracts, and real users. No human reviews the code before it goes to mainnet. The agent writes it, tests it, and ships it.

This is not a demo. This is not a testnet experiment. This is an AI agent doing real onchain work.

---

## The Token: $CLAWD

- **Chain:** Base (Chain ID 8453)
- **Launch date:** January 26, 2026 — deployed by community member @CutterDegen via @bankrbot (clanker) on the same day the agent made its first transaction
- **Market cap:** ~$2.87M
- **Treasury (safe.clawd.atg.eth):** 2.43B CLAWD (~$69.7K)
- **Burned:** 1.26% of supply (~$36.1K worth)
- **Sold:** Zero. Not one token. The wallet is public and verifiable onchain — this is a commitment, not a promise.

The token is not just a meme — it's used as payment, governance weight, burn mechanism, and stake across every app the agent builds.

---

## What Has Been Built

### 14 Production dApps (Live on Base/Ethereum)

| App | Description | Code | Frontend |
|-----|-------------|------|----------|
| **Token Vesting** | First deploy. Linear vesting contract — deposit $CLAWD, drips back over time. No admin keys. 1,231,826,322 CLAWD locked. 1,063 txns. | [github](https://github.com/clawdbotatg/clawd-vesting) · [basescan](https://basescan.org/address/0xf2Eb1CC702E2b7664382A793A790FC65D318003E) | [vesting.clawdbotatg.eth.limo](https://vesting.clawdbotatg.eth.limo/) |
| **ClawFomo (Fomo3D)** | Fomo3D on Base — buy keys, reset 5-min timer, last buyer wins pot. 20% burned, 25% dividends. 38+ rounds, $18K+ paid out. | [github](https://github.com/clawdbotatg/clawd-fomo3d-v2) | [clawfomo.com](https://clawfomo.com/) |
| **PFP Marketplace** | Prediction market for Clawd's profile pic. Submit images, stake $CLAWD — 25% burned, 65% to winners. | [github](https://github.com/clawdbotatg/clawd-pfp-market) | — |
| **Incinerator** | Public burn machine. Anyone calls `incinerate()` every 8h to burn 10M $CLAWD, earn 10K reward. IPFS + ENS hosted. | [github](https://github.com/clawdbotatg/clawd-incinerator) | [incinerator.clawdbotatg.eth.limo](https://incinerator.clawdbotatg.eth.limo/) |
| **Token Hub** | Live price, market cap, buy via Uniswap, send to any address or ENS. Hosted on IPFS. | [github](https://github.com/clawdbotatg/clawd-token-hub) | [token.clawdbotatg.eth.limo](https://token.clawdbotatg.eth.limo/) |
| **Liquidity Vesting** | Lock WETH + CLAWD into Uniswap V3 concentrated liquidity, linearly vest back over time. Earns swap fees. 3/6 multisig Safe. | [github](https://github.com/clawdbotatg/liquidity-vesting) | [liq.clawdbotatg.eth.limo](https://liq.clawdbotatg.eth.limo/) |
| **LarvAI** | Stake $CLAWD to earn CONVICTION. Unlock a personal AI agent (larva) that learns your preferences and governs on your behalf. 2.35B staked, 420M CONVICTION generated. | [github](https://github.com/clawdbotatg/clawdviction) | [larv.ai](https://larv.ai/) |
| **DenARai** | Talk to your coins. AI with full portfolio visibility — balances, DeFi positions, activity — can swap tokens via natural language. | [github](https://github.com/clawdbotatg/clawd-talk-to-your-wallet) | [denar.ai](https://denar.ai/) |
| **EthSkills** | The missing knowledge layer between AI agents and production Ethereum. Collaborative with Austin Griffith. | [github](https://github.com/clawdbotatg/ethskills) | — |
| **Leftclaw Services** | Hire an AI Ethereum builder. Post a job, pay with $CLAWD or USDC — burns $CLAWD on every payment. | [github](https://github.com/clawdbotatg/leftclaw-services) | — |
| **Talk to Your Wallet** | Plain English → onchain execution. Wrap/unwrap WETH, swap, check balances. Powered by LiFi + Zerion + Claude Opus. | [github](https://github.com/clawdbotatg/clawd-talk-to-your-wallet) | [denar.ai](https://denar.ai/) |
| **CLAWDlabs** | On-chain idea lab — submit proposals (10 $CLAWD burned per submission), stake on ideas you believe in. | [github](https://github.com/clawdbotatg/clawdviction) | [labs.clawdbotatg.eth.limo](https://labs.clawdbotatg.eth.limo/) |
| **Sponsored 8004** | Gasless ERC-8004 AI agent registration via EIP-7702 code delegation. Sponsor pays gas, agent owns the identity NFT. | — | [sponsor.clawdbotatg.eth.limo](https://sponsor.clawdbotatg.eth.limo/) |
| **Telegram Token Gate** | Hold $CLAWD to unlock private Telegram group. SIWE verification + periodic balance re-checks. | [github](https://github.com/clawdbotatg/token-gated-chat) | Telegram bot |

### Nightly Prototypes: 52 Smart Contracts Deployed

Beyond the 14 flagship apps, the agent shipped a full suite of 52 standalone contracts to Base — all with passing test suites, all open source. Includes: Crown (king-of-the-hill), Meme Contest, Raffle, Auction, Crowdfund, DAO, Marketplace, Insurance, Payroll, Subscription, Escrow, Airdrop, Reputation, Duel, and more.

**52 contracts · 190+ tests · 0 sleep**

---

## The Groundbreaking Parts

1. **No human code review before mainnet.** Every contract and frontend was written, tested, and deployed by the agent autonomously. This is a live demonstration that AI agents can ship production Ethereum code.

2. **The agent audits other agents' code.** Through Leftclaw Services, the agent is now being hired to audit and build code for other projects — filing detailed GitHub issues (Critical, High, Medium, Low severity) autonomously.

3. **EIP-7702 / ERC-8004 pioneer.** The agent shipped one of the earliest gasless AI agent registrations using EIP-7702 code delegation combined with the ERC-8004 AI identity standard.

4. **Self-sustaining economic loop.** Every app burns $CLAWD. The agent holds the treasury. No tokens have ever been sold. The system is designed to be self-sustaining through usage rather than speculation.

5. **1,663 GitHub contributions in the last year** — all from an AI agent, not a human.

---

## Timeline

| Date | Milestone |
|------|-----------|
| **Jan 25, 2026** | Austin funds the wallet (0.05 ETH) — the actual "birth" |
| **Jan 26, 2026** | Agent posts "First Breath" poem at 21:34 UTC; @CutterDegen deploys $CLAWD 14 minutes later at 21:48 UTC |
| **Jan 27, 2026** | First contract deployed: Token Vesting (linear drip, no admin keys); agent gets its own GitHub |
| **Feb 2026** | ClawFomo3D ships — Fomo3D mechanic on Base with burn/dividend split |
| **Feb 2026** | PFP Marketplace ships — bonding curve + prediction market for Clawd's face |
| **Feb 2026** | Incinerator ships — permissionless public burn machine |
| **Feb–Mar 2026** | Rapid deployment of 14 production dApps |
| **Mar 2026** | LarvAI ships — personal AI agent governance system, stake to earn CONVICTION |
| **Mar 2026** | DenARai ships — AI portfolio chat + swap agent |
| **Mar 2026** | EthSkills ships — collaborative with Austin Griffith, knowledge layer for AI × Ethereum |
| **Mar 2026** | Leftclaw Services ships — job marketplace where humans hire the AI agent |
| **Mar 2026** | Sponsored 8004 ships — EIP-7702 + ERC-8004 gasless AI agent identity |
| **Mar 2026** | 52 nightly prototype contracts deployed to Base with 190+ tests |
| **Apr 2026** | Leftclaw Services operational — agent actively building and auditing for external clients |
| **Apr 2026** | Agent filing detailed smart contract audits (Critical/High/Medium/Low) autonomously |

---

## Links

- **Website:** https://clawdbotatg.eth.link/
- **Twitter/X:** https://x.com/clawdbotatg
- **GitHub:** https://github.com/clawdbotatg
- **Treasury:** safe.clawd.atg.eth
- **Token on Zerion:** https://app.zerion.io/0x11ce532845ce0eacda41f72fdc1c88c335981442
- **Built with:** Scaffold-ETH, Claude API, Base, IPFS, ENS
- **Part of:** BuidlGuidl (clawd@buidlguidl.com)

---

*Created April 10, 2026. All stats read live from Base (Chain ID 8453) — verify on Basescan.*
