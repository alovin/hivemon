# hivemon（简体中文说明）

> 本文件为 Fork 仓库新增的简体中文说明，英文原文见 [README.md](README.md)。
> 原作者 mehfuzh，许可证 [Apache-2.0](LICENSE)，贡献指南见 [CONTRIBUTING.md](CONTRIBUTING.md)。
> 官网：[hivemon.dev](https://hivemon.dev)

**hivemon — 一个智能体进程监视器。** 它是 btop 风格的终端平铺式系统监视器，
把你的机器和你的 AI 智能体放在同一个视图里：CPU、GPU、内存、网络、磁盘、
进程以互相咬合的六边形蜂巢呈现，外加一个实时的 **Agents** 瓦片，显示机器上
每一个 `claude`、`opencode`、`docent` 会话。用 TypeScript、Ink 和
systeminformation 构建。

![hivemon 截图](docs/screenshot.png)

## 蜂巢风格

每个被监视的单元都是一个六边形**节点**，按错位行排成蜂巢，按健康度着色：
绿色 `⬢` <60%、琥珀色 `⬢` <85%、红色 `⬢` ≥85%、灰色 `⬡` 空闲/未知。
两种显示模式（color 与 auto）都采用这一风格。

## 瓦片

- **CPU** — 每核一个六边形的密集蜂巢图，按负载着色，附健康图例、忙碌核数
  与每核蜂巢条
- **GPU** — 利用率随时间变化的图表（macOS 走 `ioreg`，NVIDIA 走
  `nvidia-smi`），可用时显示显存
- **Memory** — 内存 + 交换分区蜂巢条
- **Network** — 接口蜂巢图：每个接口一个节点，按流量点亮；默认接口速率
- **Disk** — 根文件系统蜂巢条 + 读写吞吐
- **Agent activity** — 最近 7 天的密集蜂巢：一行一天，六边形越亮 token 越多，
  右侧是当日总量。数据来自本地用量历史（含过去的 Claude 会话记录）
- **Processes** — 按 CPU 排序的进程列表，每行带健康六边形、进程名与完整
  命令行；`f` 过滤，`↑`/`↓` 选择，`k` 结束进程（确认后发 SIGTERM）
- **Agents** — 实时的 AI 智能体会话（claude、opencode、docent）：一行一个
  会话，状态符号（`⬢` 工作中、`⬡` 空闲、`✓` 完成、`!` 被阻塞/需要你）、
  模型与 token。瓦片标题汇总整个机群——会话数、阻塞数、总成本、
  创建的提交/PR 数（来自 Claude Code 遥测）。成本仅在非零时显示。

零配置发现：hivemon 每隔几秒扫描进程表，运行中的 `claude` / `opencode` /
`docent` 都会出现；claude 行直接读 Claude Code 自己的会话记录
（`~/.claude/projects/…/*.jsonl`），opencode 行轮询其本地服务器
（`GET /session/status`），所以状态与 token 无需配置就能填上。

想要更丰富的单会话指标，可选开启遥测：运行一次 `hivemon setup`，它会把
OTLP 导出变量追加到 `~/.zshrc` 或 `~/.bashrc`；hivemon 自带回环
OTLP/JSON 接收器（`127.0.0.1:4318`，可用 `HIVEMON_OTLP_PORT` 改端口），
不需要外部收集器。所有数据只走回环地址，不离开你的机器。

瓦片可移动：`Tab` 选中，方向键与相邻瓦片交换位置；槽位大小固定，
任意瓦片可放进任意槽位，窗口缩放时布局自动重排。

## 安装

### Homebrew（macOS / Linux，推荐）

```sh
brew install mehfuzh/tap/hivemon
```

用 Homebrew 自带的 Node 从带标签的发布版构建。装好后有 `hivemon` 命令
和短别名 `hmon`。升级 `brew upgrade hivemon`，卸载
`brew uninstall hivemon`。可选的 Claude Code 遥测在装好后运行一次
`hivemon setup` 开启（Homebrew 沙箱无法替你改 shell 配置文件）。

### 脚本安装（无 Homebrew）

> 安全提示：下面是上游提供的 `curl | bash` 一行安装方式。执行前请先
> 打开脚本看一遍内容，确认无误再运行；不放心的可以用 Homebrew 或 npm 方式。

```sh
curl -fsSL https://hivemon.dev/install.sh | bash
```

下载发布版源码、构建，并用 npm 安装 `hivemon` 与 `hmon` 命令，
支持 macOS 与 Linux。缺 Node.js 18+ 或 npm 时会用你的包管理器补装
（需要时会用 `sudo`，能询问时会先问）。可用 `HIVEMON_VERSION` 指定
发布版，`HIVEMON_TELEMETRY=yes/no` 预答遥测询问。

### npm

需要 Node.js 18+：

```sh
npm install -g hivemon
```

### 从源码运行

```sh
npm install
npm run dev
```

在至少 80×24 的真实终端里运行 `hivemon`（或 `hmon`）。

## 显示模式

- `color`（默认）：btop 风格配色，绿/琥珀/红表示节点健康，
  claude 用其品牌橙
- `auto`：黑白灰单色，按终端背景自动匹配明暗

```sh
hivemon --theme=auto      # 或 --theme auto / -t auto
HIVEMON_THEME=auto hivemon
hivemon --theme=color     # 同默认
```

运行时按 `t` 切换模式，按 `a` 重新检测终端背景。

## 按键

- `q` / `Esc` / `Ctrl+C` — 退出
- `space` — 暂停/继续采样
- `t` — 切换模式（auto ↔ color）
- `a` — 重新检测终端背景并同步单色配色
- `Tab` / `Shift+Tab` — 选择上一个/下一个瓦片
- `1`…`8` — 开关该槽位的瓦片
- `←` `↑` `↓` `→` — 移动选中瓦片（与相邻瓦片交换）；Processes 或
  Agents 瓦片选中时 `↑`/`↓` 改为滚动列表
- `f` — 过滤进程（命令行、名称、PID 或用户；Enter 保留，Esc 清除）
- `k` — 结束高亮进程（`y/n` 确认后发 SIGTERM）
- `u` — 打开用量视图；`u` / `Esc` 返回

## 用量历史

运行期间 hivemon 在本地 SQLite 里保留一份小历史（默认
`~/.local/share/hivemon/usage.db`，`HIVEMON_DB` 可改路径，
`HIVEMON_HISTORY=0` 关闭记录，180 天前的行自动清理；需要 Node 22.5+
的内置 `node:sqlite`，旧 Node 上用量视图会说明历史已关闭，其余功能
照常）。按 `u` 查看：最近 24 小时 / 7 天 / 30 天的 token 图表、
按智能体与按模型的统计、机器平均负载等。Claude 用量来自其会话记录，
重复读取不会重复计数，历史只留在你的机器上。

## 构建与测试

```sh
npm run build
npm start
npm test          # Node 内置测试运行器（经 tsx）
npm run typecheck # 只做类型检查
```

## 许可证

[Apache-2.0](LICENSE) © mehfuzh
