# Module 01: DNS Fundamentals

## 🤔 What Problem Does DNS Solve?

Imagine the internet without DNS. To visit Google, you'd type `142.250.193.206`. To check your email, you'd type `74.125.24.18`. To watch Netflix, another number. **Impossible to remember.**

DNS (Domain Name System) is the **phonebook of the internet**. It translates **human-readable domain names** (like `google.com`) into **IP addresses** (like `142.250.193.206`) that computers use to identify each other.

```
You type:    google.com
DNS returns: 142.250.193.206
Browser:     Connects to 142.250.193.206 on port 443
```

---

## 🏗️ The DNS Hierarchy

DNS is a **hierarchical, distributed** system. It's NOT a single database. It's a tree structure with millions of servers worldwide.

```
                        . (Root)
                        |
         +--------------+--------------+
         |              |              |
       .com           .org           .in
         |              |              |
    +----+----+      +--+--+       +---+---+
    |         |      |     |       |       |
 google    amazon  wiki  linux   irctc   gov
    |
 +--+--+
 |     |
mail  maps
```

### The 4 Levels of DNS

| Level | Example | Who Manages It |
|-------|---------|----------------|
| **Root** | `.` | ICANN (13 root server clusters worldwide) |
| **TLD (Top-Level Domain)** | `.com`, `.org`, `.in` | TLD Registries (Verisign for .com, PIR for .org) |
| **Second-Level Domain** | `google.com`, `amazon.in` | Domain owners (you, companies) |
| **Subdomain** | `mail.google.com`, `docs.google.com` | Domain owners |

### 🔑 Key Insight for DevOps

> Every part of this hierarchy is managed by **different servers**. When one fails, only its subtree is affected — not the entire internet. This is **fault isolation by design**.

---

## 📖 DNS Terminology You Must Know

### FQDN (Fully Qualified Domain Name)
The complete domain name ending with a dot (the root):
```
www.google.com.
│   │      │  │
│   │      │  └── Root (usually hidden)
│   │      └───── TLD
│   └──────────── Second-Level Domain
└──────────────── Subdomain (hostname)
```

### Domain vs Hostname
- **Domain**: `google.com` — the organizational boundary
- **Hostname**: `www.google.com` — a specific machine within the domain

### Namespace
DNS uses a **hierarchical namespace**. Each label (between dots) can be up to **63 characters**, and the full domain name can be up to **253 characters**.

---

## 🧩 Key Components of the DNS System

### 1. DNS Client (Resolver / Stub Resolver)
Your computer's DNS client. When you type a URL, the stub resolver sends the query.
- **Windows**: Built into the OS networking stack
- **Linux**: Configured in `/etc/resolv.conf`

```bash
# Linux: See which DNS servers your machine uses
cat /etc/resolv.conf
```

```powershell
# Windows: See DNS configuration
ipconfig /all | findstr "DNS"
```

### 2. Recursive Resolver (DNS Recursor)
The "middleman." Your ISP or a public resolver (like `8.8.8.8`) that does the heavy lifting:
- Receives your query
- Chases the answer through the hierarchy
- Caches the result
- Returns the final answer to you

**Common Public Resolvers:**

| Provider | Primary | Secondary |
|----------|---------|-----------|
| Google | `8.8.8.8` | `8.8.4.4` |
| Cloudflare | `1.1.1.1` | `1.0.0.1` |
| OpenDNS | `208.67.222.222` | `208.67.220.220` |

### 3. Authoritative Name Server
The **source of truth** for a domain. When you buy `myapp.com`, you set up authoritative name servers that hold the actual DNS records.

```bash
# Find the authoritative name servers for google.com
dig NS google.com
```

### 4. Root Name Servers
13 logical root server clusters (named a.root-servers.net through m.root-servers.net). They don't know every domain, but they know where to find every TLD server.

---

## 🔄 How a DNS Query Works (Simplified)

Let's trace what happens when you type `www.example.com` in your browser:

```
Step 1: Browser checks its own cache → Miss
Step 2: OS checks its local cache → Miss
Step 3: Query goes to Recursive Resolver (e.g., 8.8.8.8)
Step 4: Resolver checks its cache → Miss
Step 5: Resolver asks Root Server → "Go ask .com TLD server"
Step 6: Resolver asks .com TLD → "Go ask ns1.example.com"
Step 7: Resolver asks ns1.example.com → "Here's the IP: 93.184.216.34"
Step 8: Resolver caches the result, returns IP to your OS
Step 9: OS caches the result, returns IP to browser
Step 10: Browser connects to 93.184.216.34
```

> **Total time**: Usually **20-120ms** for an uncached query. **<1ms** for a cached one.

---

## 🛠️ Hands-on: Your First DNS Queries

### Exercise 1: Query a Domain

```bash
# Basic lookup
nslookup google.com

# More detailed lookup with dig
dig google.com
```

**What to observe:**
- The **ANSWER SECTION** shows the IP address(es)
- The **Query time** shows how long the resolution took
- The **SERVER** shows which resolver answered

### Exercise 2: Query with Specific DNS Server

```bash
# Ask Google's DNS specifically
dig @8.8.8.8 google.com

# Ask Cloudflare's DNS
dig @1.1.1.1 google.com
```

### Exercise 3: Check Your Local DNS Config

```bash
# Linux/macOS
cat /etc/resolv.conf

# Windows (PowerShell)
Get-DnsClientServerAddress
```

### Exercise 4: Observe DNS Caching

```bash
# First query — note the query time
dig example.com

# Immediately query again — notice the faster response
dig example.com
```

> The second query should be significantly faster because the recursive resolver cached the answer.

---

## 💡 Why This Matters for DevOps

| Scenario | DNS Knowledge Required |
|----------|----------------------|
| Deploying a website | Point domain to server IP via A/CNAME records |
| Setting up email | Configure MX, SPF, DKIM, DMARC records |
| SSL/TLS certificates | DNS validation for Let's Encrypt (TXT records) |
| Load balancing | Round-robin DNS, GeoDNS, weighted routing |
| Kubernetes | CoreDNS, service discovery, internal DNS |
| Incident response | "Is DNS down?" — the first question in every outage |
| Zero-downtime migrations | TTL management during cutovers |

---

## ✅ Module 1 Checklist

- [ ] I understand what DNS does and why it exists
- [ ] I can explain the DNS hierarchy (Root → TLD → SLD → Subdomain)
- [ ] I know the difference between a stub resolver, recursive resolver, and authoritative server
- [ ] I can run basic `dig` and `nslookup` commands
- [ ] I understand that DNS is distributed and hierarchical by design

---

**Next → [Module 02: DNS Record Types](./02-dns-record-types.md)**
