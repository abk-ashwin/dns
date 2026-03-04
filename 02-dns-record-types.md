# Module 02: DNS Record Types

Every DNS zone contains **records** — these are the actual data entries that map names to values. As a DevOps engineer, you'll work with these records **daily**.

---

## 📋 Record Type Quick Reference

| Type | Purpose | Example |
|------|---------|---------|
| **A** | Maps name → IPv4 address | `web.example.com → 93.184.216.34` |
| **AAAA** | Maps name → IPv6 address | `web.example.com → 2606:2800:220:1:...` |
| **CNAME** | Alias — points name → another name | `www.example.com → web.example.com` |
| **MX** | Mail server for a domain | `example.com → mail.example.com (priority 10)` |
| **TXT** | Arbitrary text (SPF, DKIM, verification) | `example.com → "v=spf1 include:_spf.google.com ~all"` |
| **NS** | Delegates zone to a name server | `example.com → ns1.example.com` |
| **SOA** | Zone metadata (serial, refresh, retry) | Start of Authority for the zone |
| **PTR** | Reverse lookup: IP → name | `34.216.184.93 → web.example.com` |
| **SRV** | Service location (host + port) | `_sip._tcp.example.com → sip.example.com:5060` |
| **CAA** | Certificate Authority Authorization | Which CAs can issue certs for this domain |

---

## 🅰️ A Record (Address Record)

The **most fundamental record**. Maps a domain name to an IPv4 address.

```
; Format: NAME    TTL    CLASS    TYPE    VALUE
web.example.com.  300    IN       A       93.184.216.34
```

### Hands-on: Query A Records

```bash
# Query A record for google.com
dig A google.com

# You'll often see multiple A records (Round-Robin DNS)
dig A google.com +short
```

### Multiple A Records (Round-Robin)

You can have **multiple A records** for the same domain. DNS will rotate through them, providing basic **load balancing**:

```
app.example.com.  300  IN  A  10.0.1.1
app.example.com.  300  IN  A  10.0.1.2
app.example.com.  300  IN  A  10.0.1.3
```

> ⚠️ **DevOps Note**: Round-robin DNS is NOT true load balancing. It doesn't check server health. Use actual load balancers (ALB, Nginx, HAProxy) for production.

---

## 🔤 AAAA Record (IPv6 Address)

Same as A record, but for **IPv6** addresses.

```
web.example.com.  300  IN  AAAA  2606:2800:0220:0001:0248:1893:25c8:1946
```

```bash
# Query AAAA records
dig AAAA google.com
```

> **DevOps Tip**: Always set up AAAA records alongside A records for dual-stack (IPv4 + IPv6) support. Cloud providers like AWS, GCP, and Azure support IPv6.

---

## 🔗 CNAME Record (Canonical Name / Alias)

Points one name to **another name** (not an IP). The resolver then looks up the target name.

```
www.example.com.   300  IN  CNAME  web.example.com.
web.example.com.   300  IN  A      93.184.216.34
```

**Resolution chain:**
```
www.example.com → CNAME → web.example.com → A → 93.184.216.34
```

### Hands-on: Query CNAME

```bash
dig CNAME www.github.com
# You'll see www.github.com is a CNAME to github.github.io
```

### ⚠️ CNAME Rules (Critical for DevOps!)

| Rule | Why |
|------|-----|
| **Cannot coexist** with other records at the same name | RFC 1034: CNAME means "this name is an alias, look there instead" |
| **Cannot be at zone apex** (`example.com`) | If `example.com` has a CNAME, you can't also have MX, NS, SOA records |
| **Creates extra lookup** | Adds latency — resolver must follow the chain |

### The Zone Apex Problem & Solutions

You **cannot** do this:
```
# ❌ INVALID — CNAME at zone apex conflicts with NS/SOA
example.com.  300  IN  CNAME  myapp.herokuapp.com.
example.com.  300  IN  NS     ns1.example.com.   # CONFLICT!
```

**Solutions used in the real world:**

| Solution | Provider | How It Works |
|----------|----------|-------------|
| **ALIAS record** | Route 53 (AWS) | Behaves like CNAME but resolves at the DNS level |
| **ANAME record** | DNS Made Easy | Same concept as ALIAS |
| **Flattening** | Cloudflare | Automatically resolves CNAME and returns A record |

```bash
# See how Cloudflare handles this — returns A record even though it's logically a CNAME
dig example.com  # If behind Cloudflare
```

---

## ✉️ MX Record (Mail Exchange)

Specifies **which mail server** handles email for a domain. Has a **priority** value (lower = higher priority).

```
example.com.  300  IN  MX  10  mail1.example.com.
example.com.  300  IN  MX  20  mail2.example.com.
example.com.  300  IN  MX  30  mail3.example.com.
```

**Priority logic:**
- Email first tries `mail1` (priority 10)
- If `mail1` is down, tries `mail2` (priority 20)
- If both are down, tries `mail3` (priority 30)

### Hands-on: Query MX Records

```bash
# See Google's mail servers
dig MX google.com

# See your company's mail setup
dig MX yourdomain.com
```

### DevOps Use Case: Setting Up Google Workspace / Microsoft 365

When onboarding a domain to Google Workspace:
```
example.com.  3600  IN  MX  1   ASPMX.L.GOOGLE.COM.
example.com.  3600  IN  MX  5   ALT1.ASPMX.L.GOOGLE.COM.
example.com.  3600  IN  MX  5   ALT2.ASPMX.L.GOOGLE.COM.
example.com.  3600  IN  MX  10  ALT3.ASPMX.L.GOOGLE.COM.
example.com.  3600  IN  MX  10  ALT4.ASPMX.L.GOOGLE.COM.
```

---

## 📝 TXT Record (Text Record)

Stores **arbitrary text data**. Heavily used for **verification and security**.

### Common TXT Record Uses

#### 1. SPF (Sender Policy Framework) — Email Authentication
Tells receiving mail servers which IPs are allowed to send email on your behalf:
```
example.com.  3600  IN  TXT  "v=spf1 include:_spf.google.com ~all"
```
- `v=spf1` → SPF version 1
- `include:_spf.google.com` → Allow Google's mail servers
- `~all` → Soft-fail all others (mark as suspicious but don't reject)

#### 2. DKIM (DomainKeys Identified Mail) — Email Signing
```
google._domainkey.example.com.  3600  IN  TXT  "v=DKIM1; k=rsa; p=MIGfMA0GCS..."
```

#### 3. DMARC (Domain-based Message Authentication)
```
_dmarc.example.com.  3600  IN  TXT  "v=DMARC1; p=reject; rua=mailto:dmarc@example.com"
```

#### 4. Domain Verification (Google, AWS, etc.)
```
example.com.  300  IN  TXT  "google-site-verification=abc123..."
example.com.  300  IN  TXT  "aws-verification=xyz789..."
```

#### 5. Let's Encrypt DNS Challenge
```
_acme-challenge.example.com.  300  IN  TXT  "gfj9Xq...token..."
```

### Hands-on: Query TXT Records

```bash
# See TXT records for a domain
dig TXT google.com

# Check SPF record
dig TXT google.com +short
```

---

## 🏛️ NS Record (Name Server)

Delegates authority for a zone to specific name servers. These tell the world "**these servers are authoritative for this domain**."

```
example.com.  86400  IN  NS  ns1.example.com.
example.com.  86400  IN  NS  ns2.example.com.
```

### Hands-on

```bash
# Find authoritative name servers
dig NS google.com
dig NS amazon.com
```

> **DevOps Note**: When you buy a domain from GoDaddy but host DNS on Cloudflare or AWS Route 53, you change the NS records at the registrar to point to your DNS provider's name servers.

---

## 📜 SOA Record (Start of Authority)

Every DNS zone has exactly **one SOA record**. It contains zone metadata:

```
example.com.  86400  IN  SOA  ns1.example.com. admin.example.com. (
    2024030401  ; Serial number (YYYYMMDDNN)
    3600        ; Refresh (1 hour) — how often secondary checks for updates
    900         ; Retry (15 min) — retry interval if refresh fails
    604800      ; Expire (7 days) — secondary stops serving if can't reach primary
    86400       ; Minimum TTL (1 day) — negative caching TTL
)
```

### Field Breakdown

| Field | Value | Meaning |
|-------|-------|---------|
| **MNAME** | `ns1.example.com.` | Primary name server |
| **RNAME** | `admin.example.com.` | Admin email (@ replaced with .) |
| **Serial** | `2024030401` | Version number — increment on every change |
| **Refresh** | `3600` | Secondary checks for updates every 1 hour |
| **Retry** | `900` | If refresh fails, retry every 15 min |
| **Expire** | `604800` | After 7 days of failed refreshes, stop serving |
| **Minimum** | `86400` | How long to cache "record not found" responses |

### Hands-on

```bash
dig SOA google.com
dig SOA example.com
```

---

## 🔄 PTR Record (Pointer — Reverse DNS)

Maps an **IP address back to a domain name**. Used for:
- Email server validation (receiving servers check reverse DNS)
- Network troubleshooting
- Security logging

```
# Forward: name → IP
web.example.com.  300  IN  A     93.184.216.34

# Reverse: IP → name
34.216.184.93.in-addr.arpa.  300  IN  PTR  web.example.com.
```

> Notice the IP is **reversed** and `.in-addr.arpa.` is appended.

### Hands-on

```bash
# Reverse lookup
dig -x 8.8.8.8
# Should return: dns.google

dig -x 1.1.1.1
# Should return: one.one.one.one
```

---

## 🎯 SRV Record (Service Locator)

Specifies the **host and port** for specific services. Used by protocols like SIP, LDAP, XMPP, and in **Kubernetes**.

```
# Format: _service._protocol.name  TTL  CLASS  SRV  priority  weight  port  target
_http._tcp.example.com.  300  IN  SRV  10  60  80  web1.example.com.
_http._tcp.example.com.  300  IN  SRV  10  40  80  web2.example.com.
_http._tcp.example.com.  300  IN  SRV  20  0   80  web3.example.com.
```

**Fields:**
- **Priority**: Lower = preferred (like MX)
- **Weight**: Between same-priority records (60% to web1, 40% to web2)
- **Port**: The service port
- **Target**: The actual hostname

> **Kubernetes Connection**: Headless services in Kubernetes create SRV records for pod discovery.

---

## 🔒 CAA Record (Certificate Authority Authorization)

Specifies which **Certificate Authorities** are allowed to issue SSL/TLS certificates for your domain.

```
example.com.  3600  IN  CAA  0  issue  "letsencrypt.org"
example.com.  3600  IN  CAA  0  issue  "digicert.com"
example.com.  3600  IN  CAA  0  iodef "mailto:security@example.com"
```

- `issue` — CAs allowed to issue regular certs
- `issuewild` — CAs allowed to issue wildcard certs
- `iodef` — Where to report violations

```bash
dig CAA google.com
```

---

## 🧪 Hands-on Lab: Explore Real-World DNS

### Lab 1: Map Out a Company's DNS

```bash
# Pick a domain (e.g., github.com) and query all record types
echo "=== A Records ==="
dig A github.com +short

echo "=== AAAA Records ==="
dig AAAA github.com +short

echo "=== NS Records ==="
dig NS github.com +short

echo "=== MX Records ==="
dig MX github.com +short

echo "=== TXT Records ==="
dig TXT github.com +short

echo "=== SOA Record ==="
dig SOA github.com +short

echo "=== CAA Records ==="
dig CAA github.com +short
```

### Lab 2: Trace a CNAME Chain

```bash
# Follow the CNAME chain for www.github.com
dig +trace www.github.com
```

### Lab 3: Check Email Security Records

```bash
# Check SPF
dig TXT google.com | grep spf

# Check DMARC
dig TXT _dmarc.google.com

# Check DKIM (you need to know the selector)
dig TXT google._domainkey.google.com
```

---

## ✅ Module 2 Checklist

- [ ] I can explain what each major record type does (A, AAAA, CNAME, MX, TXT, NS, SOA, PTR, SRV, CAA)
- [ ] I understand the CNAME restrictions (no zone apex, no coexistence)
- [ ] I know what SPF, DKIM, and DMARC are and how they use TXT records
- [ ] I can query any record type using `dig`
- [ ] I understand priority and weight in MX and SRV records

---

**Previous ← [Module 01: DNS Fundamentals](./01-dns-fundamentals.md)**
**Next → [Module 03: DNS Resolution](./03-dns-resolution.md)**
