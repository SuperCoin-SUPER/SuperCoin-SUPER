![SuperCoin proof of stake profile guide](assets/supercoin-proof-stake-profile-banner.png)

# SuperCoin

SuperCoin (SUPER) is a pure Proof-of-Stake coin live since May 2014.

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.01.12

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) |


## What SuperCoin does

SuperCoin is a cryptocurrency with its own blockchain. It launched in May 2014 as a hybrid X11 Proof-of-Work and Proof-of-Stake network, and since version 2.1.2 in August 2014 it has run on pure Proof-of-Stake. Holders keep SUPER in the SuperCoin-Qt desktop wallet on Windows, macOS or Linux, stake it while the wallet is open and unlocked, send it to any SuperCoin address, pay privately with SuperSend and swap it for BTC or USDT from the same app. Your private keys stay in a wallet file on your own computer, so you encrypt the wallet, back up the file and keep the backups offline. Every confirmed payment is final, a transaction needs 3 confirmations and a newly minted stake needs 50. The guides in this account walk through each task with the exact menu names, the timing rules and the recovery steps before anything goes wrong.

## Guides by need

| Need | Repository | Start with |
| --- | --- | --- |
| Install, update and verify the wallet | supercoin-wallet-guides | <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-download-windows.md">SuperCoin Wallet download for Windows</a> |
| Fix a stalled sync or a missing balance | supercoin-wallet-guides | <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-not-syncing.md">SuperCoin wallet not syncing</a> |
| Back up, encrypt and restore a wallet | supercoin-wallet-guides | <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-backup.md">Back up the SuperCoin wallet</a> |
| Stake SUPER and read the rewards | supercoin-staking-guides | <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-guide.md">How to stake SuperCoin</a> |
| Send a private payment | supercoin-wallet-guides | <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-supersend-guide.md">SuperCoin SuperSend guide</a> |
| Swap SUPER for BTC or USDT | supercoin-wallet-guides | <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-swap-btc-usdt.md">Swap SUPER in the wallet</a> |
| Buy SUPER and move it to your wallet | supercoin-wallet-guides | <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-buy-exchange.md">Where to buy SuperCoin</a> |
| Spot a scam or a fake download | supercoin-wallet-guides | <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-support-scam.md">SuperCoin support scams</a> |

## Popular questions

### Can I mine SuperCoin?

No. The network has run on pure Proof-of-Stake since August 2014 and new coins come from staking. <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-pos-vs-pow.md">SuperCoin Proof-of-Stake vs Proof-of-Work</a> explains the switch from X11 mining.

### Where do my keys live?

In the wallet file on your own computer. <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-wallet-safe.md">Is the SuperCoin wallet safe</a> covers key storage, backups and what to do if a wallet is exposed.

### Why did my new deposit not stake at once?

Coins must be held for at least 1 day before they can stake, and coin age stops growing after 60 days. <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-stake-maturity.md">Stake maturity and coin age</a> lists all three timing rules.

### What does SuperSend hide?

It hides the on-chain link between sender and recipient. <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-supersend-mixing-nodes.md">SuperSend Trustless and the mixing nodes</a> shows how a payment is routed.

### Is there a phone app?

SuperCoin-Qt is the desktop wallet for Windows, macOS and Linux. <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-phone-app.md">Is there a SuperCoin phone app</a> gives the short answer.

## Repositories

- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet">supercoin-wallet</a> holds the official SuperCoin Wallet release for Windows, macOS and Linux, the download block and the start of the guides.
- supercoin-wallet-guides collects the install, sync, backup, security, swap, tax, SuperSend and Tor guides in one place.
- supercoin-staking-guides collects the staking, reward, maturity, consensus and superblock guides.
- solana-sdk holds developer SDK helpers for the Solana network, with the companion SuperCoin Wallet download on the same page.
- cryptography holds the hashing and signature helper library used across the project tooling.

## How to start with SuperCoin in five steps

1. Download the SuperCoin Wallet release for Windows, macOS or Linux from the download block above, then compare the SHA-256 value of the file with the value on the release page. The steps are in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-verify-download.md">how to verify a SuperCoin download</a>.
2. Install the wallet, open it and wait until the synchronisation bar reaches the top. A wallet that is still downloading blocks cannot show the right balance yet, and <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-not-syncing.md">SuperCoin wallet not syncing</a> covers a download that stops moving.
3. Open Encrypt Wallet and set a long, unique passphrase, then write it on paper and keep the paper away from the computer. The full routine is in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-encrypt.md">encrypt your SuperCoin wallet</a>.
4. Open Backup Wallet, save a copy of the wallet file, copy it to a USB drive that stays offline and store a second copy in a different safe place, as <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-backup.md">the backup guide</a> describes.
5. Receive SUPER to an address from the Receive tab, then keep the wallet open and unlocked for staking. <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-guide.md">How to stake SuperCoin</a> takes you from the first deposit to the first reward.

## What the SuperCoin network runs on

SuperCoin launched in May 2014 on a hybrid X11 Proof-of-Work and Proof-of-Stake chain, and version 2.1.2 in August 2014 moved it to pure Proof-of-Stake. Proof-of-Stake blocks arrive about every 20 seconds, a payment needs 3 confirmations, and coins must be held for at least 1 day before they can stake. Coin age stops growing after 60 days, and a newly minted stake needs 50 confirmations before it can be spent. The network uses ports 19390 and 19391, and the RPC port stays local to your computer. Launch funding was a mini-IPO of 5% of the Proof-of-Work coins, with no other premine. A Proof-of-Stake superblock adds a 1,024-coin bonus to a normal stake with roughly a 1 in 5 million coin-day chance. The history and the consensus switch are covered in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-what-is.md">what SuperCoin is</a>, and the bonus schedule is in <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-superblocks.md">SuperCoin superblocks</a>.

## Start here

Download the current SuperCoin Wallet release for your system, check its SHA-256 value and install it. Let the wallet synchronise, open Encrypt Wallet and set a long passphrase, then use Backup Wallet and keep the copy offline. After that, <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-what-is.md">what SuperCoin is</a> fills in the coin history, and the staking guides take you from the first deposit to the first reward.
