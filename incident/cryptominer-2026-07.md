# Incident report: cryptominer on an internet-facing lab server (July 2026)

## Summary

| | |
|---|---|
| **System** | My team's lab server (HPE ProLiant DL360 Gen9, Rocky Linux, 192 GB RAM), the only one of four team servers with a public IP, given one as a test of the v1.0 plan. It also hosted a self-hosted Mailcow mail server in Docker. |
| **What happened** | A covert cryptominer ran from a binary disguised as `login`, relaunched at boot by a fake `thermald` systemd service. |
| **How it was found** | `ss -tuapn` showed a process named only with digits holding a connection to an unfamiliar external IP. |
| **Confirmed by** | SHA-256 hash of the binary, flagged as a cryptominer on [VirusTotal](https://www.virustotal.com/gui/file/03268ea824543befe8f8aeca332fbe3f7e3517fe0ca2d1fe0e355142c8f42607) |
| **Entry point** | Not determined (see [Root cause](#root-cause)) |
| **Response** | Stopped and removed the persistence, preserved the binary and logs, then wiped and reinstalled the server. Mailcow wasn't redeployed. |
| **Design change** | The v1.0 plan to give servers public IPs was abandoned after this test, and v2.5 removed them. Administrative access moved behind WireGuard. |

## Timeline (KST)

| When | Event |
|---|---|
| Jul 23–24 | Server installed. Mailcow deployed with its ports open to the internet. SSH set to key-only logins but still reachable on the public IP. I had considered limiting SSH to Tailscale, but dropped it because of the free plan's user limit; WireGuard on the management gateway replaced it later. |
| Jul 29 17:42 | After a reboot, `sshd` listens on `0.0.0.0:22`. Within minutes the journal shows internet-wide login attempts. |
| Jul 29–30 | The captured journal excerpt covers about 12 hours: 524 SSH log entries from 69 distinct source IPs, including logins for usernames that don't exist (`admin` ×35, `test`, `debian`, `ubuntu`, `ansible`, `supervisor`, …) and a scanner retrying RSA key logins every hour. No successful logins appear. The full journal was far larger (over 100,000 entries by my count at the time); only this excerpt was kept. |
| Jul 30 | During a routine check, `ss -tuapn` shows an unknown numeric process connected to `45.153.34.138:21629`. Investigation and cleanup follow. |

## Detection and analysis

1. **Unexpected connection.** Most outbound connections were explainable. GNOME, installed on these servers for teaching purposes, runs a weather widget that fetches from AWS-hosted endpoints. One connection belonged to a process whose name was only digits.
2. **Memory-only, but persistent.** The process's executable lived under `/run`, which is RAM-backed, yet it came back after a reboot, so something was relaunching it.
3. **Load history.** `top` on the otherwise idle server showed a 15-minute load average of 7.46 against 0.00 for the last minute, a trace of heavy CPU use that had only just stopped.
4. **Persistence found.** A search for recently changed unit files (`find /etc/systemd/system/ -type f -mtime -7`) turned up one:

   ```ini
   [Unit]
   Description=System Service for thermald
   After=network.target

   [Service]
   ExecStart=/usr/local/bin/login
   Nice=-20
   Restart=always
   RestartSec=3
   KillMode=process

   [Install]
   WantedBy=multi-user.target
   ```

   It's named after Intel's real thermal daemon. It runs at the highest CPU priority (`Nice=-20`) and restarts the payload three seconds after it dies.
5. **The payload.** `/usr/local/bin/login` (named after a real system binary) was a statically linked x86-64 ELF with no section headers, a typical sign of a packed or stripped binary. Its SHA-256 hash matched a cryptominer on VirusTotal.

## Persistence hunt

Before removing anything, I checked the other common places attackers hide persistence:

| Checked | Result |
|---|---|
| Root and user crontabs, `/etc/cron*`, `/etc/crontab` | Only the expected Mailcow backup job |
| systemd timers (`systemctl list-timers --all`) | Nothing unexpected |
| systemd user units (`~/.config/systemd/user/`) | None |
| `/etc/rc.d/rc.local` | Default, unmodified |
| Shell startup files (`/etc/profile`, `/etc/bashrc`, `.bashrc`) for `curl`, `wget`, `/tmp` or `/dev/shm` | Nothing found |
| `/root/.ssh/authorized_keys` and user `authorized_keys` | No `authorized_keys` file for root. User key files checked. |
| Running executables in `/tmp`, `/dev/shm` or `/var/tmp` (`ls -la /proc/*/exe`) | None |

## Containment and recovery

```bash
sudo systemctl stop thermald.service
sudo systemctl disable thermald.service
sudo rm -f /etc/systemd/system/thermald.service
sudo systemctl daemon-reload
sudo file /usr/local/bin/login     # identify, hash and preserve before deleting
sudo rm -f /usr/local/bin/login
```

After copying the binary and the logs off the machine as evidence, I wiped and reinstalled the server rather than trusting the cleanup. Creating a system service requires root, so the attacker had probably gained root, and anything I hadn't found could still have been there.

## Root cause

Not determined. At the time SSH was deliberately still reachable on the public IP, which is the decision the lessons below reverse. The candidates, with what the evidence says about each:

- **SSH.** The port was open to the internet and under constant attack, but password logins were disabled, and the captured journal excerpt shows no successful logins. A compromise before I locked SSH down can't be ruled out.
- **The internet-facing mail server.** Mailcow exposed several services (web, SMTP, IMAP) to the internet, a much larger attack surface than SSH.
- **An unpatched vulnerability** in something else exposed.

## Indicators of compromise

| Type | Value |
|---|---|
| SHA-256 | `03268ea824543befe8f8aeca332fbe3f7e3517fe0ca2d1fe0e355142c8f42607` |
| Remote endpoint | `45.153.34.138:21629` |
| Persistence | `/etc/systemd/system/thermald.service` (fake) |
| Payload | `/usr/local/bin/login`, with a copy running from `/run` under a numeric name |

## Lessons

- **Don't expose management services to the internet, even hardened ones.** Key-only SSH is good practice, but the safest SSH port is one the internet can't reach. Put it behind a VPN, or at least a jump host.
- **Every exposed service is attack surface.** Self-hosting a mail server on the same machine as everything else multiplied the ways in.
- **Know what normal looks like.** I spotted the miner because I could explain every other connection on the box.
- **Preserve, then rebuild.** Capture evidence first, then reinstall from a clean image rather than trusting a cleanup.

---
*Excluded from this public report: the mail server logs (they contain other people's email addresses), the server's public IP and domain, and an alerting integration's credentials.*
