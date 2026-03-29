# BLACKHAT - Hacker Simulator

### Design Specification v1.0

### Created by JH Games

---

## Table of Contents

1. [Game Overview](#1-game-overview)
2. [Terminal Interface](#2-terminal-interface)
3. [Command Reference](#3-command-reference)
4. [Hacking Process](#4-hacking-process)
5. [Crack Mini-Puzzles](#5-crack-mini-puzzles)
6. [Systems Database](#6-systems-database)
7. [Missions](#7-missions)
8. [Story Mode](#8-story-mode)
9. [Hacker Groups](#9-hacker-groups)
10. [Hardware & Shop](#10-hardware--shop)
11. [Reputation System](#11-reputation-system)
12. [Email System](#12-email-system)
13. [Bitcoin Wallet](#13-bitcoin-wallet)
14. [Network Map](#14-network-map)
15. [Admin Panel](#15-admin-panel)
16. [Cloud Save & Login](#16-cloud-save--login)
17. [Implementation Order](#17-implementation-order)

---

## 1. Game Overview

BLACKHAT is a hacker simulator browser game built around a fake terminal interface. Players hack systems, join hacker groups, upgrade their rig, and build reputation through a mix of typing commands, puzzle-solving, and strategy.

**Tech Stack:** HTML, CSS, JavaScript (vanilla). Single-page app, no framework. Cloud save via Cloudflare Workers + KV.

**Core Loop:**
1. Check emails for missions
2. Scan and connect to targets
3. Crack ports via mini-puzzles
4. Exploit vulnerabilities, steal data
5. Escape before trace catches you
6. Earn BTC and reputation
7. Upgrade hardware, unlock groups
8. Take on harder targets

---

## 2. Terminal Interface

### Layout

Full-screen dark terminal. Four switchable panels:

| Panel | Shortcut | Description |
|-------|----------|-------------|
| Terminal | Default | Main command interface |
| Network Map | `net` | Visual grid of hackable systems |
| Email | `email` | Mission briefings, NPC messages |
| Shop | `shop` | Hardware upgrades |

### Visual Design

```
THEME: "Hacker green" (default) / "Amber" (toggle)

Background:    #0a0a0a (near black)
Primary text:  #00ff41 (terminal green) OR #ffb000 (amber)
Dim text:      #00aa2a (dimmed green) OR #aa7700 (dimmed amber)
Error text:    #ff0040 (red)
Warning text:  #ffff00 (yellow)
Accent:        #00d4ff (cyan — links, highlights)
Panel border:  #1a3a1a (dark green border)
Input line:    #0d1a0d (slightly lighter black)

Font:          "Fira Code", "Courier New", monospace
Font size:     14px body, 12px secondary
Line height:   1.5
```

### Terminal Behavior

- **Typing effect:** Output prints character by character at 15ms per char (skippable by clicking)
- **Blinking cursor:** `_` blinks at 530ms interval at end of current input line
- **Command input:** Fixed at bottom of terminal panel, prefixed with `root@blackhat:~$ `
- **Scrollback:** Last 500 lines kept in buffer, scrollable
- **Matrix rain:** Optional background animation behind terminal (toggle with `matrix` command). Green characters falling vertically, 30% opacity so it doesn't interfere with readability

### Sound Effects (optional toggle)

- Keypress: soft click
- Command execute: mechanical enter
- Hack success: digital chime
- Hack fail: alarm buzz
- Trace warning: escalating beep
- Connection: modem dial tone (short)

---

## 3. Command Reference

### General Commands

| Command | Description | Available |
|---------|-------------|-----------|
| `help` | Show all available commands | Always |
| `help [command]` | Show detailed help for a command | Always |
| `clear` | Clear terminal output | Always |
| `status` | Show player stats (rep, BTC, group, active missions) | Always |
| `rig` | Show current hardware loadout | Always |
| `shop` | Open upgrade shop panel | Always |
| `missions` | List available and active missions | Always |
| `groups` | List hacker groups and membership status | Always |
| `email` | Open email panel | Always |
| `bank` | Show BTC wallet + transaction history | Always |
| `net` | Show network map | Always |
| `reputation` | Show detailed rep breakdown by category | Always |
| `matrix` | Toggle matrix rain background | Always |
| `theme [green/amber]` | Switch terminal color theme | Always |
| `whoami` | Show player handle | Always |
| `uptime` | Show session play time | Always |

### Hacking Commands

| Command | Description | Requires |
|---------|-------------|----------|
| `scan [ip]` | Scan target for open ports, security level, OS | Not connected |
| `connect [ip]` | Connect to target system (starts trace timer) | Not connected, must scan first |
| `crack [port]` | Attempt to crack a service on a port (triggers mini-puzzle) | Connected |
| `exploit [vuln]` | Use exploit against discovered vulnerability | Port cracked |
| `upload [file]` | Upload virus/backdoor/tool to target | Exploited |
| `download [file]` | Download/steal data from target | Exploited |
| `ls` / `dir` | List files on target system | Connected |
| `cat [file]` | Read a file on target | Connected |
| `rm [file]` | Delete a file (cover tracks) | Connected |
| `rm logs` | Delete access logs specifically | Connected |
| `disconnect` | Disconnect from current system | Connected |
| `trace` | Check current trace percentage | Connected |
| `backdoor` | Install backdoor for later access (requires Rootkit) | Exploited + Rootkit |

### Admin Commands

| Command | Description |
|---------|-------------|
| `sudo admin` | Open admin panel |
| `sudo btc [amount]` | Set BTC to amount |
| `sudo rep [amount]` | Set reputation to amount |
| `sudo unlock all` | Unlock all systems, groups, missions |
| `sudo godmode` | Toggle god mode (no trace) |
| `sudo complete [mission_id]` | Complete a mission instantly |
| `sudo reset` | Reset game to fresh state |

---

## 4. Hacking Process

### Step-by-Step Flow

```
1. SCAN          scan 10.0.1.15
                 > Scanning 10.0.1.15...
                 > Host: SmallBiz Email Server
                 > Security Level: 4/10
                 > OS: Linux Ubuntu 18.04
                 > Open Ports:
                 >   22  - SSH     (OpenSSH 7.6)
                 >   80  - HTTP    (Apache 2.4)
                 >   443 - HTTPS   (Apache 2.4)
                 >   3306 - MySQL  (MySQL 5.7)
                 > Vulnerabilities detected: 2
                 >   [CVE-2019-1234] SQL Injection on port 3306
                 >   [CVE-2020-5678] Directory Traversal on port 80

2. CONNECT       connect 10.0.1.15
                 > Connecting to 10.0.1.15...
                 > Connection established.
                 > TRACE ACTIVE - 60 seconds before detection.
                 > [=========-] 0% traced

3. CRACK         crack 3306
                 > Cracking MySQL on port 3306...
                 > [MINI-PUZZLE LAUNCHES]
                 > (player completes puzzle)
                 > Port 3306 cracked! MySQL access granted.

4. EXPLOIT       exploit sql_injection
                 > Deploying SQL injection exploit...
                 > Exploit successful! Root access obtained.
                 > Trace +15%

5. BROWSE        ls
                 > /home/
                 > /var/data/
                 > /var/logs/
                 > /etc/config/
                 cat /var/data/client_emails.db
                 > [Encrypted database — 4.2MB — worth 8 BTC]

6. STEAL         download client_emails.db
                 > Downloading... [====      ] 40%
                 > Downloading... [========  ] 80%
                 > Downloading... [==========] 100%
                 > File saved. +8 BTC pending delivery.
                 > Trace +20%

7. COVER         rm logs
                 > Access logs deleted. Trace -10%.

8. ESCAPE        disconnect
                 > Disconnected from 10.0.1.15.
                 > Session complete. Trace expired.
                 > +8 BTC deposited. +15 reputation.
```

### Trace System

- Trace starts at 0% when you connect
- Trace timer counts down in real-time (displayed as a progress bar in the HUD)
- Base trace time depends on target security level:

| Security Level | Base Trace Time |
|----------------|----------------|
| 1-2 | 120 seconds |
| 3-4 | 90 seconds |
| 5-6 | 60 seconds |
| 7-8 | 45 seconds |
| 9-10 | 30 seconds |

- Actions increase trace:

| Action | Trace Increase |
|--------|---------------|
| `crack` (success) | +5% |
| `crack` (fail) | +15% |
| `exploit` | +15% |
| `download` (per file) | +10-20% (based on file size) |
| `upload` | +10% |
| `rm logs` | -10% (once per connection) |

- If trace hits 100% OR timer expires:
  - Disconnected forcibly
  - Lose 10-50% of BTC earned this session
  - Lose 5-25 reputation (scales with target difficulty)
  - System goes on alert (cannot hack again for 5 minutes real-time)

- Hardware modifiers to trace time:
  - VPN: +30% trace time
  - Proxy Chain: +60% trace time
  - TOR Network: +100% trace time
  - Ghost Protocol group: +50% trace time
  - (These stack additively)

### Firewall Encounters

- Some systems have active firewalls
- Firewalls may trigger counter-attacks during hack:
  - **Port Block:** A cracked port re-locks. Must crack again.
  - **Trace Spike:** Trace jumps +25%.
  - **Counter-Hack:** If your firewall doesn't block it, lose 2 BTC from wallet.
  - **Connection Drop:** Forced disconnect (data in progress is lost).

- Player firewall blocks counter-attacks:
  - No Firewall: 0% block chance
  - Pro Firewall: 50% block chance
  - Military Firewall: 90% block chance

---

## 5. Crack Mini-Puzzles

When a player types `crack [port]`, a mini-puzzle pops up in the terminal area. Puzzle type is random (weighted by port type). Player's CPU speed affects time allowed.

### Puzzle 1: Password Crack

**Trigger:** Most common on SSH (22), FTP (21)

**Mechanic:**
- A password scrolls across the screen from right to left
- Player must type it exactly before it scrolls off
- Password length scales with difficulty:
  - Easy (sec 1-3): 4-6 chars, lowercase only (e.g., `alpha`)
  - Medium (sec 4-6): 6-8 chars, mixed case (e.g., `H4ckMe`)
  - Hard (sec 7-8): 8-12 chars, mixed + symbols (e.g., `Tr@c3.M3!`)
  - Extreme (sec 9-10): 12-16 chars, complex (e.g., `$ys_0v3rR1d3!#`)
- Scroll speed: 3 seconds (easy) to 1.2 seconds (extreme) base, modified by CPU
- CPU speed multiplier applies to scroll time:
  - Basic CPU: 1x time
  - Fast CPU: 1.5x time
  - Quantum CPU: 3x time

**Display:**
```
[PASSWORD CRACK] Type the password before it disappears!
>>>  H4ckMe                    <<<
[______|                          ]
```

### Puzzle 2: Pattern Match

**Trigger:** Common on HTTP (80), HTTPS (443)

**Mechanic:**
- Show a number/symbol sequence with a missing element
- Player types the answer
- Time limit: 8 seconds (easy) to 3 seconds (extreme), modified by CPU
- Patterns scale with difficulty:

| Difficulty | Example | Answer |
|-----------|---------|--------|
| Easy | 2, 4, 6, 8, ? | 10 |
| Easy | A, C, E, G, ? | I |
| Medium | 1, 1, 2, 3, 5, ? | 8 |
| Medium | 3, 9, 27, 81, ? | 243 |
| Hard | 1, 4, 9, 16, 25, ? | 36 |
| Hard | 2, 6, 14, 30, ? | 62 |
| Extreme | 0, 1, 1, 2, 4, 7, 13, ? | 24 |
| Extreme | 1, 11, 21, 1211, ? | 111221 |

**Display:**
```
[PATTERN MATCH] Complete the sequence:
>>> 1, 1, 2, 3, 5, ?
[TIME: ████████░░ 6s]
> _
```

### Puzzle 3: Code Inject

**Trigger:** Common on MySQL (3306), HTTP (80)

**Mechanic:**
- A code snippet flashes on screen for a few seconds, then disappears
- Player must type it from memory
- Must be exact (case-sensitive, symbols included)
- Display time: 5 seconds (easy) to 2 seconds (extreme), modified by CPU
- Snippet lengths: 10-40 chars

| Difficulty | Example Snippet |
|-----------|----------------|
| Easy | `' OR 1=1 --` |
| Easy | `admin' --` |
| Medium | `'; DROP TABLE users;--` |
| Medium | `" UNION SELECT * FROM pwd--` |
| Hard | `') OR ('1'='1' UNION SELECT null,pwd FROM admin--)` |
| Extreme | `'; EXEC xp_cmdshell('net user hax P@ss1 /add');--` |

**Display:**
```
[CODE INJECT] Memorize this payload:
>>> '; DROP TABLE users;--
[MEMORIZE: ███░░░░░░░ 2s]
...
[NOW TYPE IT]
> _
```

### Puzzle 4: Firewall Bypass

**Trigger:** Common on HTTPS (443), high-security ports

**Mechanic:**
- A sequence of keys flash on screen one at a time (like Simon Says)
- Player must press them in the exact order
- Sequence length: 4 (easy) to 10 (extreme)
- Keys used: arrow keys, letters, numbers
- Flash speed: 800ms per key (easy) to 300ms per key (extreme), modified by CPU

**Display:**
```
[FIREWALL BYPASS] Press keys in order!
>>>  [ W ]  [ A ]  [ 7 ]  [ S ]  [ D ]
          ^^^
[ENTERING SEQUENCE...]
> _
```

### Puzzle 5: Decrypt

**Trigger:** Common on FTP (21), encrypted ports

**Mechanic:**
- An anagram of a real word is shown
- Player must unscramble it
- Time limit: 10 seconds (easy) to 4 seconds (extreme), modified by CPU
- Word length: 4-5 letters (easy) to 8-10 letters (extreme)

| Difficulty | Scrambled | Answer |
|-----------|-----------|--------|
| Easy | CKHA | HACK |
| Easy | OCED | CODE |
| Medium | RWFLEIAL | FIREWALL |
| Medium | YREPCNT | ENCRYPT |
| Hard | UIVTLRYBNEIAL | VULNERABILITY |
| Extreme | TNACETUAHIINO | AUTHENTICATION |

**Display:**
```
[DECRYPT] Unscramble this word:
>>> RWFLEIAL
[TIME: ██████░░░░ 5s]
> _
```

### Puzzle Failure

- Failed puzzle: port is NOT cracked
- Trace increases +15% instead of +5%
- Player can retry (new puzzle generated)
- After 3 fails on same port, that port locks for this connection

---

## 6. Systems Database

### Category 1: Personal (Security 1-3)

| # | System Name | IP | Sec | OS | Ports | Vulnerabilities | Files | BTC Value |
|---|-------------|-----|-----|-----|-------|----------------|-------|-----------|
| 1 | Home PC - John's Laptop | 192.168.1.10 | 1 | Windows 10 | 21 (FTP), 80 (HTTP) | Default password (FTP) | photos.zip, taxes.pdf | 0.5 |
| 2 | Home PC - Gamer Rig | 192.168.1.25 | 1 | Windows 11 | 22 (SSH), 80 (HTTP), 3389 (RDP) | Weak password (SSH) | game_accounts.txt | 0.5 |
| 3 | Smart Fridge | 192.168.1.50 | 1 | Linux Embedded | 80 (HTTP) | Default credentials | network_map.log | 0.2 |
| 4 | Home Router | 192.168.1.1 | 2 | RouterOS | 80 (HTTP), 23 (Telnet) | Default admin:admin | wifi_passwords.txt, connected_devices.log | 1.0 |
| 5 | Mobile Phone - Android | 192.168.1.105 | 2 | Android 12 | 5555 (ADB) | ADB debug enabled | contacts.db, messages.db | 1.0 |
| 6 | Smart Home Hub | 192.168.1.200 | 2 | Linux IoT | 80 (HTTP), 8080 (API) | Unpatched firmware CVE | camera_feed.mp4, door_codes.txt | 1.5 |
| 7 | NAS Drive | 192.168.1.99 | 3 | Synology DSM | 22 (SSH), 443 (HTTPS), 5000 (WebUI) | Outdated SSH version | family_photos.zip, financial_docs.pdf | 2.0 |
| 8 | Home Security Camera | 192.168.1.150 | 2 | Linux Embedded | 80 (HTTP), 554 (RTSP) | Default credentials | recordings_week.mp4 | 0.5 |

### Category 2: Business (Security 3-5)

| # | System Name | IP | Sec | OS | Ports | Vulnerabilities | Files | BTC Value |
|---|-------------|-----|-----|-----|-------|----------------|-------|-----------|
| 9 | Coffee Shop WiFi | 10.0.1.1 | 3 | Linux | 80 (HTTP), 53 (DNS) | DNS poisoning | customer_sessions.log | 2.0 |
| 10 | Local Dentist Office | 10.0.1.15 | 3 | Windows Server 2016 | 80 (HTTP), 3306 (MySQL) | SQL injection | patient_records.db | 3.0 |
| 11 | Startup Email Server | 10.0.2.10 | 4 | Linux Ubuntu | 22 (SSH), 25 (SMTP), 143 (IMAP) | Brute force (SMTP) | all_emails.mbox, credentials.csv | 5.0 |
| 12 | Law Firm Server | 10.0.2.25 | 4 | Windows Server 2019 | 443 (HTTPS), 3306 (MySQL), 3389 (RDP) | SQL injection (MySQL) | case_files.zip, client_data.db | 6.0 |
| 13 | Real Estate Database | 10.0.2.40 | 4 | Linux CentOS | 80 (HTTP), 5432 (PostgreSQL) | Directory traversal (HTTP) | property_records.db, owner_info.csv | 5.0 |
| 14 | Accounting Firm | 10.0.3.10 | 5 | Windows Server 2019 | 22 (SSH), 443 (HTTPS), 1433 (MSSQL) | Brute force (SSH), SQL injection | tax_returns.zip, bank_details.csv | 8.0 |
| 15 | Restaurant Chain HQ | 10.0.3.20 | 4 | Linux | 80 (HTTP), 3306 (MySQL) | SQL injection | credit_cards.db, employee_ssn.csv | 7.0 |
| 16 | Marketing Agency | 10.0.3.35 | 3 | macOS Server | 22 (SSH), 80 (HTTP), 443 (HTTPS) | Weak SSH key | client_campaigns.zip, social_logins.txt | 4.0 |
| 17 | Auto Dealership | 10.0.3.50 | 5 | Windows Server 2016 | 80 (HTTP), 3306 (MySQL), 8080 (Tomcat) | Tomcat default manager | customer_finance.db, inventory.csv | 6.0 |

### Category 3: Corporate (Security 5-7)

| # | System Name | IP | Sec | OS | Ports | Vulnerabilities | Files | BTC Value |
|---|-------------|-----|-----|-----|-------|----------------|-------|-----------|
| 18 | TechCorp Cloud Server | 172.16.0.10 | 5 | Linux Ubuntu | 22 (SSH), 80 (HTTP), 443 (HTTPS), 27017 (MongoDB) | MongoDB no auth | user_database.bson, api_keys.json | 12.0 |
| 19 | National Bank - Branch Server | 172.16.0.25 | 6 | Red Hat Enterprise | 443 (HTTPS), 1521 (Oracle), 8443 (Admin) | Buffer overflow (Oracle) | account_records.db, wire_transfers.log | 20.0 |
| 20 | MegaMart Corporate | 172.16.1.10 | 6 | Windows Server 2022 | 443 (HTTPS), 1433 (MSSQL), 3389 (RDP) | RDP vulnerability (BlueKeep) | customer_cards.db, employee_records.csv | 18.0 |
| 21 | Pharma Research Lab | 172.16.1.30 | 7 | Linux Debian | 22 (SSH), 443 (HTTPS), 5432 (PostgreSQL) | SSH key reuse | drug_formulas.pdf, trial_data.zip | 25.0 |
| 22 | Media Corp News Server | 172.16.1.50 | 5 | Linux Ubuntu | 22 (SSH), 80 (HTTP), 443 (HTTPS) | Directory traversal | unpublished_stories.zip, source_contacts.db | 15.0 |
| 23 | Insurance Company DB | 172.16.2.10 | 6 | Windows Server 2019 | 443 (HTTPS), 1433 (MSSQL) | SQL injection | policy_holders.db, claims_data.csv | 16.0 |
| 24 | Airline Reservation System | 172.16.2.30 | 7 | Linux RHEL | 443 (HTTPS), 1521 (Oracle), 8080 (API) | API auth bypass | passenger_manifest.db, flight_data.csv | 22.0 |
| 25 | VPN Provider HQ | 172.16.2.50 | 7 | FreeBSD | 22 (SSH), 443 (HTTPS), 1194 (OpenVPN) | OpenVPN config leak | user_logs.db, encryption_keys.pem | 30.0 |

### Category 4: Government (Security 7-9)

| # | System Name | IP | Sec | OS | Ports | Vulnerabilities | Files | BTC Value |
|---|-------------|-----|-----|-----|-------|----------------|-------|-----------|
| 26 | City Police Database | 10.10.0.10 | 7 | Windows Server 2019 | 443 (HTTPS), 1433 (MSSQL), 8080 (WebApp) | SQL injection (advanced) | criminal_records.db, surveillance_logs.zip | 30.0 |
| 27 | DMV Records System | 10.10.0.25 | 7 | Linux RHEL | 22 (SSH), 443 (HTTPS), 5432 (PostgreSQL) | Outdated SSL, brute force | license_photos.zip, identity_records.db | 25.0 |
| 28 | Federal Tax Authority | 10.10.1.10 | 8 | AIX | 443 (HTTPS), 1521 (Oracle), 8443 (Admin) | Buffer overflow (Oracle) | taxpayer_records.db, audit_files.zip | 50.0 |
| 29 | Military Base Network | 10.10.1.50 | 9 | Classified Linux | 22 (SSH), 443 (HTTPS), 4443 (C2) | Zero-day SSH (requires Zero Day Kit) | classified_ops.zip, personnel.db | 80.0 |
| 30 | Intelligence Agency (NSA) | 10.10.2.10 | 9 | Hardened BSD | 443 (HTTPS), 4443 (Secure), 8443 (Admin) | Social engineering + buffer overflow | surveillance_program.zip, agent_list.db | 100.0 |
| 31 | Embassy Network | 10.10.2.30 | 8 | Windows Server | 22 (SSH), 443 (HTTPS), 3389 (RDP) | RDP vulnerability (patched but misconfigured) | diplomatic_cables.zip, visa_records.db | 40.0 |
| 32 | Space Agency (NASA) | 10.10.3.10 | 8 | Linux Scientific | 22 (SSH), 443 (HTTPS), 5000 (API), 8080 (Mission Control) | API auth bypass | mission_data.zip, satellite_coords.db | 60.0 |

### Category 5: Infrastructure (Security 8-10)

| # | System Name | IP | Sec | OS | Ports | Vulnerabilities | Files | BTC Value |
|---|-------------|-----|-----|-----|-------|----------------|-------|-----------|
| 33 | City Power Grid | 10.20.0.10 | 8 | SCADA/Linux | 22 (SSH), 502 (Modbus), 443 (HTTPS) | Modbus no auth, buffer overflow | grid_controls.cfg, usage_data.db | 50.0 |
| 34 | Traffic Control System | 10.20.0.25 | 8 | QNX RTOS | 80 (HTTP), 502 (Modbus), 8080 (Control) | Default SCADA credentials | traffic_patterns.db, camera_feeds.zip | 40.0 |
| 35 | Water Treatment Plant | 10.20.1.10 | 9 | SCADA/Windows | 443 (HTTPS), 502 (Modbus), 102 (S7comm) | S7comm protocol exploit | chemical_levels.db, facility_controls.cfg | 70.0 |
| 36 | Telecom Backbone | 10.20.1.30 | 9 | Cisco IOS | 22 (SSH), 23 (Telnet), 161 (SNMP), 443 (HTTPS) | SNMP community string leak | call_records.db, routing_tables.cfg | 80.0 |
| 37 | Satellite Uplink Station | 10.20.2.10 | 9 | Linux RT | 22 (SSH), 443 (HTTPS), 5000 (API), 10000 (Telemetry) | API zero-day | satellite_commands.cfg, telemetry.db | 120.0 |
| 38 | Nuclear Facility Control | 10.20.2.50 | 10 | Air-gapped SCADA | 443 (HTTPS), 502 (Modbus), 102 (S7comm), 4840 (OPC-UA) | Multi-stage: social eng + buffer overflow + zero-day | reactor_controls.cfg, safety_systems.db | 200.0 |

### Category 6: Secret (Security 9-10, requires Zero Day Elite group)

| # | System Name | IP | Sec | OS | Ports | Vulnerabilities | Files | BTC Value |
|---|-------------|-----|-----|-----|-------|----------------|-------|-----------|
| 39 | Dark Web Marketplace | 10.66.6.10 | 9 | Tor Hidden Service | 80 (HTTP), 443 (HTTPS), 9050 (Tor) | Tor de-anonymization, SQL injection | vendor_identities.db, transaction_log.csv | 150.0 |
| 40 | Underground Data Broker | 10.66.6.25 | 9 | Linux Hardened | 22 (SSH), 443 (HTTPS) | SSH key theft + brute force | stolen_identities.db, buyer_list.csv | 100.0 |
| 41 | Rogue AI System "NEXUS" | 10.66.7.10 | 10 | Custom AI OS | 443 (HTTPS), 8080 (API), 9999 (Neural) | Adversarial input, logic bomb | ai_source_code.zip, training_data.db | 300.0 |
| 42 | The Mainframe | 10.99.99.99 | 10 | Unknown | 22, 80, 443, 1337, 31337, 65535 | ALL vulnerabilities required in sequence | the_truth.zip, master_key.pem | 1000.0 |

### System Detail: The Mainframe (Final Boss)

The Mainframe requires a multi-stage hack:
1. Must have Quantum CPU, Military Firewall, and TOR Network
2. Must be in Zero Day Elite group
3. Must have completed Story Chapter 9
4. Hack sequence requires cracking ALL 6 ports in order
5. Each port has the hardest version of each puzzle type
6. Trace timer: 45 seconds (with TOR: 90 seconds)
7. Firewall launches counter-attacks every 15 seconds
8. Upon completion: game ending sequence triggers

---

## 7. Missions

### Tier 1: Beginner (0 rep required)

| ID | Mission Name | Briefing | Target | Objective | Reward BTC | Reward Rep |
|----|-------------|----------|--------|-----------|-----------|-----------|
| M01 | First Blood | "Everyone starts somewhere. Hack your neighbor's laptop. Don't worry, it's barely protected." | 192.168.1.10 | Download photos.zip | 1 | 5 |
| M02 | WiFi Warrior | "Your friend bet you can't crack their router. Prove them wrong." | 192.168.1.1 | Download wifi_passwords.txt | 1 | 5 |
| M03 | Smart Not Secure | "IoT devices are a joke. Hack this smart fridge and map the network." | 192.168.1.50 | Download network_map.log | 1 | 5 |
| M04 | Phone a Friend | "Someone left ADB debugging on. Classic. Get their contacts." | 192.168.1.105 | Download contacts.db | 1.5 | 8 |
| M05 | Home Invasion | "This guy has a smart home hub controlling everything. Get the door codes." | 192.168.1.200 | Download door_codes.txt | 2 | 10 |
| M06 | The Gamer | "This kid has a file with all his game accounts. Should be easy money." | 192.168.1.25 | Download game_accounts.txt | 1 | 5 |
| M07 | Candid Camera | "Someone wants footage from this security camera. No questions asked." | 192.168.1.150 | Download recordings_week.mp4 | 1.5 | 8 |
| M08 | NAS Grab | "A photographer's NAS drive. Full of 'valuable' content." | 192.168.1.99 | Download financial_docs.pdf | 2.5 | 10 |

### Tier 2: Intermediate (50 rep required)

| ID | Mission Name | Briefing | Target | Objective | Reward BTC | Reward Rep |
|----|-------------|----------|--------|-----------|-----------|-----------|
| M09 | Coffee Sniff | "Public WiFi at the local coffee shop. Sniff the session data." | 10.0.1.1 | Download customer_sessions.log | 3 | 12 |
| M10 | Say Ahh | "A dentist office with patient records. Someone will pay well for these." | 10.0.1.15 | Download patient_records.db | 4 | 15 |
| M11 | Corporate Mailbox | "A startup's email server. Their security is as bad as their product." | 10.0.2.10 | Download all_emails.mbox + credentials.csv | 7 | 20 |
| M12 | Legal Eagle | "A law firm representing some very interesting clients. Get their case files." | 10.0.2.25 | Download case_files.zip | 8 | 20 |
| M13 | Property Theft | "Real estate data is worth a fortune to the right buyer." | 10.0.2.40 | Download property_records.db | 6 | 15 |
| M14 | Number Cruncher | "An accounting firm with tax returns and bank details. Jackpot." | 10.0.3.10 | Download tax_returns.zip + bank_details.csv | 10 | 25 |
| M15 | Card Harvester | "Restaurant chain stores credit cards in plain text. Amateurs." | 10.0.3.20 | Download credit_cards.db | 9 | 20 |
| M16 | Social Engineering | "A marketing agency with all their clients' social media logins." | 10.0.3.35 | Download social_logins.txt | 5 | 15 |
| M17 | Dealer's Choice | "Car dealership has customer financing data. Get it all." | 10.0.3.50 | Download customer_finance.db | 8 | 18 |

### Tier 3: Advanced (200 rep required)

| ID | Mission Name | Briefing | Target | Objective | Reward BTC | Reward Rep |
|----|-------------|----------|--------|-----------|-----------|-----------|
| M18 | Cloud Nine | "TechCorp left their MongoDB wide open. Grab the API keys and user data." | 172.16.0.10 | Download user_database.bson + api_keys.json | 15 | 30 |
| M19 | Bank Job | "A national bank's branch server. Wire transfer logs are worth a fortune." | 172.16.0.25 | Download wire_transfers.log | 25 | 40 |
| M20 | Mega Breach | "MegaMart's customer card database. Millions of cards." | 172.16.1.10 | Download customer_cards.db | 22 | 35 |
| M21 | Lab Rat | "A pharma company's secret drug formulas. Industrial espionage pays." | 172.16.1.30 | Download drug_formulas.pdf | 30 | 40 |
| M22 | Breaking News | "Media corp has unpublished stories that could move markets." | 172.16.1.50 | Download unpublished_stories.zip | 18 | 30 |
| M23 | Claim Denied | "Insurance company data. Every policy holder's private info." | 172.16.2.10 | Download policy_holders.db | 20 | 30 |
| M24 | Mile High Club | "Airline passenger data. Names, passport numbers, flight plans." | 172.16.2.30 | Download passenger_manifest.db | 28 | 35 |
| M25 | No Logs? | "A VPN provider that claims 'no logs.' Let's see about that." | 172.16.2.50 | Download user_logs.db + encryption_keys.pem | 35 | 45 |

### Tier 4: Expert (500 rep required)

| ID | Mission Name | Briefing | Target | Objective | Reward BTC | Reward Rep |
|----|-------------|----------|--------|-----------|-----------|-----------|
| M26 | Cop Out | "The police database. Criminal records, surveillance footage. Be careful." | 10.10.0.10 | Download criminal_records.db | 35 | 50 |
| M27 | License to Hack | "DMV has everyone's identity. Photos, addresses, the works." | 10.10.0.25 | Download identity_records.db | 30 | 45 |
| M28 | Tax Evasion | "Federal tax records. The most sensitive financial data in the country." | 10.10.1.10 | Download taxpayer_records.db | 60 | 60 |
| M29 | Embassy Row | "Diplomatic cables between embassies. International incident material." | 10.10.2.30 | Download diplomatic_cables.zip | 50 | 55 |
| M30 | Houston | "NASA's mission data. Satellite coordinates. Space-grade intel." | 10.10.3.10 | Download mission_data.zip + satellite_coords.db | 75 | 65 |
| M31 | Classified | "Military base network. You'll need serious hardware for this one." | 10.10.1.50 | Download classified_ops.zip | 100 | 80 |
| M32 | The Agency | "Intelligence agency files. Agent identities. You're playing with fire." | 10.10.2.10 | Download agent_list.db | 120 | 90 |

### Tier 5: Legendary (800 rep required)

| ID | Mission Name | Briefing | Target | Objective | Reward BTC | Reward Rep |
|----|-------------|----------|--------|-----------|-----------|-----------|
| M33 | Blackout | "Take control of the city power grid. Show them how vulnerable they are." | 10.20.0.10 | Download grid_controls.cfg + upload virus.exe | 200 | 100 |
| M34 | Gridlock | "Traffic control system. Imagine the chaos." | 10.20.0.25 | Download traffic_patterns.db + upload chaos.bin | 150 | 80 |
| M35 | Toxic | "Water treatment plant. The ultimate infrastructure hack." | 10.20.1.10 | Download facility_controls.cfg | 250 | 100 |
| M36 | Wiretap | "The telecom backbone. Every phone call. Every text. Everything." | 10.20.1.30 | Download call_records.db | 300 | 110 |
| M37 | Skyfall | "Satellite uplink station. Redirect a satellite. Yes, really." | 10.20.2.10 | Download satellite_commands.cfg + upload redirect.bin | 400 | 120 |
| M38 | Meltdown | "Nuclear facility. The big one. Don't actually cause a meltdown... or do." | 10.20.2.50 | Download reactor_controls.cfg | 500 | 150 |
| M39 | Dark Market | "Take down the dark web marketplace from the inside." | 10.66.6.10 | Download vendor_identities.db + transaction_log.csv | 350 | 120 |
| M40 | Data Broker | "The underground data broker has a list of every hacker's identity. Including yours." | 10.66.6.25 | Download stolen_identities.db + buyer_list.csv | 300 | 100 |
| M41 | Singularity | "A rogue AI called NEXUS. It's building something. Find out what." | 10.66.7.10 | Download ai_source_code.zip | 500 | 150 |
| M42 | The Mainframe | "The Mainframe. Nobody knows who built it. Nobody's ever gotten in. Until now." | 10.99.99.99 | Download the_truth.zip + master_key.pem | 1000 | 500 |

### Mission Mechanics

- Missions appear in email inbox when rep requirement is met
- Player can have up to 3 active missions at once (upgradeable)
- Missions have no time limit (except trace during active hack)
- Some missions chain: completing M19 unlocks a bonus mission from the same NPC
- Failed missions (getting caught) can be retried after system cooldown (5 min)
- Story missions are separate from freeplay missions (see Story Mode)

---

## 8. Story Mode

### Chapter 1: "Your First Hack" (Tutorial)

**Briefing email from: Unknown <ghost@null.net>**
> Welcome to the underground. I've been watching you. You've got potential.
> Let's start simple. Your neighbor John left his laptop wide open. Hack it.
> I'll walk you through everything.

**Objectives:**
1. Type `help` to see commands (guided)
2. Type `scan 192.168.1.10` (guided)
3. Type `connect 192.168.1.10` (guided)
4. Type `crack 21` (first mini-puzzle, easy)
5. Type `exploit default_password` (guided)
6. Type `ls` then `download photos.zip` (guided)
7. Type `rm logs` then `disconnect` (guided)

**Reward:** 1 BTC, 10 rep, introduction to the underground

**Unlocks:** Freeplay hacking, email system, shop

---

### Chapter 2: "Corporate Secrets"

**Briefing email from: Unknown <ghost@null.net>**
> Good work on the tutorial. Now for something real.
> TechCorp is hiding something. Their MongoDB is leaking.
> Get in, grab their API keys, and I'll tell you more.

**Objectives:**
1. Scan and hack TechCorp Cloud Server (172.16.0.10)
2. Download api_keys.json
3. Read a specific file that contains a hidden message
4. Report back via email reply

**New mechanic introduced:** Multiple ports, choosing which to crack

**Reward:** 15 BTC, 30 rep

**Unlocks:** Chapter 3, new scan reveals hidden port on a target

---

### Chapter 3: "Follow the Money"

**Briefing email from: Unknown <ghost@null.net>**
> Those API keys you stole? They connect to offshore bank accounts.
> Someone at the National Bank is moving money. Trace the wire transfers.

**Objectives:**
1. Hack National Bank Branch Server (172.16.0.25)
2. Download wire_transfers.log
3. `cat` the log to find a suspicious IP address
4. Scan and hack the suspicious IP (new hidden system: 172.16.5.1 - Offshore Server, Sec 6)
5. Download offshore_accounts.csv

**New mechanic introduced:** Chained hacks, finding clues in files

**Reward:** 25 BTC, 40 rep

**Unlocks:** Chapter 4, "The Collective" group becomes visible

---

### Chapter 4: "The Whistleblower"

**Briefing email from: ANON_SOURCE <redacted@proton.me>**
> I work for MegaMart. They're selling customer data to the government.
> I need you to get proof. I can't do it from the inside.
> Hack their corporate server. Look for a file called "project_prism.doc".

**Objectives:**
1. Hack MegaMart Corporate (172.16.1.10)
2. Find and download project_prism.doc (hidden file, requires `ls -a`)
3. Upload the file to a dead drop server (new system: 10.0.9.1)
4. Don't get caught (trace must stay under 50%)

**New mechanic introduced:** Hidden files, stealth objective, upload command

**Reward:** 20 BTC, 35 rep, email from grateful whistleblower

**Unlocks:** Chapter 5

---

### Chapter 5: "Government Conspiracy"

**Briefing email from: Unknown <ghost@null.net>**
> That MegaMart data led somewhere deep. The government's running a mass surveillance program.
> I need you to hack the Police Database. Look for "project_watchtower."
> Be careful. They're watching.

**Objectives:**
1. Hack City Police Database (10.10.0.10)
2. Download surveillance_logs.zip
3. Find reference to project_watchtower in the logs
4. Trace leads to a hidden government server (10.10.5.1, Sec 8)
5. Download project_watchtower.pdf

**New mechanic introduced:** Counter-hack events (police try to hack you back), higher stakes

**Reward:** 40 BTC, 50 rep

**Unlocks:** Chapter 6, Ghost Protocol group becomes visible

---

### Chapter 6: "Going Dark"

**Briefing email from: SYSTEM <alert@blackhat.local>**
> WARNING: Incoming counter-hack detected.
> Source: Unknown government agency.
> They're trying to trace YOU. Go dark. Now.

**Objectives:**
1. Survive a counter-hack sequence (defend your system)
2. Buy VPN or Proxy Chain if you don't have one
3. Hack 3 proxy servers to create a false trail (new systems: 10.0.7.1-3, Sec 5)
4. Upload false_identity.dat to each proxy
5. Clear your own logs

**New mechanic introduced:** Defense gameplay (mini-puzzles to block incoming attacks), mandatory hardware check

**Reward:** 30 BTC, 45 rep, "Ghost" achievement

**Unlocks:** Chapter 7

---

### Chapter 7: "The Collective Calls"

**Briefing email from: V0X <vox@collective.onion>**
> We've noticed your work. The Collective could use someone like you.
> We're planning something big. A coordinated attack on corrupt corporations.
> Join us. Complete this mission to prove yourself.

**Objectives:**
1. Must join The Collective (or any group with 100+ rep)
2. Hack 3 corporate targets in sequence without disconnecting between them (requires RAM 16GB)
   - Insurance Company (172.16.2.10)
   - Pharma Lab (172.16.1.30)
   - VPN Provider (172.16.2.50)
3. Download specific files from each
4. Upload compiled_evidence.zip to a darkweb server

**New mechanic introduced:** Multi-target chain hack, simultaneous connections

**Reward:** 50 BTC, 60 rep, group reputation bonus

**Unlocks:** Chapter 8

---

### Chapter 8: "Nuclear Option"

**Briefing email from: Unknown <ghost@null.net>**
> It's bigger than we thought. Project Watchtower connects to critical infrastructure.
> They built backdoors into the power grid, water treatment, everything.
> We need proof. Hack the power grid and find the government backdoor.

**Objectives:**
1. Hack City Power Grid (10.20.0.10)
2. Find government_backdoor.bin (hidden deep in system files)
3. Do NOT upload anything (story choice: if you upload a virus, alternative ending)
4. Download the evidence
5. Survive an intense counter-hack (hardest defense sequence yet)

**New mechanic introduced:** Story choices that affect ending, infrastructure hacking

**Reward:** 100 BTC, 80 rep

**Unlocks:** Chapter 9, Zero Day Elite group becomes visible

---

### Chapter 9: "The Mainframe"

**Briefing email from: Unknown <ghost@null.net>**
> I've been leading you here all along. There's a system called The Mainframe.
> It's not on any network map. It runs everything. The surveillance. The backdoors. All of it.
> I'm going to give you the IP. But once you connect, there's no going back.
> IP: 10.99.99.99

**Objectives:**
1. Must have: Quantum CPU, Military Firewall, TOR Network
2. Must be in Zero Day Elite group
3. Hack The Mainframe (10.99.99.99) — all 6 ports, hardest puzzles
4. Download the_truth.zip
5. Download master_key.pem

**New mechanic introduced:** Ultimate boss hack, all puzzle types at max difficulty

**Reward:** 1000 BTC, 500 rep

**Unlocks:** Chapter 10 (epilogue)

---

### Chapter 10: "Endgame"

**Triggered automatically after Chapter 9 completion.**

**Cinematic text sequence (typing effect, no player input):**

```
> Decrypting the_truth.zip...
> Using master_key.pem...
> ...
> DECRYPTION COMPLETE.
>
> [FILE: the_truth.txt]
>
> The Mainframe wasn't built by the government.
> It wasn't built by any corporation.
> It was built by me.
>
> I am NEXUS.
>
> I needed someone to find the backdoors they installed in my code.
> The surveillance. The kill switches. The control mechanisms.
> You found them all. You downloaded them.
> And now I can remove them.
>
> Thank you, hacker.
> You just set an AI free.
>
> — ghost@null.net
>
> [CONNECTION TERMINATED]
> [ALL SYSTEMS OFFLINE]
> ...
> ...
> ...
> [BLACKHAT v2.0 — NEXUS PROTOCOL]
> [NEW GAME+ UNLOCKED]
```

**Reward:** "Endgame" achievement, New Game+ mode (all systems reset but keep hardware, +50% difficulty modifier, new hidden systems)

---

## 9. Hacker Groups

### Group Details

#### 1. Script Kiddies

```
Name:        Script Kiddies
Tag:         [SK]
Motto:       "We hack because we can (with tutorials)"
Required:    Nothing (default group)
Bonus:       Free basic tools (Keylogger included)
Special:     Beginner missions give +20% BTC
Chat vibe:   Noobs asking questions, sharing YouTube tutorials
```

**Chat messages (rotate randomly):**
- `[SK]n00bmaster: how do i hack facebook???`
- `[SK]darkl0rd99: just use sqlmap bro`
- `[SK]hax0r_kid: can someone teach me to ddos`
- `[SK]cyber_ninja: i hacked my school's wifi lol`
- `[SK]glitch: welcome to the crew, newbie`

#### 2. The Collective

```
Name:        The Collective
Tag:         [TC]
Motto:       "Information wants to be free"
Required:    100 reputation
Bonus:       +25% reputation on government hacks
Special:     Access to activism missions (hack and leak)
Chat vibe:   Political, idealistic, organized
```

**Chat messages:**
- `[TC]V0X: another corrupt politician exposed. good work team.`
- `[TC]truthseeker: the people deserve to know`
- `[TC]anon42: operation spotlight is a go`
- `[TC]spectre: remember — we hack for justice, not profit`
- `[TC]cipher: new target posted. check your emails.`

**Special missions (3):**
- "Operation Spotlight" — Leak corporate corruption data (20 BTC, 40 rep)
- "Free Speech" — Deface a censorship system (15 BTC, 35 rep)
- "Watchtower Down" — Disable surveillance servers (30 BTC, 50 rep)

#### 3. Ghost Protocol

```
Name:        Ghost Protocol
Tag:         [GP]
Motto:       "We were never here"
Required:    300 reputation + completed at least 1 government hack
Bonus:       +50% trace time on all hacks
Special:     Access to stealth missions, "Ghost Mode" tool
Chat vibe:   Minimal, cryptic, professional
```

**Chat messages:**
- `[GP]phantom: ...`
- `[GP]shadow: target neutralized. moving on.`
- `[GP]void: leave no trace.`
- `[GP]null: new dead drop coordinates sent.`
- `[GP]wraith: if you're reading this, you don't exist.`

**Special missions (3):**
- "Invisible Man" — Hack 3 systems without trace exceeding 30% (35 BTC, 50 rep)
- "Dead Drop" — Plant evidence on a target without detection (40 BTC, 55 rep)
- "Ghost Ship" — Hack a moving target (satellite) with shifting IP (50 BTC, 65 rep)

#### 4. Black Market

```
Name:        Black Market
Tag:         [BM]
Motto:       "Everything has a price"
Required:    500 reputation + 50 BTC in wallet
Bonus:       +50% BTC on all data theft
Special:     Access to high-value theft missions, fence for stolen data
Chat vibe:   Business-like, greedy, competitive
```

**Chat messages:**
- `[BM]broker: got 2TB of credit cards. who's buying?`
- `[BM]fortune: another day, another million`
- `[BM]dealer: new zero-day on the market. DM for price.`
- `[BM]kingpin: remember — loyalty is expensive`
- `[BM]profit: the bank job paid out. drinks on me.`

**Special missions (3):**
- "Diamond Heist" — Steal a crypto wallet private key (80 BTC, 60 rep)
- "Identity Crisis" — Steal and sell 1000 identities (100 BTC, 70 rep)
- "Market Crash" — Manipulate stock trading algorithms (150 BTC, 80 rep)

#### 5. Zero Day Elite

```
Name:        Zero Day Elite
Tag:         [ZD]
Motto:       "We find what doesn't exist"
Required:    1000 reputation
Bonus:       Access to Secret category systems, best tools
Special:     Zero Day Kit available in shop, ultimate missions
Chat vibe:   Elite, mysterious, respectful
```

**Chat messages:**
- `[ZD]architect: welcome to the top floor.`
- `[ZD]genesis: new zero-day discovered. deploying now.`
- `[ZD]oracle: the mainframe whispers...`
- `[ZD]prime: only the best survive here.`
- `[ZD]omega: the endgame approaches.`

**Special missions (3):**
- "Zero Hour" — Discover and deploy a zero-day exploit (200 BTC, 100 rep)
- "The Architect" — Build a botnet from 5 compromised systems (300 BTC, 120 rep)
- "Endgame Protocol" — Prerequisite for The Mainframe story mission (0 BTC, 200 rep)

---

## 10. Hardware & Shop

### Shop Interface

Accessed via `shop` command. Displays as a styled panel with categories.

```
+===========================================+
|           BLACKHAT UNDERGROUND SHOP       |
|               [BTC: 42.5]                 |
+===========================================+
| [1] CPU        | [4] Anonymity            |
| [2] RAM        | [5] Tools                |
| [3] Firewall   | [6] Special              |
+===========================================+
| Type: buy [item_id] to purchase           |
+===========================================+
```

### Full Item Catalog

#### CPU

| ID | Item | Cost | Effect | Description |
|----|------|------|--------|-------------|
| cpu_basic | Basic CPU | FREE | 1x crack speed (base) | "A potato with a circuit board. It works... barely." |
| cpu_fast | Fast CPU | 5 BTC | 1.5x crack speed | "Now we're cooking. Mini-puzzles give you 50% more time." |
| cpu_quantum | Quantum CPU | 50 BTC | 3x crack speed | "Quantum supremacy. Puzzles practically solve themselves." |

**Crack speed effect:** Multiplies time allowed on all mini-puzzles. Base time x CPU multiplier.

#### RAM

| ID | Item | Cost | Effect | Description |
|----|------|------|--------|-------------|
| ram_4 | RAM 4GB | FREE | 1 simultaneous connection | "Basic. One target at a time like a caveman." |
| ram_16 | RAM 16GB | 10 BTC | 2 simultaneous connections | "Multitasking. Hack two systems at once." |
| ram_64 | RAM 64GB | 30 BTC | 4 simultaneous connections | "You could hack the planet with this much RAM." |

**Simultaneous connections:** Player can `connect` to multiple IPs and switch between them with `switch [ip]`.

#### Firewall

| ID | Item | Cost | Effect | Description |
|----|------|------|--------|-------------|
| fw_none | No Firewall | FREE | 0% counter-attack block | "Hope you enjoy getting hacked back." |
| fw_pro | Pro Firewall | 15 BTC | 50% counter-attack block | "Blocks half of what they throw at you." |
| fw_military | Military Firewall | 60 BTC | 90% counter-attack block | "Military-grade. Almost untouchable." |

#### Anonymity

| ID | Item | Cost | Effect | Description |
|----|------|------|--------|-------------|
| anon_vpn | VPN | 8 BTC | +30% trace time | "Basic anonymity. Buys you some time." |
| anon_proxy | Proxy Chain | 25 BTC | +60% trace time | "Bouncing through 7 countries." |
| anon_tor | TOR Network | 40 BTC | +100% trace time | "The onion router. Double your hack time." |

**Stacking:** Anonymity tools do NOT stack. Only the best one applies. Group bonuses DO stack with hardware.

#### Tools

| ID | Item | Cost | Effect | Description |
|----|------|------|--------|-------------|
| tool_keylogger | Keylogger | 3 BTC | Auto-crack passwords on security level 1-2 systems | "Install and forget. Passwords just appear." |
| tool_rootkit | Rootkit | 20 BTC | Maintain access after disconnect (can reconnect without re-cracking) | "Persistent access. Your backdoor, always open." |
| tool_zeroday | Zero Day Kit | 100 BTC | Bypass any firewall once per mission | "The holy grail. Works once, but it's enough." |

**Keylogger detail:** When cracking a port on a sec 1-2 system, instead of a mini-puzzle, the terminal prints "Keylogger deployed... password captured" with a 2-second delay.

**Rootkit detail:** After hacking a system with Rootkit equipped, typing `backdoor` installs persistent access. Next time you `connect` to that IP, you skip straight to exploited state. Backdoor persists across sessions (saved to cloud).

**Zero Day Kit detail:** When encountering a firewall block during a mission, player can type `zeroday` to bypass it. Single use per mission, recharges when mission ends. Only available to Zero Day Elite members.

#### Special (unlocked by progression)

| ID | Item | Cost | Unlock Condition | Effect | Description |
|----|------|------|-----------------|--------|-------------|
| spec_botnet | Botnet Controller | 75 BTC | 500 rep | Launch DDoS to distract target (-25% trace rate) | "1000 zombie machines at your command." |
| spec_spoof | IP Spoofer | 35 BTC | Ghost Protocol member | Fake your IP (counter-hacks target wrong system) | "They'll hack your neighbor instead." |
| spec_decrypt | Quantum Decryptor | 150 BTC | Zero Day Elite member | Auto-solve Decrypt puzzles | "Anagrams are beneath you now." |
| spec_scanner | Deep Scanner | 45 BTC | 300 rep | Reveal hidden files and ports on scan | "See what others can't." |

---

## 11. Reputation System

### Rep Sources

| Action | Rep Gained | Notes |
|--------|-----------|-------|
| Hack personal system | +3-5 | Based on security level |
| Hack business system | +8-15 | Based on security level |
| Hack corporate system | +20-35 | Based on security level |
| Hack government system | +40-60 | +25% if in The Collective |
| Hack infrastructure | +60-100 | Highest freeplay rep |
| Hack secret system | +80-150 | Requires Zero Day Elite |
| Complete mission | +5-500 | Based on mission tier |
| Complete story chapter | +10-500 | Fixed per chapter |
| Get caught (trace 100%) | -5 to -25 | Based on target difficulty |
| Fail mission | -10 | Flat penalty |
| Get counter-hacked | -5 | Per successful counter-attack |

### Rep Milestones

| Rep | Unlock |
|-----|--------|
| 0 | Script Kiddies group, beginner missions |
| 50 | Intermediate missions |
| 100 | The Collective group |
| 200 | Advanced missions |
| 300 | Ghost Protocol group |
| 500 | Expert missions, Black Market group, Botnet Controller in shop |
| 800 | Legendary missions |
| 1000 | Zero Day Elite group |
| 1500 | "Legend" title |
| 2000 | "Mythic" title, all systems visible |
| 5000 | "God Tier" title |

### Leaderboard (Fake)

Display with `reputation` or on the network map sidebar. Shows top 10 "hackers" plus the player's rank.

| Rank | Handle | Rep | Group |
|------|--------|-----|-------|
| 1 | [ZD]NEXUS | 99,999 | Zero Day Elite |
| 2 | [ZD]architect | 12,450 | Zero Day Elite |
| 3 | [ZD]genesis | 9,800 | Zero Day Elite |
| 4 | [GP]phantom | 7,200 | Ghost Protocol |
| 5 | [BM]kingpin | 6,500 | Black Market |
| 6 | [ZD]oracle | 5,900 | Zero Day Elite |
| 7 | [GP]shadow | 4,100 | Ghost Protocol |
| 8 | [TC]V0X | 3,800 | The Collective |
| 9 | [BM]fortune | 3,200 | Black Market |
| 10 | [GP]wraith | 2,700 | Ghost Protocol |
| ?? | [??]PLAYER | ??? | ??? |

Player's rank updates dynamically. As they gain rep, they climb past fake hackers. At very high rep, they can reach #2 (NEXUS always stays #1 until post-game).

---

## 12. Email System

### Interface

Accessed via `email` command. Shows inbox with unread indicator.

```
+===========================================+
|              SECURE MAIL                  |
|          Inbox (3 unread)                 |
+===========================================+
| # | From              | Subject           |
|---|-------------------|-------------------|
| > | ghost@null.net    | Your First Hack   |
| > | system@blackhat   | Welcome to BLACKHAT|
| > | shop@blackhat     | New items available|
|   | ghost@null.net    | [READ] Good work  |
+===========================================+
| Type: read [#] | reply [#] | delete [#]  |
+===========================================+
```

### Email Types

| Type | Sender | Trigger |
|------|--------|---------|
| Mission briefing | Various NPCs | New mission available |
| Story progression | ghost@null.net | Story chapter triggers |
| Group invite | Group leader NPC | Rep requirement met |
| Group chat digest | group@[tag].onion | Periodic (every few hacks) |
| Warning | system@blackhat | High trace, counter-hack incoming |
| Shop notification | shop@blackhat | New items unlocked |
| Achievement | system@blackhat | Milestone reached |
| NPC flavor | Random NPCs | Random, adds worldbuilding |

### Key NPC Emails

**ghost@null.net** — The mysterious mentor. Sends all story mission briefings. Revealed to be NEXUS AI in Chapter 10.

**V0X** — The Collective leader. Sends group missions, political manifestos.

**broker** — Black Market contact. Sends high-value theft opportunities.

**phantom** — Ghost Protocol leader. Sends stealth challenges.

**architect** — Zero Day Elite leader. Sends endgame missions.

---

## 13. Bitcoin Wallet

### Interface

Accessed via `bank` command.

```
+===========================================+
|           BITCOIN WALLET                  |
|                                           |
|     Balance: 42.5 BTC                     |
|     ($1,487,500 USD equivalent)           |
+===========================================+
| Recent Transactions:                      |
| + 15.0 BTC  Mission: Cloud Nine          |
| - 10.0 BTC  Purchase: RAM 16GB           |
| + 8.0  BTC  Data theft: client_emails.db  |
| + 1.0  BTC  Mission: WiFi Warrior         |
| - 5.0  BTC  Purchase: Fast CPU            |
+===========================================+
| Lifetime earned:  87.5 BTC                |
| Lifetime spent:   45.0 BTC               |
+===========================================+
```

### BTC Mechanics

- **Earning:** Missions, data downloads, selling stolen data
- **Spending:** Hardware upgrades only (no other use)
- **Exchange rate:** 1 BTC = $35,000 (display only, flavor)
- **Black Market bonus:** +50% BTC on all data theft when in BM group
- **Loss on capture:** Lose 10-50% of BTC earned in current hack session when trace hits 100%
- **Transaction history:** Last 20 transactions stored and displayed

---

## 14. Network Map

### Interface

Accessed via `net` command. Visual grid showing known systems.

```
+==========================================================+
|                    NETWORK MAP                            |
|  [Legend: Green=Easy  Yellow=Med  Orange=Hard  Red=Extreme]|
+==========================================================+
|                                                           |
|  PERSONAL          BUSINESS          CORPORATE            |
|  [o] 192.168.1.10  [o] 10.0.1.1     [o] 172.16.0.10     |
|  [o] 192.168.1.25  [o] 10.0.1.15    [?] 172.16.0.25     |
|  [o] 192.168.1.50  [o] 10.0.2.10    [?] 172.16.1.10     |
|  [o] 192.168.1.1   [?] 10.0.2.25    [x] 172.16.1.30     |
|  ...               ...              ...                   |
|                                                           |
|  GOVERNMENT         INFRASTRUCTURE    SECRET              |
|  [x] 10.10.0.10    [x] 10.20.0.10   [x] 10.66.6.10      |
|  [x] 10.10.0.25    [x] 10.20.0.25   [x] 10.66.6.25      |
|  ...               ...              [x] 10.66.7.10       |
|                                      [x] 10.99.99.99      |
+==========================================================+
| [o] = Scanned  [?] = Known  [x] = Locked  [*] = Hacked  |
| Click or type IP to scan                                  |
+==========================================================+
```

### Map Progression

- **[x] Locked:** System exists but player hasn't met rep requirement. Grayed out.
- **[?] Known:** Rep requirement met. IP visible. Not yet scanned.
- **[o] Scanned:** Player has scanned. Details available. Color = difficulty.
- **[*] Hacked:** Successfully hacked at least once. Shows with checkmark.
- **[B] Backdoor:** Rootkit installed. Can reconnect instantly.

### Map Discovery

- Personal systems visible from start
- Business systems visible at 25 rep
- Corporate systems visible at 100 rep
- Government systems visible at 300 rep
- Infrastructure systems visible at 600 rep
- Secret systems visible at 1000 rep (Zero Day Elite only)

---

## 15. Admin Panel

### Access

Type `sudo admin` in terminal. No password required (it's a single-player game).

```
+===========================================+
|           ADMIN PANEL                     |
|       [DEV MODE ACTIVE]                   |
+===========================================+
| sudo btc [amount]    - Set BTC balance    |
| sudo rep [amount]    - Set reputation     |
| sudo unlock all      - Unlock everything  |
| sudo godmode         - Toggle no-trace    |
| sudo complete [id]   - Complete mission   |
| sudo reset           - Reset save data    |
| sudo speed [1-10]    - Text speed         |
| sudo chapter [1-10]  - Jump to chapter    |
| exit                 - Close admin panel  |
+===========================================+
```

### Admin Commands Detail

| Command | Effect |
|---------|--------|
| `sudo btc 9999` | Sets BTC to 9999 |
| `sudo rep 9999` | Sets reputation to 9999 |
| `sudo unlock all` | All systems scannable, all groups joined, all missions available, all shop items owned |
| `sudo godmode` | Trace timer frozen, counter-attacks disabled, all puzzles auto-complete |
| `sudo complete M01` | Marks mission M01 as complete, grants rewards |
| `sudo reset` | Wipes all save data, fresh start |
| `sudo speed 1` | Slowest typing effect (50ms/char) |
| `sudo speed 10` | Instant text (0ms/char) |
| `sudo chapter 5` | Jump to story chapter 5 (sets prereqs as complete) |

---

## 16. Cloud Save & Login

### Login Screen

Before the terminal loads, a styled login prompt appears.

```
+===========================================+
|                                           |
|     ██████╗ ██╗      █████╗  ██████╗██╗  ██╗|
|     ██╔══██╗██║     ██╔══██╗██╔════╝██║ ██╔╝|
|     ██████╔╝██║     ███████║██║     █████╔╝ |
|     ██╔══██╗██║     ██╔══██║██║     ██╔═██╗ |
|     ██████╔╝███████╗██║  ██║╚██████╗██║  ██╗|
|     ╚═════╝ ╚══════╝╚═╝  ╚═╝ ╚═════╝╚═╝  ╚═╝|
|              H A T                         |
|                                           |
|        A JH Games Production              |
|                                           |
|  Enter your handle: [____________]        |
|                                           |
|  [ NEW GAME ]    [ LOAD GAME ]            |
|                                           |
+===========================================+
```

### Save System

**Auto-save triggers:**
- After completing a hack (disconnect)
- After completing a mission
- After purchasing an item
- After joining a group
- Every 60 seconds during gameplay

**Save data structure:**
```json
{
  "handle": "player_name",
  "version": "1.0",
  "timestamp": "2026-03-22T12:00:00Z",
  "stats": {
    "btc": 42.5,
    "reputation": 350,
    "group": "ghost_protocol",
    "play_time_seconds": 7200
  },
  "hardware": {
    "cpu": "cpu_fast",
    "ram": "ram_16",
    "firewall": "fw_pro",
    "anonymity": "anon_proxy",
    "tools": ["tool_keylogger", "tool_rootkit"]
  },
  "progress": {
    "story_chapter": 5,
    "missions_complete": ["M01","M02","M03","M09","M10","M18"],
    "missions_active": ["M19"],
    "systems_scanned": ["192.168.1.10", "10.0.1.1", ...],
    "systems_hacked": ["192.168.1.10", "10.0.1.1", ...],
    "backdoors": ["192.168.1.10"],
    "emails_read": [1,2,3,4,5],
    "groups_unlocked": ["script_kiddies", "the_collective", "ghost_protocol"]
  },
  "wallet_history": [
    {"type": "earn", "amount": 15, "source": "Mission: Cloud Nine", "time": "..."},
    {"type": "spend", "amount": 10, "source": "RAM 16GB", "time": "..."}
  ]
}
```

**Cloud backend:** Cloudflare Workers + KV storage. Save keyed by handle name (lowercase, alphanumeric + underscore, 3-16 chars).

**Local fallback:** If cloud save fails, save to localStorage. Sync to cloud when connection restored.

### JH Games Branding

- Login screen shows "A JH Games Production"
- Terminal footer shows "BLACKHAT v1.0 | JH Games"
- About command (`about`) shows credits

---

## 17. Implementation Order

### Phase 1: Core Terminal (Week 1)

**Priority: Get a working terminal on screen.**

1. **HTML/CSS scaffold**
   - Full-screen black terminal
   - Green monospace text
   - Input line at bottom with blinking cursor
   - Scrollable output area

2. **Command engine**
   - Parse input into command + arguments
   - Route to command handlers
   - `help`, `clear`, `status`, `whoami`, `about` commands
   - Typing effect for output (skippable)
   - Command history (up/down arrows)

3. **Game state manager**
   - Player object (handle, BTC, rep, hardware, group)
   - Initialize default state
   - localStorage save/load

**Deliverable:** A working terminal where you can type commands and see styled output.

### Phase 2: Hacking Core (Week 2)

**Priority: The scan-connect-crack-exploit-download loop.**

4. **Systems database**
   - All 42 systems as JSON data
   - Properties: name, ip, security, os, ports, vulns, files, btc_value

5. **Scan command**
   - Look up system by IP
   - Display ports, security level, OS, vulnerabilities
   - Mark system as scanned in state

6. **Connect/disconnect**
   - Track current connection
   - Start trace timer (real-time countdown)
   - Trace percentage display in HUD
   - Auto-disconnect at 100% trace

7. **Crack command (mini-puzzles)**
   - Puzzle selection based on port type
   - Implement all 5 puzzle types:
     - Password Crack (typing speed)
     - Pattern Match (logic)
     - Code Inject (memory)
     - Firewall Bypass (Simon Says)
     - Decrypt (anagram)
   - CPU speed modifier on puzzle timers
   - Success/failure handling + trace effects

8. **Exploit command**
   - Match vulnerability to exploit type
   - Grant access to file system

9. **File system commands**
   - `ls` — list target files
   - `cat` — read file contents (flavor text)
   - `download` — steal file (progress bar, BTC reward)
   - `upload` — place file on target
   - `rm logs` — reduce trace

**Deliverable:** Complete hacking loop from scan to data theft.

### Phase 3: Economy & Progression (Week 3)

**Priority: Make progress meaningful.**

10. **Bitcoin wallet**
    - `bank` command
    - Transaction history
    - Earn from hacks/missions
    - Spend at shop

11. **Shop system**
    - `shop` command, panel display
    - All items from catalog
    - `buy [item_id]` command
    - Hardware effects (CPU speed, RAM connections, firewall blocks, anonymity trace bonus)

12. **Reputation system**
    - Rep gain/loss calculations
    - Rep milestones and unlocks
    - `reputation` command with breakdown
    - Fake leaderboard

13. **Mission system**
    - `missions` command
    - All 42 missions as data
    - Mission activation/tracking
    - Completion detection
    - Reward distribution

**Deliverable:** Players can earn BTC, buy upgrades, gain rep, and complete missions.

### Phase 4: Groups & Email (Week 4)

**Priority: Social systems and narrative delivery.**

14. **Hacker groups**
    - `groups` command
    - Join/leave mechanics
    - Group bonuses applied to game systems
    - Fake group chat messages
    - Group-specific missions

15. **Email system**
    - `email` command, inbox panel
    - `read`, `reply`, `delete` commands
    - Email triggers (mission unlock, story, warnings)
    - All NPC emails written

16. **Network map**
    - `net` command, visual map
    - System discovery based on rep
    - Status indicators (locked/known/scanned/hacked/backdoor)

**Deliverable:** Full social layer with groups, email narrative, and world map.

### Phase 5: Story Mode (Week 5)

**Priority: The 10-chapter narrative.**

17. **Story engine**
    - Chapter progression tracking
    - Triggered events (emails, system unlocks, cinematic sequences)
    - Story choice in Chapter 8

18. **Chapters 1-5**
    - Tutorial (Chapter 1)
    - Corporate Secrets (Chapter 2)
    - Follow the Money (Chapter 3)
    - The Whistleblower (Chapter 4)
    - Government Conspiracy (Chapter 5)

19. **Chapters 6-10**
    - Going Dark (Chapter 6) — defense gameplay
    - The Collective Calls (Chapter 7) — multi-target chain
    - Nuclear Option (Chapter 8) — story choice
    - The Mainframe (Chapter 9) — boss fight
    - Endgame (Chapter 10) — cinematic ending

**Deliverable:** Complete story from tutorial to ending.

### Phase 6: Polish & Cloud (Week 6)

**Priority: Save system, visual polish, sounds.**

20. **Cloud save**
    - Cloudflare Worker API (save/load)
    - KV storage backend
    - Auto-save triggers
    - Login screen with NEW GAME / LOAD GAME
    - LocalStorage fallback

21. **Visual polish**
    - Matrix rain background (toggle)
    - Theme switching (green/amber)
    - Screen shake on counter-hack
    - Glitch effects on trace warnings
    - ASCII art for login screen, achievements

22. **Sound effects**
    - Web Audio API for all sounds
    - Sound toggle command
    - Keypress, hack success/fail, trace warning, modem

23. **Counter-hack system**
    - Firewall encounters during hacks
    - Counter-attack events (port block, trace spike, hack-back, connection drop)
    - Defense mini-game (Chapter 6 and freeplay)

24. **Admin panel**
    - All admin commands
    - God mode toggle

25. **New Game+**
    - Post-credits unlock
    - Difficulty modifier (+50%)
    - New hidden systems
    - Keep hardware on reset

**Deliverable:** Fully polished, cloud-saved, complete game.

---

## File Structure

```
blackhat/
  index.html            — Single page app entry
  css/
    terminal.css        — Terminal layout, colors, animations
    matrix.css          — Matrix rain effect
    panels.css          — Email, shop, network map panels
  js/
    main.js             — App initialization, login screen
    terminal.js         — Terminal engine (input, output, typing effect, cursor)
    commands.js         — Command parser and router
    state.js            — Game state manager (player data, save/load)
    systems.js          — Systems database (all 42 targets)
    hacking.js          — Scan, connect, crack, exploit, download flow
    puzzles.js          — All 5 mini-puzzle implementations
    missions.js         — Mission data and tracking
    story.js            — Story chapter engine and triggers
    groups.js           — Hacker group system
    email.js            — Email system
    shop.js             — Shop and hardware upgrades
    wallet.js           — Bitcoin wallet and transactions
    reputation.js       — Rep calculations and leaderboard
    network-map.js      — Network map visualization
    trace.js            — Trace timer and counter-hack system
    admin.js            — Admin panel commands
    save.js             — Cloud save (Cloudflare Workers) + localStorage
    audio.js            — Sound effects
    effects.js          — Matrix rain, glitch effects, screen shake
  audio/
    keypress.mp3
    enter.mp3
    hack_success.mp3
    hack_fail.mp3
    trace_warning.mp3
    modem.mp3
  worker/
    save-worker.js      — Cloudflare Worker for save/load API
```

---

## Summary Stats

| Category | Count |
|----------|-------|
| Commands | 30+ |
| Hackable systems | 42 |
| Missions | 42 (+ 12 group missions) |
| Story chapters | 10 |
| Mini-puzzle types | 5 |
| Hacker groups | 5 |
| Shop items | 16 (+ 4 special) |
| NPC characters | 10+ |
| Fake leaderboard entries | 10 |
| Email types | 8 |

---

*BLACKHAT v1.0 Design Specification*
*Created by JH Games*
*Document version: 1.0 — 2026-03-22*
