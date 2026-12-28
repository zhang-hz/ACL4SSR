# ACL4SSR Fork 维护契约

本仓库是 [ACL4SSR](https://github.com/ACL4SSR/ACL4SSR) 的个人 fork，用于个人订阅转换（subconverter INI）和 mihomo 规则分发。在本目录工作的 Agent 必须遵守本契约。

## 第一原则：可同步

上游每天都在更新，本 fork 的价值是"上游 + 少量个人改动"。每次改动都必须保证 `ACL4SSR/master` 同步合并保持干净：

- 只追加，不重排、不批量去重、不格式化、不改编码与换行（当前 CRLF 文件：`Clash/Ruleset/Crypto.list`、`Clash/Ruleset/JetBrains.list`、`Clash/Ruleset/TencentLolm.list`；其余为 LF）。
- 不重命名、不移动、不删除既有文件或分组。
- 不修改 `scripts/`、`.github/`、`Acl/`、`Tool/`。
- `Clash/config/` 下的个人 INI 只允许在用户明确要求时调整 `ruleset=`/`custom_proxy_group` 挂载，禁止重写整个配置。
- 除本契约外不新增文件或目录。
- 删除上游规则仅限证明其错误（无效域名、大小写无法命中、重复项），且必须在报告中逐条给出证据。
- 一次改动只做一件事：只动与目标域名相关的行。

## 使用范围

只维护以下由个人 INI 实际启用的列表。来源：`Clash/config/ACL4SSR_Online_Full_Client.ini`、`Clash/config/ACL4SSR_Online_Full_DIY.ini`。

| 用途 | 列表 |
| --- | --- |
| 直连 | `Clash/LocalAreaNetwork.list`、`Clash/UnBan.list`、`Clash/Ruleset/SteamCN.list`、`Clash/ChinaDomain.list`（仅 Client）、`Clash/ChinaCompanyIp.list`、`Clash/UnBanIP.list` |
| DNS | `Clash/DNS.list` |
| Apple | `Clash/Apple.list` |
| AI | `Clash/ChatGPT.list`、`Clash/Ruleset/OpenAi.list` |
| 广告/遥测 | `Clash/WindowsSpy.list` |
| 自有服务 | `Clash/Siliconeer.list` |
| 视频 | `Clash/Ruleset/YouTube.list`、`Clash/Ruleset/Netflix.list` |
| Google | `Clash/GoogleCN.list` |
| 微软 | `Clash/Bing.list`、`Clash/Microsoft.list`、`Clash/Office.list`、`Clash/OneDrive.list` |
| 通讯 | `Clash/Telegram.list` |
| 游戏 | `Clash/Ruleset/Steam.list`、`Clash/Ruleset/Nintendo.list`、`Clash/Xbox.list` |
| GitHub | `Clash/Ruleset/Github.list`（GEOSITE 之外的本地兜底） |
| GFWList 兜底 | `Clash/Ruleset/ProxyGFWlist.list`（CI 维护；`DIY` INI 在 GEOIP/DC 分组之后、FINAL 之前兜底，目标独立分组 `🌐 GFWList`，与 `🐟 Default` 分离） |

> GFWList 有多个文件：只用 `Clash/Ruleset/ProxyGFWlist.list`（每日 CI 由 `scripts/gfwlist_parser.py` 生成，2026-12 起 4400+ 条）或同源的 `Clash/Providers/ProxyGFWlist.yaml`；顶层 `Clash/ProxyGFWlist.list` 是历史手工列表，不再更新，新配置不要引用。

其余 `GEOSITE`/`GEOIP` 分组（openai、netflix、GOOGLE、GITHUB、CN、anycast*、datacenter* 等）来自 `zhang-hz/geoip` 仓库，不在本仓库维护。

### 镜像同步

部分列表有 mihomo provider 镜像。改动列表时必须同步镜像并更新两边的 `# 数量：`：

| 列表 | 镜像 |
| --- | --- |
| `Clash/Apple.list` | `Clash/Providers/Apple.yaml` |
| `Clash/ChinaDomain.list` | `Clash/Providers/ChinaDomain.yaml` |
| `Clash/ChinaCompanyIp.list` | `Clash/Providers/ChinaCompanyIp.yaml` |
| `Clash/LocalAreaNetwork.list` | `Clash/Providers/LocalAreaNetwork.yaml` |
| `Clash/Ruleset/OpenAi.list` | `Clash/Providers/Ruleset/OpenAi.yaml` |
| `Clash/Ruleset/YouTube.list` | `Clash/Providers/Ruleset/YouTube.yaml` |
| `Clash/Ruleset/Netflix.list` | `Clash/Providers/Ruleset/Netflix.yaml` |
| `Clash/Ruleset/Steam.list` | `Clash/Providers/Ruleset/Steam.yaml` |
| `Clash/Ruleset/SteamCN.list` | `Clash/Providers/Ruleset/SteamCN.yaml` |
| `Clash/Ruleset/Nintendo.list` | `Clash/Providers/Ruleset/Nintendo.yaml` |
| `Clash/Ruleset/Github.list` | `Clash/Providers/Ruleset/Github.yaml` |

`Clash/ChatGPT.list`、`Clash/Bing.list`、`Clash/Microsoft.list`、`Clash/Office.list`、`Clash/OneDrive.list`、`Clash/Telegram.list`、`Clash/GoogleCN.list`、`Clash/UnBan.list`、`Clash/UnBanIP.list`、`Clash/DNS.list`、`Clash/WindowsSpy.list`、`Clash/Siliconeer.list` 没有手写镜像。

## 禁止手改的生成物

以下文件由 CI（`.github/workflows/update.yml`）或脚本生成，手改会被覆盖：

- `Clash/Providers/ProxyGFWlist.yaml`、`Clash/Ruleset/ProxyGFWlist.list`
- `Clash/Providers/UnBan.yaml`、`Clash/Ruleset/UnBan.list`（会合并已有条目，但会重排）
- `Clash/mrs/*.mrs`

`Clash/UnBan.list`（顶层）是手写文件，不在生成范围内；只改它即可，不要为了"镜像一致"去改生成物。

## 节点筛选

地区组 `url-test` 正则的写法约定（`ACL4SSR_Online_Full_DIY.ini`）：

- 中文用全称/城市名，避免单字歧义：`日` 会命中尼日利亚，`美` 会命中亚美尼亚/南美，`印度` 会命中印度尼西亚。
- 国家码、ISO3、机场码用边界：`(^|[^A-Za-z])CODE([^A-Za-z]|$)`，避免 `US` 命中 RUSSIA/AUSTRALIA、`IN` 命中 CHINA/FINLAND、`AR` 命中 ARABIA/BULGARIA、`TR` 命中 AUSTRIA、`RU` 命中 PERU。
- 英文国家/城市名用 `(?i:...)` 作用域，整条正则不加 `(?i)`（否则代码会大小写不敏感误伤）。
- 改完用代表性节点名验证正例与反例（至少含 `尼日利亚`、`印度尼西亚`、`白俄罗斯`、`澳大利亚`、`沙特阿拉伯`、`亚美尼亚`、`尼日尔`）。

## 规则格式

- 一行一条，`TYPE,value[,options]`；类型大写；域名一律小写。
- `DOMAIN-SUFFIX,example.com` 已包含所有子域；不要写 `*.example.com`（不会被匹配）。
- `DOMAIN-KEYWORD` 只在确有必要时使用，并确认不会误伤同缀站点。
- IP 规则用 `IP-CIDR,10.0.0.0/8,no-resolve` / `IP-CIDR6,...,no-resolve`；provider 镜像（`behavior: ipcidr`）用纯 CIDR。
- 新增条目放在对应分组的末尾或既有字母序位置，不新建分组标题。
- 保留原有注释与空行；`# 内容：`/`# 数量：` 头部的数量按实际规则行数（YAML 镜像包含被注释掉的规则行）更新。

## 研究纪律

1. 官方来源优先：官网帮助文档、官方 GitHub 仓库、官方状态页。
2. 交叉验证：对照成熟规则集（`v2fly/domain-list-community`、`blackmatrix7/ios_rule_script`、`Loyalsoldier/clash-rules`、上游 ACL4SSR）。
3. 每个新增域名必须可解析（DoH，避免本地 DNS 污染）：

   ```bash
   curl -s "https://cloudflare-dns.com/dns-query?name=<domain>&type=A" \
     -H 'accept: application/dns-json'
   ```

   返回 `"Status": 0` 且有 Answer 才可加入；CNAME-only 域名需给出解释。
4. 不凭记忆添加域名；不确定就不加，写进报告的"未采纳"。

## 校验

```bash
python3 -m unittest discover -s scripts/tests
/tmp/mihomo convert-ruleset domain text Clash/Ruleset/YouTube.list /tmp/check.mrs   # 列表
/tmp/mihomo convert-ruleset domain yaml Clash/Providers/Ruleset/YouTube.yaml /tmp/check.mrs  # 镜像
```

mihomo v1.19.34 的本地副本在 `/tmp/mihomo`（缺失时从 MetaCubeX/mihomo release 下载）。改动 provider/Ruleset 镜像后，按 CI 流程复现 `Clash/mrs/<name>_domain.mrs`（`scripts/gfwlist_parser.py` 的 split 逻辑），生成的二进制由 Lead 统一提交，Agent 不手写 mrs。

## 交付

- 提交信息用中文，写清每组新增域名与证据来源。
- 多文件改动走分支 + PR；单文件小改动可直接提交 `master`。
- 推送凭据：`/home/gmw/.config/acl4ssr/github-token`（0600，仓库外，禁止写入仓库或日志）。
- 不在仓库保留临时脚本、缓存或 `__pycache__`。

## 已知问题（未经授权不要顺手修）

- gfwlist 通配符规则被生成成 `DOMAIN-SUFFIX,*...`，在 mihomo/subconverter 中不生效（需改 `scripts/gfwlist_parser.py`）。
- IP provider 格式不一致：`ChinaIpV6.yaml`、`NetflixIP.yaml`、`GoogleCNProxyIP.yaml` 使用 `IP-CIDR(6),` 写法，作为 `behavior: ipcidr` provider 加载时会被丢弃；`ChinaIp`/`ChinaCompanyIp`/`AmazonIp` 用纯 CIDR，但解析器不识别纯 CIDR、不生成 mrs。
- 手写列表存在历史重复条目（`ProxyGFWlist`、`ProxyLite`、`Crypto`、`MIUIPrivacy`、`BanProgramAD` 等）。
- `Google_domain.mrs` 由 CI 下次运行自愈。
- `Clash/Ruleset/MOO.list`、`Clash/Providers/Ruleset/RemoteDesktop.yaml` 为空文件。
