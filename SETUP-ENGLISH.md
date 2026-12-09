# Android Remote Storage – English Setup Guide

Use this guide to access selected files on your Android phone from a Windows 10/11 PC or another Android device over your private Tailscale network.

## Required apps

- Main Android phone: [Tailscale](https://tailscale.com/download) and [Primitive FTPd](https://f-droid.org/packages/org.primftpd/)
- Windows PC: [Tailscale](https://tailscale.com/download) and [WinSCP](https://winscp.net/eng/download.php)
- Second Android phone: Tailscale and an SFTP-capable file manager such as [Voyager](https://github.com/AlanHuang99/Voyager)

## Main Android: start the SFTP server

1. Install Tailscale and Primitive FTPd.
2. Sign in to Tailscale and connect the phone to your tailnet.
3. Grant Primitive FTPd the Android file/media permissions it needs.
4. Open Primitive FTPd and select **SFTP** mode. Do not use plain FTP.
5. Set a strong username and password; keep anonymous access disabled.
6. Select only the folder you want to share.
7. Start the server and note the SFTP port displayed by the app.
8. Find the phone's Tailscale IPv4 address in Tailscale (commonly in the `100.x.x.x` range).

Use the port shown in the app; do not assume a default port.

## Windows 10/11: connect with WinSCP

1. Install Tailscale on Windows and sign in to the same tailnet.
2. In WinSCP, create a new site:
   - File protocol: **SFTP**
   - Host name: the Android phone's Tailscale IP
   - Port number: the SFTP port shown by Primitive FTPd
   - User name and password: the credentials configured in Primitive FTPd
3. Verify the host-key fingerprint belongs to your phone before accepting it.
4. Browse the shared folder and transfer files.

## Second Android: connect with an SFTP file manager

1. Install Tailscale and sign in to the same tailnet.
2. Install an SFTP-capable file manager.
3. Add an SFTP connection using the main phone's Tailscale IP, the displayed SFTP port, and your configured credentials.
4. Verify the server identity and connect.

## Security

- Use SFTP, not unencrypted plain FTP.
- Disable anonymous access and use a strong, unique password.
- Do not configure router port forwarding or expose the SFTP port publicly.
- Allow only trusted devices and users in your tailnet.
- Stop the server when you are finished.
- Android scoped-storage restrictions generally prevent access to protected app-private and system folders in a non-root setup.
- Review battery/background restrictions if Android stops the server while the app is not visible.

## Troubleshooting

- **Connection timeout:** verify both devices are online in Tailscale, the server is running, and the IP/port are correct.
- **Authentication failed:** check the username and password.
- **Permission denied or empty folder:** review Android storage permissions and the shared folder selection.
- **Server stops in background:** check battery optimization and background activity settings.
- **Host key changed:** investigate before accepting a replacement key.

## References

- [Tailscale documentation](https://tailscale.com/docs/)
- [Primitive FTPd on F-Droid](https://f-droid.org/packages/org.primftpd/)
- [Primitive FTPd source](https://github.com/wolpi/prim-ftpd)
- [WinSCP](https://winscp.net/eng/download.php)
- [Voyager source](https://github.com/AlanHuang99/Voyager)
