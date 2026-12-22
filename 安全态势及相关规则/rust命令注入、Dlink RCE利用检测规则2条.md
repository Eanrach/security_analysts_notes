以下两条均为可直接校验的 Sigma 规则，字段约定见 [README](README.md)。第一条由原来的裸正则改写而来，使用了新的 UUID；第二条保留原 UUID，修正了无法解析的空白字符并重写了检测条件。

## CVE-2024-24576利用

CVE-2024-24576（BatBadBut）影响 Windows 上 Rust 标准库 1.77.2 之前的版本：当程序通过 `std::process::Command` 执行 `.bat`/`.cmd` 并把不可信输入作为参数时，Rust 生成给 `cmd.exe` 的命令行可被参数中的引号或 `%...%` 变量展开突破。它不是“任意 Rust 进程都会中招”的通用命令注入；需要同时满足 Windows、执行批处理文件、不可信参数三个条件，单靠进程命令行也无法确认调用方是 Rust。

原笔记只有一条不是 Sigma 的 PCRE：内联 `(?i)` 前置写法不通用，`\\"` 的部分约束把 `&calc` 这类无空格命令排除在外，也无法检查规则语法。下面将其改为 `process_creation` 规则：进程映像是 `cmd.exe`，命令行包含 `/c` 与批处理扩展名，并出现 CVE 公布的两种逃逸形态：

- 反斜杠转义的双引号后跟 `cmd.exe` 元字符，例如 `\"&calc.exe`；这对应参数中含 `"` 的经典注入；
- `%CMDCMDLINE%` 或其子串展开形式，例如 `%CMDCMDLINE:~-1%&calc.exe`，利用变量展开先于引号解析。

这是基于进程命令行的启发式检测。正常批处理也可能带转义引号和 `&`，应结合父进程、脚本路径、发起用户及业务白名单复核。

修复与缓解：将使用脆弱的 Rust 工具链/依赖的应用升级到使用 Rust 1.77.2 或更高版本重新构建；更根本的是不要把不可信输入传给 `.bat`/`.cmd`，或避免在 Windows 上以批处理作为命令入口。检测前置条件是开启 Windows 进程创建命令行审计或 EDR 的命令行遥测。

```
title: Potential CVE-2024-24576 Rust Batch File Argument Injection
id: 1385f3ce-e36b-4f12-ba60-a51fe7a60942
status: test
description: Detects cmd.exe command lines consistent with CVE-2024-24576 BatBadBut argument injection, where a Rust program invokes a .bat or .cmd file and an argument contains a backslash-escaped double quote followed by a cmd.exe metacharacter, or a CMDCMDLINE variable expansion. Heuristic; review the caller and script.
references:
    - https://blog.rust-lang.org/2024/04/09/cve-2024-24576/
    - https://flatt.tech/research/posts/batbadbut-you-cant-securely-execute-commands-on-windows/
    - https://nvd.nist.gov/vuln/detail/CVE-2024-24576
    - https://programlife.net/2024/04/14/cve-2024-24576-rust-command-injection-vulnerability/
author: Eanrach
date: 2024-05-13
modified: 2026-12-22
tags:
    - attack.execution
    - attack.t1059.003
    - cve.2024-24576
logsource:
    category: process_creation
    product: windows
detection:
    selection_image:
        Image|endswith: '\cmd.exe'
    selection_cmd:
        CommandLine|contains: '/c'
    selection_batch:
        CommandLine|contains:
            - '.bat'
            - '.cmd'
    selection_pattern:
        CommandLine|re: '(?i)(?:\\" *(?:&|\||>|<|\(|\))|%CMDCMDLINE(?::[^%]+)?%)'
    condition: selection_image and selection_cmd and selection_batch and selection_pattern
falsepositives:
    - Legitimate batch-file launchers whose arguments contain embedded quotes followed by shell operators
    - Build, installer or administrative scripts that intentionally compose cmd.exe command lines
level: high
```

参考：[Rust 安全公告](https://blog.rust-lang.org/2024/04/09/cve-2024-24576/)、[BatBadBut 技术分析](https://flatt.tech/research/posts/batbadbut-you-cant-securely-execute-commands-on-windows/)、[原笔记引用的漏洞分析](https://programlife.net/2024/04/14/cve-2024-24576-rust-command-injection-vulnerability/)。

## CVE-2024-3273利用

D-Link 多款 NAS 的 `/cgi-bin/nas_sharing.cgi` 存在硬编码后门账号与 `system` 参数命令注入。原始研究给出的请求形式是：

```
GET /cgi-bin/nas_sharing.cgi?user=messagebus&passwd=&cmd=15&system=<BASE64命令>
```

后续公开 Nuclei 模板还使用了另一组硬编码凭据并把 `system` 设为命令的 Base64。机制仍然是：访问 `nas_sharing.cgi`，带 `passwd=`、`cmd=15`，并在 `system` 中放入非空值。旧规则要求 URL 中出现固定的连续子串 `user=messagebus&passwd=&cmd=15&system=`，无法匹配另一组凭据、参数重排或中间插入其他参数；同时 `response.body|contains: root` 会把任何包含 “root” 的网页都当成成功，而执行 `id` 以外的命令时响应又不一定包含该词。YAML 还因整段缩进使用不间断空格而解析失败。

新规则只要求 GET、正确路由、`cmd=15`、存在 `passwd` 参数且 `system` 非空，不再绑定单一凭据或参数顺序，也不依赖响应正文。若需确认命令执行成功，可对同源响应另行要求 `status: 200` 且 `response_body` 包含 `uid=0(root)`（或 `uid=<数字>(<名称>) gid=<数字>` 等命令输出特征），但不要把 `root` 作为唯一关键字。

```
title: D-Link NAS CVE-2024-3273 Command Injection via nas_sharing.cgi
id: d8e3702d-35d5-4adc-9724-2a1a9a75b64d
status: test
description: Detects GET requests to the D-Link NAS nas_sharing.cgi handler with cmd=15, a passwd parameter and a non-empty system parameter, as used for command injection in CVE-2024-3273. Matching is independent of which hardcoded backdoor credentials were sent.
references:
    - https://www.freebuf.com/news/397297.html
    - https://github.com/adhikara13/CVE-2024-3273
    - https://github.com/netsecfish/dlink
    - https://supportannouncement.us.dlink.com/security/publication.aspx?name=SAP10383
author: Eanrach
date: 2024-05-13
modified: 2026-12-22
tags:
    - attack.initial-access
    - attack.execution
    - attack.t1190
    - cve.2024-3273
logsource:
    category: webserver
detection:
    selection_endpoint:
        method: GET
        url|contains: '/cgi-bin/nas_sharing.cgi?'
    selection_backdoor:
        url|contains|all:
            - 'cmd=15'
            - 'passwd='
    selection_command:
        url|re: '(?i)[?&]system=[^&]+'
    condition: selection_endpoint and selection_backdoor and selection_command
falsepositives:
    - Authorized vulnerability scanners or custom clients using the same CGI command and parameters for administration
level: critical
```

参考：[原始研究 netsecfish/dlink](https://github.com/netsecfish/dlink)、[Nuclei 模板](https://github.com/projectdiscovery/nuclei-templates/blob/main/http/cves/2024/CVE-2024-3273.yaml)、[D-Link 安全公告](https://supportannouncement.us.dlink.com/security/publication.aspx?name=SAP10383)、[FreeBuf 报道](https://www.freebuf.com/news/397297.html)。
