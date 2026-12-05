# Wenxing Tools · Wenxing-Office-Collection

[简体中文](#简体中文) · [English](#english)

---

## 简体中文

一个给 Windows 用的「一体式小工具箱」（启动时自动提权，一次 UAC 之后不再问）：装软件、修驱动、清残留、看硬件、管进程、开服务器、部署本地 AI、改系统设置、升级系统，全都塞进一个单文件程序里。
作者：周书逸（独立开发者），文星是德灵 WenxingDeling 工作室 · 版本 `v1.1.zw`

产品主页：https://wenxing312.github.io/Wenxing-Tools/ （版本、功能与下载入口一页看完）

### 下载

| 版本 | 说明 | 文件 | 大小 | SHA256 |
| --- | --- | --- | --- | --- |
| 安装版 | 带安装向导，装到系统里，可在应用列表找到 | [Release 页下载](https://github.com/Wenxing312/Wenxing-Tools/releases/latest) | 637,520 B | `56dbe4db868dfbc69f7d17b1eeb9e0242d801ea52f146f6238dfa5b9be5c06ce` |
| U 盘系统版 | 解压到 U 盘即用，不写注册表 | [Release 页下载](https://github.com/Wenxing312/Wenxing-Tools/releases/latest) | 592,759 B | `10021fd81d9bd13340d051f69d944c37ccfb316ba633273214ca510a35b8f8b3` |
| 低误报版 | 不混淆、不加密字符串、不自签名，杀软误报率最低 | [Release 页下载](https://github.com/Wenxing312/Wenxing-Tools/releases/latest) | 489,310 B | `285ad4f10bd74e6cd8f8d1abc2d24b2161a73b1682610ebd307dbe26267127b5` |

官方下载入口：https://github.com/Wenxing312/Wenxing-Tools/releases/latest
国内备用直链（CDN，速度快但地址可能随批次变化）：
- 安装版 `https://aka.doubaocdn.com/s/790f43vcU5`
- U 盘版 `https://aka.doubaocdn.com/s/LUY95xxIeF`
- 低误报版 `https://aka.doubaocdn.com/s/y9IA7cJ86d`

不再提供微软商店版，但您仍能从仓库中下载 v1.0.zw 旧版本的 Store 版。

下载后请先算一遍哈希，和上表对不上就是被改过的包：

```powershell
Get-FileHash .\WenxingTools_Setup_v1.1.zw.exe -Algorithm SHA256
```

### 怎么验是不是官方包

打开程序 → 左侧「关于」，底部会显示两行：

- **构建指纹**：本批（v1.1.zw）`61009B76`（低误报版 `15C72789`）
- **文件校验**：显示「与登记值一致，是官方包」才是原包；显示「与登记值不符，可能被改动过」说明 exe 被替换过

### v1.1.zw 更新了什么

- **系统设置扩到 318 项**：12 个分类里 78 项改为直接读写注册表（开关 / 下拉 / 「− 数字 +」步进），点了立刻生效；其余 240 项仍是系统页面入口，可跨类搜索
- **内网穿透四路**：Cloudflare 临时隧道、Cloudflare 固定域名、frp 公共节点（内置 7 个 afrp.net 预设 + 节点自检，支持 tcp/udp）、ngrok 免费固定地址
- **启动自动提权**：整个进程只弹一次 UAC，改 HKLM 的设置项不再逐项要权限（不想提权可传 `--noelevate`）
- **低误报构建**：新增 `-Clean` 构建，不混淆、不加密字符串、不自签名，专治 360 一类启发式误报
- **关于页的「本版更新」修好了**：以前 changelog 没打进发布包，那行一直显示旧文案，现在按 `data\changelog.txt` 实时显示

### 它有什么

- **软件安装**：67 个常用软件勾选即装、所有软件实时清单、软件更新一页过关；中文名也能搜
- **驱动管理**：扫本机设备，缺驱动列出来，能装的一键装，也能装本地驱动包
- **程序管理**：卸载 + 清残留 + 清注册表索引，运行中的也能强制删
- **任务管理**：进程内存/CPU 占用、结束进程树、右键查文件位置
- **硬件配置 / 系统信息**：CPU、内存、显卡、磁盘、主板一次看全（进页前已后台预热，不用等）
- **磁盘管理**：分区、盘符、文件系统、容量；大文件扫描可按 100 MB / 500 MB / 1 GB 分档，还能一键复制清单
- **系统优化**：体检 / 查杀 / 内存 + 启动项管理；体检提醒可换行、分「需要处理 / 建议看一下」
- **网络**：加速体检、热点共享、局域网互传（带传输进度动画）、急速下载，四合一
- **本地 AI**：一键或详细部署 Ollama 模型，按内存与显存自动选档，模型只下到本机
- **服务器**：用这台电脑开我的世界（Java/基岩）、网站、远程主机，文件放哪个盘、服务器名自己定
- **内网穿透（四种，都不用自有域名）**：① Cloudflare 临时隧道（免注册，地址会变）② Cloudflare 固定域名（要自己域名）③ frp 公共节点（内置 7 个 afrp.net 免注册节点，支持 tcp/udp，我的世界联机用这个，带节点自检）④ ngrok 免费固定地址（免费账号送 1 个永久域名，重启不变）；断了自动重连，配置自动记住
- **系统设置**：12 个分类共 318 项，其中 **78 项可直接改真值**（开关/下拉/加减，读写注册表，点了就生效，不是跳转），其余 240 项是系统页面入口；左栏可跨类搜索；另有蓝牙管理、屏幕比例一键优化
- **系统升级（真执行）**：一键升级（官方安装助手，保留文件）、用 ISO 静默就地升级、一键换系统（保留文件 / 清空，走 systemreset）、备份个人文件；升级进度 live 跟 setupact.log
- **格式转换**：按文件头认真实格式，图片/表格/文本/压缩包直转

支持中文、英文、德文、法文、西班牙文、俄文、日文、阿拉伯文、希腊文、文言文十种界面语言。

### 系统要求

- Windows 7 / 8 / 8.1 / 10 / 11，一个安装包通吃：安装时自动检测系统版本，写进 `data\winver.txt`，主程序按它选运行分支。
- 需要 .NET Framework 4.0 以上（Win8 起系统自带）。Win7 上玻璃主题会自动关掉。
- 系统版本号读注册表，不依赖程序清单，老系统上不会被认错。

### 版权

版权所有 © 2026 周书逸 · 文星是德灵 WenxingDeling 工作室，**保留所有权利**。
允许下载使用、原样转发完整原包；禁止修改后再发布、改名换壳、冒充官方、商业售卖。
完整条款见仓库里的 [LICENSE](LICENSE)。

### 被杀软报毒怎么办

这软件没买代码签名证书，又是「启动就要管理员 + 会下载 cloudflared/ngrok/frpc + 改注册表」的工具，360、火绒这类看重行为的引擎很容易先判可疑（QVM 启发式）。本机 Windows Defender 扫混淆版和干净版都是 `found no threats`，但各家判定标准不一样。

- **换低误报版**：`WenxingTools_v1.1.zw_clean.zip` 是不混淆、不加密字符串、不自签名的构建，误报率明显更低，功能完全一样。
- **就地加白**：360 弹窗时选「信任此程序」；已经被隔离就去「恢复区」恢复，再把整个文件夹（不只是 exe，还有 `data\`、`apps\`、`servers\`）加进信任区。
- **提交误报**：360 的「可疑文件上报」/ open.soft.360.cn，一般 1–3 个工作日入库。注意每次重新打包哈希都会变，新包需要重新报一次。
- **学校机房**：如果装的是 360 天擎企业版，学生端通常没权限加白，这种情况只能找机房管理员，或者用教师机/WinPE 环境跑。

---

## English

An all-in-one toolbox for Windows that elevates itself at launch, so you see exactly one UAC prompt and never again. Install software, fix drivers, clean leftovers, inspect hardware, manage processes, run servers, deploy local AI models, tweak system settings and upgrade Windows, all packed into one single-file program.

Author: Zhou Shuyi (independent developer), Wenxing Deling Studio · Version `v1.1.zw`

Product page: https://wenxing312.github.io/Wenxing-Tools/ (overview, features and download entry on one page)

### Download

| Edition | What it is | File | Size | SHA256 |
| --- | --- | --- | --- | --- |
| Setup | Guided installer, registers the app so it shows up in your app list | [Download from Release](https://github.com/Wenxing312/Wenxing-Tools/releases/latest) | 637,520 B | `56dbe4db868dfbc69f7d17b1eeb9e0242d801ea52f146f6238dfa5b9be5c06ce` |
| USB portable | Unzip to a USB stick and run, writes nothing to the registry | [Download from Release](https://github.com/Wenxing312/Wenxing-Tools/releases/latest) | 592,759 B | `10021fd81d9bd13340d051f69d944c37ccfb316ba633273214ca510a35b8f8b3` |
| Low false-positive | No obfuscation, no encrypted strings, no self-signing; lowest antivirus false-positive rate | [Download from Release](https://github.com/Wenxing312/Wenxing-Tools/releases/latest) | 489,310 B | `285ad4f10bd74e6cd8f8d1abc2d24b2161a73b1682610ebd307dbe26267127b5` |

Official download page: https://github.com/Wenxing312/Wenxing-Tools/releases/latest
Mainland China mirror (CDN, faster but the links may change per batch):
- Setup: `https://aka.doubaocdn.com/s/790f43vcU5`
- USB portable: `https://aka.doubaocdn.com/s/LUY95xxIeF`
- Low false-positive: `https://aka.doubaocdn.com/s/y9IA7cJ86d`

The Microsoft Store edition is no longer published, but the v1.0.zw Store build is still available from this repository.

Always hash the file you downloaded. If it does not match the table above, the package was modified:

```powershell
Get-FileHash .\WenxingTools_Setup_v1.1.zw.exe -Algorithm SHA256
```

### How to verify an official package

Open the app and click **About** in the left sidebar. Two lines appear at the bottom:

- **Build fingerprint**: this batch (v1.1.zw) is `61009B76` (`15C72789` for the low false-positive build)
- **File check**: "matches the registered value, official package" means the file is authentic; "does not match the registered value, possibly modified" means the executable was swapped

### What is new in v1.1.zw

- **System settings expanded to 318 entries**: 78 of the 12 categories now read and write the registry directly (toggles, drop-downs, minus/number/plus steppers) and apply immediately; the other 240 remain entry points to the matching Windows page, with cross-category search
- **Four tunneling options**: temporary Cloudflare tunnel, Cloudflare with your own domain, public frp nodes (7 built-in afrp.net presets, node self-test, tcp/udp), and a free fixed address from ngrok
- **Automatic elevation at launch**: one UAC prompt for the whole process, so changing HKLM settings no longer asks per item (pass `--noelevate` to opt out)
- **Low false-positive build**: a new `-Clean` build without obfuscation, encrypted strings or self-signing, aimed at heuristic engines such as 360 Total Security
- **Fixed the "what changed in this version" panel on the About page**: the changelog used to be left out of release packages, so the panel kept showing old text; it now reads `data\changelog.txt` at runtime

### Features

- **Software installer**: tick any of 67 common programs to install, live inventory of everything installed, updates handled on one page, Chinese names searchable
- **Driver manager**: scans local devices, lists missing drivers, installs what is available in one click, also accepts local driver packages
- **Program manager**: uninstall, remove leftovers, clean registry traces, force-delete files in use
- **Task manager**: per-process memory and CPU usage, kill process trees, jump to the executable location from the context menu
- **Hardware and system info**: CPU, RAM, GPU, disks and motherboard in one view, preloaded in the background before you open the page
- **Disk manager**: partitions, drive letters, file systems, capacity; large-file scan with 100 MB / 500 MB / 1 GB buckets and one-click copy of the list
- **System optimization**: health check, malware sweep, memory and startup-item management; findings wrap onto new lines and are grouped into "needs action" and "worth a look"
- **Network**: speed check, hotspot sharing, LAN file transfer with progress animation, and a download accelerator, four in one
- **Local AI**: one-click or detailed Ollama deployment, automatically picks a model size from available RAM and VRAM, models are downloaded to this machine only
- **Servers**: host Minecraft (Java and Bedrock), websites and remote hosts from this computer, with a choice of data drive and server name
- **Tunneling (four options, none require your own domain)**: (1) temporary Cloudflare tunnel, no signup, address changes; (2) Cloudflare with your own domain; (3) public frp nodes, 7 built-in afrp.net nodes without signup, tcp and udp, the recommended choice for Minecraft multiplayer, with node self-test; (4) ngrok free fixed address, one permanent domain on a free account that survives restarts. Reconnects automatically when the tunnel drops and remembers your configuration
- **System settings**: 318 entries in 12 categories, **78 of which write real values** (toggles, drop-downs, steppers, straight to the registry, applied on click rather than opening a page), the remaining 240 open the matching Windows page; cross-category search in the left column, plus Bluetooth management and a one-click screen scaling preset
- **Windows upgrade (actually performed)**: one-click upgrade through the official assistant with files kept, silent in-place upgrade from an ISO, full reset with or without keeping files through systemreset, and personal file backup; progress tails setupact.log live
- **Format converter**: detects the real format from file headers and converts images, spreadsheets, text and archives directly

The interface ships in ten languages: Chinese, English, German, French, Spanish, Russian, Japanese, Arabic, Greek and Classical Chinese.

### System requirements

- Windows 7 / 8 / 8.1 / 10 / 11 from a single installer: the setup detects the OS version, writes it to `data\winver.txt`, and the main program picks its run branch from that file
- .NET Framework 4.0 or later (bundled with Windows 8 and newer). The glass theme is disabled automatically on Windows 7
- The OS version is read from the registry rather than the manifest, so older systems are never misidentified

### License

Copyright © 2026 Zhou Shuyi · Wenxing Deling Studio. **All rights reserved.**

Downloading, using and redistributing the complete original package unmodified is permitted. Republishing modified builds, renaming or rebranding, impersonating the official release and commercial resale are prohibited. See [LICENSE](LICENSE) for the full terms.

### Antivirus false positives

The app ships without a code-signing certificate, and it requests administrator rights at launch, downloads cloudflared/ngrok/frpc and writes to the registry. Behaviour-based engines such as 360 Total Security and Huorong therefore tend to flag it first (QVM heuristics). Windows Defender reports `found no threats` for both the obfuscated and the clean build on the author machine, but every vendor applies its own rules.

- **Use the low false-positive build**: `WenxingTools_v1.1.zw_clean.zip` is built without obfuscation, encrypted strings or self-signing. It has a noticeably lower false-positive rate and identical functionality.
- **Whitelist in place**: choose "trust this program" in the 360 popup. If the file was already quarantined, restore it from the quarantine area and add the whole folder to the exclusion list, not just the executable: `data\`, `apps\` and `servers\` matter too.
- **Report the false positive**: use the 360 suspicious-file submission form or open.soft.360.cn. Vendor processing usually takes one to three business days. Note that every rebuild changes the hash, so each new package has to be reported again.
- **School computer labs**: if the lab runs 360 Tianqing Enterprise, student accounts usually cannot add exclusions. In that case ask the lab administrator, or run the app on a teacher machine or from WinPE.