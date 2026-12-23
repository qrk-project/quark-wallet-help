![Quark Wallet pool payout missing fix](assets/quark-wallet-guide-article-banner.png)

# Quark Wallet Not Receiving Pool Payouts: How to Fix It

Check the payout address, the pool record, and your wallet's own address audit.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Check payouts on the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a>, which lists every address in wallet.dat and whether it has received QRK.

If a pool shows a completed payout but your Quark Wallet does not, check that the payout address belongs to your wallet, confirm the wallet is synced, and run the address audit view. If the pool shows the payout as pending, wait or contact the pool. The wallet cannot credit a payout that the pool never sent.

<!-- ARTICLE-BODY-BEGIN -->

## Confirm the payout address belongs to your wallet

Open the Receive tab in Quark Wallet and compare the address with the one in your pool settings, character by character. A single wrong character sends the reward to a different address that your wallet does not control.

If the address looks different, copy a fresh receiving address from Quark Wallet and update the pool setting. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-mining.md">Quark mining and payout guide</a> shows where to paste it.

## Check the pool record and the network

Open your pool dashboard and find the payout record. A completed payout comes with a transaction ID. Copy that ID and paste it into a Quark block explorer. If the explorer shows the transaction, the reward is on the network and the wallet can find it after a sync or rescan.

If the pool shows no record of the payout, the issue is on the pool side. Ask the pool operator for the payout history before you change anything in your wallet.

## Use the address audit view

Open the address audit view in Quark Wallet. It lists every address in wallet.dat, shows whether each one has received QRK, and checks the result against the network. Find your pool payout address in the list.

If the address is not listed at all, the wallet in front of you is not reading the wallet.dat that owns the address. Check the data folder path in the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md">data folder guide</a>.

## Wait for confirmation or check pending state

A pool payout often waits for the pool to reach its minimum payout amount and for the pool's own confirmations. Once the pool broadcasts it, the payment appears in the Transactions list as pending and confirms within minutes.

If the payout appears as pending for a long time, read the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-transaction-stuck.md">stuck transaction fix</a>.

If the balance reads zero after the sync, read the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-balance-zero.md">balance zero guide</a>.

Run the audit view and the address check on the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> for complete results.

## FAQ

### Is my pool payout lost if it never appears in the wallet?
Not lost when the explorer shows the payout transaction. Paste the transaction ID in a block explorer and confirm the destination address belongs to your wallet.

### How do I find the payout address for my pool?
Open the Receive tab in Quark Wallet, copy an address, and paste it into the pool payout settings. Check every character before you save.

<!-- ARTICLE-BODY-END -->

## How to install Quark Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe">quark-wallet-v0.10.7.5-win.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `a880a84c6b0c4c0a0aeeca9c0475aa3cfa7699999cc45eacff90b393ac714dfa`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg">quark-wallet-v0.10.7.5-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `ecf6d8bb8cc666110f1c34ed128225b21ef6cd1766907901442a368265fbf585`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip && unzip -o app.zip && chmod +x quark-qt && ./quark-qt
```

Manual install:
1. Download <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip">quark-wallet-v0.10.7.5-linux.zip</a>.
2. Extract the archive.
3. Run `quark-qt`.

Check the download: run the command below and compare the result with `0089b8a1bf14832963c4c376e8ebdf1e3cd22e7d10a4090bab223f936240e739`.

```bash
sha256sum app.zip
```


## Related guides
- [Quark mining and payout guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-mining.md)
- [Balance zero guide](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-balance-zero.md)
- [Stuck transaction fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-transaction-stuck.md)
- [Quark Wallet data folder guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
