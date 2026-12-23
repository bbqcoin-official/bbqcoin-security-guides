![BBQCoin Wallet security guides](assets/bbqcoin-wallet-guides-hub-banner.png)

# BBQCoin Wallet security guides: verify, protect and report

How to check the app, guard your 12 words and report impersonators.

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |


> Always compare the installer you downloaded with the SHA-256 value on https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest.

## What this guide collection covers

This repository holds 9 guides on safety for BBQCoin Wallet, the non-custodial desktop wallet for the BBQCoin (BQC) network. A non-custodial wallet puts the keys in your hands, so the real risks sit outside the code: a file from the wrong site, a phone app that copies the name, a message that asks for your recovery phrase, or 12 words kept in a place a stranger can reach. The guides explain how the wallet works and how to keep those risks away from your BQC.

The collection starts with what the wallet is and what it is not. It explains the open-source code, the release hashes and the fact that the wallet is desktop only. Then it covers the scams that use the BBQCoin name, the right way to report a fake app or a security bug and the safe way to contact support. The last guides step back to the coin itself: which BBQCoin is the BQC network from 2012, how to tell it apart from tokens and games with the same name, and where press requests go. Each guide starts with a short answer, then the steps, then the next action.

## Check the wallet and its downloads

- The [safety and legit guide](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-wallet-safe-legit.md) explains the non-custodial design, where the keys live and how to confirm you have the real app.
- The [download verification guide](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-verify-download.md) gives the SHA-256 command for Windows, macOS and Linux and shows what a matching value proves.
- The [open source guide](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-wallet-open-source-audit.md) explains what the public code shows, how to read a release page and where the project stands on third-party audits.
- The [official website guide](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-official-website.md) names the account, the release page and the support addresses you can trust.

## Spot scams and report them

- The [scam warning guide](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-wallet-scam-warning.md) lists the common tricks around the BBQCoin name and what to do if you shared your recovery phrase.
- The [fake app report guide](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-fake-app-report.md) explains how to report a fake app, a copycat page or a security bug with the details the project needs.
- The [support contact guide](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-wallet-support.md) lists the one support address and what support can and cannot do, plus what never to send in an email.

## Protect the keys and know the coin

- The [recovery phrase safety guide](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-recovery-phrase-safety.md) explains what the 12 words control, how to store the paper copy offline and what to do if the words are exposed.
- The [press kit guide](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-wallet-press-kit.md) gives editors the boilerplate, the product facts to quote correctly and the one address for media requests.
- The [identity guide](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-which-coin.md) tells the 2012 BQC coin apart from tokens, games and apps that borrow the name.
- The [history guide](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-2012-history.md) covers the July 2012 launch, the early years and the chain the wallet connects to today.

## Risk and first action table

| Situation | First action |
| --- | --- |
| You are not sure the download page is real | Open the official website guide, then verify the hash |
| The installer hash does not match | Delete the file and download it again from the release page |
| A support account asks for your 12 words | Stop, take a screenshot and report the message |
| You typed your 12 words into a website | Create a new wallet and move your BQC to it now |
| You lost the paper with the 12 words | Read the recovery phrase guide to see why no ticket can help |
| You found a copycat phone app | Report it to support and to the app store |
| You found a bug in the wallet | Email security@bbqcoin.io with the steps to reproduce it |
| You need a statement for an article | Email press@bbqcoin.io and use the press kit facts |

## Questions people ask

### Is BBQCoin Wallet open source?

Yes. The wallet code and the three developer libraries are public on the bbqcoin-official GitHub account, and every release lists SHA-256 values for the installers. The [open source guide](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-wallet-open-source-audit.md) explains what you can check yourself.

### Has the wallet had a third-party audit?

No third-party audit report is published for this release. The project publishes the source code and the release hashes, and the [open source guide](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-wallet-open-source-audit.md) explains how to review both.

### What do I do if someone asks for my recovery phrase?

Do not answer and do not send anything. Support never asks for the 12 words, a private key or a password, and the [scam warning guide](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-wallet-scam-warning.md) lists the next steps.

### How can I be sure this is the real BBQCoin?

Use the bbqcoin-official GitHub account for downloads and check that the coin is BQC on its own proof-of-work network from 2012. The [identity guide](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-which-coin.md) lists the signs of a lookalike token or app.

## How to install BBQCoin

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe">BBQCoin-wallet-v0.10.4.1-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `5758493de86c7f2abdb1741cccd2b917093228fd920400e69be045b596983b55`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg">BBQCoin-wallet-v0.10.4.1-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `0089b8a1bf14832963c4c376e8ebdf1e3cd22e7d10a4090bab223f936240e739`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip && unzip -o app.zip && chmod +x bbqcoin-qt && ./bbqcoin-qt
```

Manual install:
1. Download <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip">BBQCoin-wallet-v0.10.4.1-linux.zip</a>.
2. Extract the archive.
3. Run `bbqcoin-qt`.

Check the download: run the command below and compare the result with `7731d091b8bcad6943ccc02ffb4a82fe2d8d1676ab5460991dfebc932a18a742`.

```bash
sha256sum app.zip
```


## About and license

These guides are published by the bbqcoin-official account for users of BBQCoin Wallet. The main app and its release files live in the [BBQCoin-wallet](https://github.com/bbqcoin-official/BBQCoin-wallet) repository. The guides are released under the MIT license stated in that repository README. For install and wallet fixes, see [bbqcoin-wallet-guides](https://github.com/bbqcoin-official/bbqcoin-wallet-guides); for the built-in swap, see [bbqcoin-swap-guides](https://github.com/bbqcoin-official/bbqcoin-swap-guides).
