![Quark Wallet RPC connection guide](assets/quark-wallet-guide-article-banner.png)

# How to Connect to the Quark Wallet RPC Interface

Enable the server, use port 8372, and test the connection.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


The RPC interface is part of the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> on Windows, macOS and Linux.

To connect to Quark Wallet over RPC, start quark-qt with the server option, set a username and password in quarkcoin.conf, and connect on port 8372. From PHP or another language, send a JSON-RPC request with the matching credentials. Test with a simple call before you build on it.

<!-- ARTICLE-BODY-BEGIN -->

## Enable the RPC interface

Close Quark Wallet. Create or edit quarkcoin.conf in the data folder and add these lines:

```
server=1
rpcuser=yourusername
rpcpassword=yourpassword
rpcport=8372
```

Start the wallet again. The server listens on the local machine by default. Keep the RPC port on localhost unless you understand the network risks of exposing it.

The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-command-line-options.md">command line options guide</a> shows how to start quark-qt with extra flags when you prefer not to edit the file.

## Connect from PHP

Use a JSON-RPC client library in PHP and point it at 127.0.0.1 on port 8372 with the same username and password. A simple request body looks like this:

```
{"jsonrpc":"1.0","id":"test","method":"getblockcount","params":[]}
```

Send the body with the content type application/json and HTTP basic authentication. The default port is 8372. If the connection is refused, confirm the wallet is running and that quarkcoin.conf is in the data folder the app reads.

## Test with a simple call

Call getblockcount first. A number in the response means the connection works. Then call getinfo to read the wallet state, including the connections and block height.

If the call fails with an authentication error, the username or password in quarkcoin.conf does not match the client. If the call fails with a connection error, check the port and confirm the server option is on.

## Confirm the wallet is synced

RPC calls that read balances or send payments return correct results only when the wallet is synced. Open the status bar in the app and check the block height. If the height is frozen, the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-not-syncing.md">not syncing fix</a> clears the stall.

The configuration file sits next to wallet.dat, so the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md">data folder guide</a> shows where to create quarkcoin.conf on each system.

Use the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> for the RPC interface on Windows, Mac and Linux.

## FAQ

### Why does my PHP RPC call fail to connect?
The most common cause is the wrong port or a missing server option. Confirm quarkcoin.conf is in the data folder the wallet reads and that rpcport is 8372.

### Is the RPC port open to the internet?
No. By default the RPC port binds to 127.0.0.1 only, so other machines cannot reach it. Do not forward the port from your router.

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
- [Command line options guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-command-line-options.md)
- [Quark Wallet data folder guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md)
- [Not syncing fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-not-syncing.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
