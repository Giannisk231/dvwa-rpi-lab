# Home Lab: Ethical Pentesting on a Raspberry Pi Server

## Objective

A personal lab for practicing fundamental network security techniques (reconnaissance, web exploitation, brute force) using my own equipment, with traffic analysis performed via Wireshark. All tests were conducted exclusively within a closed local network, on hardware that I own.

## Setup

**Target (server):**
- Raspberry Pi 3 Model A+
- Raspberry Pi OS (Debian 13 "trixie")
- Static IP: `192.168.1.50` (WLAN, via a TP-Link TL-WA850RE extender)
- Services: OpenSSH 10.0, Apache 2.4.72

**Attacker machine:**
- Kali Linux
- Static IP: `192.168.1.7`
- Tools: `nmap`, `hydra`, `Wireshark`

**Vulnerable application:**
- [DVWA (Damn Vulnerable Web Application)](https://github.com/digininja/DVWA), installed natively (not via Docker—the official `vulnerables/web-dvwa` image does not support the ARM architecture, resulting in an `exec format error` crash).
- Stack: Apache2 + PHP + MariaDB

## Network Issues & Resolution

The Raspberry Pi failed to obtain an IPv4 address via DHCP (only IPv6 via SLAAC was functional). Checking `journalctl -u NetworkManager` revealed a recurring error: `dhcp4: state changed no lease`. The cause: the DHCP lease time on the WiFi extender was set too low (3 minutes). Solution: Assign a static IP using `nmcli`:

```bash
sudo nmcli connection modify wifi1234 ipv4.method manual \
ipv4.addresses 192.168.1.50/24 \
ipv4.gateway 192.168.1.1 \
ipv4.dns "192.168.1.1,8.8.8.8"
sudo nmcli connection up wifi1234
```

## Step 1: Reconnaissance

```bash
nmap -sV -A 192.168.1.50
```

**Result:**
- Port 22/tcp: OpenSSH 10.0p2 (Debian)
- Port 80/tcp: Apache httpd 2.4.72 (Debian)

## Step 2: SQL Injection (DVWA, Security Level: Low)

In the "User ID" field of the "SQL Injection" module, a classic UNION-based bypass was tested:

```
1' OR '1'='1
```

**Result:** All rows from the users table were returned instead of just one—a classic authentication/filter bypass resulting from unsanitized input, which allowed the `OR '1'='1'` condition to make the `WHERE` clause always evaluate to true.

It was also verified via Wireshark (filter: `ip.addr == 192.168.1.50 && http`) that the payload is transmitted in **plaintext** within the HTTP GET request—a fundamental lesson on why HTTP without TLS fully exposes exploitation attempts to anyone monitoring the network. ## Step 3: Brute Force (DVWA Brute Force module)

Initial test:
```bash
hydra -l admin -P /tmp/mini.txt 192.168.1.50 http-get-form \
"/vulnerabilities/brute/:username=^USER^&password=^PASS^&Login=Login:incorrect"
```

**Problem:** False positive — all passwords were reported as "valid." Cause: The DVWA brute-force page requires a valid `PHPSESSID` session cookie; without it, the response never contains the word `incorrect` (due to a redirect to the login page), causing Hydra to incorrectly interpret every attempt as successful.

**Fix:** Add the session cookie to the request header:
```bash
hydra -l admin -P /tmp/mini.txt 192.168.1.50 http-get-form \
"/vulnerabilities/brute/:username=^USER^&password=^PASS^&Login=Login:H=Cookie: PHPSESSID=<session_id>; security=low:incorrect"
```

In Wireshark, the brute-force attack was clearly visible as a rapid, repeated pattern of HTTP GET requests to the same endpoint—one of the most recognizable signatures in network traffic analysis.

## Key Takeaways (Lessons Learned)

1. **Session management is critical** for exploitation tools to function correctly; ignoring it leads to erroneous conclusions.
2. **Unencrypted HTTP** exposes all traffic—whether malicious or legitimate—in plaintext, making it easily detectable via basic packet capture. 3. **Repeated request patterns** (e.g., brute force) are easily identifiable through traffic analysis, even without an IDS/IPS.
4. **Architectural compatibility** (ARM vs. x86) is a significant factor when running pre-built security tools/images on a Raspberry Pi.

## Disclaimer

All tests were conducted exclusively on personal equipment, within an isolated local network, and solely for educational purposes.
