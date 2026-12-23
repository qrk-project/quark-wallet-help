![Quark Wallet balance zero fix](assets/quark-wallet-guide-article-banner.png)

# Quark Wallet Balance Missing or Zero: How to Fix It

Check sync, confirm the right wallet.dat, rescan, and read odd transactions.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Read balances on the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> after the status bar shows a full sync.

A zero or missing balance usually means the wallet is not synced, the wrong wallet.dat is loaded, or a rescan is needed. Check the status bar first, confirm the data folder holds the wallet.dat with your keys, and run a rescan. If a transaction shows an odd amount, compare the transaction ID with a block explorer before you worry.

<!-- ARTICLE-BODY-BEGIN -->

## Check sync and the status bar

Open the status bar and read the peer count, the last block time and the chain height. When the height is below the network tip, the wallet cannot show recent payments. Leave the wallet open until the height settles at the tip, then restart it once.

If the height does not move, the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-not-syncing.md">not syncing fix</a> covers the checks in order.

## Confirm the right wallet.dat is loaded

Quark Wallet reads wallet.dat from the data folder: %APPDATA%\Quarkcoin on Windows, ~/Library/Application Support/Quarkcoin on Mac, and ~/.quarkcoin on Linux. Confirm the file sits there and carries the exact name wallet.dat.

If you restored from a backup, the <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-restore-empty.md">restore shows empty fix</a> explains the filename rule that fixes most empty restores.

## Rescan the wallet

1. Quit Quark Wallet.
2. Back up wallet.dat to a separate drive.
3. Start the wallet and run the rescan from Settings, or start quark-qt with -rescan.
4. Wait for the scan to finish and check the balance again.

The rescan reads the blockchain for every transaction tied to your keys, so it restores the correct balance when the wallet missed history. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md">data folder guide</a> lists every file the scan uses.

## What to do about an odd unconfirmed transaction

If a payment shows an unconfirmed transaction for a different amount, or an address seems missing, copy the transaction ID and check it in a block explorer. Your funds are on the chain under addresses in wallet.dat, and the rescan shows the correct set.

If mining payouts are missing, the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-pool-payout-missing.md">pool payout fix</a> covers the pool side and the wallet side.

For the wallet itself, install the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> before deeper repairs.

## FAQ

### Why does Quark Wallet show zero balance after sync?
The wallet may be reading a different wallet.dat than the one with your keys. Confirm the file name and run a rescan.

### Can a rescan recover missing QRK?
A rescan finds every transaction tied to the keys in wallet.dat. If the keys are in the file, the balance returns after the scan.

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
- [Not syncing fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-not-syncing.md)
- [Restore shows empty fix](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-restore-empty.md)
- [Quark Wallet data folder guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md)
- [Pool payout missing fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-pool-payout-missing.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
