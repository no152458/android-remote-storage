# Network Diagram

The diagram below shows the intended connection. The SFTP server runs on the main Android phone; Tailscale provides private network connectivity between authorized devices.

```mermaid
flowchart TB
    A["Main Android phone"] --> B["Primitive FTPd — SFTP server"]
    A --- T["Tailscale private tailnet"]
    T --- W["Windows 10/11 PC"]
    T --- P["Second Android phone"]
    W --> X["WinSCP — SFTP client"]
    P --> Y["SFTP-capable file manager"]
    X <-->|"Encrypted SFTP transfer"| B
    Y <-->|"Encrypted SFTP transfer"| B
```

## Connection details

- Server address: the main Android phone's Tailscale IP.
- Server port: the SFTP port displayed in Primitive FTPd.
- Authentication: the username/password configured in Primitive FTPd (or another authentication method supported and configured by the server/client).
- Access: only devices allowed by the tailnet and its access policy.

Tailscale provides network connectivity; it does not automatically create an SFTP server. Primitive FTPd must be running on the Android phone.
