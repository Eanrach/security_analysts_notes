# DinodasRAT 监测场景及处置建议

本文件是可交给 SOAR 编排的监测/处置流程，不是可直接加载的 Sigma YAML。IOC 与持久化行为来自文末公开分析；情报会过期，启用前请确认时效性和所覆盖的变种。

## 第一步：IOC 监控

对命中的网络 IOC 或文件哈希进入下一步。若日志里只出现对情报域名的通信，需要再判断实际解析/连接的 IP 是否为情报 IP：是则进入下一步；若域名被 sinkhole 到非情报地址，只能说明该主机尝试解析过可疑域名，不能据此认定 C2 已通联，可按内部流程通知相关人员后结束或降级观察。

**域名**

- `update.centos-yum.com`：Kaspersky 报告的 Linux 变种 C2 域名，解析到 `199.231.211.19`
- `update.microsoft-settings.com`：原笔记误写为 `update.microsoft-setting.com`（少了一个 `s`）；Kaspersky 报告指出它是 Windows 变种的 C2 域名，并与 Linux C2 共用 `199.231.211.19`

**IP**

- `199.231.211.19`

**MD5**

- `8138f1af1dc51cde924aa2360f12d650`
- `decd6b94792a22119e1b5a1ed99e8961`

**SHA-256（原笔记列出，本次在引用的公开报告中未复核）**

- `6302acdfce30cec5e9167ff7905800a6220c7dda495c0aae1f4594c7263a29b2`
- `57f64f170dfeaa1150493ed3f63ea6f1df3ca71ad1722e12ac0f77744fb1a829`

原笔记把四条哈希都列在 `HASHs` 下，其中前两条是 64 位 SHA-256、后两条是 32 位 MD5；这里按算法归位。两个 SHA-256 在用于阻断或高置信 IOC 之前，应回查样本库确认来源与时效。

## 第二步：寻找 DinodasRAT 运行痕迹

通过提前部署的主机 agent 或 EDR，在回溯窗口（例如 24 小时）内检查以下行为。先做资产基线对比，再判断是否异常。

### 文件/持久化路径

- `/etc/.netc.conf`：保存受害者标识、新旧 C2 等配置的隐藏配置文件，通常由恶意样本写入。
- `/etc/rc.local`：Ubuntu 的持久化方式；样本创建该文件或向其中追加自身路径，并可能执行 `chmod 777 /etc/rc.local`。
- `/lib/systemd/system/rc.local.service`（部分系统上等同 `/usr/lib/systemd/system/rc.local.service`）：样本写入或修改该 unit，使其启动 `/etc/rc.local`。
- `/etc/systemd/system/rc.local.service`：指向上述 unit 的软链接，使服务生效。
- `/etc/rc.d/rc.local`、`/etc/init.d/<SELF_FILE_NAME>`：RedHat/SysV 分支使用的开机脚本或服务脚本；这是原笔记未覆盖的变种行为。

### 关联命令（按实际产品版本变量替换）

- `ln -s /lib/systemd/system/rc.local.service /etc/systemd/system/`
- `chmod 777 /etc/rc.local`
- 在 SysV 分支还会出现 `mv /etc/ch.sh /etc/init.d/[SELF_FILE_NAME]`，随后对写入的 `init.d` 脚本执行 `chmod 777`。

如果同一主机同时出现对 `/etc/.netc.conf` 的异常创建/写入，以及对 `/etc/rc.local` 或 `rc.local.service` 的异常修改，并伴随相关进程/启动项变化，应高度怀疑已被 DinodasRAT 植入并进入持久化阶段。仅有 `rc.local` 相关操作也可能是正常运维、安装包或其他启动项配置；不能只凭单个文件改动判定失陷。原笔记中的 `/tmp/.netc.ini` 未在本次引用的 Kaspersky、Virus Bulletin 或 Check Point 分析中得到确认，建议先作为版本相关性线索单独验证，不要直接作为高置信判据。

## 第三步：阻断链接

在完成证据固定后，联动防火墙、DNS、代理等设备阻止受害主机访问上述 IOC，尤其是实际的上线 C2。若主机不是重要业务主机且已获得处置授权，可按应急预案隔离网络；不要只依赖 host 名屏蔽，因为恶意软件可能直接使用硬编码 IP 或更换域名。对已被篡改的 `rc.local`/systemd 项先留证再清除，并轮换可能已外泄的凭据。

## 第四步：通知人员处理/结束流程

通知相关人员进行应急响应与取证，确认持久化是否清除、是否存在横向移动或数据外泄，并反馈处理结果。IOC 会过期，清除了当前文件不代表主机已可信；应结合镜像/样本分析和重装建议收尾。

## 参考资料

- [Analysis of DinodasRAT Linux implant（Kaspersky Securelist）](https://securelist.com/dinodasrat-linux-implant/112284/)
- [A wild RAT appears: reversing DinodasRAT on Linux（Virus Bulletin 论文）](https://www.virusbulletin.com/uploads/pdf/conference/vb2024/papers/A-wild-RAT-appears-reversing-DinodasRAT-on-Linux.pdf)
- [Malware Spotlight: Linodas aka DinodasRAT for Linux（Check Point Research）](https://research.checkpoint.com/2024/29676/)
- [VirusTotal 样本行为](https://www.virustotal.com/gui/file/15412d1a6b7f79fad45bcd32cf82f9d651d9ccca082f98a0cca3ad5335284e45/behavior)
- [VirusShare 样本](https://virusshare.com/file?15412d1a6b7f79fad45bcd32cf82f9d651d9ccca082f98a0cca3ad5335284e45)
