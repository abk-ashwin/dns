# Module 04: DNS Zones & Zone Files

A **zone** is the administrative boundary over a portion of the DNS namespace. Understanding zones is key when you manage your own DNS infrastructure or debug delegation issues.

---

## 🗺️ Zone vs Domain — What's the Difference?

| Concept | Definition | Example |
|---------|-----------|---------|
| **Domain** | A node in the DNS tree and everything below it | `example.com` (includes `www`, `mail`, `api`, etc.) |
| **Zone** | The portion of a domain that a **single server** is responsible for | `example.com` zone might NOT include `shop.example.com` if that's delegated |

```
      example.com  ◄── Zone 1 (managed by ns1.example.com)
      /     |    \
    www    mail   shop  ◄── shop.example.com is DELEGATED
                   |
                  api   ◄── Zone 2 (managed by ns1.shop.example.com)
```

**Key insight**: Delegation creates a **new zone**. The parent zone contains NS records pointing to the child zone's name servers.

---

## 📄 Zone File Format

A zone file is a **plain text file** that contains all the DNS records for a zone. It follows the **BIND format** (most widely used).

### Complete Zone File Example

```dns
; Zone file for example.com
; File: /etc/bind/zones/db.example.com

$TTL    86400       ; Default TTL (1 day)
$ORIGIN example.com.

; ─── SOA Record ────────────────────────────────────────────
@   IN  SOA   ns1.example.com. admin.example.com. (
            2024030401  ; Serial (YYYYMMDDnn)
            3600        ; Refresh (1 hour)
            900         ; Retry (15 min)
            604800      ; Expire (7 days)
            86400       ; Negative Cache TTL (1 day)
)

; ─── Name Server Records ──────────────────────────────────
@       IN  NS    ns1.example.com.
@       IN  NS    ns2.example.com.

; ─── Glue Records (IP of name servers in this zone) ───────
ns1     IN  A     203.0.113.10
ns2     IN  A     203.0.113.11

; ─── Mail Exchange Records ────────────────────────────────
@       IN  MX    10  mail1.example.com.
@       IN  MX    20  mail2.example.com.

; ─── A Records (IPv4) ─────────────────────────────────────
@       IN  A     93.184.216.34       ; example.com itself
www     IN  A     93.184.216.34       ; www.example.com
mail1   IN  A     203.0.113.20
mail2   IN  A     203.0.113.21
api     IN  A     203.0.113.30
staging IN  A     203.0.113.40

; ─── AAAA Records (IPv6) ──────────────────────────────────
@       IN  AAAA  2606:2800:0220:0001:0248:1893:25c8:1946
www     IN  AAAA  2606:2800:0220:0001:0248:1893:25c8:1946

; ─── CNAME Records ────────────────────────────────────────
blog    IN  CNAME www.example.com.    ; blog.example.com → www
docs    IN  CNAME docs.readthedocs.io. ; External service

; ─── TXT Records ──────────────────────────────────────────
@       IN  TXT   "v=spf1 mx include:_spf.google.com ~all"
_dmarc  IN  TXT   "v=DMARC1; p=quarantine; rua=mailto:dmarc@example.com"

; ─── CAA Records ──────────────────────────────────────────
@       IN  CAA   0 issue "letsencrypt.org"

; ─── Subdomain Delegation ────────────────────────────────
; Delegate shop.example.com to its own name servers
shop    IN  NS    ns1.shop.example.com.
shop    IN  NS    ns2.shop.example.com.
ns1.shop IN  A    198.51.100.10   ; Glue record
ns2.shop IN  A    198.51.100.11   ; Glue record
```

### Zone File Syntax Rules

| Symbol | Meaning |
|--------|---------|
| `@` | Represents the zone origin (`$ORIGIN`) |
| `.` (trailing dot) | FQDN — stops appending the origin |
| No trailing dot | Relative name — origin is appended automatically |
| `;` | Comment |
| `$TTL` | Default TTL for records that don't specify one |
| `$ORIGIN` | The base domain for relative names |

### ⚠️ Common Mistake: Missing Trailing Dot

```dns
; ✅ CORRECT — trailing dot makes it absolute
www   IN  CNAME  other.example.com.

; ❌ WRONG — without trailing dot, system appends $ORIGIN
; This becomes: other.example.com.example.com.  (BROKEN!)
www   IN  CNAME  other.example.com
```

---

## 🔄 Zone Transfers (AXFR / IXFR)

Zone transfers replicate zone data from **primary** to **secondary** name servers.

| Type | Name | What It Does |
|------|------|-------------|
| **AXFR** | Full Zone Transfer | Sends entire zone file |
| **IXFR** | Incremental Zone Transfer | Sends only changes since a given serial |

```
Primary (ns1) ──AXFR/IXFR──> Secondary (ns2)
                              Secondary (ns3)
```

### How It Works

1. Secondary checks primary's SOA serial number (based on **Refresh** interval)
2. If primary's serial is higher → secondary requests transfer
3. AXFR sends everything; IXFR sends only the diff

### Hands-on: Attempt a Zone Transfer

```bash
# Try AXFR against a server (most servers block this for security)
dig AXFR example.com @ns1.example.com

# Try against a server that allows it (for learning)
dig AXFR zonetransfer.me @nsztm1.digi.ninja
```

> **Security Note**: Zone transfers should be restricted to authorized secondary servers only. An open AXFR exposes your entire DNS infrastructure to attackers.

---

## 🏗️ Primary vs Secondary DNS

| Role | Responsibilities |
|------|-----------------|
| **Primary (Master)** | Holds the writable zone file; where changes are made |
| **Secondary (Slave)** | Read-only copy; receives updates via zone transfer |

### Why Have Secondary Servers?

1. **Redundancy** — If primary goes down, secondary still answers queries
2. **Geographic distribution** — Place secondaries near users for lower latency
3. **Load distribution** — Spread query load across multiple servers

### Modern Approach: Hidden Primary

```
                    ┌──────────────┐
                    │ Hidden       │
                    │ Primary      │ ← All edits happen here
                    │ (not in NS)  │
                    └──────┬───────┘
                           │ AXFR/IXFR
                    ┌──────┴───────┐
              ┌─────┤              ├─────┐
              ▼     ▼              ▼     ▼
          ns1 (public)        ns2 (public)
          (Secondary)         (Secondary)
```

> The hidden primary is NOT listed in NS records. Only secondaries serve public queries. This protects the primary from direct attacks.

---

## 🐋 Hands-on: Run Your Own DNS Server with Docker

### Lab: Set Up BIND9 in Docker

Create the following files in your workspace:

**docker-compose.yml:**
```yaml
version: '3.8'

services:
  dns-server:
    image: ubuntu/bind9:latest
    container_name: my-dns-server
    ports:
      - "5053:53/tcp"
      - "5053:53/udp"
    volumes:
      - ./bind-config/named.conf:/etc/bind/named.conf
      - ./bind-config/zones:/etc/bind/zones
    restart: unless-stopped
```

**bind-config/named.conf:**
```
options {
    directory "/var/cache/bind";
    listen-on { any; };
    allow-query { any; };
    recursion no;  // Authoritative only
};

zone "lab.local" {
    type master;
    file "/etc/bind/zones/db.lab.local";
};
```

**bind-config/zones/db.lab.local:**
```dns
$TTL    300
$ORIGIN lab.local.

@   IN  SOA   ns1.lab.local. admin.lab.local. (
            2024030401
            3600
            900
            604800
            300
)

@       IN  NS    ns1.lab.local.
ns1     IN  A     172.20.0.2

; Your apps
@       IN  A     192.168.1.100
www     IN  A     192.168.1.100
api     IN  A     192.168.1.101
db      IN  A     192.168.1.102

; CNAME examples
blog    IN  CNAME www.lab.local.
docs    IN  CNAME www.lab.local.

; Email
@       IN  MX    10  mail.lab.local.
mail    IN  A     192.168.1.110

; TXT records
@       IN  TXT   "v=spf1 mx ~all"
```

### Running and Testing

```bash
# Start the DNS server
docker-compose up -d

# Query your custom DNS server
dig @localhost -p 5053 lab.local
dig @localhost -p 5053 www.lab.local
dig @localhost -p 5053 api.lab.local
dig @localhost -p 5053 blog.lab.local
dig @localhost -p 5053 MX lab.local

# Test a non-existent record (should get NXDOMAIN)
dig @localhost -p 5053 nonexistent.lab.local

# Stop the server
docker-compose down
```

---

## 🔧 BIND Configuration Deep Dive

### Key BIND Configuration Directives

```
options {
    directory "/var/cache/bind";    // Working directory
    listen-on { any; };             // Listen on all interfaces
    listen-on-v6 { any; };          // IPv6 too
    allow-query { any; };           // Who can query
    allow-transfer { none; };       // Block zone transfers by default
    recursion no;                   // Don't do recursive lookups
    dnssec-validation auto;         // Enable DNSSEC validation
    forwarders {                    // Forward unknown queries
        8.8.8.8;
        1.1.1.1;
    };
};
```

### Access Control Lists (ACLs)

```
acl "trusted" {
    10.0.0.0/8;
    172.16.0.0/12;
    192.168.0.0/16;
    localhost;
};

options {
    allow-query { trusted; };
    allow-transfer { 10.0.1.2; 10.0.1.3; };  // Only to secondaries
};
```

---

## ✅ Module 4 Checklist

- [ ] I understand the difference between a zone and a domain
- [ ] I can read and write a BIND zone file
- [ ] I know about the trailing dot convention and `$ORIGIN`
- [ ] I understand AXFR/IXFR zone transfers
- [ ] I know the difference between primary and secondary DNS servers
- [ ] I've run (or can run) a DNS server in Docker

---

**Previous ← [Module 03: DNS Resolution](./03-dns-resolution.md)**
**Next → [Module 05: DNS Tools & Troubleshooting](./05-dns-tools.md)**
