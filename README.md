# Keenetic Dual WAN: Hybrid Port (Untagged + Tagged VLAN)

Configure a Keenetic router to run **two ISP connections on a single physical WAN port** — one untagged (main ISP, typically DHCP/CGNAT) and one tagged (secondary ISP with static IP, e.g. VLAN 1234) — with per-segment policy routing so different Wi-Fi SSIDs or LAN segments exit through different providers.

---

## Use Case

| Segment | SSID / Interface | WAN Exit | IP |
|---|---|---|---|
| Home | `The_Predtech` | Main ISP (CGNAT) | dynamic |
| Frankfurt | `Goethestrasse` | Static ISP via VLAN 1234 | 203.0.113.10 |

---

## Prerequisites

- Keenetic router with KeeneticOS 4.x or 5.x
- ISP port configured in **hybrid mode** by the ISP:
  - **Untagged** frames → main connection (DHCP/CGNAT)
  - **Tagged VLAN N** → secondary static IP connection
- Static IP block from secondary ISP

> **Important:** Do NOT add a VLAN tag on the router side if the ISP port is in **Access mode** (untagged only). VLAN tagging is only needed when the ISP uses **Hybrid/Trunk mode**.

---

## Architecture

```
Internet
    │
    ├─── GigabitEthernet1 (untagged) ──→ Main ISP (DHCP, CGNAT)
    │         │
    │         └─── GigabitEthernet1/Vlan1234 (tagged VLAN 1234) ──→ Static ISP
    │
    │  Router internal switch
    │
    ├─── Bridge0 (Home)      192.168.6.0/24
    │       ├── GigabitEthernet0/Vlan1  (LAN ports, untagged)
    │       ├── WifiMaster0/AccessPoint0  "The_Predtech" 2.4GHz
    │       └── WifiMaster1/AccessPoint0  "The_Predtech" 5GHz
    │                    ↓ policy: default (all WANs)
    │
    └─── Bridge2 (Frankfurt) 192.168.7.0/24
            ├── GigabitEthernet0/Vlan1234  (LAN ports, tagged — for wired mesh nodes)
            ├── WifiMaster0/AccessPoint2  "Goethestrasse" 2.4GHz
            └── WifiMaster1/AccessPoint2  "Goethestrasse" 5GHz
                         ↓ policy: Policy1 → GigabitEthernet1/Vlan1234 only
```

---

## Step-by-Step Configuration

### 1. Create the WAN VLAN Subinterface

In the Keenetic web UI go to **Internet → Add connection** and choose **Wired (IPoE)**. Set the VLAN ID to your ISP's VLAN (e.g. 1234) and configure the static IP.

Via CLI (Telnet/SSH to the router):

```
interface GigabitEthernet1/Vlan1234
  description "Secondary ISP"
  security-level public
  ip address 203.0.113.10 255.255.255.240
  ip gateway 203.0.113.1
  ip name-server 203.0.113.53
  ip name-server 8.8.8.8
  ip mtu 1500
  ip global 175
  up
done
```

Also add a static default route for the secondary ISP:

```
ip route default 203.0.113.1 GigabitEthernet1/Vlan1234
```

### 2. Add DNS for the Secondary Interface

```
ip name-server 203.0.113.53 "" on GigabitEthernet1/Vlan1234
ip name-server 8.8.8.8 "" on GigabitEthernet1/Vlan1234
```

### 3. Configure the LAN Switch (for wired access to secondary segment)

Allow VLAN 1234 frames through the LAN trunk ports so wired mesh nodes can join the secondary segment:

```
interface GigabitEthernet0/0
  switchport mode trunk
  switchport trunk vlan 1234

interface GigabitEthernet0/Vlan1234
  ip dhcp client dns-routes
  up
```

Repeat for other LAN ports as needed.

### 4. Create the Secondary LAN Segment (Bridge)

```
interface Bridge2
  rename Frankfurt
  description "Goethestrasse (Secondary ISP)"
  include GigabitEthernet0/Vlan1234
  include WifiMaster0/AccessPoint2
  include WifiMaster1/AccessPoint2
  security-level private
  ip address 192.168.7.1 255.255.255.0
  ip mtu 1500
  band-steering
  up
```

Enable NAT:

```
ip nat Frankfurt
```

### 5. Configure the Secondary SSID

```
interface WifiMaster0/AccessPoint2
  ssid Goethestrasse
  authentication wpa-psk
  encryption wpa2 wpa3
  up

interface WifiMaster1/AccessPoint2
  ssid Goethestrasse
  follow WifiMaster0/AccessPoint2
  up
```

### 6. Configure DHCP for the Secondary Segment

**Always specify `default-router` and `dns-server` explicitly** — without them clients get no DNS and appear to have no internet even though routing works.

```
ip dhcp pool Frankfurt
  range 192.168.7.100 192.168.7.200
  default-router 192.168.7.1
  dns-server 8.8.4.4 203.0.113.53
  lease 86400
  bind Frankfurt
  enable
```

### 7. Create a Policy for the Secondary WAN

```
ip policy Policy1
  description Frankfurt-NetOne
  permit global GigabitEthernet1/Vlan1234
  no permit global ISP
```

> **Note:** When you create a new WAN interface, Keenetic automatically adds it to ALL existing policies. The `no permit global ISP` line explicitly removes the main ISP from this policy so only the secondary WAN is used. This is normal behavior — do not try to remove the auto-added interface from the main policy as it may break things.

### 8. Assign the Policy to the Secondary Segment

```
ip hotspot
  policy Frankfurt Policy1
```

### 9. Save Configuration

```
system configuration save
```

---

## Troubleshooting

### No internet on secondary segment (but IP address is assigned)

**Symptom:** Devices get a 192.168.7.x address but see "No internet connection". IP-based connections (by IP address) work, but domain names do not.

**Cause 1 — Missing DNS in DHCP pool.**  
The DHCP pool must explicitly include `dns-server`. Without it, clients receive no DNS server and domain names don't resolve. Fix: add `dns-server 8.8.8.8 8.8.4.4` to the pool and reconnect clients.

**Cause 2 — Gateway ARP not resolving.**  
If the ISP hasn't completed provisioning, ARP for the gateway (e.g. 203.0.113.1) will fail. Verify:
```
show ip arp
```
If the gateway has no entry, the ISP provisioning is incomplete. Add the static default route:
```
ip route default 203.0.113.1 GigabitEthernet1/Vlan1234
```
This forces the route into the policy routing table even without ARP resolution.

**Cause 3 — Policy uses wrong default route.**  
Check the policy routing table:
```
show ip route policy Policy1
```
The `0.0.0.0/0` entry should point to `GigabitEthernet1/Vlan1234`. If it shows the main ISP, the gateway ARP is failing — the static default route (above) is the fix.

### Ping-check shows green but secondary WAN has no internet

The ping-check probe travels via whichever default route is currently active. If the secondary WAN gateway isn't ARP-resolved, pings route via the main ISP and appear green even though the secondary WAN isn't working. Use `show ip arp` to verify the gateway has an ARP entry.

### LAN ports disappeared from Home segment after adding ports to secondary segment

When adding LAN ports to a second segment via the web UI (without tag option), the switch changes the port's access VLAN and removes it from the Home segment (VLAN 1). A spurious VLAN interface (e.g. `GigabitEthernet0/Vlan2`) may also be created.

**Fix via CLI:**
```
interface GigabitEthernet0/0
  switchport access vlan 1

interface Bridge2
  no include GigabitEthernet0/Vlan2

no interface GigabitEthernet0/Vlan2

system configuration save
```

For LAN ports to participate in the secondary segment, use **trunk mode** (tagged VLAN), not access mode. The secondary segment uses `GigabitEthernet0/Vlan1234` (tagged VLAN 1234 through the trunk).

### Mesh nodes only connect to the main SSID, not the secondary

Each mesh node (other Keenetic router acting as an AP) must be configured individually:
1. Create an AccessPoint with the same SSID and password on the mesh node
2. Add it to a bridge with an IAPP key matching the main router's Bridge2 IAPP key
3. Or connect the mesh node via a LAN port with VLAN 1234 trunk enabled — the node will receive tagged frames and can participate in the secondary segment if configured

---

## Key Differences: Access vs Hybrid ISP Port Mode

| ISP Port Mode | Router VLAN config | Keenetic interface |
|---|---|---|
| **Access** (untagged only) | No VLAN tag | Static IP directly on `GigabitEthernet1` |
| **Hybrid** (untagged + tagged) | VLAN subinterface on router | `GigabitEthernet1/VlanN` for secondary ISP |
| **Trunk** (all tagged) | VLAN for each ISP | `GigabitEthernet1/VlanM` + `GigabitEthernet1/VlanN` |

---

## Complete Working Config

```
! ── WAN ─────────────────────────────────────────────────────────────────────

interface GigabitEthernet1
    rename ISP
    security-level public
    ip dhcp client hostname Main
    ip mtu 1500
    ip global 350
    up

interface GigabitEthernet1/Vlan1234
    description "Frankfurt NetOne"
    security-level public
    ip address 203.0.113.10 255.255.255.240
    ip mtu 1500
    ip global 175
    ping-check profile _WEBADMIN_GigabitEthernet1/Vlan1234
    up

! ── LAN switch — trunk VLAN 1234 through physical ports ─────────────────────

interface GigabitEthernet0/0
    switchport mode access
    switchport mode trunk
    switchport access vlan 1
    switchport trunk vlan 1234
    up

interface GigabitEthernet0/Vlan1
    description "Home VLAN"
    up

interface GigabitEthernet0/Vlan1234
    up

! ── LAN bridges ──────────────────────────────────────────────────────────────

interface Bridge0
    rename Home
    include GigabitEthernet0/Vlan1
    include AccessPoint
    include AccessPoint_5G
    security-level private
    ip address 192.168.6.1 255.255.255.0
    up

interface Bridge2
    rename Frankfurt
    include GigabitEthernet0/Vlan1234
    include WifiMaster0/AccessPoint2
    include WifiMaster1/AccessPoint2
    security-level private
    ip address 192.168.7.1 255.255.255.0
    up

! ── Default routes ────────────────────────────────────────────────────────────

ip route default 192.0.2.1 ISP
ip route default 203.0.113.1 GigabitEthernet1/Vlan1234

! ── DHCP — explicit DNS is required ──────────────────────────────────────────

ip dhcp pool Frankfurt
    range 192.168.7.100 192.168.7.200
    default-router 192.168.7.1
    dns-server 8.8.4.4 203.0.113.53
    lease 86400
    bind Frankfurt
    enable

! ── DNS per WAN ───────────────────────────────────────────────────────────────

ip name-server 203.0.113.53 "" on GigabitEthernet1/Vlan1234
ip name-server 8.8.8.8 "" on GigabitEthernet1/Vlan1234

! ── Policy routing ────────────────────────────────────────────────────────────

ip policy Policy1
    description Frankfurt-NetOne
    permit global GigabitEthernet1/Vlan1234
    no permit global ISP

! ── NAT ──────────────────────────────────────────────────────────────────────

ip nat Home
ip nat Frankfurt

! ── Hotspot (segment → policy assignment) ────────────────────────────────────

ip hotspot
    policy Home permit
    policy Frankfurt Policy1
```

---

*Tested on Keenetic Hopper SE (KN-3812), KeeneticOS 5.00.C.8.0-1*
