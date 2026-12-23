![BBQCoin which coin guide](assets/bbqcoin-wallet-guide-article-banner.png)

# Which BBQCoin Is This? BQC, Tokens and Lookalikes

Tell the 2012 BQC coin apart from tokens and games that use the name.

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |


You can <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">download the latest BBQCoin Wallet release</a> from the project account to stay with the real coin.

BBQCoin (BQC) is the open-source Scrypt proof-of-work coin announced in July 2012, and BBQCoin Wallet is its desktop wallet. Other projects use the BBQCoin and BBQ names for tokens on other chains, for games and for copycat apps. They are not the BQC network, and none of them is published by the bbqcoin-official account.

<!-- ARTICLE-BODY-BEGIN -->

## BBQCoin the BQC coin

The real BBQCoin is a coin on its own proof-of-work network with the ticker BQC. It launched in 2012, and the wallet connects to that same chain. The <a href="https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-what-is.md">BBQCoin explainer</a> describes what the coin is and how the network records transactions.

BQC is not a token on Ethereum, BNB Chain or any other chain. A contract address from another network is not the BBQCoin coin.

## Tokens and games that borrow the name

Tokens that use a BBQ or BBQCoin name on another chain belong to their own creators. They have no link to the BQC coin or this wallet. The same goes for a Telegram game or an airdrop that uses the BBQ name: the project runs no game, no token sale and no airdrop.

The <a href="https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-2012-history.md">BBQCoin history guide</a> covers the 2012 launch and the chain behind the BQC ticker. If an app calls itself a BBQCoin wallet, check its source: the real app is desktop only and comes from GitHub.

## How to check a coin before you trust it

Use these checks when a page, a chat or an exchange lists a BBQCoin asset:

| Claim | What the real project says |
| --- | --- |
| Ticker | BQC on its own proof-of-work network |
| App | BBQCoin Wallet for Windows, macOS and Linux, desktop only |
| Download source | The bbqcoin-official account on GitHub |
| Support accounts | Email only; no official Telegram, X or Discord |

A project with a lookalike token cannot restore your BQC or help with this wallet. For the wallet's own safety rules, <a href="https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-wallet-safe-legit.md">the safety guide</a> explains the non-custodial design.

To check the files you download, <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">get the current BBQCoin Wallet release</a> and compare the hash.

## FAQ

### Is BBQCoin dead?

No. The BQC chain from 2012 is still the network behind BBQCoin Wallet, and the wallet project on GitHub keeps a current desktop release.

### Is BBQCoin still alive?

Yes. The coin has a running proof-of-work chain and a current desktop wallet release on the bbqcoin-official account.

### I played the BBQ Telegram game. Is that your product?

No. The BBQCoin Wallet project runs no Telegram game, with or without an airdrop. A game that uses the name is a separate product.

<!-- ARTICLE-BODY-END -->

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


## Related guides

- [What is BBQCoin](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-what-is.md)
- [BBQCoin history since 2012](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-2012-history.md)
- [BBQCoin official website and download](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-official-website.md)
- [Download the current release](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest)
