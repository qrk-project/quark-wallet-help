![Quark Wallet stuck transaction fix](assets/quark-wallet-guide-article-banner.png)

# Quark Transaction Stuck Unconfirmed: How to Fix It

Check the transaction, restart safely, and recover only with a backup.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Pending transactions show clearly in the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> for Windows, Mac and Linux.

A stuck Quark transaction is usually waiting for the wallet or the network to catch up. Copy the transaction ID, check it in a block explorer, make sure the wallet is synced, and restart the app. If the payment stays unconfirmed, back up wallet.dat before you try -salvagewallet or a rescan.

<!-- ARTICLE-BODY-BEGIN -->

## Check the transaction in a block explorer

Open the Transactions list, select the payment, and copy the transaction ID. Paste the ID into a Quark block explorer. A pending transaction that shows in the explorer is on the network and normally confirms in minutes.

If the explorer cannot find the ID at all, the payment never left your wallet. Wait for the sync to finish and try the send again.

## Make sure the wallet is synced

A wallet that is still downloading blocks shows old balances and waits before it relays new payments. Open the status bar and check the peer count and block height. When the height matches the tip, restart the wallet.

If the height does not move, the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-send-qrk.md">QRK send and receive guide</a> shows the normal send flow, and the data folder guide confirms the wallet state.

## Restart and give the payment time

Close Quark Wallet fully and open it again. The wallet reconnects to peers and checks pending transactions. Leave it open for several minutes and watch the Transactions list.

If the amount was large, a fee or a coin split can delay the payment. Read the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-transaction-too-large.md">transaction too large guide</a> to see how the send wizard splits large amounts.

## Recover with a backup first

1. Quit Quark Wallet.
2. Copy wallet.dat to a separate drive.
3. Start the wallet with the -salvagewallet option only if the file is damaged.
4. Wait for the wallet to finish and sync.

The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-command-line-options.md">command line options guide</a> explains -salvagewallet, -rescan and the other flags in detail.

The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md">data folder guide</a> shows where wallet.dat sits on each system.

If the wallet still will not start after these steps, install the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> over the old app.

If the balance still looks wrong after the rescan, read the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-balance-zero.md">balance zero fix</a> before you send anything else.

## FAQ

### How long should a Quark transaction stay pending?
Most payments confirm within minutes. If the explorer shows the transaction after an hour, keep the wallet open and check that it is fully synced.

### Does restarting Quark Wallet cancel a pending payment?
No. Restarting only reconnects the wallet to peers and checks the transaction again. The payment stays valid on the network.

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
- [QRK send and receive guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-send-qrk.md)
- [Transaction too large guide](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-transaction-too-large.md)
- [Balance zero fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-balance-zero.md)
- [Command line options guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-command-line-options.md)
- [Quark Wallet data folder guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
