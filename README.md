# Small Office Network: Hardware Identification and Troubleshooting

A practical computer networks project that builds a small office LAN, identifies its standard hardware, configures IPv4 settings, and diagnoses common connectivity faults with built-in Windows commands.

## Project overview

The lab uses a star topology. Five Windows PCs connect to a central Gigabit switch. The switch connects to the LAN side of a broadband router, and the router connects through its WAN port to the ISP modem or fibre terminal.

```text
Internet / ISP
      |
 Modem / ONT
      |
 Router (LAN: 192.168.1.1)
      |
  8-port switch
  |  |  |  |  |
 PC1 PC2 PC3 PC4 PC5
```

The project also identifies the role of each component:

- **NIC (Network Interface Card):** Connects a PC to Ethernet or Wi-Fi and has a MAC address.
- **Switch:** Forwards local network frames between devices using MAC addresses.
- **Router:** Connects the office LAN to other networks and serves as the default gateway. It may also provide DHCP, NAT, firewall, and Wi-Fi services.
- **Ethernet cable:** Carries the wired link between PCs, switch, and router. The lab uses Cat6 patch cables.
- **Modem/ONT:** Connects the router to the ISP service.
- **Access point:** Provides Wi-Fi access to the LAN; it may be built into the router.

## Objectives

- Identify common small-office network hardware and describe its role.
- Understand a star-topology LAN and how traffic moves across it.
- Configure IPv4 addresses, subnet masks, gateways, and DNS servers.
- Use Windows command-line tools to test connectivity.
- Introduce, diagnose, repair, and record four common network faults.

## Lab equipment

| Item | Quantity | Details |
|---|---:|---|
| Windows PCs | 5 | Windows 10/11 with Ethernet NICs |
| Gigabit switch | 1 | 8-port unmanaged switch |
| Broadband router | 1 | Router with LAN, WAN, NAT, and Wi-Fi |
| Cat6 patch cables | 6 | RJ-45, straight-through |
| ISP connection | 1 | Modem or fibre ONT connected to router WAN |

## IPv4 address plan

The LAN uses `192.168.1.0/24` with subnet mask `255.255.255.0`. The router is `192.168.1.1`. The five PC addresses are static and outside the example DHCP pool (`192.168.1.100`–`192.168.1.199`). Keep every address unique on the LAN.

| Device | Location | IPv4 address | Subnet mask | Default gateway | DNS servers |
|---|---|---|---|---|---|
| Router LAN | Server corner | `192.168.1.1` | `255.255.255.0` | — | — |
| PC1 | Reception | `192.168.1.11` | `255.255.255.0` | `192.168.1.1` | `8.8.8.8`, `8.8.4.4` |
| PC2 | Accounts | `192.168.1.12` | `255.255.255.0` | `192.168.1.1` | `8.8.8.8`, `8.8.4.4` |
| PC3 | Manager | `192.168.1.13` | `255.255.255.0` | `192.168.1.1` | `8.8.8.8`, `8.8.4.4` |
| PC4 | Design | `192.168.1.14` | `255.255.255.0` | `192.168.1.1` | `8.8.8.8`, `8.8.4.4` |
| PC5 | Records | `192.168.1.15` | `255.255.255.0` | `192.168.1.1` | `8.8.8.8`, `8.8.4.4` |

> **Network note:** The DNS addresses shown are the values specified in the project brief. In a real network, use DNS servers approved for that network. Confirm that the addresses are unused and do not overlap with the router's DHCP pool before configuring a live LAN.

## Setup

1. Power on the switch and router.
2. Connect the ISP modem/ONT to the router's WAN port.
3. Connect a router LAN port to switch port 1.
4. Connect each PC to a switch port with a Cat6 cable. Check that the NIC and switch link lights come on.
5. On each Windows PC, open **Control Panel → Network and Sharing Center → Change adapter settings**.
6. Right-click **Ethernet → Properties → Internet Protocol Version 4 (TCP/IPv4) → Properties**.
7. Select **Use the following IP address** and enter the PC's address, subnet mask, and gateway from the table. Enter the preferred and alternate DNS servers.
8. Open Command Prompt and run `ipconfig /all` to confirm the settings.

## Connectivity checks

Run these in order, starting with the nearest part of the network and moving outward:

```bat
ipconfig /all
ping 127.0.0.1
ping 192.168.1.12
ping 192.168.1.1
ping 8.8.8.8
nslookup www.google.com
tracert 8.8.8.8
arp -a
netstat -an
```

Use a different peer PC address where appropriate. The loopback test checks the local TCP/IP stack; a peer ping checks the LAN; the gateway ping checks the PC-to-router path; an IP ping checks internet reachability without relying on DNS; and `nslookup` checks name resolution. `tracert` helps locate where an internet path stops. `arp -a` displays the local IP-to-MAC mapping table, and `netstat -an` displays listening ports and network connections.

Useful command details:

| Command | What it helps check |
|---|---|
| `ipconfig` | IP address, subnet mask, gateway, and link state |
| `ipconfig /all` | Full adapter, MAC, DHCP, and DNS details |
| `ipconfig /renew` | Requests a new DHCP lease when DHCP is in use |
| `ipconfig /flushdns` | Clears the local DNS resolver cache |
| `ping <address>` | Tests reachability to an address |
| `tracert <address>` | Shows the hops toward a destination |
| `nslookup <name>` | Queries DNS for a hostname |
| `arp -a` | Shows cached IP-to-MAC mappings |
| `netstat -an` | Shows active and listening connections |

## Fault-injection exercise

Introduce one fault at a time in a controlled lab, record the symptom and command output, correct it, then repeat the relevant tests.

| ID | Fault | Example symptom | Repair |
|---|---|---|---|
| F1 | Unplug PC3's Ethernet cable | No link light; `ipconfig` reports media disconnected | Reseat or replace the cable and check the switch port |
| F2 | Give PC4 the same address as PC2 (`192.168.1.12`) | Windows conflict warning; peer reachability may be inconsistent | Restore PC4 to its unique address (`192.168.1.14`) |
| F3 | Set PC5's gateway to `192.168.1.254` | Local LAN may work, but off-LAN traffic fails | Set the gateway to `192.168.1.1` |
| F4 | Set PC1's DNS to `192.168.1.250` | IP connectivity may work while hostname lookup fails | Restore the configured DNS server(s), then run `ipconfig /flushdns` |

## Troubleshooting workflow

1. Define the scope: one PC or every PC, and which services fail.
2. Check power, cable seating, and link lights.
3. Confirm the NIC is enabled; run `ping 127.0.0.1`.
4. Check the PC's address, mask, gateway, and DNS with `ipconfig /all`.
5. Test another PC on the LAN.
6. Test the router at `192.168.1.1`.
7. Test an external IP address, then use `tracert` if it fails.
8. Test DNS with `nslookup` if IP connectivity works but names do not.
9. Change one setting at a time, retest, and document the result.

| Symptom | Likely area to investigate |
|---|---|
| No link light or “Media disconnected” | Cable, switch port, NIC, or adapter driver |
| Address starts with `169.254` | DHCP did not provide an address; check DHCP or the connection |
| LAN works but internet does not | Default gateway, router WAN, modem/ONT, or ISP path |
| Internet by IP works but names fail | DNS server settings or resolver cache |
| Multiple PCs lose connectivity | Switch/router power, cabling, or shared network equipment |

## Expected results

With correct cabling and configuration, the PCs should reach each other on the LAN, reach the router gateway, and resolve hostnames when the internet and configured DNS service are available. In the fault exercise, each injected fault should produce a symptom consistent with its layer, and connectivity should return after the corresponding correction.

Command outputs in the project report are sample outputs. Replace them with observations or screenshots from the actual lab if evidence of practical testing is required.

## Scope and limitations

This is a Windows-focused instructional lab for a small IPv4 LAN. It uses static addresses and a simple unmanaged switch. Actual internet access depends on the router, modem/ONT, ISP, firewall, and DNS availability. Do not introduce duplicate addresses or change gateway/DNS settings on a production network; use an isolated lab or obtain the network administrator's approval.

## Further extensions

- Add a network printer or file server and document its address reservation.
- Replace the unmanaged switch with a managed switch and explore VLANs.
- Compare static addressing with DHCP reservations.
- Add a network diagram and screenshots from a completed lab run.

## Source

Prepared from the accompanying project brief, *Identification of Standard Network Hardware Components and Troubleshooting Connectivity Issues in a Small Office Network*.
