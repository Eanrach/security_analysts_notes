# 检测规则字段约定与维护说明

本目录中的规则以 Sigma 语法书写，YAML 代码块是规则本体，其余内容是对触发条件、关联方式和局限性的说明。Sigma 只定义检测逻辑，不负责把通用字段名映射到具体 SIEM；部署前需要按实际日志源完成字段映射，并回放样本验证。

## 字段约定

为了让同一类日志在不同规则中保持一致，本目录统一使用下列规范化字段。

### HTTP/Web 访问日志（`category: webserver`）

| 字段 | 含义 |
| --- | --- |
| `method` | HTTP 请求方法，如 `GET`、`POST` |
| `url` | 原始请求目标，包含路径和查询字符串；尽量保留接收到的百分号编码 |
| `status` | HTTP 响应状态码，整数，如 `403` |
| `cookie` | 请求头 `Cookie` 的值 |
| `set_cookie` | 响应头 `Set-Cookie` 的一个或多个值；多个值可拼接保存 |
| `user_agent` | 请求头 `User-Agent` 的值 |
| `request_body` | HTTP 请求体原文；上传类规则要求保留可检索的文件内容，不能只留摘要 |
| `response_body` | HTTP 响应体原文 |
| `src_ip` | 客户端地址，供告警关联使用（本目录 HTTP 规则不直接按该字段过滤） |

如果采集器先对 URL 或正文做了解码，应保证解码后的值仍能匹配规则中的明文字符串；对编码绕过敏感的规则同时写了明文和常见 URL 编码两种形式。若只保留摘要、哈希或解析后的参数，规则能力会下降，应先调整采集或另写对应字段的规则。

### 代理日志（`category: proxy`）

| 字段 | 含义 |
| --- | --- |
| `md5` | 文件 MD5，32 位十六进制字符串 |
| `src_ip` | 连接源地址 |
| `dst_ip` | 连接目的地址 |
| `domain` | 访问或解析的域名，已规范化为小写主机名 |

### Windows 进程创建日志（`category: process_creation`，`product: windows`）

使用 Sigma 通用 Windows 字段 `Image`（进程映像路径）和 `CommandLine`（包含参数的完整命令行）。需要开启命令行审计或由 EDR 提供等价字段。

## 从旧字段迁移

早期笔记中同一语义的字段有多种写法。本目录已统一为：

| 旧写法 | 现统一字段 |
| --- | --- |
| `URL`、`url` | `url` |
| `method` | `method` |
| `status`、`response.status` | `status` |
| `cookie`、`Cookie` | `cookie` |
| `Set-Cookie` | `set_cookie` |
| `headers` 中匹配 `User-Agent` | `user_agent` |
| `httpbody`、`http.body` | `request_body` |
| `response.body` | `response_body` |
| `fileHash` | `md5` |
| `sourceIP` | `src_ip` |
| `destIP` | `dst_ip` |

如果现有平台坚持使用旧字段名，请在解析层建立别名，或在复制规则后统一批量替换；不要把同一规则的字段混用两套命名。LvtLocker 的 `md5` 字段只存 MD5，不要与 SHA-1/SHA-256 字段混放。

## 校验与状态

- 本次修订日期：2026-12-22。
- 15 条 YAML 规则均已通过 PyYAML 6.0.5 解析，以及 sigma-cli 4.2.0 / pySigma 2.5.0 的 `sigma check` 语法、检测条件和修饰符校验；另检查了规则 `id` 唯一性和日期格式。
- 使用 pySigma 的规则匹配器回放了 88 个合成正/反例（覆盖每条规则及常见编码变体），全部断言通过；同一批规则也成功编译为 Splunk SPL 与 Elasticsearch Lucene 查询。合成样本只验证规则逻辑，不代替真实日志回放。
- 上述检查只证明规则结构有效，不代表字段存在、后端转换完全等价或已在生产数据上验证。`status: test` 是有意保留的：请用目标平台的正常流量与构造样本回放后再升级状态。
- `level` 是建议的告警级别。关于漏洞严重性、检测置信度、业务白名单的取舍应在部署时结合资产与日志质量调整。

## 本次修订的注意事项

- 修正了无法解析的 YAML（嵌套单引号、制表符、不间断空格）、不符合命名空间的标签、斜杠日期和重复的规则 UUID。
- 统一了字段名，并收紧了大量依赖短关键字或要求过窄请求格式的条件；具体变化见各规则前后的文字说明。
- CrushFTP 的 `GET /WebInterface/` 匿名会话获取是正常行为，只作为上下文规则保留，不能单独作为入侵告警；应重点关注带 `<INCLUDE>` 的模板注入请求。
- LvtLocker 的 IOC 规则现在对文件 MD5 与网络 IOC 使用 OR，以覆盖只有一个侧面的日志；单条 IOC 命中不等同于已发生勒索加密，需要与下方 TerraMaster 利用规则或主机侧行为关联。
- 规则以原始请求/响应内容可检索为前提。若日志缺少请求体、响应体或 Cookie，请依据文中的替代建议补充数据源，而不要直接启用依赖缺失字段的规则。
