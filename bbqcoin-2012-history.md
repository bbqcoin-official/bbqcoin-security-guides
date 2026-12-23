![BBQCoin 2012 history guide](assets/bbqcoin-wallet-guide-article-banner.png)

# BBQCoin History: From the 2012 Launch to Today

The July 2012 coin, the record of the early years and the chain today.

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |


You can <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">download the latest BBQCoin Wallet release</a> to use the chain that started in 2012.

BBQCoin (BQC) is an open-source Scrypt proof-of-work cryptocurrency announced in July 2012. It is one of the early coins built on the Scrypt algorithm rather than SHA-256. The project publishes no founder profile; the source code and the public chain are its record.

<!-- ARTICLE-BODY-BEGIN -->

## A coin announced in July 2012

BBQCoin was announced in July 2012 with the ticker BQC and its own proof-of-work network. Scrypt mining was designed to reward ordinary computers as well as specialized hardware, and coins from that period tested the idea in public.

The coin is not a token and does not run on another chain. <a href="https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-what-is.md">The BBQCoin explainer</a> covers the coin, the BQC ticker and how the network records transactions.

## What the public record shows about 2012 to 2014

The project does not keep a separate written archive of the 2012 to 2014 period. What survives is the chain itself and the open-source code, which anyone can read and check.

Later projects borrowed the BBQCoin name for tokens and games. Those are not part of this history: the BQC chain is the one the desktop wallet connects to, as <a href="https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-which-coin.md">the identity guide</a> explains.

## The chain that BBQCoin Wallet connects to today

BBQCoin Wallet is the current desktop client for the BQC network. It connects to the chain announced in 2012, holds BQC and adds a built-in swap for BTC and USDT. The release ships for Windows, macOS and Linux with published SHA-256 values.

The wallet is non-custodial, so the 12-word recovery phrase is what carries your access forward across computers. <a href="https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-wallet-safe-legit.md">The safety guide</a> describes the key model.

For the current client, <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">get the current BBQCoin Wallet release</a> from the project account and install it fresh.

## FAQ

### Who made BBQCoin?

The project publishes no founder profile for the 2012 coin. The open-source code and the public chain are its documented record.

### Is the 2012 BQC chain still running?

Yes. The BQC network announced in July 2012 is the chain that BBQCoin Wallet connects to today.

### Where can I read what happened in 2012 to 2014?

The project keeps no separate archive of that period. The chain and the open-source code are the record you can check.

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
- [Which BBQCoin is this](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-which-coin.md)
- [BBQCoin official website and download](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-official-website.md)
- [Download the current release](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest)
