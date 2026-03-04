# Module 05: DNS Tools & Troubleshooting

Every DevOps engineer needs a solid toolkit for querying, debugging, and monitoring DNS. This module covers the essential tools and real-world troubleshooting patterns.

---

## 🛠️ Tool Installation

### Linux (Debian/Ubuntu)
```bash
sudo apt update
sudo apt install -y dnsutils    # dig, nslookup, host
sudo apt install -y whois       # whois
sudo apt install -y bind9-utils # named-checkzone, named-checkconf
```

### Linux (RHEL/CentOS/Fedora)
```bash
sudo dnf install -y bind-utils  # dig, nslookup, host
sudo dnf install -y whois
```

### macOS
```bash
# dig and nslookup are pre-installed
brew install whois  # If you need a newer version
```

### Windows
```powershell
# nslookup is built-in
# For dig, install via WSL or use:
winget install ISC.BIND9  # Includes dig
# Or simply use WSL:
wsl --install
```

---

## 🔍 Tool #1: `dig` (Domain Information Groper)

The **gold standard** DNS tool. Every DevOps engineer should master `dig`.

### Basic Syntax

```bash
dig [@server] [name] [type] [options]
```

### Essential `dig` Commands

```bash
# ─── Basic Queries ────────────────────────────────────
dig google.com                  # Default A record query
dig google.com A                # Explicit A record
dig google.com AAAA             # IPv6 address
dig google.com MX               # Mail servers
dig google.com NS               # Name servers
dig google.com TXT              # Text records
dig google.com SOA              # Start of Authority
dig google.com ANY              # All record types (may be blocked)

# ─── Using a Specific DNS Server ──────────────────────
dig @8.8.8.8 google.com        # Ask Google's DNS
dig @1.1.1.1 google.com        # Ask Cloudflare's DNS
dig @ns1.google.com google.com  # Ask authoritative directly

# ─── Output Control ──────────────────────────────────
dig google.com +short           # Only the answer (great for scripts)
dig google.com +noall +answer   # Clean answer section only
dig google.com +noall +answer +ttlid  # With TTL

# ─── Tracing ──────────────────────────────────────────
dig +trace google.com           # Full resolution trace
dig +trace +nodnssec google.com # Trace without DNSSEC noise

# ─── Reverse Lookup ──────────────────────────────────
dig -x 8.8.8.8                 # IP to hostname
dig -x 1.1.1.1                 # Should return one.one.one.one

# ─── Advanced ────────────────────────────────────────
dig +tcp google.com             # Force TCP
dig +dnssec google.com          # Request DNSSEC records
dig +edns google.com            # Show EDNS info
dig +stats google.com           # Show query statistics
dig +multiline SOA google.com   # Pretty-print SOA
```

### Reading `dig` Output

```
; <<>> DiG 9.18.1 <<>> google.com          ← Tool version & query
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 12345
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; QUESTION SECTION:                       ← What you asked
;google.com.                    IN    A

;; ANSWER SECTION:                         ← The answer!
google.com.             217     IN    A     142.250.193.206
                        ^^^                 
                        TTL (seconds remaining in cache)

;; Query time: 12 msec                     ← How long it took
;; SERVER: 8.8.8.8#53(8.8.8.8) (UDP)      ← Which resolver answered
;; WHEN: Mon Mar 04 09:00:00 IST 2026     ← Timestamp
;; MSG SIZE  rcvd: 55                      ← Response size
```

### Important Flags in the Header

| Flag | Meaning |
|------|---------|
| `qr` | This is a response (not a query) |
| `rd` | Recursion Desired — client asked for recursion |
| `ra` | Recursion Available — server supports recursion |
| `aa` | Authoritative Answer — response from authoritative server |
| `tc` | Truncated — response too large for UDP, retry TCP |

### Status Codes

| Status | Meaning |
|--------|---------|
| `NOERROR` | Success |
| `NXDOMAIN` | Domain does not exist |
| `SERVFAIL` | Server failed to process query |
| `REFUSED` | Server refused the query |
| `FORMERR` | Malformed query |

---

## 🔍 Tool #2: `nslookup`

Simpler than `dig`, available on **every OS** including Windows.

```bash
# ─── Basic Lookup ─────────────────────────────────────
nslookup google.com
nslookup google.com 8.8.8.8        # Use specific DNS server

# ─── Specific Record Types ──────────────────────────
nslookup -type=MX google.com
nslookup -type=NS google.com
nslookup -type=TXT google.com
nslookup -type=SOA google.com
nslookup -type=CNAME www.github.com

# ─── Reverse Lookup ──────────────────────────────────
nslookup 8.8.8.8

# ─── Interactive Mode ────────────────────────────────
nslookup
> server 8.8.8.8        # Change DNS server
> set type=MX            # Set record type
> google.com             # Query
> set type=A             # Change type
> www.github.com
> exit
```

### PowerShell Alternative (Windows)

```powershell
# Windows-native DNS cmdlets
Resolve-DnsName google.com
Resolve-DnsName google.com -Type MX
Resolve-DnsName google.com -Type TXT
Resolve-DnsName google.com -Server 8.8.8.8
Resolve-DnsName -Name 8.8.8.8 -Type PTR    # Reverse lookup
```

---

## 🔍 Tool #3: `host`

The simplest DNS tool — great for quick lookups and scripts.

```bash
# Basic lookup
host google.com
host -t MX google.com
host -t NS google.com
host -t TXT google.com

# Reverse lookup
host 8.8.8.8

# Verbose mode
host -v google.com

# Use specific DNS server
host google.com 8.8.8.8
```

---

## 🔍 Tool #4: `whois`

Looks up **domain registration information** — who owns it, when it expires, registrar details.

```bash
whois google.com
whois example.com

# Key fields to look for:
# - Registrar
# - Creation Date
# - Expiry Date
# - Name Servers
# - Status (clientDeleteProhibited, etc.)
```

> **DevOps Use Case**: Check domain expiry dates! Expired domains = your app goes offline.

---

## 🔍 Tool #5: Online DNS Tools

| Tool | URL | Best For |
|------|-----|----------|
| **DNSChecker** | https://dnschecker.org | Check DNS propagation globally |
| **MXToolbox** | https://mxtoolbox.com | Email DNS diagnostics |
| **IntoDNS** | https://intodns.com | Full DNS health check |
| **Google DNS Flush** | https://developers.google.com/speed/public-dns/cache | Flush Google DNS cache |
| **What's My DNS** | https://whatsmydns.net | Global propagation check |
| **DNS Viz** | https://dnsviz.net | Visualize DNSSEC chain |

---

## 🧰 Scripting with DNS Tools

### Script 1: Monitor DNS Propagation

```bash
#!/bin/bash
# dns-propagation-check.sh
# Usage: ./dns-propagation-check.sh example.com A

DOMAIN=$1
RECORD_TYPE=${2:-A}

DNS_SERVERS=(
    "8.8.8.8:Google"
    "1.1.1.1:Cloudflare"
    "208.67.222.222:OpenDNS"
    "9.9.9.9:Quad9"
    "76.76.2.0:ControlD"
)

echo "╔═══════════════════════════════════════════════════╗"
echo "║  DNS Propagation Check                           ║"
echo "║  Domain: $DOMAIN ($RECORD_TYPE)                  ║"
echo "╚═══════════════════════════════════════════════════╝"
echo ""

for entry in "${DNS_SERVERS[@]}"; do
    IFS=':' read -r server name <<< "$entry"
    result=$(dig @$server $DOMAIN $RECORD_TYPE +short 2>/dev/null | head -5)
    printf "%-15s %-12s → %s\n" "$server" "($name)" "$result"
done
```

### Script 2: DNS Health Check

```bash
#!/bin/bash
# dns-health-check.sh
# Usage: ./dns-health-check.sh example.com

DOMAIN=$1

echo "=== DNS Health Check for $DOMAIN ==="
echo ""

echo "--- A Records ---"
dig $DOMAIN A +short

echo ""
echo "--- Name Servers ---"
dig $DOMAIN NS +short

echo ""
echo "--- MX Records ---"
dig $DOMAIN MX +short

echo ""
echo "--- SPF Record ---"
dig $DOMAIN TXT +short | grep spf

echo ""
echo "--- DMARC Record ---"
dig _dmarc.$DOMAIN TXT +short

echo ""
echo "--- CAA Records ---"
dig $DOMAIN CAA +short

echo ""
echo "--- SOA Record ---"
dig $DOMAIN SOA +short

echo ""
echo "--- DNSSEC Status ---"
dig $DOMAIN +dnssec +short | head -3
```

### Script 3: TTL Monitor (Watch TTL Countdown)

```bash
#!/bin/bash
# ttl-monitor.sh
# Usage: ./ttl-monitor.sh example.com

DOMAIN=$1
echo "Monitoring TTL for $DOMAIN (Ctrl+C to stop)"
echo "Time                TTL     IP"
echo "──────────────────────────────────────"

while true; do
    result=$(dig $DOMAIN +noall +answer)
    ttl=$(echo "$result" | awk '{print $2}' | head -1)
    ip=$(echo "$result" | awk '{print $NF}' | head -1)
    timestamp=$(date '+%H:%M:%S')
    printf "%s        %5s   %s\n" "$timestamp" "$ttl" "$ip"
    sleep 5
done
```

---

## 🩺 Troubleshooting Playbook

### Scenario 1: "The website is down!"

```bash
# Step 1: Is DNS resolving at all?
dig myapp.example.com +short
# Empty = DNS is broken. Has an IP = DNS is fine, problem is elsewhere.

# Step 2: Compare resolvers
dig @8.8.8.8 myapp.example.com +short
dig @1.1.1.1 myapp.example.com +short
# Different results = propagation issue

# Step 3: Check authoritative directly
dig NS example.com +short
dig @ns1.example.com myapp.example.com +short
# This bypasses all caches

# Step 4: Full trace
dig +trace myapp.example.com
# Look for where the chain breaks
```

### Scenario 2: "DNS change isn't propagating"

```bash
# Step 1: What's the current TTL?
dig myapp.example.com
# If TTL is 86400, you might wait up to 24 hours

# Step 2: Is the authoritative server returning the new value?
dig @$(dig NS example.com +short | head -1) myapp.example.com +short
# If yes → Just wait for caches to expire
# If no → The change wasn't applied correctly

# Step 3: Flush local cache and retry
ipconfig /flushdns        # Windows
sudo systemd-resolve --flush-caches  # Linux
```

### Scenario 3: "Email isn't working"

```bash
# Step 1: Check MX records
dig MX example.com +short
# No MX records = email won't work

# Step 2: Verify MX targets resolve
dig $(dig MX example.com +short | awk '{print $2}' | head -1)
# The MX target must have an A record

# Step 3: Check SPF
dig TXT example.com +short | grep spf
# Missing SPF = emails might be rejected as spam

# Step 4: Check DMARC
dig TXT _dmarc.example.com +short
```

### Scenario 4: "SSL certificate validation failing"

```bash
# Check CAA records — is your CA allowed?
dig CAA example.com +short

# Check if the domain points to the right server
dig example.com +short

# For Let's Encrypt DNS challenge:
dig TXT _acme-challenge.example.com +short
```

---

## 📊 DNS Monitoring in Production

### Key DNS Metrics to Monitor

| Metric | Why It Matters |
|--------|---------------|
| **Resolution time** | High latency = poor user experience |
| **NXDOMAIN rate** | Spike might indicate misconfiguration or attack |
| **SERVFAIL rate** | Upstream DNS issues |
| **Query volume** | Unusual spikes might indicate DDoS |
| **TTL values** | Ensure no records have accidentally low TTLs |

### Tools for DNS Monitoring

| Tool | Type | Use Case |
|------|------|----------|
| **Prometheus + dns_exporter** | Metrics | Track resolution times and availability |
| **Grafana** | Visualization | Dashboard for DNS metrics |
| **dnstop** | Real-time | Live DNS traffic analysis |
| **tcpdump** | Packet capture | Deep DNS debugging |
| **Datadog/CloudWatch** | Cloud | Managed DNS monitoring |

### Capture DNS Traffic with tcpdump

```bash
# Capture all DNS traffic on port 53
sudo tcpdump -i any port 53 -n

# Capture and save to file for analysis
sudo tcpdump -i any port 53 -w dns_capture.pcap

# Filter for specific domain
sudo tcpdump -i any port 53 -n | grep "example.com"
```

---

## ✅ Module 5 Checklist

- [ ] I can use `dig` with various flags and options
- [ ] I can read and interpret `dig` output (flags, status codes, TTL)
- [ ] I can use `nslookup` for quick lookups (especially on Windows)
- [ ] I can write simple DNS monitoring scripts
- [ ] I have a troubleshooting playbook for common DNS issues
- [ ] I know about online DNS tools for propagation checks

---

**Previous ← [Module 04: Zones & Zone Files](./04-zones-and-zone-files.md)**
**Next → [Module 06: DNS in DevOps](./06-dns-in-devops.md)**
