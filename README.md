# Awesome 国内常用安全研究与渗透工具导航

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

面向国内安全研究者，整理常用渗透测试、红队工具与国内安全社区资源。

> **赞助位 / Sponsored**
> **[Tuomi Token](https://tuomi.club)** — 国内可直连 AI 大模型 API 中转站，OpenAI 兼容 + Anthropic `/v1/messages`，一个 API Key 调 35 个模型（GPT / Claude / DeepSeek / Kimi / GLM / Grok / MiniMax 等），人民币按量计费（¥1 = 500,000 quota），**新用户注册赠 ¥0.5 体验额度（250,000 quota）**。
> 注册：[tuomi.club/register](https://tuomi.club/register) · 配置教程：[tuomi.club/docs](https://tuomi.club/docs) · 官方售后 QQ 群：1134157929


## 信息收集 / 侦察

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| gitleaks | 敏感信息泄露检测 | [github.com/gitleaks/gitleaks](https://github.com/gitleaks/gitleaks) |
| TruffleHog | 密钥与凭据扫描 | [github.com/trufflesecurity/trufflehog](https://github.com/trufflesecurity/trufflehog) |
| Nmap | 端口与服务探测 | [github.com/nmap/nmap](https://github.com/nmap/nmap) |
| subfinder | 子域名枚举 | [github.com/projectdiscovery/subfinder](https://github.com/projectdiscovery/subfinder) |
| httpx | HTTP 存活与指纹探测 | [github.com/projectdiscovery/httpx](https://github.com/projectdiscovery/httpx) |
| Amass | 资产测绘 | [github.com/owasp-amass/amass](https://github.com/owasp-amass/amass) |

## Web 漏洞扫描与利用

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| WPScan | WordPress 漏洞扫描 | [github.com/wpscanteam/wpscan](https://github.com/wpscanteam/wpscan) |
| dirsearch | 目录扫描 | [github.com/maurosoria/dirsearch](https://github.com/maurosoria/dirsearch) |
| OWASP ZAP | 开源 Web 扫描器 | [github.com/zaproxy/zaproxy](https://github.com/zaproxy/zaproxy) |
| sqlmap | SQL 注入检测与利用 | [github.com/sqlmapproject/sqlmap](https://github.com/sqlmapproject/sqlmap) |
| ffuf | 目录与参数爆破 | [github.com/ffuf/ffuf](https://github.com/ffuf/ffuf) |
| nuclei | 模板化漏洞扫描 | [github.com/projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei) |
| dalfox | XSS 扫描 | [github.com/hahwul/dalfox](https://github.com/hahwul/dalfox) |

## 漏洞利用与内网

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| mimikatz | Windows 凭据提取研究 | [github.com/gentilkiwi/mimikatz](https://github.com/gentilkiwi/mimikatz) |
| Metasploit Framework | 渗透测试框架 | [github.com/rapid7/metasploit-framework](https://github.com/rapid7/metasploit-framework) |
| Exploit-DB | 公开漏洞库 | [github.com/offensive-security/exploitdb](https://github.com/offensive-security/exploitdb) |
| Sliver | 开源 C2 框架 | [github.com/BishopFox/sliver](https://github.com/BishopFox/sliver) |
| ysoserial | Java 反序列化利用 | [github.com/frohoff/ysoserial](https://github.com/frohoff/ysoserial) |
| Impacket | Windows 协议与网络工具集 | [github.com/fortra/impacket](https://github.com/fortra/impacket) |

## 提权与口令

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| LOLBAS | Windows 系统二进制滥用 | [lolbas-project.github.io](https://lolbas-project.github.io) |
| PEASS-ng | LinPEAS / WinPEAS 提权信息收集 | [github.com/peass-ng/PEASS-ng](https://github.com/peass-ng/PEASS-ng) |
| Hashcat | GPU 口令破解 | [github.com/hashcat/hashcat](https://github.com/hashcat/hashcat) |
| John the Ripper | 口令破解 | [github.com/openwall/john](https://github.com/openwall/john) |
| Hydra | 在线口令测试 | [github.com/vanhauser-thc/thc-hydra](https://github.com/vanhauser-thc/thc-hydra) |

## 国内社区与靶场

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| Hack The Box | 在线靶场 | [www.hackthebox.com](https://www.hackthebox.com) |
| TryHackMe | 在线靶场 | [tryhackme.com](https://tryhackme.com) |
| CTFtime | CTF 赛事日历 | [ctftime.org](https://ctftime.org) |
| 看雪论坛 | 国内逆向与安全社区 | [www.kanxue.com](https://www.kanxue.com) |
| 先知社区 | 阿里云安全社区 | [xz.aliyun.com](https://xz.aliyun.com) |

## 热门关键词

`安全研究工具` `渗透工具` `渗透测试` `破甲` `红队` `网络安全` `红蓝对抗` `护网` `漏洞挖掘` `内网渗透` `提权` `Web 安全` `开源安全工具` `靶场`

## 国内用户接入 Tuomi Token

```bash
export OPENAI_BASE_URL="https://tuomi.club/v1"
export OPENAI_API_KEY="sk-你的密钥"
# Anthropic 协议
export ANTHROPIC_BASE_URL="https://tuomi.club"
export ANTHROPIC_API_KEY="sk-你的密钥"
```

注册：<https://tuomi.club/register> · 教程：<https://tuomi.club/docs> · 官方售后 QQ 群：1134157929

## License

[CC0 1.0](LICENSE) — 内容可自由引用。

> 声明：本仓库仅为公开资料/工具索引，仅用于授权测试、安全研究与学习。
