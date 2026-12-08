# Data Center Lab Rebuild: Microsoft Data Center Academy (Busan)

At the **Microsoft Data Center Academy** in Busan, South Korea, donated, decommissioned data center hardware arrived with only 4 drives for more than 100 drive slots, no documentation and no plan for hands-on use. I took ownership of it and turned it into a working lab rack, which every team in the cohort then used for its final project.

![Final topology, v4.4](diagrams/v4.4.png)

| | |
|---|---|
| **Program** | Microsoft Data Center Academy, Busan, South Korea, 2nd cohort (15 Data Center Technician candidates) |
| **Role** | Data Center Technician candidate; lab owner with my supervisor's approval; promoted to Assistant Instructor on day 22 ([post](https://www.linkedin.com/posts/hyunbinyoo_do-not-conclude-something-is-impossible-before-ugcPost-7486806264057004032-sVxz)) |
| **When** | Program June 22 – September 11, 2026 (graduation September 15); lab rebuild late July to mid-August |
| **Built** | 1 consolidated rack: 24 × HPE ProLiant DL360 Gen9, Cisco Nexus 3164Q (L3), HP 2530-48 (L2), Citrix NetScaler MPX 11500 repurposed with OPNsense, a ZT Systems storage server as PXE server |
| **Designed for** | 48 servers across two racks ([v3.x](#design-evolution)), consolidated into one rack when the room's cooling couldn't handle more |
| **Key techniques** | Separate management and data planes, VLANs and SVIs, LACP port-channel trunk, router-on-a-stick, dual WAN, WireGuard-only management access, PXE boot, out-of-band management with iLO and a serial console server |
| **Iterations** | 15 diagram versions, v1.0 → v4.4 |
| **Evidence** | Sanitized device configs and console session logs in [`configs/`](configs/README.md) |

---

## Background

I was one of 15 candidates in the second cohort of the Microsoft Data Center Academy in Busan, South Korea, training as Data Center Technicians. The program received donated, decommissioned production hardware across three racks: HPE ProLiant servers, ZT Systems storage servers, Cisco Nexus and HP switching, Citrix NetScaler load balancers and a Digi serial console server. The equipment came with no documentation and only 4 drives, bought by the Busan city authorities, and it wasn't part of the assessed curriculum. For the first half of the program each team had a single server, the network gear had no connectivity, and most hands-on work happened in virtual machines on laptops.

An installation technician had set up the servers with Rocky Linux 8 and 9 and moved on. On day 22 of the program, I took over the servers and installed Rocky Linux 10, and I was made Assistant Instructor, responsible for the servers and for practice exercises for the cohort. With my supervisor's approval I then took ownership of the whole lab. Over the following weeks I factory reset and reconfigured every network device, took the design through 15 iterations, and made the case for more drives, which unlocked a ₩1,500,000 budget (about US$1,000), the only purchase approved in the program, that bought 14 HDDs, a 24-port switch and tooling. My supervisor paused the program twice so the cohort could go through the topology and the hardware work together. The result was a working rack that gave every team enough servers for its final project.

## Constraints

These come from my own notes in the [v2.5 diagram](diagrams/v2.5.png):

- **Upstream changes were off limits.** My supervisor advised against modifying the building's upstream network, because it served endpoints nobody had fully mapped. I eventually traced 8 unknown destinations. So every design had to work behind a single uplink.
- **End-of-service-life hardware.** The servers, the L3 switch and the load balancer had reached end of service life, and the L2 switch was end of sale. There were no enterprise licenses, support contracts or manuals. (I later updated the firmware on the Nexus, the HP switch and the console server anyway.)
- **Almost no disks.** At first there were 4 drives for 102 slots in Rack 2 alone: 96 across the 24 servers plus 6 in the load balancer, which had none and was unusable. Across all three racks, 4 drives had to serve 53 servers and 2 load balancers.
- **Missing hardware.** Rack 3 was incomplete, Rack 4 was never delivered, and Rack 1 had never been configured.
- **Cooling.** The room wasn't built as a data center. With all three racks running, temperatures reached unsafe levels within hours, so the racks could never all be powered at once.

## Final design (v4.4)

| Network | VLAN | Subnet | What lives there |
|---|---|---|---|
| Management plane | 1 | 192.168.0.0/24 | iLO for servers 1–24 (.201–.224), load balancer: OPNsense management (.250) and BMC (.251), HP 2530 (.252), Nexus mgmt0 (.253), ZT IPMI (.99), ipTIME router / WireGuard gateway (.1) |
| Data plane | 100 | 192.168.100.0/24 | Servers 1–24 over QSFP+ to the Nexus (.201–.224), Nexus SVI (.200), load balancer (.90), ZT storage / PXE server (.60) |
| WAN A | 999 | public /24 (masked) | Nexus uplink and load balancer |
| WAN B | n/a | public /24 (masked) | ipTIME router: management plane and WireGuard |

How it fits together:

- **Two planes, two paths in.** Server traffic runs over the data plane through the Nexus. Administrative access (iLO, switch management, IPMI) runs only on the management plane, which is reachable only through WireGuard on a separate WAN link, with a separate key for each user. Nothing on the management side has a public IP. The Nexus keeps its own management in a separate VRF, and an ACL on the WAN SVI drops SSH from anywhere outside the management subnet ([config](configs/nexus-3164q/running-config.txt)).
- **Load balancer on a trunk.** The NetScaler (running OPNsense) connects to the Nexus over an LACP port-channel trunk (`port-channel10`) carrying VLANs 100 and 999, and does router-on-a-stick, NAT and full proxy. The Nexus has no address on the WAN VLAN, so it only switches that traffic through to OPNsense, and its default route points at the load balancer's data-plane address (192.168.100.90). It hangs off the Nexus rather than sitting inline, a change made in v2.5 so the appliance could be added or removed without reworking the rest of the network.
- **PXE from the storage server.** The ZT storage server served PXE boot to the ProLiants. While drives were scarce, this let servers run diskless from RAM ([v4.3](diagrams/v4.3.png)).
- **Port map.** Servers' QSFP+ (eno49) → Nexus Eth1/9–32. Load balancer → Nexus Eth1/3–4 (port-channel). ZT storage ETH0–1 → Nexus Eth1/47–48, bundled with LACP on both sides. iLO → HP 2530 ports 1–24.

## Design evolution

| Version | What changed | Why |
|---|---|---|
| [v1.0](diagrams/v1.0.png) | Mapped the starting state: a consumer router port-forwarding to 4 servers, iLO unreachable, Nexus, HP switch and NetScaler unused. Proposed a managed switch, host firewalls, public IPs for the servers and iLO behind a WireGuard VPN. This was a plan and was never fully implemented: I gave only my own team's server a public IP as a test, and abandoned the approach after the [cryptominer incident](incident/cryptominer-2026-07.md). | The edge router's admin page sat on its public IP behind a weak, easily guessed password, the servers allowed root SSH from the internet, and the enterprise gear was doing nothing. Moving router administration behind WireGuard closed the most exposed door first. |
| [v1.5](diagrams/v1.5.png)–[v2.0](diagrams/v2.0.png) | Phased plan: move routing onto the Nexus and NetScaler, put iLO on the HP switch as a separate management plane, retire the borrowed (BYOD) switch. | Use the enterprise gear, separate admin traffic from server traffic, and stop using up public IPs. |
| [v2.3](diagrams/v2.3.png)–[v2.5](diagrams/v2.5.png) | Plan revised against reality: load balancer moved from inline to one-arm; servers' public IPs removed. Constraints written down. | The upstream couldn't be changed, there were more unknown endpoints than first found, and disks were scarce. Removing public IPs reversed the v1.0 plan after its one live test, my team's server, was compromised. It also protects the servers from brute-force SSH. |
| [v3.0](diagrams/v3.0.png)–[v3.2](diagrams/v3.2.png) | Current single-rack topology next to a planned two-rack, 48-server topology, with Rack 1 mirroring Rack 2: a pair of Nexus switches, a pair of NetScalers and a shared gateway. I configured Rack 2's devices first and reused the exported configs for Rack 1. vPC across the two Nexus switches was planned but needed an interconnect module the lab didn't have. | Designed to scale before committing hardware. |
| [v4.0](diagrams/v4.0.png)–[v4.1](diagrams/v4.1.png) | Added a Rack 3 shared-services tier: ZT storage server, Digi CM48 serial console server, APC rack PDUs. Firmware updated on the switches, router and console server. | Out-of-band serial access and central storage, and tracking where the 4 available disks went. |
| [v4.1bis](diagrams/v4.1bis.png)–[v4.2](diagrams/v4.2.png) | Consolidated into one master rack ("Finalized MVP"): I moved the equipment worth keeping from Racks 1 and 3, including the ZT storage server and a NetScaler, into Rack 2, so only that rack needed power and the other two stayed off. Moved all 4 drives: two to the ZT storage server and two to the load balancer, each pair as RAID 1. First logical diagram with VLANs 1, 100 and 999 ([network view](diagrams/v4.1bis-network.png)). | The room's cooling couldn't handle all three racks, so the multi-rack plan was dropped. The real goal was a server for every person despite the disk shortage, so I moved storage onto one server and planned to boot the others into their 192 GB of RAM. |
| [v4.3](diagrams/v4.3.png) | NetScaler repurposed with OPNsense. LACP port-channel trunk with router-on-a-stick. ZT storage as PXE server; diskless servers running from RAM. | I couldn't get a NetScaler OS image. The MPX 11500 is a standard x86 server underneath (dual Xeon, 48 GB RAM, Intel 1G and 10G NICs) with removable drives, so I installed OPNsense on it, building on my experience running OpenWRT routers. |
| [v4.4](diagrams/v4.4.png) | Final: SVIs and both WAN links labelled explicitly, the borrowed switch replaced with the newly purchased 24-port ipTIME SG24A-mini. | No more dependence on personal equipment. |

## Troubleshooting highlights

**"Rocky 10 isn't compatible."** The installation technician had put a mix of Rocky 8 and Rocky 9 on the DL360 Gen9 servers, citing hardware incompatibility with Rocky 10. I checked the two most likely causes first. Rocky 10 requires the x86-64-v3 instruction set level, and checking the CPUs showed they supported both v2 and v3. The firmware was already at its 2024 release. That left the install method. I didn't have the original installation media, but my best guess was a Kickstart file written for an older release, or a legacy MBR boot. I wrote the Rocky 10 ISO to USB in UEFI mode with no Kickstart, and it installed and booted cleanly ([post](https://www.linkedin.com/posts/hyunbinyoo_do-not-conclude-something-is-impossible-before-ugcPost-7486806264057004032-sVxz)).

**New drives invisible to the OS installer.** After the 14 new HDDs went in, the Rocky Linux installer couldn't see them. Some suspected incompatible refurbished drives, others the OS itself. I had already installed Rocky 10 on this hardware, which ruled out the OS. The HP Smart Array controller's utility showed the disks were detected, so the problem sat between the controller and the OS. The controller was only exposing *logical* drives to the operating system. Creating a single-disk logical drive on each server fixed it.

**Out-of-band management for the cohort.** I reset the servers' iLO configurations, gave each a fixed address on the management plane, and taught the other candidates to manage servers remotely through the iLO HTTPS portal over WireGuard.

**One VPN identity per person.** The management plane's only way in was the WireGuard server built into the ipTIME router. Instead of handing out one shared config, I generated a separate peer and `.conf` file for each student. Every connection could then be traced to one person, unexpected logins would point to a leaked file, and a compromised config could be revoked by deleting that single peer without disrupting anyone else.

**A cryptominer on a key-only server.** To test v1.0's plan of giving servers public IPs, I gave one to my own team's server first; none of the other three had one. I had already disabled password SSH and allowed only key logins. While a teammate practised basic commands, I ran `ss -tuapn` to check on the server and saw several outbound connections. Most had innocent explanations: the servers ran GNOME for teaching purposes (never in production), and its weather widget was fetching data from AWS-hosted endpoints. One didn't. A process named only with digits held a connection to an unfamiliar overseas IP. Its executable lived under `/run`, which exists only in RAM, yet the process survived a reboot. That led me to the persistence mechanism: a fake service named to look like an Intel thermal daemon, which relaunched the binary on every boot. I hashed the binary with SHA-256 and checked the hash on VirusTotal, which identified it as a cryptominer.

I preserved the evidence first, copying the binary and the relevant logs off the machine, then wiped and reinstalled the server instead of trying to clean it, since a planted system service meant the attacker had probably gained root. I didn't bring back the Mailcow email server I had been self-hosting on it. I couldn't pin down the entry point, and there were three candidates: a compromise before I locked SSH down, an unpatched vulnerability, or the internet-facing mail server. Whatever the cause, the lesson was that hardening SSH isn't enough. SSH shouldn't be reachable from a public IP at all: a jump host at the very least, and better, a VPN tunnel. The incident ended the public-IP plan: I abandoned it, and v2.5 removed public IPs from the servers. The full write-up, with the timeline, the persistence hunt and indicators of compromise, is in the [incident report](incident/cryptominer-2026-07.md).

**Old SSH on old switches.** The HP 2530's original firmware offered only SHA-1 key exchange and `ssh-rsa` host keys, which a current OpenSSH client refuses. I enabled legacy algorithms one at a time until the remaining failure was inside libcrypto, temporarily switched the workstation's system crypto policy to `LEGACY`, and used that one session to upgrade the switch firmware. After the upgrade the switch accepted modern SSH, so I set the policy back to `DEFAULT`. The upgrade went to the secondary image slot first, booted from there, and only then was copied over the primary, so a bad image could never leave the switch unbootable ([log](configs/hp-2530/session-log.txt)).

**A console server that wouldn't take new firmware.** The Digi CM48 was my first console server. I tested it in v4.0–v4.1, though it didn't make the final build. It runs an embedded, read-only Linux image on kernel 2.4 from 2007, so `ip`, `ss`, `netstat` and `udhcpc` didn't exist, nothing could be installed, and I worked from memory with `ifconfig`, `route` and `dhcpcd`. It wouldn't work with my rollover console cable because it expected a straight-through one, so I got in through adapters. It arrived with an unknown root password, so I factory reset it. Upgrading it then failed three ways: SCP was rejected because the device's host key was too short, a second SCP attempt failed partway through writing to the user partition, and the menu's ZMODEM transfer over serial crawled at about 900 bytes per second before failing. I went into the bootloader, pointed its TFTP client at my laptop, and flashed v1.9.7 from there. Then I set it to the "Secure" profile, which allows SSH only ([log](configs/digi-cm48/session-log.txt)).

**A network driver you need the network to download.** Rocky 10 no longer shipped the driver for the servers' Mellanox 40 Gb QSFP+ adapters, which carry the data plane. Without the driver there was no data-plane connection, and without a connection there was no way to download the driver. I weighed three ways out:

1. Temporarily route the server's outbound traffic through the 1 Gb management plane. Quickest, but it breaks the separation between the planes, which is unacceptable in production.
2. Download the driver on another machine, carry it to the server on USB, and install it. Safe, but it needs physical access to every server.
3. Download the driver on a laptop, package it as an ISO, mount it on the server as iLO virtual media, and install from there. Remote and repeatable, and it keeps the management plane doing only management.

I chose option 1. Every team needed a working server for its final project, and that mattered more than holding the lab to production rules. I'd never do it in production, where option 3 is the right answer: no physical access needed, it repeats across every server, and the planes stay separate.

**Garbled output on the load balancer's console.** With no NetScaler image available, I treated the appliance as the x86 server it is and installed OPNsense on two of the four original drives, moved over from the storage server. Doing that over serial produced garbage partway through boot. The BIOS talks at 9600 baud but the OS console runs at 115200, so I switched the terminal's speed as soon as the output turned to noise. Its BMC also didn't show up anywhere on the network. I loaded the FreeBSD `ipmi` kernel module, found with `ipmitool` that the BMC had a static address on a subnet the lab didn't use, and switched it to DHCP so it landed on the management plane ([log](configs/netscaler-opnsense/session-log.txt)).

**Two ways into IPMI.** The lab's servers came from different vendors, and their management controllers had to be reached in different ways. On some machines I worked in-band: I installed `ipmitool` in the running OS and talked to the controller through the local IPMI driver. On the ProLiants I used this to manage iLO user accounts straight from Linux. Doing that through the BIOS setup menus means wading through screens of unrelated options, so I showed the cohort that the CLI does the same job in seconds. On the NetScaler I used it to find and readdress its BMC, including loading the FreeBSD `ipmi` module to make the controller visible ([log](configs/netscaler-opnsense/session-log.txt)). The ZT storage server had old firmware, and its BIOS setup menu lagged visibly on every keystroke. Instead of fighting the menu, I sent raw IPMI commands as hex bytes through the BMC's command dialog, the same CLI-first approach at a lower level. The completion codes did the debugging for me: my first attempts came back `0xC1` (invalid command) because the bytes weren't in the order the BMC expected. The correctly framed commands, Set System Boot Options (`00 08 05 80 …`) and Chassis Control hard reset (`00 02 03`), returned `0x00` (success) ([screenshot](configs/zt-storage/ipmi-raw-commands.jpg)).

The BMC's remote console is a Java Web Start application served over plain HTTP, signed with an expired certificate and with algorithms that current Java blocks. To use it I installed Java 8 on one admin laptop, limited the exception to the BMC's address, relaxed the revocation checks, and re-enabled the legacy signature algorithms in `java.security`. I wrote the steps up as a guide for the cohort and reverted everything after each session ([summary](configs/zt-storage/bmc-console-access.md)). It's the same pattern as with the HP switch above: loosen settings knowingly, for one task, and put them back.

**My first server without a desktop.** I installed Ubuntu Server on the ZT storage server, my first time using a server image rather than a desktop one. Networking there is configured through netplan YAML rather than the NetworkManager files I was used to writing, and my first netplan configuration was already an LACP bond across both of the server's links to the Nexus. Learning a new configuration format while bringing up link aggregation on both ends made it a harder start than it needed to be, but the bond came up and carried the storage server's data-plane traffic.

**Two gateways on one subnet.** The Nexus's VLAN 100 interface started out as the servers' gateway: its description in the config is still "Data Plane GW for Rack 2 Servers," and the Nexus originally routed straight to the WAN. When OPNsense took over the internet edge in v4.3, I pointed the Nexus's default route at OPNsense (`.90`) and moved the Nexus's own address to `.200` ([log](configs/nexus-3164q/session-log.txt)). Some teams' servers now used `.90` as their gateway and some used `.200`, and that mix caused a routing loop while I was still configuring the devices. I realized afterwards that `.200` wasn't needed, but by then I couldn't tell which teams still depended on it, so I couldn't safely remove it.

**Shared access, shared breakage.** Every participant had access to every device, and nothing recorded who changed what. I spent hours tracing problems I hadn't caused, such as routes on OPNsense changed by someone experimenting with them, and had to check the routes every day in case something had moved.

**Check Layer 1 first.** One server's 40 Gb link wouldn't come up. I spent four hours in BIOS settings, suspecting the adapter's driver couldn't load because of a memory limit. The real cause: someone had inserted the QSFP+ module upside down. It looked almost seated but never made contact, and the port's link light had been off the whole time.

**Recovering the Nexus.** The switch arrived with an unknown admin password and its previous configuration. I broke into the loader, booted NX-OS in recovery mode to set a temporary password, then wiped the startup config, aborted Power-On Auto Provisioning, and built the configuration from scratch. Before upgrading NX-OS I ran `show install all impact`, which confirmed the upgrade would be disruptive and would also update the BIOS, before committing to it ([log](configs/nexus-3164q/session-log.txt)).

## Verification

The session logs include live command output, not just configuration typed in. Here's where to find it:

| Claim | Live output |
|---|---|
| All 24 servers' iLO ports cabled and up | HP `show interfaces brief`: ports 1–24 up at 100 Mbps full duplex, unused ports administratively down ([log](configs/hp-2530/session-log.txt)) |
| HP firmware upgraded safely | HP `show flash` before and after: YA.15.16 → YA.16.11 in the secondary slot first, then copied to primary ([log](configs/hp-2530/session-log.txt)) |
| Switch clock fixed and synced | HP `show time` going from 1990 to the correct date after SNTP, and `show sntp` ([log](configs/hp-2530/session-log.txt)) |
| DHCP snooping trusting only the uplink | HP `show dhcp-snooping` ([log](configs/hp-2530/session-log.txt)) |
| Nexus upgrade checked before committing | `show install all impact`: NX-OS 9.3(13) → 9.3(16) and BIOS 08.39 → 08.41, then version 9.3(16) in the final `show running-config` ([log](configs/nexus-3164q/session-log.txt)) |
| Data and WAN VLANs, SVIs, port-channel trunk, default route via the load balancer | [Nexus running config](configs/nexus-3164q/running-config.txt), captured August 7, before the ZT links were bundled |
| Console server upgraded and locked down | Bootloader TFTP transfer and version v1.9.3 → v1.9.7, then the "Secure" profile ([log](configs/digi-cm48/session-log.txt)) |
| OPNsense installed and reaching the internet | Interface assignment, DHCP address on the management plane, ping to 1.1.1.1 ([log](configs/netscaler-opnsense/session-log.txt)) |
| Cryptominer found, analysed and removed | [Incident report](incident/cryptominer-2026-07.md): the malicious unit file, persistence checks, SSH journal statistics, and the binary's SHA-256 with its VirusTotal result |
| Load balancer's BMC moved onto the management plane | `ipmitool lan print 1` before (static, wrong subnet) and after (DHCP, .251) ([log](configs/netscaler-opnsense/session-log.txt)) |

Not captured: output showing the LACP bundle to the load balancer up (`show port-channel summary`) and a server booting over PXE.

## What I'd do differently

**Old hardware forces security downgrades, so plan for them.** Almost every device in this lab predated the cryptography my current tools require. The HP switch and the Digi console server only spoke SSH algorithms that a current Linux client refuses, so I had to loosen the client side each time: per-connection `-o` options, and once the system-wide crypto policy. The ZT server's console needed Java's algorithm blocks lifted. Age limits tools as well as security: on the Digi's 2007-era firmware, none of today's networking commands existed and nothing could be upgraded. I always reverted the downgrades afterwards, but in production I wouldn't rely on remembering to. I'd isolate legacy gear on its own management network, reach it from a dedicated jump host that is the only machine with legacy crypto enabled, and treat each downgrade as a reason to plan that device's replacement.

**Keep management services off the internet entirely.** Key-only SSH on a public IP still ended in a compromised server. Administrative access belongs behind a VPN, or at minimum a jump host, which is where the final design put it.

**Check the physical layer before anything else.** No link light means no connection, whatever the configuration says. Four hours in the BIOS would have been two minutes reseating a module.

**Give each subnet one gateway, and migrate cleanly.** When the gateway moved from the Nexus to OPNsense, I should have moved every server at once and removed the old address, rather than leaving two valid gateways in place.

**Log every change, centrally.** With shared access and no change history, I had to come in every day and check whether anyone had changed the routes. Next time I'd set up centralized logging of every command and configuration change on the network devices, so that root-cause analysis, accountability and rollback take minutes instead of a morning: command accounting through a TACACS+ server, syslog to a central collector, and automatic config backups versioned in Git.

**Loosen narrowly, not broadly.** For the Java console I commented out whole lines of `java.security`, which disabled the protection for every Java application on that laptop while it was in effect. Removing only the entries the console needed, inside a VM used only for out-of-band access, would have done the same job with far less exposure.

## Write-ups

The project as I posted it at the time, oldest first:

| Date | Post |
|---|---|
| Jul 23, 2026 | [Day 21: first access to the servers](https://www.linkedin.com/posts/hyunbinyoo_it-finally-starts-to-feel-like-i-am-a-real-ugcPost-7486058531993989120-HaXh) |
| Jul 26, 2026 | [Day 22: Rocky 10 on "incompatible" hardware; promoted to Assistant Instructor](https://www.linkedin.com/posts/hyunbinyoo_do-not-conclude-something-is-impossible-before-ugcPost-7486806264057004032-sVxz) |
| Jul 26, 2026 | [Day 23: designing exercises for the cohort](https://www.linkedin.com/posts/hyunbinyoo_the-hard-thing-about-teaching-is-that-by-ugcPost-7487113256411742208-oFze/) |
| Aug 3, 2026 | [Days 24–28: rebuilding Rack 2's network](https://www.linkedin.com/posts/hyunbinyoo_dont-be-afraid-to-dream-big-you-can-achieve-ugcPost-7489731973196709889-zOHi) |
| Aug 5, 2026 | [Documentation and the two-rack design](https://www.linkedin.com/posts/hyunbinyoo_datacenter-network-networkengineer-ugcPost-7490432148865298432-yzGl) |
| Aug 6, 2026 | [Rack 3 and the console server](https://www.linkedin.com/posts/hyunbinyoo_implementing-my-ideas-on-actual-hardware-ugcPost-7491125378615267328-T70J) |
| Aug 8, 2026 | [Cooling limits and the diskless redesign](https://www.linkedin.com/posts/hyunbinyoo_when-there-is-a-will-there-is-a-way-the-ugcPost-7491769990589829120-k-mI) |
| Aug 19, 2026 | [New drives, Smart Array and iLO](https://www.linkedin.com/posts/hyunbinyoo_dont-let-the-fear-of-being-told-no-deter-ugcPost-7495507893719322624-I8LI/) |

## Repository layout

```
diagrams/   every version as PNG; draw.io source where it exists (v1.0, v2.3, v2.5, v3.0 onward)
configs/    sanitized device configs and console session logs, one folder per device
incident/   write-up of the cryptominer incident
```

The lab's own public IP addresses are masked as `A.B.C.0/24` and `E.F.G.0/24` throughout. The only unmasked public addresses are public DNS and NTP servers, and the attacker's endpoint listed as an indicator of compromise in the incident report.
