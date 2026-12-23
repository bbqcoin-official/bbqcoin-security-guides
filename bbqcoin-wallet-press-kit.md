![BBQCoin Wallet press kit guide](assets/bbqcoin-wallet-guide-article-banner.png)

# BBQCoin Wallet Press Kit and Media Contact

The facts to quote and the one address for press requests.

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |


You can <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">download the latest BBQCoin Wallet release</a> to confirm the current files and version before you publish.

Press and brand requests for BBQCoin Wallet go to press@bbqcoin.io. Editors can quote the product facts below as written, without claiming an affiliation the project does not have. The project lists no official social accounts, and media inquiries have one address.

<!-- ARTICLE-BODY-BEGIN -->

## Boilerplate for a BBQCoin Wallet article

Use this text as a starting point and keep the names as written:

"BBQCoin Wallet is a non-custodial desktop wallet for the BBQCoin (BQC) network, available for Windows, macOS and Linux. It holds BQC and includes a built-in swap between BQC and BTC or USDT. The wallet is open source, and its code and releases are published on the bbqcoin-official account on GitHub."

The <a href="https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-official-website.md">official website guide</a> lists the GitHub account and the support addresses you can cite as sources.

## Product facts to quote correctly

These points are the ones articles get wrong most often:

- Name: BBQCoin Wallet; coin: BBQCoin (BQC); platform: Windows, macOS and Linux desktops.
- There is no mobile app; the wallet is desktop only.
- The wallet is non-custodial: keys stay on the user's computer, and a 12-word recovery phrase restores the wallet.
- The built-in swap covers BQC, BTC and USDT, with a 0.5% swap fee plus network fees.
- The swap is not offered in a restricted list of countries; the wallet itself works in those countries.
- The releases are open source and carry SHA-256 values for every installer.

For the coin itself, <a href="https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-what-is.md">the BBQCoin explainer</a> covers the network and the BQC ticker.

To confirm the product details before publication, <a href="https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-wallet-safe-legit.md">the safety and legit guide</a> describes the wallet design.

## How to request brand assets and interviews

Email press@bbqcoin.io with the outlet name, the topic and the deadline. Ask for the logo file and any screenshots you need instead of cropping them from a random page. Use the product name and the BQC ticker exactly as shown in the boilerplate.

Do not present a third-party review as a project statement. To review the product yourself, <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">get the current BBQCoin Wallet release</a> and cite the release tag you tested.

## FAQ

### Who do I contact for BBQCoin Wallet press requests?

Email press@bbqcoin.io with your outlet, topic and deadline. Press requests use that address.

### Is there an official BBQCoin social media account?

No official Telegram, X or Discord account is listed for the project. Cite the GitHub account and the official pages instead.

### Can I use the BBQCoin name in an article?

Yes, for editorial coverage. Keep the product name and the BQC ticker as written and do not imply an endorsement.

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

- [BBQCoin official website and download](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-official-website.md)
- [What is BBQCoin](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-what-is.md)
- [Is BBQCoin Wallet open source and audited](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-wallet-open-source-audit.md)
- [Download the current release](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest)
