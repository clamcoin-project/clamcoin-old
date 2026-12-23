![Clam Coin Wallet repository guide](assets/clam-coin-wallet-download-app-banner.png)

# clamcoin-old: Older Clam Coin Repository

Historical Clam Coin material. The downloads below are the companion Clam Coin Wallet desktop app.

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


## What this repository does

This repository keeps the older Clam Coin material from the project's early years. It is not the source of the current application, and it does not publish current installers. The Clam Coin Wallet application lives in the clam-desktop-wallet repository, and the release page of that repository is the only place that publishes the Windows, macOS and Linux files with their SHA-256 values.

The material here documents where the project came from: the 2014 distribution to holders of Bitcoin, Litecoin and Dogecoin, the proof-of-stake consensus the project called Proof-of-Working-Stake, and the client names that older posts still use. Readers meet those names often. They write clamclient, clamcoin client, clam client and clamqt for the same desktop program, and the program itself is clam-qt with a window and clamd on the command line.

Most searches that reach this repository are looking for one of three things: the current wallet downloads, the claim procedure for an old key, or the staking rules. All three now live in the current application and in the guide hubs of this account, and each link in this page points there.

## Who uses it

Existing holders use this repository to match old notes and old file names against the current release line. When a forum post from 2015 names a build, the release history of the project explains which tag it refers to, and the current application replaces every one of those builds for claiming, holding and staking.

Developers and writers use it to trace how the network description changed over time: the snapshot block heights, the share of about 4.6 CLAM per eligible address, the 1 CLAM block reward and the rule that a wallet must be unlocked to take part in staking.

New holders do not need this repository. Install the current Clam Coin Wallet from the release page of clam-desktop-wallet, then follow the hub guides for the job at hand.

## Setup

This repository needs no installation. It holds reference material, and the companion application is the thing to install:

1. Open the release page of clam-desktop-wallet.
2. Download the file that matches your operating system.
3. Compare the SHA-256 value of the file with the value printed beside it in the release table.
4. Run the installer and let Clam Coin Wallet sync the chain.

The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-download.md">Clam Coin Wallet download for every platform</a> page lists the three files with their platform names and requirements. Once the wallet runs, the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-first-sync.md">Clam Coin Wallet first sync guide</a> covers the waiting time of the first launch.

## Contents

The repository holds historical project material from the 2014 launch period. Where an old file and a current file share a name, the current release page is the authority on the build. Where an old page describes a claim procedure or a staking rule, the rule has not changed: an address that held at the snapshot blocks still has coins to claim, and staking still needs a running, unlocked, synced wallet.

The three guide hubs carry the answers in full. clam-wallet-guides covers install, sync repair, backup and security. clam-claim-guides covers the claim for 2014 keys and the local key import. clam-staking-guides covers rewards, selection and the history of the coin.

## Questions people ask

### How do I download the current wallet?

Take the file from the release page of clam-desktop-wallet and compare its SHA-256 value with the row printed on that page. The download table in this repository repeats the three platform files for convenience.

### Is this repository the source of the current application?

No. The current application lives in clam-desktop-wallet, and this repository keeps older material from the project's history.

### Why do old posts use different client names?

Older posts write clamclient, clamcoin client, clam client, clamqt and clam walet for the same desktop program. The client itself is clam-qt with a window and clamd on the command line, and the current release carries both.

### What happened to the addresses claimed in 2015?

A mass dig emptied a large set of eligible addresses in 2015, and two 2017 reports describe keys that had been public losing their coins. The claim hub of this account explains what that means for a zero balance.

## Documentation and license

The current documentation starts with the <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-what-is.md">What CLAM coin is explained</a> page, which sets out the 2014 distribution and the launch. Holders who arrive with an old key start with the <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/claim-clams.md">CLAM claiming from old keys procedure</a>, which does the whole job inside the client on your own computer.

The project is open source. Read the LICENSE file in this repository for the license text, and read the release page of clam-desktop-wallet for the files of the current application.
