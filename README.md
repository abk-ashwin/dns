# 🌐 DNS Masterclass for DevOps Engineers

A complete, hands-on learning guide to DNS — from fundamentals to production-grade DevOps practices.

## 📚 Learning Path

| #  | Module | Topics |
|----|--------|--------|
| 01 | [DNS Fundamentals](./01-dns-fundamentals.md) | What DNS is, why it exists, the hierarchy, namespace |
| 02 | [DNS Record Types](./02-dns-record-types.md) | A, AAAA, CNAME, MX, TXT, NS, SOA, PTR, SRV, CAA |
| 03 | [DNS Resolution](./03-dns-resolution.md) | Recursive vs iterative, caching, TTL, stub resolvers |
| 04 | [Zones & Zone Files](./04-zones-and-zone-files.md) | Zone delegation, SOA, zone transfers, BIND config |
| 05 | [DNS Tools & Troubleshooting](./05-dns-tools.md) | dig, nslookup, host, whois, traceroute, common issues |
| 06 | [DNS in DevOps](./06-dns-in-devops.md) | Cloud DNS, Kubernetes DNS, service discovery, load balancing |
| 07 | [Hands-on Labs](./labs/) | Practical exercises with real commands |

## ⚡ Quick Start

```bash
# Verify you have the tools
dig -v
nslookup -version
```

> If `dig` is not installed, see [Module 05](./05-dns-tools.md) for installation instructions.

## 🎯 Prerequisites

- A terminal (Linux/macOS/WSL on Windows)
- Basic networking knowledge (IP addresses, ports)
- Curiosity 🚀
