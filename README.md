# HookNext

**中文** | [English](README_EN.md)

### [官网与使用文档 · hooknext.me](https://hooknext.me)

[下载最新版](https://github.com/littleWhiteDuck/HookNextHome/releases) · [快速上手](https://hooknext.me/docs/getting-started/first-hook) · [开发路线图](https://hooknext.me/docs/roadmap)

HookNext 是一款 Android 应用 Hook 配置与记录分析工具。无需编写代码，即可创建规则、调整参数与返回值，或观察应用的运行行为。

在手机上配置，在横屏大屏上展开阅读，也可以通过局域网浏览器管理配置与记录。本仓库提供项目介绍和基础教程，不包含 Android 客户端源码。

## 功能概览

| 你想做什么 | HookNext 提供的功能 |
| --- | --- |
| 配置应用行为 | 修改返回值、参数和字段，按条件执行规则 |
| 观察运行过程 | 记录方法调用，按需开启算法、界面、剪贴板、文件等扩展 |
| 阅读与整理记录 | 分类浏览、折叠重复记录、搜索、筛选、标记和导出 |
| 查找配置目标 | 浏览 DEX 类、方法和字段，导入成员签名 |
| 备份与迁移 | 备份、恢复、导入和分享配置，迁移 SimpleHook 自定义配置 |
| 在大屏继续工作 | 横屏分栏阅读，Web 标签页、子配置弹层和记录悬浮多窗 |
| 连接其他工具 | 使用兼容的 MCP 客户端，导出 Frida 脚本 |

## 界面预览

以下截图来自当前版本，内容仅使用 HookTest 测试数据。手机展示竖屏，大屏展示横屏；有底栏的主页面采用液态玻璃悬浮底栏。点击缩略图可查看原图。

<div align="center">
<table>
<tr>
<td align="center"><a href="screenshots/phone-home.webp"><img src="screenshots/phone-home.webp" alt="配置管理" width="200"></a><br><strong>配置管理</strong><br><sub>集中管理目标应用，开关与常用操作一目了然</sub></td>
<td align="center"><a href="screenshots/phone-editor.webp"><img src="screenshots/phone-editor.webp" alt="Hook 编辑器" width="200"></a><br><strong>Hook 编辑器</strong><br><sub>选择模式，填写方法、参数和值</sub></td>
</tr>
<tr>
<td align="center"><a href="screenshots/phone-extension.webp"><img src="screenshots/phone-extension.webp" alt="扩展配置" width="200"></a><br><strong>扩展配置</strong><br><sub>按需要开启记录与观察能力</sub></td>
<td align="center"><a href="screenshots/phone-record.webp"><img src="screenshots/phone-record.webp" alt="记录卡片详情" width="200"></a><br><strong>记录卡片详情</strong><br><sub>分区阅读输入、输出与调用信息</sub></td>
</tr>
<tr>
<td colspan="2" align="center"><a href="screenshots/landscape-home.webp"><img src="screenshots/landscape-home.webp" alt="横屏配置管理" width="520"></a><br><strong>横屏配置管理</strong><br><sub>液态玻璃悬浮底栏，配置与编辑页面左右展开</sub></td>
</tr>
<tr>
<td colspan="2" align="center"><a href="screenshots/landscape-records.webp"><img src="screenshots/landscape-records.webp" alt="横屏记录阅读" width="520"></a><br><strong>横屏记录阅读</strong><br><sub>同时查看列表与详情，便于查找和对照</sub></td>
</tr>
</table>
</div>

<details>
<summary>日志折叠与记录统计</summary>

<div align="center">
<table>
<tr>
<td align="center"><a href="screenshots/landscape-record-folding.webp"><img src="screenshots/landscape-record-folding.webp" alt="重复记录折叠" width="520"></a><br><strong>重复记录折叠</strong><br><sub>显示重复次数，展开后查看每次记录的时间与状态</sub></td>
</tr>
<tr>
<td align="center"><a href="screenshots/landscape-record-statistics.webp"><img src="screenshots/landscape-record-statistics.webp" alt="独立记录统计" width="520"></a><br><strong>独立记录统计</strong><br><sub>查看记录概览、类型和应用分布，以及保留策略</sub></td>
</tr>
</table>
</div>

</details>

<details>
<summary>长按菜单、设置与界面缩放</summary>

<div align="center">
<table>
<tr>
<td align="center"><a href="screenshots/phone-home-actions.webp"><img src="screenshots/phone-home-actions.webp" alt="应用卡片长按菜单" width="200"></a><br><strong>应用卡片长按菜单</strong><br><sub>启动、查看信息、调整顺序和管理配置；重启与强停需要特权模式</sub></td>
<td align="center"><a href="screenshots/phone-record-summary.webp"><img src="screenshots/phone-record-summary.webp" alt="按类型汇总" width="200"></a><br><strong>按类型汇总</strong><br><sub>选择记录类别，继续查看具体内容</sub></td>
</tr>
<tr>
<td align="center"><a href="screenshots/phone-settings.webp"><img src="screenshots/phone-settings.webp" alt="设置首页" width="200"></a><br><strong>设置首页</strong><br><sub>选择工作模式，进入外观、备份和远程访问设置</sub></td>
<td align="center"><a href="screenshots/phone-appearance.webp"><img src="screenshots/phone-appearance.webp" alt="界面缩放" width="200"></a><br><strong>界面缩放</strong><br><sub>按设备和阅读习惯调整比例，图中为 90%</sub></td>
</tr>
</table>
</div>

</details>

<details>
<summary>Web 工作台、子配置弹层与悬浮多窗</summary>

<div align="center">
<table>
<tr>
<td align="center"><a href="screenshots/web-workbench.webp"><img src="screenshots/web-workbench.webp" alt="Web 工作台" width="520"></a><br><strong>Web 工作台</strong><br><sub>在浏览器标签页中管理 HookTest 配置</sub></td>
</tr>
<tr>
<td align="center"><a href="screenshots/web-extension-popover.webp"><img src="screenshots/web-extension-popover.webp" alt="扩展子配置弹层" width="520"></a><br><strong>扩展子配置弹层</strong><br><sub>在当前页面展开相关选项，完成后保存配置</sub></td>
</tr>
<tr>
<td align="center"><a href="screenshots/web-record-windows.webp"><img src="screenshots/web-record-windows.webp" alt="记录悬浮多窗" width="520"></a><br><strong>记录悬浮多窗</strong><br><sub>保留列表，将完整记录与输入、输出字段分窗对照</sub></td>
</tr>
</table>
</div>

</details>

## 教程导航

- [安装与激活](#安装与激活)
- [用 HookTest 完成第一次测试](#用-hooktest-完成第一次测试)
- [自定义 Hook 配置](#自定义-hook-配置)
- [扩展配置](#扩展配置)
- [记录查看与管理](#记录查看与管理)
- [DEX 浏览器与签名导入](#dex-浏览器与签名导入)
- [备份、分享与迁移](#备份分享与迁移)
- [Web 工作台与 MCP](#web-工作台与-mcp)
- [外观与界面缩放](#外观与界面缩放)
- [常见问题](#常见问题)

## 安装与激活

HookNext 支持 Android 8.0 及以上。执行 Hook 需要兼容的 Xposed 环境，例如 LSPosed。

1. 从本仓库的 [Releases](https://github.com/littleWhiteDuck/HookNextHome/releases) 下载 APK 并安装。
2. 在框架管理器中启用 HookNext，将准备测试的应用加入模块作用域。
3. 首次启用模块时，按框架管理器提示完成必要的重启。
4. 打开 HookNext，选择适合设备的工作模式并完成授权。

| 模式 | 需要准备什么 |
| --- | --- |
| Root | 可用的 Root 环境，并授予 HookNext 权限 |
| Shizuku | 启动 Shizuku，并授权 HookNext |
| 普通模式 | 按应用提示授予所需的目录访问权限，能力受系统限制 |

工作模式负责文件访问，不能替代 Xposed 环境。部分框架支持 HookNext 辅助请求作用域，可能仍需你确认；不支持时请手动设置。

更新可直接安装新版 APK，或在「设置 → 关于」中检查。升级前建议备份，升级后完全重启目标应用。

[完整说明：环境要求](https://hooknext.me/docs/getting-started/requirements) · [下载与安装](https://hooknext.me/docs/getting-started/download) · [工作模式](https://hooknext.me/docs/configuration/modes)

## 用 HookTest 完成第一次测试

先用一条只读记录规则验证流程。安装并打开 HookTest，确认包名为 `me.duck.hooktest`，并已加入 HookNext 的模块作用域。

1. 在 HookNext 首页打开添加入口，选择 HookTest；已经添加过的应用可直接打开卡片。
2. 进入配置，新建一条 Hook，填写下面的内容。
3. 启用规则，保存应用配置，确认写入成功，再开启首页的应用开关。
4. 完全关闭并重新打开 HookTest，首页基础 Hook 检查会触发该方法。
5. 回到 HookNext「记录」页刷新，按应用找到 HookTest，查看返回值记录。

| 字段 | 内容 |
| --- | --- |
| Hook 模式 | 记录返回值 |
| 类名 | `me.duck.hooktest.MainActivity` |
| 方法名 | `getReturnValue` |
| 参数类型 | 留空（无参方法） |

仅启用这条记录规则时，返回值为“默认的返回值”或 `defaultValue`，取决于 HookTest 的界面语言。如果导入过其他测试规则，先关闭会修改该方法返回值的规则。不同 HookTest 版本若有变化，可用 DEX 浏览器核对成员。

**留意保存提示**：显示“已保存但未写入配置文件”时，编辑内容仍保留。先检查工作模式和授权，再重试同步；写入成功后完全重启目标应用。

[完整教程：第一次 HookTest 测试](https://hooknext.me/docs/getting-started/first-hook)

## 自定义 Hook 配置

先确认目标方法和实际数据，再选择要做的操作。长按首页应用卡片可以打开快捷菜单；重启、强制停止等操作需要相应特权工作模式。

| 目标 | 选择的模式 |
| --- | --- |
| 观察调用结果 | 记录返回值、记录参数值、记录参数和返回值 |
| 调整方法行为 | 修改返回值、修改参数值 |
| 跳过原方法 | 拦截方法执行（返回 `null`，需确认目标能够接受） |
| 调整字段 | 修改静态变量值、修改实例变量值 |
| 观察字段 | 记录静态变量值、记录实例变量值 |

### 从记录到修改

确认上一节的记录正常后，可在 HookTest 上尝试一条返回值修改规则：使用相同类名、方法名和空参数列表，选择「修改返回值」，值类型选 `STRING`，填写 `HookNext demo`。保存、确认写入并完全重启 HookTest 后，核对对应检查项显示的内容。

修改返回值可能跳过原方法，影响原有行为；本例仅用于测试应用。完成后关闭这条规则，恢复记录或继续测试其他场景。

### 填写规则时注意

- 类名、方法名、参数数量和参数类型必须与目标成员一致，特别注意同名重载。
- 修改参数时，按位置选择需要替换的参数，并填写匹配的值类型。
- 字符串、布尔值、数字、`null` 和 JSON 数据应选择对应的值类型；不要只依靠文本猜测类型。
- 实例字段需要绑定对象的方法或构造方法；根据需要选择执行前或执行后。
- 需要限制命中范围时，添加参数或返回值条件。先从“相等”条件开始，并用记录确认实际内容。
- 大小比较采用字符串比较，不能直接当作数值范围判断；通配符也会扩大命中范围，建议先用精确成员。

[完整教程：创建规则](https://hooknext.me/docs/custom-hook/create) · [Hook 模式](https://hooknext.me/docs/custom-hook/modes) · [条件与断言](https://hooknext.me/docs/custom-hook/conditions) · [JSON 数据](https://hooknext.me/docs/custom-hook/json-data)

## 扩展配置

扩展提供常用的观察与调整选项，无需逐个填写方法名。

1. 在「扩展」页添加 HookTest 或其他已获授权的测试应用。
2. 开启应用的扩展总开关，再开启需要的功能；只开子项、关闭总开关不会生效。
3. 展开子配置，按需调整记录堆栈、Base64、Hex 和大小限制等选项。
4. 保存并确认写入，完全重启目标应用，执行一次测试，然后刷新记录。

| 常见类别 | 用途 |
| --- | --- |
| 算法 | 观察 Base64、消息摘要、HMAC、加密解密的输入与输出 |
| 界面 | 观察 Toast、对话框、弹窗和点击信息 |
| 数据 | 观察 JSON、剪贴板、文件、Intent 等操作 |
| 其他调整 | 根据测试需要选择签名、WebView 等相关选项 |

建议一次只开启一两项，先确认结果，再扩大范围。不同应用使用的实现不同，扩展并不保证覆盖所有调用。

[完整教程：扩展功能](https://hooknext.me/docs/extensions) · [记录设置与子配置](https://hooknext.me/docs/extensions/settings)

## 记录查看与管理

记录由目标应用产生，回到 HookNext 刷新后导入阅读。一次测试推荐这样进行：

1. 按应用或类型进入记录列表，再用关键字、已读状态或标记缩小范围。
2. 打开单条记录，以卡片模式查看输入、输出、时间与相关调用信息。
3. 在列表显示选项中开启「折叠重复记录」，查看重复次数，需要时展开每次记录。
4. 标记重要内容，按当前需要选择导出范围，保存为可读文本或 JSON。
5. 需要清理时使用记录菜单；手动删除后可使用界面提供的撤销入口。

折叠只改变展示，不会丢弃重复记录；每次记录保留各自的时间、已读和标记状态。删除本地记录也不会阻止目标应用继续产生新记录。

「记录统计」是独立入口，可查看记录总数、去重分组、未读与标记数量，以及类型和应用分布，并调整保留策略。它与记录页的“按类型汇总”不同。

[完整教程：记录管理](https://hooknext.me/docs/records) · [导出记录](https://hooknext.me/docs/records/export)

## DEX 浏览器与签名导入

在编辑器中打开 DEX 浏览器，选择已安装应用，或 APK、APKS、DEX 文件。按包和类查找方法、字段，核对参数和类型，再带回编辑器。

编辑器也可粘贴成员签名，先检查识别结果，再应用到规则。签名只是定位成员的辅助信息，不能证明规则一定命中；应用升级后要重新核对。

[完整教程：DEX 浏览器](https://hooknext.me/docs/configuration/backup#dex-浏览器) · [成员签名与通配符](https://hooknext.me/docs/custom-hook/wildcards)

## 备份、分享与迁移

### 备份与恢复

在「设置 → 备份与恢复」中选择目录，手动备份，也可按需开启自动备份。备份包含配置及备份范围内的应用设置，不含运行记录、目标应用自身数据或 APK；记录需要单独导出。

恢复前查看预览并先备份当前状态。**完整备份恢复会替换当前配置与相应设置，不能当作普通配置合并导入。**

### 导入、分享与 SimpleHook 迁移

- 分享部分规则时，使用配置分享或导出入口。
- 收到剪贴板、文件、分享内容或 HTTPS 配置后，先查看导入预览，核对包名、规则和冲突。
- 完全重复项默认不选中；同一应用内容不同的配置，需要明确选择保留或替换。
- 迁移 SimpleHook 时，复制其自定义配置，在备份与恢复工具中选择对应导入入口，检查识别结果后导入。再逐条核对，启用并保存，确认作用域后重启测试；扩展与环境设置需另行检查。

### 导出 Frida 脚本

在备份与恢复工具中选择「导出至 Frida 脚本」，勾选自定义配置并保存生成的文件。查看导出摘要中的跳过项，再在自己的 Frida 环境中验证。**Frida 脚本导出已可用**，与路线图中的 Frida 集成是不同能力。

[完整教程：备份与迁移](https://hooknext.me/docs/configuration/backup) · [Frida 导出](https://hooknext.me/docs/configuration/frida-export)

## Web 工作台与 MCP

### 在浏览器中使用

1. 打开「设置 → 局域网 Web 访问」，选择访问范围、端口与密码，启动服务。
2. 电脑访问时，使用页面显示的局域网地址，并确保与手机在同一可信网络。
3. 在标签页中编辑配置，打开扩展子配置弹层，或阅读记录。
4. 在记录操作菜单中选择「在新浮窗打开」；字段旁也可选择「在浮窗查看」，移动并调整多个窗口来对照内容。
5. 保存后检查写入结果，完全重启目标应用，再刷新记录验证。

`127.0.0.1` 仅供当前 Android 设备访问，不能作为另一台电脑的连接地址。局域网使用请设置访问密码；用完可停止服务。

### 连接 MCP 客户端

在相应设置中开启 MCP，首次使用选择「只读」，再从地址旁复制「MCP 配置」导入兼容客户端。需要修改配置时，再按实际需求调整授权等级。连接配置可能含令牌，请勿公开。

[完整教程：局域网 Web](https://hooknext.me/docs/remote-access/web) · [MCP 接入](https://hooknext.me/docs/remote-access/mcp-client)

## 外观与界面缩放

在「设置 → 外观与交互」中选择主题、底栏样式与界面缩放。缩放范围为 **80%–110%**，默认 **100%**；可从 90% 试起，再按设备和阅读习惯调整。它只影响 HookNext，不改变系统或其他应用。

液态玻璃悬浮底栏需要 Android 13 及以上；其他系统可选择可用样式。

[完整教程：外观设置](https://hooknext.me/docs/configuration/appearance)

## 常见问题

| 遇到的问题 | 先检查什么 |
| --- | --- |
| 配置保存了但没效果 | 规则与应用开关、写入结果、模块作用域，以及目标应用是否完全重启 |
| Root 或 Shizuku 已可用，Hook 仍不执行 | 工作模式不能替代框架；确认模块已启用且目标应用在作用域中 |
| 没有记录 | 先在目标应用触发操作，再刷新；检查是否开启了对应记录能力和文件访问授权 |
| 找不到类或方法 | 用 DEX 浏览器核对目标版本、类名、参数类型和重载 |
| 修改后应用异常 | 先关闭相关规则，检查值类型与错误记录，再从只读记录开始验证 |
| 记录太多或变慢 | 缩小目标范围，关闭不必要的记录项，调整大小与保留策略 |
| 普通模式读写失败 | 按提示重新授权正确目录，核对系统限制，必要时选择其他可用模式 |
| 电脑打不开 Web | 确认服务、同一网络、局域网地址、端口和网络隔离设置 |
| 恢复备份后配置变少 | 完整恢复是替换操作；恢复前应备份当前状态并检查预览 |

反馈问题时，提供 HookNext 与 Android 版本、框架、工作模式、目标应用版本及已脱敏的错误记录。

[完整说明：常见问题](https://hooknext.me/docs/troubleshooting/faq) · [逐步排查](https://hooknext.me/docs/troubleshooting/steps)

## 完整使用文档

| 内容 | 官网入口 |
| --- | --- |
| 安装与第一次测试 | [开始使用](https://hooknext.me/docs/getting-started) |
| 自定义规则、模式和值类型 | [自定义 Hook](https://hooknext.me/docs/custom-hook) |
| 扩展与子配置 | [扩展说明](https://hooknext.me/docs/extensions) |
| 记录、折叠与统计 | [记录管理](https://hooknext.me/docs/records) |
| 备份与配置迁移 | [备份与导入](https://hooknext.me/docs/configuration/backup) |
| 浏览器与 AI 客户端 | [远程使用](https://hooknext.me/docs/remote-access) |

## 正在开发

- **Rhino 脚本支持**：使用 JavaScript 编写更灵活的 Hook 逻辑。
- **Frida 集成**：进一步衔接配置与 Frida 脚本工作流。

现有的 Frida 脚本导出已经可用。开发方向可能调整，暂不承诺发布日期，详情见[路线图](https://hooknext.me/docs/roadmap)。

## 关于

HookNext 延续了 [SimpleHook](https://github.com/littleWhiteDuck/SimpleHook) 用配置表达 Hook 的思路，并完善配置、记录和远程使用体验。SimpleHook 自定义配置可迁移，但仍需检查和测试。

请仅在自有或已获授权的应用与设备上使用。功能以实际安装版本和发布说明为准；升级前建议备份，公开分享前请清理凭据与私人数据。
