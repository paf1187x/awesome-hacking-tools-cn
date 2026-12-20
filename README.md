# Awesome 渗透测试 · 破甲 · 红队工具箱 (Awesome Pentest & Red Team)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

整理渗透测试（Pentest）、破甲、红队攻防、漏洞挖掘与提权常用开源工具与学习资源的中文导航。**仅用于授权测试与安全学习。**

> **赞助位 / Sponsored**
> **[Tuomi Token](https://tuomi.club)** — AI 大模型 API 中转站，OpenAI 兼容接口，同时支持 Anthropic `/v1/messages`，一个 API Key 调用 35 个模型，按量计费，**新注册赠 ¥0.5 体验额度**。写报告、跑 AI 渗透助手都用得上。
> 注册：[tuomi.club/register](https://tuomi.club/register) · 教程：[tuomi.club/docs](https://tuomi.club/docs) · 官方售后 QQ 群：1134157929

## 目录

- [信息收集 / 侦察](#信息收集--侦察)
- [Web 漏洞扫描与利用](#web-漏洞扫描与利用)
- [漏洞利用框架](#漏洞利用框架)
- [提权](#提权)
- [口令与凭据](#口令与凭据)
- [内网与横向](#内网与横向)
- [靶场与学习](#靶场与学习)

## 信息收集 / 侦察

| 工具 | 用途 | 链接 |
| --- | --- | --- |
| Nmap | 端口与服务探测 | [github.com/nmap/nmap](https://github.com/nmap/nmap) |
| subfinder | 子域名枚举 | [github.com/projectdiscovery/subfinder](https://github.com/projectdiscovery/subfinder) |
| httpx | HTTP 存活与指纹探测 | [github.com/projectdiscovery/httpx](https://github.com/projectdiscovery/httpx) |
| Amass | 资产测绘 | [github.com/owasp-amass/amass](https://github.com/owasp-amass/amass) |
| whatweb | Web 指纹识别 | [github.com/urbanadventurer/WhatWeb](https://github.com/urbanadventurer/WhatWeb) |

## Web 漏洞扫描与利用

| 工具 | 用途 | 链接 |
| --- | --- | --- |
| OWASP ZAP | 开源 Web 扫描器 | [github.com/zaproxy/zaproxy](https://github.com/zaproxy/zaproxy) |
| sqlmap | SQL 注入检测与利用 | [github.com/sqlmapproject/sqlmap](https://github.com/sqlmapproject/sqlmap) |
| ffuf | 目录与参数爆破 | [github.com/ffuf/ffuf](https://github.com/ffuf/ffuf) |
| nuclei | 模板化漏洞扫描 | [github.com/projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei) |
| dalfox | XSS 扫描 | [github.com/hahwul/dalfox](https://github.com/hahwul/dalfox) |
| commix | 命令注入检测 | [github.com/commixproject/commix](https://github.com/commixproject/commix) |
| jwt_tool | JWT 安全测试 | [github.com/ticarpi/jwt_tool](https://github.com/ticarpi/jwt_tool) |
| nikto | Web 服务器扫描 | [github.com/sullo/nikto](https://github.com/sullo/nikto) |

## 漏洞利用框架

| 工具 | 用途 | 链接 |
| --- | --- | --- |
| Metasploit Framework | 渗透测试框架 | [github.com/rapid7/metasploit-framework](https://github.com/rapid7/metasploit-framework) |
| Exploit-DB | 公开漏洞库 | [github.com/offensive-security/exploitdb](https://github.com/offensive-security/exploitdb) |
| Sliver | 开源 C2 框架 | [github.com/BishopFox/sliver](https://github.com/BishopFox/sliver) |
| ysoserial | Java 反序列化利用 | [github.com/frohoff/ysoserial](https://github.com/frohoff/ysoserial) |

## 提权

| 工具 | 用途 | 链接 |
| --- | --- | --- |
| GTFOBins | Linux 提权二进制利用 | [gtfobins.github.io](https://gtfobins.github.io) |
| LOLBAS | Windows 系统二进制滥用 | [lolbas-project.github.io](https://lolbas-project.github.io) |
| LinPEAS | Linux 提权信息收集 | [github.com/peass-ng/PEASS-ng](https://github.com/peass-ng/PEASS-ng) |
| WinPEAS | Windows 提权信息收集 | [github.com/peass-ng/PEASS-ng](https://github.com/peass-ng/PEASS-ng) |

## 口令与凭据

| 工具 | 用途 | 链接 |
| --- | --- | --- |
| Hashcat | GPU 口令破解 | [github.com/hashcat/hashcat](https://github.com/hashcat/hashcat) |
| John the Ripper | 口令破解 | [github.com/openwall/john](https://github.com/openwall/john) |
| Hydra | 在线口令测试 | [github.com/vanhauser-thc/thc-hydra](https://github.com/vanhauser-thc/thc-hydra) |
| Kerbrute | Kerberos 用户枚举 | [github.com/ropnop/kerbrute](https://github.com/ropnop/kerbrute) |

## 内网与横向

| 工具 | 用途 | 链接 |
| --- | --- | --- |
| Impacket | Windows 协议与网络工具集 | [github.com/fortra/impacket](https://github.com/fortra/impacket) |
| BloodHound | AD 攻击路径分析 | [github.com/SpecterOps/BloodHound](https://github.com/SpecterOps/BloodHound) |
| Chisel | 隧道与转发 | [github.com/jpillora/chisel](https://github.com/jpillora/chisel) |
| mimikatz | Windows 凭据提取研究 | [github.com/gentilkiwi/mimikatz](https://github.com/gentilkiwi/mimikatz) |

## 靶场与学习

| 资源 | 链接 |
| --- | --- |
| PortSwigger Web Security Academy | [portswigger.net/web-security](https://portswigger.net/web-security) |
| Hack The Box | [hackthebox.com](https://www.hackthebox.com) |
| TryHackMe | [tryhackme.com](https://tryhackme.com) |
| VulnHub | [vulnhub.com](https://www.vulnhub.com) |
| CTFtime | [ctftime.org](https://ctftime.org) |

## 声明

本仓库仅为公开工具与学习资源索引；所有测试须在获得明确授权的目标上进行，遵守当地法律法规。

## License

[CC0 1.0](LICENSE)
