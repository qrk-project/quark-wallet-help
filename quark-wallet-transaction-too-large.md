![Quark Wallet transaction too large fix](assets/quark-wallet-guide-article-banner.png)

# Quark Wallet Transaction Too Large: How to Fix It

Split the send, read the fee, and let the send wizard pick the coins.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


The send wizard in the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> splits large payments so you do not have to.

The "transaction too large" error means the payment needs more small coins than a single transaction allows. The send wizard in the current release selects coins and splits a large amount into several inputs automatically. Review the fee it shows before you confirm, and send in smaller amounts if you prefer to keep each payment simple.

<!-- ARTICLE-BODY-BEGIN -->

## Why a send is refused as too large

Quark Wallet pays with the coins you received earlier. If your balance is made of many small coins, a large payment needs many inputs. The network limits how large a single transaction can be in bytes, so the wallet must split the payment or ask for a fee.

The fix is built into the send wizard of the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a>, which builds the split for you.

## Split the amount with the send wizard

1. Open the Send tab and enter the destination address and amount.
2. Read the fee and the total the wizard shows before you confirm.
3. Confirm the payment. When the wizard splits it, each part appears in the Transactions list.
4. Wait for all parts to confirm before you treat the payment as complete.

If you prefer a manual split, send half the amount, wait for it to confirm, and send the rest. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-send-qrk.md">QRK send and receive guide</a> shows the confirmation states.

## Fees explained

The fee shown before you confirm compensates the network for the size of the transaction. A payment with many inputs needs a larger fee than a small payment. The wizard shows the amount before you press Send, so you never pay a fee you did not see.

If the send stays pending after you confirm, read the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-transaction-stuck.md">stuck transaction fix</a>.

## Check the available balance

The Send tab shows the spendable balance after the fee and any pending payments. If the spendable amount looks lower than expected, a pending payment may still be in flight. The <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-balance-zero.md">balance zero guide</a> covers pending and missing coins.

For advanced coin selection flags, read the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-command-line-options.md">command line options guide</a>.

## FAQ

### Why does Quark Wallet ask for a fee on a small send?
The fee pays for the transaction size in bytes. A payment built from many small coins needs a larger fee, and the wallet always shows it before you confirm.

### Is it safe to split a large payment into several transactions?
Yes. A split payment is a set of normal transactions to the same address. The Transactions list shows each part until all of them settle.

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
- [Stuck transaction fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-transaction-stuck.md)
- [Balance zero guide](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-balance-zero.md)
- [Command line options guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-command-line-options.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
