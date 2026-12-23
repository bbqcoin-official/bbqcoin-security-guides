![BBQCoin Wallet safety guide](assets/bbqcoin-wallet-guide-article-banner.png)

# Is BBQCoin Wallet Safe and Legit?

How the non-custodial design works and how to confirm the real app.

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |


You can <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">download the latest BBQCoin Wallet release</a> from the project account before you judge the app for yourself.

BBQCoin Wallet is a real, non-custodial desktop wallet for the BBQCoin network, published on GitHub as open source. Your private keys and 12-word recovery phrase are generated on your own computer and never sent to a server. The main risk is not the wallet design; it is a copycat download, so verify the source and the file hash.

<!-- ARTICLE-BODY-BEGIN -->

## What makes the wallet non-custodial

Non-custodial means no company holds your keys. The wallet runs on your machine, creates the keys there and signs transactions there. There is no account login and no server-side password that can lock you out of your coins.

That design puts one responsibility on you: the recovery phrase. Whoever has the 12 words controls the funds, so the phrase belongs on paper offline. <a href="https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-recovery-phrase-safety.md">The recovery phrase safety guide</a> shows the storage rules.

## Where your keys and recovery phrase live

The wallet file and its local password stay on your computer. The recovery phrase is shown once when you create the wallet and can rebuild it on any supported computer. The project states that keys are generated on the device and are never sent to a server.

No request from support, a website or a chat needs your phrase. If someone asks for it, stop. The <a href="https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-wallet-open-source-audit.md">open source guide</a> explains how to read the published code on GitHub if you want to verify these claims.

## How to confirm you have the real app

Use the project account on GitHub as the only download source. Match the installer file name and compare the SHA-256 value from the release page with the file on your computer. A file that matches the published hash is the one the project shipped.

The wallet is desktop only, so an Android or iOS app with the same name is not this project. <a href="https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-which-coin.md">The identity guide</a> explains how to tell the real project from coins and apps that use the name.

Read <a href="https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-wallet-scam-warning.md">the scam warning guide</a> before you install anything from a link you did not expect.

To install a verified copy, <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">get the current BBQCoin Wallet release</a> from the project account.

## FAQ

### Is BBQCoin Wallet safe?

The wallet is non-custodial and open source, and your keys stay on your computer. Safety then depends on the recovery phrase you keep and the installer you check.

### Where are my private keys stored?

In the wallet file on your own computer, protected by your local password. No server receives them.

### Is BBQCoin Wallet a real wallet?

Yes. It is the desktop wallet from the bbqcoin-official account on GitHub and it holds BQC with a built-in BTC and USDT swap.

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

- [Which BBQCoin is this](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-which-coin.md)
- [Is BBQCoin Wallet open source and audited](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-wallet-open-source-audit.md)
- [BBQCoin wallet scam warning](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-wallet-scam-warning.md)
- [Protect your BBQCoin recovery phrase](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-recovery-phrase-safety.md)
- [Download the current release](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest)
