\# Wenxing Tools · Wenxing-Office-Collection



一个给 Windows 11 用的「一体式小工具箱」：装软件、修驱动、清残留、看硬件、管进程、分区和网络，全都塞进一个单文件程序里。

作者：周书逸（初一生），文星是德灵 WenxingDeling 工作室 · 版本 `v1.0.zw`



\*An all-in-one little toolbox for Windows 11: installing software, repairing drivers, cleaning leftovers, checking hardware, managing processes, partitioning and networking — all packed into a single-file program.\*

\*Author: Zhou Shuyi (a first-year middle schooler), WenxingDeling Studio · Version `v1.0.zw`\*



\## 下载



\*Downloads\*



| 版本 | 说明 | 文件 | 大小 | SHA256 |

| --- | --- | --- | --- | --- |

| 安装版 | 带安装向导，装到系统里，可在应用列表找到 | 在 文件 中下载 | 536,144 B | `d45297bcca19e7ac3bbf7914e1fd76da92afcd60d01925df09294ed43e206bb1` |

| 商店版 | 给商店上架用的同源版本 | 在 文件 中下载 | 536,144 B | `fe6736e96d3da6f0a9d7ab2f08bfa5292a976b404b71e1eccf72c4501bb57f93` |

| U 盘绿色包 | 解压即用，不写注册表 | 在 文件 中下载 | 494,789 B | `f38f2f79dbd89a1ad1d246d751a51e7603934517fd4c26d04c64151d6ef7119c` |



\*English:\*



| Version | Description | File | Size | SHA256 |

| --- | --- | --- | --- | --- |

| Installer | Comes with a setup wizard, installs into the system and shows up in the app list | Download from Files | 536,144 B | `d45297bcca19e7ac3bbf7914e1fd76da92afcd60d01925df09294ed43e206bb1` |

| Store build | Same source build, prepared for Store submission | Download from Files | 536,144 B | `fe6736e96d3da6f0a9d7ab2f08bfa5292a976b404b71e1eccf72c4501bb57f93` |

| USB portable | Extract and run, no registry writes | Download from Files | 494,789 B | `f38f2f79dbd89a1ad1d246d751a51e7603934517fd4c26d04c64151d6ef7119c` |



下载后请先算一遍哈希，和上表对不上就是被改过的包：



\*After downloading, compute the hash first — if it doesn't match the table above, the file has been modified:\*



```powershell

Get-FileHash .\\WenxingTools\_Setup\_v1.0.zw.exe -Algorithm SHA256

```



\## 怎么验是不是官方包



\*How to verify it's an official build\*



打开程序 → 左侧「关于」，底部会显示两行：



\*Open the app → "About" on the left panel; two lines are shown at the bottom:\*



\- \*\*构建指纹\*\*：安装版/绿色包 `6F3F44FE`，商店版 `7435DF89`

&#x20; <br>\*Build fingerprint: `6F3F44FE` for the installer / portable build, `7435DF89` for the Store build\*

\- \*\*文件校验\*\*：显示「与登记值一致，是官方包」才是原包；显示「与登记值不符，可能被改动过」说明 exe 被替换过

&#x20; <br>\*File check: only "Matches the registered value — official build" means an original package; "Does not match — the file may have been modified" means the exe has been swapped\*



\## 它有什么



\*What it does\*



\- \*\*软件安装\*\*：常用软件勾选即装、所有软件实时清单、软件更新一页过关

&#x20; <br>\*Software install: tick common apps and they install, live list of all software, software updates all on one page\*

\- \*\*驱动管理\*\*：扫本机设备，缺驱动列出来，能装的一键装，也能装本地驱动包

&#x20; <br>\*Driver manager: scans local devices, lists the missing drivers, installs usable ones in one click, and can install local driver packages too\*

\- \*\*程序管理\*\*：卸载 + 清残留 + 清注册表索引，运行中的也能强制删

&#x20; <br>\*Program manager: uninstall + clean leftovers + clean registry entries; running programs can be force-removed as well\*

\- \*\*任务管理\*\*：进程内存/CPU 占用、结束进程树、右键查文件位置

&#x20; <br>\*Task manager: per-process memory / CPU usage, kill process trees, right-click to reveal the file location\*

\- \*\*硬件配置 / 系统信息\*\*：CPU、内存、显卡、磁盘、主板一次看全

&#x20; <br>\*Hardware / System info: CPU, memory, GPU, disks and motherboard all at a glance\*

\- \*\*磁盘管理\*\*：分区、盘符、文件系统、容量；大文件扫描可按 100 MB / 500 MB / 1 GB 分档，还能一键复制清单

&#x20; <br>\*Disk manager: partitions, drive letters, file systems, capacity; large-file scan can filter at 100 MB / 500 MB / 1 GB and copy the whole list in one click\*

\- \*\*系统优化\*\*：体检 / 查杀 / 内存 + 启动项管理（禁用只是移走，随时能启用回来）

&#x20; <br>\*System optimization: health check / malware scan / memory plus Start-up manager (disabling only moves the entry away, it can be re-enabled anytime)\*

\- \*\*网络共享 / 网络加速 / 急速下载\*\*：Wi-Fi 热点、DNS 实测切换、多线程断点续传

&#x20; <br>\*Network sharing / Network boost / Fast download: Wi-Fi hotspot, measured DNS switching, multi-threaded downloads with resume\*

\- \*\*格式转换\*\*：按文件头认真实格式，图片/表格/文本/压缩包直转

&#x20; <br>\*Format conversion: detects the real format from the file header; images / spreadsheets / text / archives convert directly\*



支持中文、英文、德文、法文、西班牙文、俄文、日文、阿拉伯文、希腊文、文言文十种界面语言。



\*Ten interface languages: Chinese, English, German, French, Spanish, Russian, Japanese, Arabic, Greek and Classical Chinese.\*



\## 版权



\*Copyright\*



版权所有 © 2026 周书逸 · 文星是德灵 WenxingDeling 工作室，\*\*保留所有权利\*\*。

允许下载使用、原样转发完整原包；禁止修改后再发布、改名换壳、冒充官方、商业售卖。

完整条款见仓库里的 \[LICENSE](LICENSE)。



\*Copyright © 2026 Zhou Shuyi · WenxingDeling Studio. \*\*All rights reserved.\*\*\*

\*Downloading and using it, and passing on the complete unmodified package, are allowed; republishing modified builds, renaming or repackaging them, impersonating the official release, or selling them are not.\*

\*See \[LICENSE](LICENSE) in this repository for the full terms.\*

