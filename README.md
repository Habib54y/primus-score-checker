# Primus Score Checker 🧡

**Live: https://habib54y.github.io/primus-score-checker/**

![Primus Score Checker](og-thumbnail.jpg)

An unofficial community dashboard by [@Novelp99](https://x.com/Novelp99)
(Telegram [@Airdroptechbd](https://t.me/Airdroptechbd)) where anyone can paste
a wallet address and see its **real, live Primus Labs score** — no login, no
wallet connect, no seed phrase, ever.

## What it shows

- **Official Primus Rank** — the exact rank Primus Labs itself returns for that
  wallet, the same number as Leaderboard → "Your Ranking" on
  [points.primuslabs.xyz](https://points.primuslabs.xyz). We do not calculate it.
- Total score, zkTLS reputation (xps), extension achievements, FHE TVL score
- Proof records and task types, an activity timeline (dates and points only),
  Day 1 (earliest attestation record), and Early Bird status
- The searched wallet's **own** Primus referral link, with copy/open buttons
- Live official Top 10 leaderboard, a downloadable share-card PNG, Post on X,
  and `?address=0x…` deep links
- Founder cards for the Primus team, and a community "$PRIM • TGE Coming?"
  banner — with the honest note that **Primus has not announced an official
  TGE date yet**

## Real data, honest limits

- Everything is fetched live in the browser from Primus's public points API
  (`api.padolabs.org`). It is undocumented, so it could change; an API failure
  shows an error, never a fake zero.
- Primus has **one** leaderboard and ranks **zkTLS reputation only**. A wallet
  can have a high total (mostly achievements) and a low official rank — that
  is Primus's own ranking, and the site explains it on screen instead of
  inventing a total-score rank Primus does not publish.
- Attestation **contents are never shown** — no account names, no platforms,
  only dates, counts and points.
- No fake points, no fake referrals, no Kaito score (Kaito per-user scores are
  not public — the Kaito link is campaign-only), no airdrop or token promises.
- No music, no sound. The hero is Primus Labs' official X profile picture
  ([@primus_labs](https://x.com/primus_labs)) as a calm 3D floating coin.

## Tech

One self-contained `index.html` on GitHub Pages — inline CSS/JS, no backend,
no build step, no keys. `og-thumbnail.jpg` (1600×900) is the share preview.

## Links

- Primus app: https://app.primuslabs.xyz?ref=ZCEZIRP
- Primus Kaito campaign: https://s.kaito.ai/G1XMQNj
- Official X: [@primus_labs](https://x.com/primus_labs) ·
  CEO Xiang Xie [@xxiang_xie](https://x.com/xxiang_xie) ·
  Co-founder Xavier [@Xavier_bham](https://x.com/Xavier_bham)
- Builder: [@Novelp99](https://x.com/Novelp99)

## Disclaimer

Unofficial community tool. Not affiliated with or endorsed by Primus Labs or
Kaito. The Primus name, logo and official profile picture belong to Primus
Labs; founder photos are public portraits, credited on the site. Not
financial advice.

## License

MIT — see [LICENSE](LICENSE). Primus branding and photos are not covered by it.
