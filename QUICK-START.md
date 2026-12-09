# Quick Start

This checklist is for a private file-transfer setup between your own Android phone and your own devices.

## Before you begin

- [ ] Install Tailscale on the Android server phone and every client device.
- [ ] Sign in to the same tailnet on each device.
- [ ] Install [Primitive FTPd](https://f-droid.org/packages/org.primftpd/) on the server phone.
- [ ] Install [WinSCP](https://winscp.net/eng/download.php) on Windows, or [Voyager](https://f-droid.org/packages/com.voyagerfiles/) on the second Android device.

## Start the server

- [ ] Open Tailscale on the server phone and confirm it is connected.
- [ ] Open Primitive FTPd and select **SFTP**.
- [ ] Set a unique, strong password; keep anonymous access off.
- [ ] Choose the folder to share and grant only the Android permissions needed.
- [ ] Start the server.
- [ ] Record the phone's Tailscale IP and the SFTP port displayed by Primitive FTPd.

## Connect from a client

Use these values in WinSCP or your Android SFTP file manager:

| Setting | Value |
|---|---|
| Protocol | SFTP |
| Host | Server phone's Tailscale IP |
| Port | Port displayed by Primitive FTPd |
| Username | Username configured in Primitive FTPd |
| Password | Password configured in Primitive FTPd |

Verify the host-key fingerprint before accepting it. Do not paste credentials into public issues or screenshots.

## Finish safely

- [ ] Stop the SFTP server when transfers are complete.
- [ ] Remove tailnet access for devices you no longer trust.
- [ ] Keep router port forwarding disabled.
- [ ] Confirm transferred files open correctly before deleting the originals.
