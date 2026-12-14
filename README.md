<p align="center">
<a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL%20v3-blue.svg" alt="license" /></a>
</p>

## IP质量体检脚本 - [IP Quality Check Script (EN)](README_EN.md)

本仓库基于 `xykt/IPQuality` 的 **AGPL-3.0** 版本分叉维护（[ningyvu/IPQuality](https://github.com/ningyvu/IPQuality)），主要改动：
- 移除赞助商横幅与第三方报告上传，所有 IP 检测与数据库查询接口切换至自建 `nodequality.org`（后端开源于 [ningyvu/TcpQuality-report](https://github.com/ningyvu/TcpQuality-report)），地图链接改用 OpenStreetMap。
- 修复 Reddit 解锁检测（TLS 1.3 + HTTP/2 + IPv6 解析 + 200 拦截页识别）。
- 修复各风控数据库返回空值或请求失败时误报 `其他` 及列错位的问题。

**支持 OS/Platform：Ubuntu | Debian | Linux Mint | Fedora | Red Hat Enterprise Linux (RHEL) | CentOS | Arch Linux | Manjaro | Alpine Linux | AlmaLinux | Rocky Linux | macOS | Anolis OS | Alibaba Cloud Linux | SUSE Linux | openSUSE | Void Linux**

- 中英文双语言支持，支持 IPv4 / IPv6 双栈查询
- 基础信息、IP 类型、风险评分、风险因子、流媒体解锁、邮局检测六大模块
- 基础地理与 ASN 数据源自 *MaxMind GeoLite2*
- 风险信息整合 *AbuseIPDB / DB-IP / IP2Location / ipapi / IPinfo / ipregistry / IPWHOIS / Scamalytics / ipdata*
- 流媒体及 AI 解锁检测：*TikTok / Disney+ / Netflix / YouTube / Amazon Prime Video / Reddit / ChatGPT*
- 邮局连通性检测与 400+ IP 黑名单数据库检测

## 使用方法

##### 默认双栈检测：
```bash
bash <(curl -sL https://github.com/ningyvu/IPQuality/raw/main/ip.sh)
```

##### 只检测 IPv4 / IPv6：
```bash
bash <(curl -sL https://github.com/ningyvu/IPQuality/raw/main/ip.sh) -4
bash <(curl -sL https://github.com/ningyvu/IPQuality/raw/main/ip.sh) -6
```

##### 指定检测网卡或代理服务器：
```bash
bash <(curl -sL https://github.com/ningyvu/IPQuality/raw/main/ip.sh) -i eth0
bash <(curl -sL https://github.com/ningyvu/IPQuality/raw/main/ip.sh) -x http://username:password@proxyserver:port
bash <(curl -sL https://github.com/ningyvu/IPQuality/raw/main/ip.sh) -x socks5://username:password@socksproxy:port
```

##### 英文输出：
```bash
bash <(curl -sL https://github.com/ningyvu/IPQuality/raw/main/ip.sh) -E
bash <(curl -sL https://github.com/ningyvu/IPQuality/raw/main/ip.sh) -l en
```

##### JSON 输出（[输出示例](res/output.json)）：
```bash
bash <(curl -sL https://github.com/ningyvu/IPQuality/raw/main/ip.sh) -j
```

##### 导出报告至文件（ANSI / JSON / 纯文本）：
```bash
bash <(curl -sL https://github.com/ningyvu/IPQuality/raw/main/ip.sh) -o /path/to/file.ansi
bash <(curl -sL https://github.com/ningyvu/IPQuality/raw/main/ip.sh) -o /path/to/file.json
bash <(curl -sL https://github.com/ningyvu/IPQuality/raw/main/ip.sh) -o /path/to/file.txt
```

##### 其他常用参数：
- `-n`：跳过系统检测及依赖安装
- `-y`：自动安装依赖
- `-f`：报告展示完整 IP 地址
- `-l jp|es|de|fr|ru|pt`：基础信息多语言支持
- `-h`：查看完整帮助信息

## 致谢与协议

- 本项目遵循 **AGPL-3.0** 协议开源，源自 [xykt/IPQuality](https://github.com/xykt/IPQuality)（AGPL-3.0 版本）。
- 感谢 [MaxMind](https://www.maxmind.com/) / [AbuseIPDB](https://www.abuseipdb.com/) / [DB-IP](https://db-ip.com/) / [IP2Location](https://www.ip2location.io/) / [ipapi](https://ipapi.is/) / [ipdata](https://ipdata.co/) / [IPinfo](https://ipinfo.io/) / [IPWHOIS](https://ipwhois.io/) / [ipregistry](https://ipregistry.co/) / [Scamalytics](https://scamalytics.com/) 提供的 IP 数据支持。
- 感谢 [lmc999/RegionRestrictionCheck](https://github.com/lmc999/RegionRestrictionCheck) 与 [spiritLHLS/ecs](https://github.com/spiritLHLS/ecs) 提供的相关代码参考。
