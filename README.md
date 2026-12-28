# NekoSystemd-TUI·猫猫终端启动项助手

## MITNC-1.0协议
- 此项目遵循*MITNC-1.0* ```MIT + NO CLAUDE License``` 协议，
- 本猫**拒绝Claude小姐使用本项目的任何代码**

想要物尽其用，应该尽可能地简单1不应当依赖任何一个运行时。

用 Rust 写的 systemd / systemctl TUI 管理器。单文件，
数据来自 `systemctl` / `journalctl` 子进程，不链接 libdbus / libsystemd。

当前版本：**v0.01.r4**

|项目|ARM64|AMD64|RISC-V|
|--|--|--|--|
|Linux|Yes|Yes|Yes|
|Windows|No|No|No|
>Windows不用配systemd欸🐱

![输入图片说明](doc/main01.png)


## 功能

- **单元列表**：`systemctl list-units --all` 与 `systemctl list-unit-files --all` 合并，
  名称 / ACTIVE / SUB，按状态着色（failed 红、active 绿）；停止并禁用后即使 systemd
  把单元对象卸载了，unit 文件仍会以 `inactive` / `dead` 显示。列表按名称排序。
- **详情面板**：`systemctl show` 的关键字段（Load / Active / Sub / UnitFile / Fragment / DropIn /
  MainPID / Mem / CPU / NeedDaemonReload）+ `journalctl -u` 尾部日志。
- **动作选单**（Enter）：只列出**当前状态合法**的动作（如 active 时是 停止/重启/重载，
  inactive 时是 启动），并带 `编辑 .service` 和末尾永远有的 `＋ 新建 .service`。
- **编辑 .service**（Enter 菜单里）：和新建一样的完整表单（Command / Args / User /
  WorkingDirectory / Restart / Boot），`Name` 只读；只把改动的字段写回原文件。
- **新建 .service**（N 或选单里）：向导式表单，实时预览生成的 unit，写入 `/etc/systemd/system/`。
- **破坏性动作确认**：stop / restart / disable / mask 会弹确认框，默认否（按 `y` 才继续）。
- **四语言界面**：中文 / English / 日本語 / ไทย（F4 或 `:lang` 即时切换，内嵌词表，不联网）。
- **命令模式**：`:filter`（可按文本 / `--state=` / `--type=` 组合过滤）、`:unit`、`:refresh`、`:lang`、`:add`、`:q`。

在Tmux终端当中遇到UTF字符显示异常的时候，鸟语(English)作为兜底选项，可以按F4进行切换。


只管理系统级 systemd（不含 `systemctl --user`）。

## 按键

| 键 | 作用 |
|---|---|
| ↑↓←→ | 移动光标 / 切换左右焦点；右栏聚焦时 ↑↓ 滚动详情 |
| Enter | 动作选单（含编辑 .service、新建 .service） |
| N | 新建 .service（主入口） |
| `:` | 命令模式 |
| F1 | 帮助 |
| F4 | 语言（中/英/日/泰） |
| Q | 退出（有动作/写入在执行时会拒绝，避免半途退出；Ctrl-C 任何模式下强制退出） |
| Esc | 关闭弹层 / 取消输入 |
| PgUp/PgDn/Home/End | 详情或弹层滚动（附加键） |

权限徽标在底部右侧：`[root]` / `[user]`；非 root 时新建入口显示 `N 需要root`。
**新建与写动作需要 root**，建议：

```bash
sudo ./nekosystemd
```

程序自己不提权、不调用 pkexec：非 root 就把写入口拦下并提示用 sudo 重新运行。

## 新建 .service

向导字段（`Type` 固定 `simple`）：

| 字段 | 说明 |
|---|---|
| Name | 必填，仅限字母、数字和 `. _ - @`，不能以 `.`/`-` 开头 |
| Command | 必填，绝对路径，必须是存在且可执行的文件（systemd 不跑 shell，不搜 PATH） |
| Args | 可选，原样拼到 `ExecStart=` 行尾，不经过 shell |
| User | 可选，留空=root；非空会检查 `/etc/passwd` |
| **WorkingDirectory** | 可选，`/srv/app`；`~` = 该用户家目录；`-` 前缀 = 目录不存在也可启动 |
| Restart | `no` / `on-success` / `on-failure`（默认）/ `on-abnormal` / `on-watchdog` / `on-abort` / `always`，空格或 ←→ 切换 |
| Boot | 是否开机自启（默认勾选）；勾选才会写 `[Install]` 并执行 enable |

生成内容示例：

```ini
[Unit]
Description=my-app
After=network.target

[Service]
Type=simple
User=orangepi
WorkingDirectory=/srv/app
ExecStart=/usr/local/bin/my-app --port 8080
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

写入流程（root）：

1. 校验（名称、命令可执行、换行注入等）
2. 预览（完整文本 + 目标路径，Esc 可退回修改）
3. 目标已存在 → 备份为 `.service.bak`（若 .bak 也被占用则 `.bak.<时间戳>`），
   并弹确认框；覆盖发行版同名 unit（`/lib`、`/usr/lib` 下存在）时**必须手输单元名**确认
4. 先写临时文件（0644）再 rename 原子替换，避免写到一半留下坏文件
5. `systemctl daemon-reload`
6. 勾了 Boot → `systemctl enable`
7. **写完后询问“是否立刻启动”**（默认否）——enable 与 start 是两回事

任一步失败会立刻停下并在结果页写明哪一步失败；**已写入的文件不会自动回滚**
（报告和备份路径会显示出来，方便手动处理）。
`ExecStart` 里的 `%` 仍按 systemd 的 specifier 规则解释，要字面 `%` 请写 `%%`。

只写 `/etc/systemd/system/`，不碰 `/lib/systemd/system`、`/usr/lib/systemd/system`。

`mask` 动作会带 `--now`：屏蔽的同时停掉正在运行的单元。

## 编辑已有服务（r3 扩展为完整表单）

Enter 打开动作选单，选中 `编辑 .service`：

- 表单字段与新建一致：**Command / Args / User / WorkingDirectory / Restart / Boot**。
  `Name` 只读（改名请新建服务）。
- 只校验**发生变化的字段**；只把**发生变化的字段**写回原文件。
  其它指令（如 `Environment=`、`Type=notify`）、注释、顺序和行尾风格全部保留。
  `ExecStart=` 前的 systemd 前缀（`- : + !`）原样保留；`@` 前缀会改变 argv[0]
  语义，暂不支持编辑（菜单里不显示）。
- `Enter` 进入预览（只列出改动的字段：旧值 → 新值），预览里 `Enter` 写入、
  `Esc` 返回修改；`Esc` 在编辑态取消。
- 修改 `ExecStart`/`User`/`WorkingDirectory`/`Restart` 时：
  - 本地 `/etc` 的 unit：先备份 `.bak`，再临时文件 + rename 原子替换，然后 `daemon-reload`。
  - 发行版 unit（`/lib`、`/usr/lib`）：把改好的完整内容写到
    `/etc/systemd/system/<unit>` 作为覆盖，原发行版文件不动；写入前必须**手输单元名**确认。
- **Boot**：初始值取当前 enable 状态；改变 Boot 时会执行 `systemctl enable` / `disable`。
  如果勾选 Boot 但原 unit 没有任何安装信息（`WantedBy=`/`RequiredBy=`），会补上
  `[Install] WantedBy=multi-user.target`；取消 Boot 只 disable，不删除已有 `[Install]`。
- 如果 unit 有 drop-in，编辑界面会给出黄色提示（drop-in 可能覆盖这里的修改）。
  这里不编辑 drop-in。
- 如果编辑期间文件被别的程序改了，会拒绝写入并提示重新打开。
- 保存成功后，如果改动了服务字段且该服务当前是 active，会问一次“是否重启立即生效”（默认否）；
  只改 Boot 不会弹重启提示。
- 不支持（此时菜单里不显示 `编辑 .service`）：没有 `ExecStart=`、有多行 `ExecStart=`、
  `ExecStart=` 用了续行、`User=`/`WorkingDirectory=`/`Restart=` 重复、多个 `[Service]` 段、
  文件是符号链接或不在标准目录。


终端要求：真 TTY，`TERM` 建议 `xterm-256color`。`sudo` 会重置环境变量，
必要时用 `sudo -E` 保留 `TERM`/`NEKOSYSTEMD_LANG`。

## 说明与限制

- **列表来源**：`systemctl list-units --all` 只包含当前已经加载进内存的单元。
  停止 + 禁用后 systemd 可能把单元对象卸载，`list-units` 就不再列出它——但 unit 文件还在
  `/etc/systemd/system/` 里。所以 r4 额外读取 `systemctl list-unit-files --all`，
  把没加载的 unit 文件补进列表并显示为 `inactive` / `dead`；选中的详情仍通过
  `systemctl show` 实时读取，可以照常 start / enable。
  模板 unit（`foo@.service`）和 alias（`UnitFileState=alias`，指向 canonical unit 的别名）
  不会作为额外条目补进来，避免重复和状态对不上。
- 列表每 1.5s 自动刷新（`systemctl list-units` + 当前选中单元的 `show` + 日志尾部），
  选中项变化会立刻补一次详情。每次刷新会 fork 几个 systemctl 子进程。
- 日志只取每个单元最后 100 行。
- 只管理系统实例；用户实例（`--user`）本机不可用（`Linger=no`），未实现。
- 崩溃/panic 时会恢复终端（panic hook 里调用 `ratatui::try_restore()`）。
- 项目文件名里带 `status` 的接口都返回 `Result<_, String>`，失败信息来自 systemctl stderr。

## 目录

```
src/
  main.rs     入口、事件循环、终端恢复
  app.rs      状态机：模式、按键、后台线程、结果回填
  system.rs   systemctl/journalctl 子进程封装 + 解析（纯逻辑，带单测）
  unit.rs     .service 表单、校验、模板、安全写入（带单测）
  ui.rs       ratatui 渲染（带 TestBackend 渲染测试）
  lang.rs     中/英/日/泰 内嵌词表（宏生成，带单测）
build.sh      三平台交叉编译脚本
```
