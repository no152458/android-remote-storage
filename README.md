# Android Remote Storage over Tailscale

Access files in your Android phone from a Windows PC or another Android device over your private Tailscale network.

**Main components:** Tailscale + Primitive FTPd (SFTP) + WinSCP / an SFTP-capable Android file manager.

> This is a community setup guide, not an official project of Tailscale, Primitive FTPd, WinSCP, or Voyager.

## How it works

```text
Android phone (SFTP server)
  Primitive FTPd + Tailscale
          |
     Private tailnet
          |
   +------+------+
   |             |
Windows 10/11   Second Android
Tailscale       Tailscale
WinSCP          SFTP file manager
```

All devices must be signed in to the same Tailscale tailnet (or have explicitly approved tailnet sharing). Connect using the Android phone's Tailscale IPv4 address (usually in the `100.x.x.x` range) and the **SFTP port shown in Primitive FTPd**. Do not assume a port number; read it from the app.

## What you need

| Device | Install |
|---|---|
| Main Android phone | [Tailscale](https://tailscale.com/download) and [Primitive FTPd](https://f-droid.org/packages/org.primftpd/) |
| Windows 10/11 PC | [Tailscale](https://tailscale.com/download) and [WinSCP](https://winscp.net/eng/download.php) |
| Second Android phone | [Tailscale](https://tailscale.com/download) and an SFTP-capable file manager such as [Voyager](https://f-droid.org/packages/com.voyagerfiles/) |

## Quick start

For a shorter guided checklist, see [QUICK-START.md](QUICK-START.md). Common questions are answered in [FAQ.md](FAQ.md), and the network layout is in [NETWORK-DIAGRAM.md](NETWORK-DIAGRAM.md).

## Setup: main Android phone (SFTP server)

1. Install Tailscale and Primitive FTPd from their official sources.
2. Open Tailscale, sign in, and connect the phone to your tailnet.
3. Open Android Settings and allow Primitive FTPd the file/media access it needs. Android wording differs by version. Grant only the access you intend to share.
4. Open Primitive FTPd and select **SFTP** server mode (not plain FTP).
5. Set a strong username and password. Keep anonymous access disabled.
6. Choose the shared folder / storage location in the app. Android scoped-storage rules may limit which folders can be exposed.
7. Start the server. Note the SFTP port displayed by Primitive FTPd.
8. In Tailscale, find the phone's Tailscale IPv4 address. Keep the app/server running while connected.

## Connect from Windows 10/11

1. Install and sign in to Tailscale on Windows using the same tailnet.
2. Install and open WinSCP. Create a new site with:
   - **File protocol:** SFTP
   - **Host name:** the Android phone's Tailscale IPv4 address
   - **Port number:** the SFTP port shown in Primitive FTPd
   - **User name / Password:** the credentials configured in Primitive FTPd
3. Connect and accept the host-key fingerprint only after checking that this is your own phone/server.
4. Browse the shared directory and transfer files.

## Connect from another Android phone

1. Install Tailscale and sign in to the same tailnet.
2. Install an SFTP-capable file manager (for example, Voyager, if compatible with your Android version).
3. Add an SFTP connection using the main phone's Tailscale IPv4 address, the port shown in Primitive FTPd, and your configured username/password.
4. Verify the server identity / host key when prompted, then browse and transfer files.

## Security checklist

- Use **SFTP**, not unencrypted FTP.
- Keep anonymous access disabled and use a unique, strong password.
- Do not configure router port forwarding or expose the SFTP port to the public internet.
- Allow access only to devices and people you trust in your tailnet. Review Tailscale device and access controls.
- Stop the Primitive FTPd server when you are finished.
- Share only the folders you need. Do not expect access to protected Android app-private data or restricted system folders without the required privileges; a non-root setup generally cannot access them.
- Avoid using public Wi-Fi unless your Tailscale connection is active and verified.

## Troubleshooting

- **Connection timed out:** confirm both devices are online in Tailscale, the server is running, and the IP and port are correct.
- **Authentication failed:** re-check the username/password and confirm anonymous access is disabled.
- **Permission denied / empty folder:** review Android storage permissions and the folder selected in Primitive FTPd.
- **Server stops in background:** check battery optimization / background activity settings for Primitive FTPd and Tailscale. Menu names vary by manufacturer.
- **Host key changed:** stop and investigate before accepting a new key; it may be a legitimate reinstall/key reset, but verify the device first.

## Official resources

- [Tailscale downloads](https://tailscale.com/download) · [Tailscale documentation](https://tailscale.com/docs/)
- [Primitive FTPd on F-Droid](https://f-droid.org/packages/org.primftpd/) · [Primitive FTPd source](https://github.com/wolpi/prim-ftpd)
- [WinSCP download](https://winscp.net/eng/download.php)
- [Voyager on F-Droid](https://f-droid.org/packages/com.voyagerfiles/) · [Voyager source](https://github.com/AlanHuang99/Voyager)

## Contributing

Corrections for current Android versions, screenshots, and tested device-specific notes are welcome. Please avoid posting private IPs, passwords, host keys, or personal files in issues.

## License

Unless a separate license file is added, no license is granted by this guide. Ask the repository owner before reusing or redistributing its text.
