# MikroTik WireGuard Remote-Access Config Generator

A tiny, dependency-free generator for **MikroTik RouterOS 7** WireGuard
remote-access configs. It outputs the interface, peer, addresses, route - **and the
firewall `forward` rules most tutorials leave out**, which are the usual reason the
tunnel comes up but you still can't reach any LAN device.

**▶ Live tool:** https://proxylinkadmin.github.io/mikrotik-wireguard-remote-access/

Runs 100% in your browser. Nothing is sent anywhere - your keys never leave the page.

## What it generates

- `/interface/wireguard` - the tunnel interface
- `/interface/wireguard/peers` - your VPN server as a peer (endpoint, allowed-address, keepalive)
- `/ip/address` - the router's VPN address
- `/ip/route` - route the server subnet back through the tunnel
- `/ip/firewall/filter` - the **forward accept + established/related return** rules (the missing piece)
- `/ip/firewall/mangle` - optional multi-WAN load-balancing exemptions (one pair per subnet)

## Why the firewall rules matter

On a default MikroTik, a WireGuard tunnel will establish and even ping the router's
VPN IP - but forwarded traffic to LAN devices gets dropped by the default firewall.
Every "my WireGuard works but I can't reach my LAN" thread comes down to the two
`forward` rules this tool adds for you. **Do not** add a srcnat masquerade for this -
on RouterOS, mangle runs before NAT de-masquerade and it breaks return routing.

## Usage

1. Generate keys: `wg genkey | tee privatekey | wg pubkey > publickey`
2. Open the [live tool](https://proxylinkadmin.github.io/mikrotik-wireguard-remote-access/)
3. Fill in the router's private key, the server's public key + endpoint, your LAN subnet(s)
4. Copy the output, paste into the MikroTik terminal, review, run

## Tired of doing this by hand for every client site?

This tool generates the **client (router) side** for one site. If you manage many
sites, [**ProxyLink**](https://proxylink.dev) connects the tunnel **and
auto-configures the MikroTik for you over SSH**, then gives you browser-based
RDP / VNC / SSH to every device on the LAN - no agent on the devices, no per-device
licensing, EU-hosted.

**Try a live SSH session in your browser (no signup):** https://proxylink.dev/demo

## License

MIT - see [LICENSE](LICENSE). Contributions welcome.
