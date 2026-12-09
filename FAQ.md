# Frequently Asked Questions

## Does Tailscale itself share my Android files?

No. Tailscale connects your devices over a private network. Primitive FTPd runs the SFTP service that provides file access. Both must be working, and your tailnet policy must permit the connection.

## Do all devices need to be on the same Wi-Fi?

No. Devices can connect over different networks when they are online in the same authorized tailnet. Tailscale may establish a direct or relayed connection depending on network conditions.

## Which IP address should I enter?

Use the server phone's Tailscale IP address shown in the Tailscale app or admin console. It is commonly in the `100.x.y.z` range. Do not use the phone's local Wi-Fi address for this setup.

## Which port should I use?

Use the SFTP port displayed by Primitive FTPd while its SFTP server is running. Do not guess a port or copy an FTP port into an SFTP client.

## Can I use FTP instead of SFTP?

This guide recommends SFTP because it encrypts the connection. Plain FTP does not encrypt credentials or file contents. Do not expose plain FTP to untrusted networks.

## Can I access every folder on Android?

Not necessarily. Android storage permissions and scoped-storage restrictions limit access. Protected app-private data and system directories are generally unavailable in a normal non-root setup. Share only the folders you need.

## Can I leave the server running all the time?

You can, but it increases the time during which the shared folder is reachable. For safer use, start the server only when needed and stop it after the transfer. Battery management may also affect background operation.

## Why is the connection slow?

Tailscale may use a relay when a direct connection is not possible. Wi-Fi/mobile signal, phone performance, storage speed, file size, and Android background restrictions can also affect transfer speed. Test with a small file first.

## Why does the host-key warning appear?

SFTP clients remember the server's host key. A changed key can happen after reinstalling/resetting the server app, but it can also indicate that you are reaching a different server. Verify the phone and its current key before accepting a change.

## Does this work when the phone screen is off?

It depends on Android version, device manufacturer, app settings, and battery restrictions. Check that Primitive FTPd remains active and that its notification/server status is visible. Do not assume background operation is guaranteed.
