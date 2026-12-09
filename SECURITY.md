# Security Policy

## Safe configuration

- Prefer SFTP. Do not use plain FTP for sensitive file transfers.
- Disable anonymous access and set a strong, unique password.
- Keep the SFTP service reachable only through your authorized Tailscale tailnet.
- Do not enable router port forwarding or expose the service directly to the public internet.
- Review tailnet device access and remove devices you no longer trust.
- Share the smallest folder scope necessary and stop the server when it is not needed.
- Verify the server host-key fingerprint when connecting.

## Reporting a security concern

Do not publish passwords, private keys, host-key secrets, personal files, or private network details in public issues. Contact the repository owner privately with a concise description and reproduction steps.

## Scope and limitations

This repository is a setup guide for third-party apps. Their security, permissions, and behavior are governed by their respective maintainers. Android version and manufacturer settings can affect storage access and background operation.
