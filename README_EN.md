<p align="center">
<a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL%20v3-blue.svg" alt="license" /></a>
</p>

## IP Quality Check Script - [IP质量体检脚本 (中文)](README.md)

This repository is an **AGPL-3.0** fork maintained at [ningyvu/IPQuality](https://github.com/ningyvu/IPQuality), based on `xykt/IPQuality` (AGPL-3.0 release). Key changes:
- Removed sponsor banners and upstream report uploads; switched IP detection and IP intelligence queries to self-hosted `nodequality.org` endpoints (open-sourced at [ningyvu/TcpQuality-report](https://github.com/ningyvu/TcpQuality-report)) and switched map links to OpenStreetMap.
- Fixed Reddit unlock detection (TLS 1.3 + HTTP/2 + IPv6 lookup + 200 block-page detection).
- Fixed empty/failed DB responses so missing fields render as aligned blanks instead of misreporting `Other`.

**Supported OS/Platform: Ubuntu | Debian | Linux Mint | Fedora | Red Hat Enterprise Linux (RHEL) | CentOS | Arch Linux | Manjaro | Alpine Linux | AlmaLinux | Rocky Linux | macOS | Anolis OS | Alibaba Cloud Linux | SUSE Linux | openSUSE | Void Linux**

- Bilingual support (English / Chinese) with IPv4 / IPv6 dual-stack testing
- Six modules: Basic Info, IP Type, Risk Score, Risk Factors, Streaming/AI Unlock, and Mail Port/Blacklist Checks
- Basic GeoIP & ASN sourced from *MaxMind GeoLite2*
- Risk intelligence integrated from *AbuseIPDB / DB-IP / IP2Location / ipapi / ipdata / IPinfo / ipregistry / IPWHOIS / Scamalytics*
- Streaming & AI unlock checks: *TikTok / Disney+ / Netflix / YouTube / Amazon Prime Video / Reddit / ChatGPT*
- Email provider connectivity and 400+ DNSBL checks

## Usage

##### Default Dual-Stack Check (English):
```bash
bash <(curl -sL https://github.com/ningyvu/IPQuality/raw/main/ip.sh) -E
```

##### IPv4-Only / IPv6-Only Check:
```bash
bash <(curl -sL https://github.com/ningyvu/IPQuality/raw/main/ip.sh) -E4
bash <(curl -sL https://github.com/ningyvu/IPQuality/raw/main/ip.sh) -E6
```

##### Specify Network Interface or Proxy:
```bash
bash <(curl -sL https://github.com/ningyvu/IPQuality/raw/main/ip.sh) -E -i eth0
bash <(curl -sL https://github.com/ningyvu/IPQuality/raw/main/ip.sh) -E -x http://username:password@proxyserver:port
bash <(curl -sL https://github.com/ningyvu/IPQuality/raw/main/ip.sh) -E -x socks5://username:password@socksproxy:port
```

##### JSON Output ([Example Output](res/output.json)):
```bash
bash <(curl -sL https://github.com/ningyvu/IPQuality/raw/main/ip.sh) -Ej
```

##### Export Report to ANSI / JSON / Plain Text:
```bash
bash <(curl -sL https://github.com/ningyvu/IPQuality/raw/main/ip.sh) -E -o /path/to/file.ansi
bash <(curl -sL https://github.com/ningyvu/IPQuality/raw/main/ip.sh) -E -o /path/to/file.json
bash <(curl -sL https://github.com/ningyvu/IPQuality/raw/main/ip.sh) -E -o /path/to/file.txt
```

##### Other Options:
- `-n`: Skip OS and dependency checks
- `-y`: Auto-install dependencies
- `-f`: Display full IP address
- `-l jp|es|de|fr|ru|pt`: Multi-language basic info
- `-h`: Show help

## Acknowledgments & License

- Licensed under **AGPL-3.0**, forked from [xykt/IPQuality](https://github.com/xykt/IPQuality) (AGPL-3.0 release).
- Thanks to [MaxMind](https://www.maxmind.com/) / [AbuseIPDB](https://www.abuseipdb.com/) / [DB-IP](https://db-ip.com/) / [IP2Location](https://www.ip2location.io/) / [ipapi](https://ipapi.is/) / [ipdata](https://ipdata.co/) / [IPinfo](https://ipinfo.io/) / [IPWHOIS](https://ipwhois.io/) / [ipregistry](https://ipregistry.co/) / [Scamalytics](https://scamalytics.com/) for IP intelligence data.
- Thanks to [lmc999/RegionRestrictionCheck](https://github.com/lmc999/RegionRestrictionCheck) and [spiritLHLS/ecs](https://github.com/spiritLHLS/ecs) for reference code.
