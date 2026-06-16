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

## Networking

This project documents a network reconnaissance and analysis exercise conducted against a local Raspberry Pi target. The objective was to discover active network services, analyze service exposure, and observe packet-level network behavior using both active and passive techniques.

The investigation was structured into two primary phases: **Active Probing** and **Passive Observation**.

### 1. Active Probing

Active probing involves sending crafted network packets directly to the target system to stimulate a response, mapping out its security posture.

For this phase, **Nmap** was utilized with the following command:
`sudo nmap -sS -sV -p- 10.42.0.100`

**Flag Breakdown:**

- **`sS` (TCP SYN Scan):** Conducts a "half-open" or stealth scan by sending a SYN packet and tearing down the connection with a RST packet before it fully establishes, minimizing application-layer logging.
- **`sV` (Service/Version Detection):** Actively probes open ports to determine the exact software name and version number running behind them.
- **`p-` (All Ports Scan):** Scans all 65,535 TCP ports to ensure hidden or non-standard services are not missed.

### 2. Passive Observation

Passive observation involves sniffing raw network traffic during the active scan to analyze exactly how the target machine responds at the TCP/IP layer.

**Wireshark** was deployed to monitor the local interface. To isolate the relevant Nmap traffic from background network noise, the following display filters were used:

**Identifying Open Ports**
To find active services, the capture was filtered for packets where the target Raspberry Pi responded with both a Synchronize and an Acknowledge flag:
`tcp.flags.syn == 1 and tcp.flags.ack == 1 and ip.src == 10.42.0.100`

**Identifying Closed Ports**
To identify unavailable services, the capture was filtered for packets where the target system rejected the connection request using a Reset flag:
`tcp.flags.reset == 1 and ip.src == 10.42.0.100`

### Key Findings & Security Implications

The combined results of the active scan and packet analysis yielded the following critical data points:

**1. Exposed Service & CVE Risk**
The scan revealed that **only Port 22 (SSH)** is open on the Raspberry Pi.

- **Detected Service:** SSH
- **Version Banner:** OpenSSH 10.0p2 Debian 7+deb13u4

> **Security Risk:** Broadcasting the exact software version presents an information disclosure risk. Attackers conducting reconnaissance can easily cross-reference OpenSSH 10.0p2 with public vulnerability databases (such as the National Vulnerability Database) to find known CVEs (Common Vulnerabilities and Exposures) and launch targeted exploits.
> 

**2. Hardware Identification via MAC Address**
Nmap successfully captured the physical MAC address of the Raspberry Pi during the local subnet scan.

- **Persistence:** Unlike IP addresses—which change frequently due to DHCP lease expirations—the MAC address is burned into the hardware and remains permanent. This is highly useful for defenders to track down the exact physical machine regardless of its network configuration.
- **Vendor Lookup:** The MAC address prefix allowed for the instant identification of the underlying hardware vendor, confirming the device footprint.
