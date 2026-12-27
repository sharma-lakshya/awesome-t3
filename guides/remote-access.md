# Remote access

[Back to the resource list](../README.md) · [First session](getting-started.md)

Your code, provider credentials, and agents live on the host. A phone, browser, or another desktop connects as a client. The host must remain awake with T3 Code running. [Official remote access guide](https://t3.codes/docs/remote-access)

## Choose a route

| Situation | Route | Starting point |
| --- | --- | --- |
| Access from anywhere with account sign-in | T3 Connect | Enable it on the host, then sign in on the client. No router port forwarding is required. |
| Devices on a trusted local or private network | LAN pairing | Enable network access and pair using a one-time link. |
| Devices already on a tailnet | Tailscale | Pair over the private network. Use Tailscale HTTPS for the hosted web app. |
| Desktop connects to a machine via SSH | Desktop-managed SSH | Add an SSH environment. Desktop starts or reuses the remote server and forwards the port. |
| Always-on VPS and mobile | Background service plus T3 Connect | Install and authenticate the provider on the VPS, set up access there, and sign in on mobile. |

[Setup and route details](https://t3.codes/docs/remote-access) · [Background service](https://t3.codes/docs/background-service)

## Connect a host

For a desktop host, enable T3 Connect in Settings → Sharing & access. For a CLI or headless host, run the following on that host and complete the sign-in flow on any device. Then sign in to the same account on the client and choose the environment. [T3 Connect setup](https://t3.codes/docs/remote-access#t3-connect-recommended)

```sh
t3 up
```

For LAN pairing, the official guide documents `t3 up --lan` for a background service and `t3 pair` to create a pairing link. On desktop, network access can instead be enabled in Sharing & access. [LAN setup](https://t3.codes/docs/remote-access#pair-over-a-lan-or-private-network)

For SSH, add an environment through Settings → Environments → Add environment → SSH in the desktop app. Provider CLIs must be on the remote non-interactive login shell's PATH. [Desktop-managed SSH](https://t3.codes/docs/remote-access#desktop-managed-ssh)

## Web clients and routes

The hosted [web app](https://app.t3.codes/) needs an HTTPS endpoint, such as T3 Connect or Tailscale HTTPS. For a plain HTTP LAN pairing URL, use a local browser directly or pair with desktop/mobile. Tailscale HTTPS requires a tailnet with MagicDNS and HTTPS certificates enabled. Follow the [official setup](https://t3.codes/docs/remote-access#tailscale-https). Direct service connections use plain HTTP, so use an appropriate trusted network. [LAN pairing](https://t3.codes/docs/remote-access#pair-over-a-lan-or-private-network) · [Service network security](https://t3.codes/docs/background-service#local-network-access)

T3 Code can keep several routes to one host and reconnect using the last working route before switching to a higher-priority available route. Routes discovered through T3 Connect still authenticate through it. Use **Pair directly** on a supported route if it must work independently of T3 Connect. [Route priority and failover](https://t3.codes/docs/remote-access#reach-one-machine-several-ways)

## Keep the host available

For unattended machines, use the [background service](https://t3.codes/docs/background-service). Closing the last desktop window normally stops its local server. On Windows and Linux, **Keep running in tray** can keep it running. Sleep or shutdown still makes the host unavailable. Check the host with `t3 status` or `t3 service status` as appropriate. [Host lifecycle](https://t3.codes/docs/remote-access#t3-connect-recommended)

Connecting a client to several environments lets you work with each one. **Linking environments** is a separate, one-way host-to-host authorization that allows agents on one machine to manage or delegate work on another. Each link has its own access level and authorizes access to a single destination. A client can view a linked thread without being paired directly, but needs a direct connection to interact. [Linked environments](https://t3.codes/docs/remote-access#link-another-environment)

## Secure and troubleshoot

Treat pairing links and codes as passwords. Enable approval for new T3 Connect devices if desired, and revoke client sessions, pairing links, and environment links from Sharing & access. Removing an environment from one client is different from deregistering a host from T3 Connect. [Manage access](https://t3.codes/docs/remote-access#manage-or-revoke-access) · [Device approval](https://t3.codes/docs/remote-access#approve-new-devices)

If a connection fails, first check that the host is awake, its service is running, and the client can reach the chosen route. For T3 Connect, open the environment's Details to locate the failing stage, or run `t3 connect status` on the host. The [troubleshooting guide](https://t3.codes/docs/t3-connect-troubleshooting) covers sign-in, tunnel, firewall, and host errors. See [t3code.org's T3 Connect guide](https://t3code.org/guides/t3-connect) for an independent walkthrough.
