![BBQCoin Wallet scam warning guide](assets/bbqcoin-wallet-guide-article-banner.png)

# BBQCoin Wallet Scam Warning and Safety Steps

Spot fake downloads, fake tokens and messages that ask for your phrase.

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |


You can <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">download the latest BBQCoin Wallet release</a> from the project account as your first safety step.

Scams around BBQCoin use the name, not a flaw in the wallet. A fake download page, a lookalike token, an "official" support account or a message begging for seed words are the common forms. You avoid all of them with three habits: download only from GitHub, verify the hash, and never share your 12 words.

<!-- ARTICLE-BODY-BEGIN -->

## Scams that use the BBQCoin name

These are the patterns seen most often:

- A download page or search ad that looks official but links a file from another host.
- A phone app that copies the BBQCoin Wallet name; the real wallet is desktop only.
- A token on another chain that borrows the BBQCoin name or ticker.
- A Telegram, X or Discord account that offers "support" and asks for your phrase.
- A website asking you to "validate" or "sync" the wallet by typing your 12 words.

Every one of them needs something from you: a download click, a seed phrase or a payment. The real wallet asks for none of those outside its own screens.

## Check an app or file before you open it

Open the GitHub account bbqcoin-official and match the repository name BBQCoin-wallet. Compare the SHA-256 value on the release page with the file on your computer before you run it. <a href="https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-verify-download.md">The verification guide</a> shows the hash command for each system.

Only the official website and the GitHub release are listed as download sources. If you found the link in a chat, a comment or a video, throw the file away and download again from the project account. For tokens, <a href="https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-which-coin.md">the identity guide</a> explains how to tell the projects apart.

<a href="https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-wallet-safe-legit.md">The safety guide</a> covers the key model behind the wallet in more detail.

## What to do if you shared your recovery phrase

If you typed your 12 words into a website or gave them to someone, the wallet is no longer private. Move your BQC to a new wallet with a new recovery phrase as soon as you can, before the scammer sweeps the funds.

If you only opened a fake file and installed it, remove it and scan the computer. Report the fake app or page with the details in <a href="https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-fake-app-report.md">the fake app report guide</a>. No one can reverse a chain transfer once it confirms, so prevention is the only real protection.

When you need a clean installer, <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">get the current BBQCoin Wallet release</a> from the project account.

## FAQ

### How do I check whether a BBQCoin token is the real one?

The real project is the BQC coin on its own network. Treat any token on another chain that uses the BBQCoin name as unrelated.

### Is a message asking for my seed phrase real support?

No. Support never asks for your recovery phrase, private key or password, and no official support account messages you first.

### What do I do if I clicked a fake download page?

Close the page, delete any file it gave you, do not run it and do not enter your recovery phrase. Download again from the GitHub project account.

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

- [Is BBQCoin Wallet safe and legit](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-wallet-safe-legit.md)
- [Report a fake BBQCoin app](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-fake-app-report.md)
- [Verify a BBQCoin Wallet download](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-verify-download.md)
- [Contact BBQCoin Wallet support](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-wallet-support.md)
- [Download the current release](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest)
