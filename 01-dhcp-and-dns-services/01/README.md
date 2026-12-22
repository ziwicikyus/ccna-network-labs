# Lab 01 - Small Office Network (DHCP, DNS & HTTP)

## Overview
A basic `192.168.10.0/24` office LAN with a Cisco Router as the Default Gateway and a single Server handling DHCP, DNS (`company.local`), and HTTP.

## Files
- [`01lab-mini-office.pkt`](./01lab-mini-office.pkt) - Working topology
- [`01lab-troubleshooting-mini-office.pkt`](./01lab-troubleshooting-mini-office.pkt) - Broken DNS scenario

## Topology
![Topology](./images/topology.png)

## IP Plan
| Device | Interface | IP Address | Mask | Gateway | DNS |
| :--- | :--- | :--- | :--- | :--- | :--- |
| R1 | Gig0/0 | 192.168.10.1 | /24 | - | - |
| SRV1 | Fa0 | 192.168.10.2 | /24 | 192.168.10.1 | 192.168.10.2 |
| PC0-2 | Fa0 | DHCP (.10+) | /24 | 192.168.10.1 | 192.168.10.2 |

## Router Config (R1)
![Router Config](<images/Ekran görüntüsü 2026-12-22 130700.png>)

## Server Configuration
![Server IP](<images/Ekran görüntüsü 2026-12-22 130733.png>)

### DNS Configuration
![Server DNS](<images/Ekran görüntüsü 2026-12-22 130809.png>)

### DHCP Configuration
![Server DHCP](<images/Ekran görüntüsü 2026-12-22 130820.png>)

## Verification
- PCs received IPs (`192.168.10.10+`) via DHCP.

![DHCP Lease](<images/Ekran görüntüsü 2026-12-22 130834.png>)

- `ping 192.168.10.1` and `ping company.local` succeeded.

![Ping Test](<images/Ekran görüntüsü 2026-12-22 131144.png>)

- `http://company.local` loaded in the browser.

![Web Verification](<images/Ekran görüntüsü 2026-12-22 131112.png>)

## Troubleshooting Case
- **Issue:** PCs can ping `192.168.10.2`, but `http://company.local` fails to load.

![DNS Error](<images/Ekran görüntüsü 2026-12-22 133201.png>)

- **Cause:** DHCP `serverPool` was handing out a non-existent DNS IP (`192.168.10.99`).
- **Fix:** Updated DHCP DNS to `192.168.10.2`, saved the pool, and renewed client DHCP leases.