# Configs and session logs

Device configs and console sessions from the lab I built at the Microsoft Data Center Academy (Busan, 2026). The diagrams show what was designed. These files show it was built: final device configs, plus my own working notes and console sessions from bringing each device up. Boot and driver output is trimmed, and every trim is marked.

| Device | Files | What it shows |
|---|---|---|
| Cisco Nexus 3164Q (L3) | [`running-config.txt`](nexus-3164q/running-config.txt), [`session-log.txt`](nexus-3164q/session-log.txt) | Password recovery from the loader, wiping the inherited config, aborting POAP, management VRF, VLANs 100 and 999 with SVIs, an ACL blocking SSH from the WAN, NX-OS 9.3(13) → 9.3(16) with an impact check first, LACP port-channel trunk to the load balancer, default route moved to the load balancer |
| HP 2530-48 (L2, management plane) | [`running-config.cfg`](hp-2530/running-config.cfg), [`session-log.txt`](hp-2530/session-log.txt) | Hardening (telnet, HTTP and TFTP off, HTTPS with its own certificate, login lockout), SNTP, DHCP snooping with only the uplink trusted, RSTP with edge ports, unused ports shut, firmware YA.15.16 → YA.16.11 using the secondary image slot |
| Digi CM48 (serial console server) | [`session-log.txt`](digi-cm48/session-log.txt) | Factory reset, firmware v1.9.3 → v1.9.7 through the bootloader's TFTP client after SCP and ZMODEM failed, "Secure" profile (SSH only, telnet, HTTP and discovery off), password policy, NTP |
| Citrix NetScaler MPX 11500 → OPNsense | [`session-log.txt`](netscaler-opnsense/session-log.txt) | OPNsense 26.7 installed over the serial console on two 3 TB drives moved from the storage server, interface assignment (1G and 10G SFP+), management address on the management plane, BMC found with `ipmitool` and moved onto DHCP |
| ZT Systems storage server | [`bmc-status.txt`](zt-storage/bmc-status.txt), [`ipmi-raw-commands.jpg`](zt-storage/ipmi-raw-commands.jpg), [`bmc-console-access.md`](zt-storage/bmc-console-access.md) | BMC health check: sensors, PSU redundancy events, enabled services. Raw IPMI commands sent through the BMC's remote console, with their completion codes. How I got the BMC's legacy Java console running, and reverted it |

**Snapshot dates.** The Nexus running config was captured on August 7, 2026, and the final design is v4.4 (August 17). Changes made after the capture aren't in it, most notably bundling Eth1/47–48 to the ZT storage server with LACP. The lab has since closed and the devices are due to be wiped, so no later capture exists.

## Redaction conventions

| Shown as | What was there |
|---|---|
| `<REDACTED-HASH>`, `<REDACTED>` on `snmp-server` lines | Password hashes and SNMPv3 keys |
| `<REDACTED>` on a password prompt | A temporary password typed in clear text |
| `A.B.C.x` | The public WAN range, masked the same way as in the diagrams |
| `<REDACTED-IPv6>`, `10.X.X.X`, `192.168.X.X` | Addressing left over from the hardware's previous owner |
| `<REDACTED-SERIAL>`, `XX:XX:XX:XX:XX:XX`, `SHA256:<REDACTED>` | Serial numbers, asset tags, MAC addresses, host key fingerprints |
| `<ZT-PART-NO>`, `<ZT-PRODUCT-NAME>`, `<ZT-BOARD>` | Hardware identity fields |

## Not captured

- **OPNsense's final configuration:** the LACP and VLAN subinterfaces, NAT and the router-on-a-stick setup. The session log covers only the install and interface assignment.
- **PXE and netplan configuration on the ZT server:** DHCP, TFTP and iPXE, and the LACP bond.
- **Operational `show` output** such as `show port-channel summary`, `show vlan brief` and `show ip interface brief`, captured while the rack was running.

The lab has closed, so these can't be captured now. They'll be added if the files turn up.
