# Raspberry Pi Security Project 

## Internet Sharing: Laptop → Raspberry Pi

### The Big Picture

You had two networks that needed to talk to each other:
Internet ←→ [Wi-Fi: wlp4s0] LAPTOP [Ethernet: enp0s31f6] ←→ Raspberry Pi

The Pi had no direct internet connection — it could only see your laptop. So your laptop needed to act as a router, receiving the Pi's traffic and forwarding it to the internet on its behalf.

---

### Concept 1: IP Forwarding

By default, Linux ignores packets that aren't addressed to it. If your laptop receives a packet from the Pi destined for `8.8.8.8`, it just drops it.

Enabling IP forwarding tells Linux "if a packet arrives that isn't for me, forward it instead of dropping it":

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

Think of it like telling your laptop "you are now a router."

---

### Concept 2: NAT and Masquerading

The Pi has a private IP (`10.42.0.39`) that the internet doesn't know about. When the Pi sends a packet to `8.8.8.8`, the internet has no idea how to send a reply back to `10.42.0.39` — it's not a public address.

**NAT (Network Address Translation)** solves this by rewriting the source IP of outgoing packets. When the Pi's packet passes through your laptop, your laptop replaces `10.42.0.39` with its own public Wi-Fi IP. When the reply comes back, your laptop rewrites it back to `10.42.0.39` and forwards it to the Pi.

**Masquerading** is a specific type of NAT designed for when your public IP can change (like Wi-Fi) — it automatically uses whatever IP your Wi-Fi has at the moment:

```bash
sudo iptables -t nat -A POSTROUTING -s 10.42.0.0/24 -o wlp4s0 -j MASQUERADE
```

This says: "for any packet from the `10.42.0.0/24` network going out through `wlp4s0`, rewrite the source IP to mine."

---

### Concept 3: iptables and Chains

`iptables` is Linux's firewall and packet filtering system. It processes packets through a series of **chains** — ordered lists of rules. Each rule says "if a packet matches this, do that."

The chains we dealt with:

- **`FORWARD` chain** — packets passing through your laptop (Pi → internet). This is what needed to `ACCEPT` traffic.
- **`POSTROUTING` chain** — packets that have been routed and are about to leave. This is where masquerading happens.

The key issue was that the `FORWARD` chain's default policy was `DROP` — meaning anything not explicitly allowed gets dropped:
Chain FORWARD (policy DROP)

We added `ACCEPT` rules to allow Pi ↔ internet traffic through.

---

### Concept 4: Rule Order Matters

`iptables` processes rules **top to bottom** and stops at the first match. This is why Docker caused problems — it inserted its own chains (`DOCKER-USER`, `DOCKER-FORWARD`) at the top, intercepting all packets before our rules were ever reached.

The fix was inserting our rules **before** Docker's with `-I` (insert) instead of `-A` (append):

```bash
sudo iptables -I FORWARD 1 ...   # Insert at position 1 (top)
sudo iptables -A FORWARD ...     # Append at bottom (too late!)
```

---

### Concept 5: firewalld Zones

`firewalld` is a higher-level tool that manages `iptables` rules for you using the concept of **zones** — trust levels assigned to network interfaces:

| Zone       | Trust level | Used for                              |
|------------|-------------|---------------------------------------|
| `external` | Low         | Your Wi-Fi — facing the internet      |
| `internal` | High        | Your ethernet — facing the Pi         |

By assigning `wlp4s0` to `external` and `enp0s31f6` to `internal`, firewalld knew which side was the internet and which was your local network, and applied the right rules automatically.

The final fix — the **rich rule** — explicitly told firewalld to accept traffic coming from the Pi's network (`10.42.0.0/24`) through the external zone, unblocking it completely.
