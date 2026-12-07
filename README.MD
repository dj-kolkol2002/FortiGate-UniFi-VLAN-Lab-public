# FortiGate 60F + UniFi VLAN WiFi Lab 🔐📡

![FortiGate](https://img.shields.io/badge/Fortinet-FortiGate_60F-EE3124?style=flat-square&logo=fortinet)
![FortiOS](https://img.shields.io/badge/FortiOS-7.2.10-EE3124?style=flat-square)
![UniFi](https://img.shields.io/badge/Ubiquiti-UniFi-0559C9?style=flat-square&logo=ubiquiti)
![VLAN](https://img.shields.io/badge/802.1Q-VLAN_20-6F42C1?style=flat-square)
![DHCP](https://img.shields.io/badge/DHCP-IPv4-4C8BF5?style=flat-square)
![NAT](https://img.shields.io/badge/NAT-Enabled-2EA44F?style=flat-square)
![Windows](https://img.shields.io/badge/Windows-UniFi_Network_Server-0078D4?style=flat-square&logo=windows11)

**Physical networking project focused on configuring a FortiGate 60F firewall with a UniFi managed switch and UniFi FlexHD access point, including VLAN segmentation, 802.1Q trunks, DHCP, routing, NAT, firewall policies and wireless Internet access.**

This project recreates a small office network in which a **FortiGate 60F** acts as the central router and firewall, a **UniFi USW Lite 16 PoE** provides managed switching and PoE, and a **UniFi FlexHD** broadcasts a separate wireless VLAN. The UniFi Network Server runs on a Windows workstation and is used to adopt and manage the UniFi devices.

The documented state represents the completed project **before the later management-VLAN and firewall-hardening changes requested by the administrator**. The purpose of this version was to prove that the native LAN and a dedicated WiFi VLAN can share the same physical uplinks while remaining logically separated.

> [!IMPORTANT]
> The FortiGate WAN interface was connected to an existing corporate network. For public documentation, the upstream IP address, subnet, gateway, DNS values and other unnecessary infrastructure details are intentionally omitted or redacted.

## 🛠️ Technologies

* **FortiGate 60F / FortiOS 7.2.10** — routing, firewall policies, DHCP, VLAN gateway and NAT.
* **Ubiquiti USW Lite 16 PoE** — managed Layer 2 switching, 802.1Q VLAN transport and PoE+.
* **Ubiquiti FlexHD** — wireless access point broadcasting the project SSID.
* **UniFi Network Server 10.5.67** — switch, access point, network and SSID management.
* **802.1Q VLANs** — logical separation of wireless clients from the native wired LAN.
* **DHCP** — automatic IPv4 configuration for native-LAN and WiFi clients.
* **NAT** — Internet access for private networks through FortiGate WAN1.
* **Windows 11** — wired management workstation and UniFi Network Server host.
* **SSH / FortiGate CLI** — UniFi adoption and network troubleshooting.

## ✨ Features

* **FortiGate as the central gateway** for the native LAN and WiFi VLAN.
* **WAN1 via DHCP** from an upstream corporate network; upstream addressing is not published.
* **Native wired LAN:** `192.168.2.0/24` with FortiGate `internal2` at `192.168.2.1`.
* **Dedicated wireless VLAN:** VLAN `20`, subnet `192.168.20.0/24`, gateway `192.168.20.1`.
* **Two 802.1Q trunk links:** FortiGate ↔ UniFi switch and UniFi switch ↔ FlexHD.
* **Native LAN untagged** across the trunk links.
* **VLAN 20 tagged** across both trunk links.
* **Separate FortiGate DHCP scopes** for native LAN and WiFi clients.
* **Third-party gateway mode in UniFi** because routing is performed by FortiGate.
* **SSID-to-VLAN mapping:** `Company-WiFi` → `WiFi-VLAN20`.
* **WiFi-to-WAN firewall policy** with source NAT enabled.
* **Manual UniFi adoption troubleshooting** through SSH and `set-inform`.
* **End-to-end validation** of DHCP, VLAN tagging, routing, DNS, NAT and Internet access.

## 🏗️ Lab Architecture

![Network Topology](img/Network-Topology.png)

The topology above is a cleaned and public-safe version of the original handwritten design. Corporate addressing upstream of WAN1 is intentionally omitted. The native LAN is untagged while WiFi traffic is carried as tagged VLAN 20 across both trunks.

```text
Corporate / Upstream Network
          |
      WAN1 (DHCP)
          |
     FortiGate 60F
     192.168.2.1
          |
       TRUNK 1
  Native LAN + VLAN 20
          |
  UniFi USW Lite 16 PoE
     192.168.2.4
       /          \
 Port 2          Port 3 / TRUNK 2
   |              Native LAN + VLAN 20
Windows PC               |
192.168.2.2          UniFi FlexHD
                     192.168.2.3
                          |
                    Company-WiFi
                       VLAN 20
                          |
                  192.168.20.0/24
```

## 🌐 Network Configuration

| Device / Interface | Role | IPv4 | Addressing | Gateway |
|---|---|---:|---|---:|
| FortiGate `wan1` | Upstream / WAN | *Not published* | DHCP | DHCP-provided |
| FortiGate `internal2` | Native LAN gateway | `192.168.2.1/24` | Static | — |
| Windows 11 PC | UniFi Network Server / wired client | `192.168.2.2/24` | DHCP reservation | `192.168.2.1` |
| UniFi FlexHD | AP management | `192.168.2.3/24` | Static | `192.168.2.1` |
| UniFi USW Lite 16 PoE | Switch management | `192.168.2.4/24` | Static | `192.168.2.1` |
| FortiGate `WiFi-VLAN20` | WiFi VLAN gateway | `192.168.20.1/24` | Static | — |
| WiFi clients | Wireless user devices | `192.168.20.100-200` | DHCP | `192.168.20.1` |

### Native LAN

```text
Network:     192.168.2.0/24
Gateway:     192.168.2.1
DHCP range:  192.168.2.100 - 192.168.2.200
```

The Windows workstation uses the reserved address `192.168.2.2`. The switch and AP use predictable management addresses in the same native LAN.

### WAN1

WAN1 is connected to an upstream corporate network and obtains configuration through DHCP:

```text
Addressing:      DHCP
IPv4 address:    provided by upstream network (not published)
Default gateway: provided by upstream DHCP (not published)
DNS:             provided by upstream DHCP (not published)
```

No upstream corporate subnet information is required to understand or reproduce the FortiGate/UniFi portion of this project.

## 🧱 VLAN Design

| Network | VLAN ID | Subnet | Gateway | Purpose |
|---|---:|---:|---:|---|
| Native LAN | Untagged / Default | `192.168.2.0/24` | `192.168.2.1` | Wired workstation and infrastructure management |
| `WiFi-VLAN20` | `20` | `192.168.20.0/24` | `192.168.20.1` | Wireless clients connected to `Company-WiFi` |

The WiFi VLAN is created as a VLAN sub-interface of FortiGate `internal2`:

```text
Name:       WiFi-VLAN20
Parent:     LAN-SWITCH (internal2)
VLAN ID:    20
IP/Netmask: 192.168.20.1/24
Role:       LAN
```

### WiFi DHCP scope

```text
Range:   192.168.20.100 - 192.168.20.200
Mask:    255.255.255.0
Gateway: 192.168.20.1
```

## 🔀 Switch Port Design

| Switch Port | Connected Device | Native Network | Tagged VLANs | PoE | Mode |
|---|---|---|---|---|---|
| Port 1 | FortiGate `internal2` | Default / native LAN | VLAN 20 | Off | Infrastructure / trunk |
| Port 2 | Windows 11 / UniFi Server | Default / native LAN | None | Not required | Access / Edge |
| Port 3 | UniFi FlexHD | Default / native LAN | VLAN 20 | PoE+ | Infrastructure / trunk |

### Trunk 1 — FortiGate ↔ UniFi Switch

```text
Native / untagged: 192.168.2.0/24
Tagged VLAN 20:    192.168.20.0/24
```

FortiGate uses the physical `internal2` interface for the native LAN and the `WiFi-VLAN20` sub-interface for 802.1Q tagged frames.

### Trunk 2 — UniFi Switch ↔ FlexHD

```text
Native / untagged: AP management on 192.168.2.0/24
Tagged VLAN 20:    Company-WiFi client traffic
PoE+:              Enabled
```

One Ethernet connection therefore carries AP management traffic, WiFi VLAN 20 traffic and power.

## 📡 UniFi Wireless Configuration

```text
SSID:            Company-WiFi
Network:         WiFi-VLAN20
VLAN ID:         20
Gateway type:    Third-party Gateway
Radio bands:     2.4 GHz + 5 GHz
Broadcasting AP: FlexHD
```

A client connected to `Company-WiFi` receives an address from `192.168.20.0/24` and uses `192.168.20.1` as its gateway.

## 🔥 FortiGate Firewall Policies

### Native LAN → WAN

```text
Incoming:    LAN-SWITCH (internal2)
Outgoing:    wan1
Source:      all
Destination: all
Schedule:    always
Service:     ALL
Action:      ACCEPT
NAT:         Enabled
```

### WiFi VLAN20 → WAN

```text
Name:        WIFI-to-WAN
Incoming:    WIFI (WiFi-VLAN20)
Outgoing:    wan1
Source:      all
Destination: all
Schedule:    always
Service:     ALL
Action:      ACCEPT
NAT:         Enabled
IP Pool:     Use Outgoing Interface Address
SSL:         no-inspection
```

This is the intentionally broad validation-stage policy used **before** the later administrator-requested hardening with more specific source objects and management segmentation.

## 🧩 UniFi Adoption

During deployment, the UniFi switch obtained an address from FortiGate DHCP but did not initially complete automatic adoption. It was identified from the FortiGate DHCP lease list and accessed over SSH.

```bash
set-inform http://<unifi-controller-ip>:8080/inform
```

After the inform address was corrected, the device completed the standard adoption process:

```text
Adopting → Provisioning → Online
```

Useful checks included:

```bash
info
nc <controller-ip> 8080
```

FortiGate DHCP verification:

```bash
execute dhcp lease-list
```

## ⚙️ The Process

1. **Initial FortiGate access:** connected locally and opened the factory management page at `192.168.1.99`.
2. **WAN configuration:** connected WAN1 to the upstream corporate network and enabled DHCP. Corporate addressing is excluded from public documentation.
3. **LAN configuration:** configured `internal2` as `LAN-SWITCH` with `192.168.2.1/24`.
4. **Native-LAN DHCP:** enabled `192.168.2.100-200` on FortiGate.
5. **UniFi Network Server:** installed the self-hosted UniFi Network application on Windows.
6. **Switch discovery and adoption:** identified the switch in FortiGate DHCP leases and used SSH/`set-inform` when necessary.
7. **Management addressing:** used predictable native-LAN addresses for the PC, AP and switch.
8. **WiFi VLAN:** created VLAN ID 20 on FortiGate with gateway `192.168.20.1/24`.
9. **UniFi network:** created `WiFi-VLAN20` in Third-party Gateway mode.
10. **FortiGate ↔ switch trunk:** configured native LAN plus tagged VLAN 20.
11. **FlexHD deployment:** connected and powered the AP through PoE+.
12. **Switch ↔ AP trunk:** configured native LAN plus tagged VLAN 20 on Port 3.
13. **SSID deployment:** created `Company-WiFi` and mapped it to VLAN 20.
14. **Firewall / NAT:** created `WIFI-to-WAN` with NAT enabled.
15. **Validation:** verified DHCP, VLAN tagging, gateway reachability, DNS and Internet connectivity.

## 📊 Proof of Concept / Testing

### Clean Network Topology

![Network Topology](img/Network-Topology.png)

**Action:** The cleaned topology is based on the supplied handwritten design but omits the upstream corporate addressing. It documents the native LAN, VLAN 20, switch ports and both trunk links.

### FortiGate Interfaces

![FortiGate Interfaces](img/Interfaces.png)

**Action:** The FortiGate interface summary confirms `LAN-SWITCH (internal2)` at `192.168.2.1/24` and `WiFi-VLAN20` at `192.168.20.1/24`.

### LAN-SWITCH Configuration

![LAN-SWITCH Configuration](img/LAN-SWITCH-conf.png)

**Action:** `internal2` is configured as the physical LAN gateway with `192.168.2.1/24` and a DHCP scope for the native wired network.

### UniFi Network / VLAN 20

![UniFi Network](img/UniFi-network.png)

**Action:** `WiFi-VLAN20` is defined with VLAN ID `20` and `Company-WiFi` is mapped to it. FortiGate remains the third-party router and DHCP server.

### Switch Port 3 / FlexHD Trunk

![AP Trunk Configuration](img/Access-Point-UniFi-conf.png)

**Action:** Port 3 is an infrastructure/trunk port with the Default network native, `WiFi-VLAN20 (20)` tagged and PoE+ enabled.

### WAN1 DHCP — Public-Safe Screenshot

![WAN1 DHCP](img/WAN-conf.png)

**Action:** WAN1 is shown in DHCP mode and connected. The upstream address, DNS, gateway and interface MAC are redacted because they are not necessary for a public portfolio repository.

### WiFi-to-WAN Firewall Policy

![WiFi to WAN Policy](img/WiFi-WAN.png)

**Action:** `WIFI-to-WAN` accepts VLAN 20 traffic toward WAN1 and performs NAT using the outgoing interface address.

## 🧪 Validation Commands

FortiGate:

```bash
# DHCP leases
execute dhcp lease-list

# Routing table
get router info routing-table all

# Public Internet reachability
execute ping 8.8.8.8
execute ping google.com

# Tagged VLAN 20 verification
diagnose sniffer packet internal2 'vlan 20' 4 0 l
```

Windows / WiFi client:

```cmd
ipconfig /all
ping 192.168.20.1
ping 8.8.8.8
nslookup google.com
curl -I https://www.google.com
```

Expected results:

```text
Wired PC:
192.168.2.2/24
Gateway 192.168.2.1

WiFi client:
192.168.20.x/24
Gateway 192.168.20.1

VLAN capture:
802.1Q vlan#20

Internet:
Public IP connectivity  OK
DNS resolution          OK
HTTPS browsing          OK
```

## 🧯 Troubleshooting Highlights

* **FortiGate LAN addressing:** the initial interface configuration was changed so `internal2` became the dedicated `192.168.2.1/24` LAN gateway.
* **Windows workstation initially used the wrong subnet:** adapter configuration and DHCP were corrected until the PC reached the FortiGate gateway.
* **UniFi OS Server startup issue:** the Windows helper/elevation service caused an initialization error during setup.
* **Switch adoption issue:** FortiGate DHCP leases were used to identify the switch, followed by SSH and `set-inform`.
* **Controller connectivity:** TCP `8080` was checked during adoption troubleshooting.
* **WAN default route:** DHCP on WAN1 supplied the upstream route automatically; the exact upstream gateway is intentionally not published.
* **WiFi IP connectivity worked before DNS:** routing and NAT were validated separately from name resolution.
* **802.1Q validation:** FortiGate packet capture confirmed real `vlan#20` tagged traffic.
* **End-to-end test:** a wireless client received a VLAN 20 address and accessed the Internet through AP → switch → FortiGate → WAN1.

## 💡 What I Learned

* Configuring a physical FortiGate firewall from its factory management state.
* Creating and troubleshooting routed VLAN sub-interfaces.
* Understanding native/untagged and tagged 802.1Q Ethernet traffic.
* Building inter-vendor trunks between FortiGate and UniFi.
* Configuring UniFi access, infrastructure and PoE ports.
* Using Third-party Gateway networks in UniFi.
* Mapping an SSID to a dedicated VLAN.
* Configuring FortiGate firewall policies and source NAT.
* Separating routing, DNS and application-layer troubleshooting.
* Manually adopting UniFi equipment using SSH and `set-inform`.
* Using FortiGate CLI tools for DHCP, routing and packet capture verification.
* Preparing technical documentation without exposing unnecessary corporate network details.

## 🚀 What Can Be Improved

The following items were intentionally left outside this documented baseline and can be implemented as a later hardening stage:

* Replace broad `all → all` rules with specific source address objects and limited service groups.
* Introduce a dedicated **VLAN 99 Management** network for the switch and access point.
* Restrict management access to dedicated administrative endpoints.
* Enable more detailed firewall logging and review traffic through FortiView.
* Add a separate guest wireless VLAN with Internet-only access.
* Back up FortiGate and UniFi configurations after major milestones.
* Add SNMP/syslog monitoring or integrate the devices into Zabbix.

## 💻 How to Recreate the Project

1. Connect FortiGate WAN1 to an upstream DHCP-enabled network.
2. Configure `internal2` as `192.168.2.1/24` and enable LAN DHCP.
3. Connect UniFi switch Port 1 to FortiGate `internal2`.
4. Connect the Windows management workstation to switch Port 2.
5. Install and start UniFi Network Server.
6. Adopt the UniFi switch; use SSH and `set-inform` if automatic adoption fails.
7. Assign native-LAN management addresses to the PC, switch and AP.
8. Create FortiGate VLAN 20 at `192.168.20.1/24` with a dedicated DHCP scope.
9. Create `WiFi-VLAN20` in UniFi with VLAN ID 20 and Third-party Gateway mode.
10. Configure switch Port 1 as native Default + tagged VLAN 20.
11. Connect FlexHD to switch Port 3 and enable PoE+.
12. Configure Port 3 as native Default + tagged VLAN 20.
13. Create `Company-WiFi` and assign it to `WiFi-VLAN20`.
14. Create the FortiGate `WIFI-to-WAN` policy with NAT enabled.
15. Connect a WiFi client and verify a `192.168.20.x` lease.
16. Validate gateway, Internet and DNS connectivity.
17. Use the FortiGate sniffer to verify `802.1Q vlan#20` frames.

> [!NOTE]
> This project was built for practical networking and IT support training. Upstream corporate addressing has been intentionally removed from the public documentation. A production environment should additionally use least-privilege firewall rules, a dedicated management network, configuration backups and centralized monitoring.

## 📂 Repository Structure

```text
.
├── README.MD
├── docs
│   └── 0825-1333.pdf
└── img
    ├── Access-Point-UniFi-conf.png
    ├── Interfaces.png
    ├── LAN-SWITCH-conf.png
    ├── Network-Topology.png
    ├── UniFi-network.png
    ├── WAN-conf.png
    └── WiFi-WAN.png
```
