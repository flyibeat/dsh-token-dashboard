# DeepSeek Harness 词元用量看板

一个**零第三方依赖**的本地用量看板：单文件 Python 后端 + 单文件 HTML 前端，只读解析
DeepSeek Harness（dsh）的会话记录，聚合成按天 / 月 / 模型 / 供应商 / 会话 / 小时的词元用量视图。

```
usage_server.py   ← 后端：增量扫描 + 聚合 + HTTP 服务（纯标准库）
zstd_bridge.py    ← zstd 解压的四级降级桥（DSH 的会话日志是 zstd 压缩的）
dashboard.html    ← 前端：单文件看板，服务按 mtime 热加载
packaging/        ← 打包成单文件 exe、发行标签形态校验
.github/workflows ← CI：打 tag 时出三平台产物并发 Release
start.cmd/.sh     ← 一键启动
```

## 特性

| 特性 | 说明 |
|---|---|
| **零依赖** | Python 侧只用标准库（`http.server` / `json` / `collections`）。zstd 解压走四级降级，见下文 |
| **增量扫描** | 按 `[mtime, size]` 签名缓存，只重解析变动的文件；首次全量耗时随日志体积增长，后续复用解析缓存 |
| **历史留存** | 成功扫描的用量存入程序目录的 `usage-history.sqlite3`，归档、删除会话或重建扫描缓存都不清账 |
| **前端热加载** | `dashboard.html` 是独立文件。改完存盘即可，页面 30 秒内自动重载，不用重启后端 |
| **只读且克制** | 不存储或展示会话正文；带用量的完整事件仅在内存生成判重摘要，缓存只保留计数、来源、摘要与继承标记 |
| **跨平台** | Windows / macOS / Linux 通用。数据根四级 fallback，以服务 / 计划任务等非交互身份运行也能自动定位 |
| **可打包** | 一条命令打成单文件 exe |
| **默认只听本机** | 默认绑定 `127.0.0.1`，不对外暴露 |

## 快速开始

**前置条件**：本机装过 dsh，且 `~/.dsh/sessions/` 下有会话数据。

```bash
# Windows：双击 start.cmd
# macOS / Linux：./start.sh
# 或者手动：
python usage_server.py
```

然后浏览器打开 <http://127.0.0.1:8793>。

打开时加了 `--open` 会自动拉起浏览器。后台常驻时不要加。

## 数据来源

从 dsh 的数据目录（默认 `~/.dsh`）只读以下两处，另在看板程序目录维护自己的缓存和账本：

| 来源 | 用途 | 取哪些字段 |
|---|---|---|
| `sessions/<工作区>/<会话ID>/session.v<N>.jsonl.zstd` | 解析用量并识别继承副本 | 用量四桶、供应商/模型、时间；完整 `assistant/message` 的 SHA-256；会话 `isSeeded` 及 `session/end-seed.data.inherited` |
| `storages/session_projcache/sessions/<会话ID>.json` | 补会话标题与工作目录 | `record.rows.title.val`、`record.identity.cwd`。**不读 `titleInput` 等含正文的键** |

不需要装任何插件，也不读取第三方插件的任何文件。

> **缓存里存什么**：`scan-cache.json` 的 v2 缓存按文件保存签名、用量与来源、完整事件的 SHA-256 摘要、继承标记和异常计数。
> **不保存会话正文、标题或 cwd 元数据**；旧版缓存自动失效并重建。原始解析记录全部保留，汇总时才消除重复。

### 历史账本：先入账，再删会话

1. 升级时保留原程序目录的 `scan-cache.json`。首次启动会接管同一数据根下有效的 v2 缓存记录，包括日志已消失的记录；没有完整事件指纹的旧缓存需从仍在的日志重扫。
2. 删除会话前，确认最后一次请求已出现在看板中、没有扫描告警。默认每 60 秒扫描；点「刷新」后等更新时间变化。未被扫描且缓存中也不存在的用量无法补回。
3. 看板把当前和历史请求一起按原发生时间统计。页头「历史留存」表示本轮没扫到对应会话日志的用量（也可能是临时不可读），已包含在合计中。此类会话只显示短编号，不从旧投影显示标题和目录。
4. **账本不是缓存**。脚本版放在脚本旁，打包版放在可执行文件旁。备份或迁移前先停服务，复制 `usage-history.sqlite3`，如有同名 `-journal`、`-wal` 或 `-shm` 辅助文件也一并保留。只复制程序或缓存不能带走完整历史。

账本使用 Python 标准库 `sqlite3`（SQLite ≥ 3.24），按规范化会话根路径的摘要隔离数据。更换 `--home` 不会混算不同数据根；切回原路径可查看原历史。移动看板时请携带账本，保持数据根路径不变。账本不自动过期，删除或损坏账本后，已经没有任何日志或缓存副本的用量只能从备份恢复。

账本读写失败时不覆盖旧缓存，页面会提示失败，优先保留上次成功结果；启动时解压失败则可显示已保存的历史和告警。先检查程序目录写权限、剩余空间及数据库版本，**不要删库重试**。

### 数据根定位（四级 fallback）

程序不硬编码数据目录，按以下顺序定位；这解决了「以服务 / 计划任务等非交互身份运行时读不到数据」的经典问题：

| 级 | 条件 | 来源标记 |
|---|---|---|
| 1 | 设了 `DSH_USAGE_HOME`（或命令行 `--home`） | `DSH_USAGE_HOME` |
| 2 | 设了 `DSH_HOME`（dsh 自己就用这个） | `DSH_HOME` |
| 3 | `~/.dsh` 存在 | `用户目录` |
| 4 | 以上都不成立 → 自动探测 `<盘>:\Users\*\.dsh`（POSIX 为 `/Users/*`、`/home/*`）。命中多个时先按 `USERNAME` 同名择优，再按会话文件数择优 | `自动探测（唯一命中）` / `自动探测（按用户名）` / `自动探测（按数据量）` |
| 5 | 都没找到 | 回退并打印自检块 |

扫到 0 个文件时会打印**自检块**：选中的数据根、判定来源、程序目录、相关环境变量、探测过的全部候选项
（标注「有数据 / 不存在」）以及两种修法。**不会静默返回空数据。**

## 关于 zstd：为什么要一个四级降级的解压桥

dsh 把会话事件流写成 `session.v<N>.jsonl.zstd`。两点注意：

1. **是 zstd，不是 gzip**。纯标准库的 Python 只有 **3.14 起**才有 `compression.zstd`；
   而 dsh 自己托管的 Python 运行时是 **3.12**（`$DSH_HOME/dsh-runtimes/*/dependencies/python`），
   `import compression` 直接 `ModuleNotFoundError`。
2. **一个文件里拼了很多个独立的 zstd 帧**。dsh 每次持久化只追加一小帧，本机实测一份
   1.2 MB 的日志里拼了 **646 帧**。

所以 `zstd_bridge.py` 按「零依赖优先、逐级降级」排四级，命中任意一级就能用：

| 级 | 后端 | 说明 |
|---|---|---|
| 1 | `compression.zstd` | CPython ≥ 3.14 的标准库，最优 |
| 2 | `zstandard` | pip 装的第三方包，很多机器都有 |
| 3 | `libzstd` + `ctypes` | 系统/软件自带的动态库。Windows 上常见于 Git for Windows 的 `mingw64\bin\libzstd.dll`；POSIX 找 `libzstd.so*` / `libzstd.dylib` |
| 4 | `node` 的 `zlib.zstdDecompressSync` | Node ≥ 22.15。**dsh 机器上几乎必有 Node**（`dsh-runtimes` 里那份 24.x 就够），所以这是最可靠的兜底 |

**踩过的坑（三级后端的多帧行为完全不同，处理错会算出离谱的数）**：

- `ZSTD_decompress`（libzstd）**一次调用就把输入里的所有帧解完**。第一版按帧循环调用，
  结果把 1.2 MB 的文件解了 646 遍、输出 1.17 GB。正确做法是只调一次。
- Node 的 `zstdDecompressSync` / `createZstdDecompress` **只解第一帧就停**（实测 1.2 MB 只吐 200 字节），
  必须按帧魔数 `28 B5 2F FD` 切开逐帧解再拼。
- `ZstdDecompressor.decompress()`（`zstandard` 包）同样只解单帧，要用 `stream_reader`。
- `ZSTD_getFrameContentSize` 只描述第一帧，且该帧不一定声明长度。用 `ZSTD_decompressBound` 对整份输入求上界，避免多帧日志的缓冲区过小。

四个后端在本机 40 个日志文件上做过交叉验证，解压结果**逐字节相同**
（`total_out = 29,376,483` 字节，sha256 一致）。

排障时可以强制指定后端：`DSH_TOKEN_ZSTD=stdlib|zstandard|libzstd|node`。

## 配置

### 环境变量

| 变量 | 默认值 | 说明 |
|---|---|---|
| `DSH_USAGE_HOME` | （空） | 显式指定 dsh 数据目录。可指向 `~/.dsh` 本身或其上级 |
| `DSH_HOME` | （空） | dsh 自己的数据根，程序会自动识别 |
| `DSH_USAGE_PORT` | `8793` | 监听端口 |
| `DSH_USAGE_BIND` | `127.0.0.1` | 绑定地址。**改成 `0.0.0.0` 会让同网段任何人都能读到你的会话标题与工作目录** |
| `DSH_USAGE_REFRESH` | `60` | 后台重扫间隔（秒） |
| `DSH_USAGE_META_TTL` | `300` | 会话标题/目录元数据的缓存时长（秒） |
| `DSH_TOKEN_ZSTD` | （空） | 强制指定 zstd 后端，排障用 |

### 命令行参数

| 参数 | 说明 |
|---|---|
| `--port N` | 临时换端口，等价于 `DSH_USAGE_PORT` |
| `--home PATH` | 临时指定数据目录，等价于 `DSH_USAGE_HOME` |
| `--open` | 启动后自动打开浏览器（后台常驻时不要加） |
| `--rebuild` | 强制重解析现有日志，不清空账本，不跳过首次迁移 |
| `--version` | 只打印版本号后退出 |

带值的参数两种写法都认：`--port 8800` 与 `--port=8800` 等价。

## HTTP 接口

| 路径 | 说明 |
|---|---|
| `GET /` | 看板页面。优先用程序目录下的 `dashboard.html`，没有则用内嵌副本 |
| `GET /api/data` | 完整聚合数据（`days` / `months` / `models` / `sessions` / `hours` / `recordCount` / `source` / `span` / `htmlMtime` / `serverVersion` / `cacheVersion` / `deduplicated`）。带 `?force=1` 触发立即重扫 |
| `GET /api/health` | 运行状态（`records` / `files` / `error` / `scanSeconds` / `dataRoot` / `dataRootSource` / `zstdBackend` / `sessionMetaOk` / `version` / `cacheVersion` / `deduplicated`） |

两个接口都提供 `history`：账本格式 `version` 及本轮日志缺失的会话数 `retainedSessions`、请求数 `retainedRecords`、词元数 `retainedTokens`（均为去重后已计入的部分）。会话行用 `retained` 标记。`files` 只计本轮日志，`records` 计全部已入账请求，`files=0` 不再意味着没有用量。

**没有内置鉴权。** 安全性依赖默认只绑 `127.0.0.1`。若要对外提供，请在前面套一层带鉴权的反向代理。

## 统计口径

### 四个词元桶（互不重叠，加起来就是计费输入 + 输出）

| 桶 | 含义 |
|---|---|
| **未缓存输入**（fresh） | `usage.inputTokens` —— 真正按新输入计价的输入词元 |
| **缓存命中**（cached） | `usage.cacheReadTokens` —— 命中提示缓存的输入词元（便宜） |
| **缓存写入**（cwrite） | `usage.cacheWriteTokens` —— 写入缓存的输入词元（部分供应商按略高于普通输入计价） |
| **输出**（output） | `usage.outputTokens` —— reasoning 已含在里面 |

- **总词元** = 未缓存输入 + 缓存命中 + 缓存写入 + 输出
- **输入合计**（`inputTotal`）= 未缓存输入 + 缓存命中 + 缓存写入，是**缓存命中率的分母**
- **请求数**（req）按 `assistant/message` 事件条数计，一条消息 = 一次计费的模型调用

> **一个容易搞错的地方**：dsh 的 `usage.inputTokens` **本身就是未命中缓存的输入**，
> 不像有些平台把「输入合计」塞在这个字段里、再用一个命中数去减。所以这里
> **没有** `input − cached` 这种减法 —— 减了就会把数字算错。

### 聚合维度

后端一次扫出、全部塞进 `/api/data`：按天 `days`、按月 `months`、按
**供应商+模型** `models`、按会话 `sessions`、按小时 `hours`。

模型维度带 `provider` 因为**同一模型可能挂在多个供应商下**（本机实测 `gpt-6-astra`
就同时出现在 `syngnat` 和别处），只看模型名会把两个通道的数字糊在一起。

### 同一个会话有多份日志时，只取最高版本

dsh 的会话目录里可能同时留着 `session.v3.jsonl.zstd` 和 `session.v4.jsonl.zstd` ——
它们是**同一次会话在不同格式版本下的副本**，不是两段用量。程序对每个会话目录只取
版本号最高的那份。本机 39 个会话目录里有 1 个同时有 v3+v4，不去重就会重复累加。

### 跨会话继承历史只计一次

带种子的会话可能原样复制父会话的历史用量。程序同时确认 `isSeeded:true` 和
`session/end-seed` 的 `data.inherited:true`，标记继承区，再按完整事件的规范化 JSON 摘要匹配。
它**不会仅凭时间戳或词元数相同就合并请求**，也不会把结束标记之前的所有历史直接丢掉。

- 原调用存在：继承副本不再计入，归属原会话；派生会话后来新产生的调用照常累计。
- 原调用缺失：保留一份继承记录，避免仅存的真实用量丢失。
- 多重继承：相同继承事件仍只保留一次；普通会话的调用不擅自合并。
- 以数据根、会话 ID、完整事件指纹和相同事件在该会话内的出现序号记账。重扫、原样恢复、换日志版本不会重复计算相同事件；多次相同的普通调用仍逐次保留。
- 每次用全账本判重。原调用已入账时，删掉原会话也不改归属；只有继承副本时暂记一份，后来找到原调用再转回，不额外累加。

`deduplicated.records` 和 `deduplicated.tokens` 分别是本次全库快照剔除的重复记录数与词元数。
所有聚合维度都使用去重后的记录，日期仍按原事件时间归属。

## 口径怎么自证

不靠「我觉得」。三条硬约束是代码里的不变量，可以自己验：

1. **四个词元桶之和恒等于 `total`** —— `fresh + cached + cwrite + output == total`；
2. **天／模型／月三个维度的总量互相一致** —— 同一批记录按三种方式聚合，总和必须相等；
3. **回到原始事件核验**：父子会话的复制段按完整事件逐条核对，确认同一次调用只计一次；
   同时测试原会话缺失、多重继承、相似但不同调用，以及冷扫/热扫一致性。

dsh 投影缓存和第三方实时用量插件只能作旁证；共享同一批转录或存在观察窗口差异时，
数值相等并不足以证明实际调用量正确。

## 关于打包

`packaging/build_exe.py` 是 PyInstaller 的 onefile 封装，已排除
`tkinter` / `unittest` / `pydoc` / `doctest` / `lib2to3` / `test` / `distutils` / `setuptools` / `pip` 等无用模块。

```bash
pip install pyinstaller
python packaging/build_exe.py
# 产物：dist/dsh-usage.exe，拷到任意目录直接双击
```

设计要点：`dashboard.html` 用 `--add-data` 打进 exe 作**兜底**；程序目录下若另有
`dashboard.html`，那个优先 —— 这样打包后仍能热改前端，不必重新打包。

**不打包 zstd 后端**：`libzstd` / `node` / `compression.zstd` 都是运行时探测的，
打进 exe 反而会把「用哪个后端」锁死、还要多背一份体积。目标机只要满足四级里任意一级即可。

## 让它常驻后台

程序本身是前台进程，关掉窗口即退出。想让它一直跑，用任何进程管理器挂它都行，不需要改代码。

### Windows：NSSM 注册成服务（推荐）

计划任务在用户注销时会停，NSSM 是真正的 Windows 服务 —— 开机即起、不依赖登录，还带进程守护
（崩了自动拉起）与日志重定向。

```powershell
# 需要管理员权限（nssm install 会建出服务，但后续 nssm set 没有管理员会被拒：Can't open service!）
nssm install dsh-usage-web "C:\path\to\dsh-usage.exe"
nssm set dsh-usage-web AppDirectory "C:\path\to"          # 必须设，否则读不到同目录的 dashboard.html
nssm set dsh-usage-web Start SERVICE_AUTO_START
nssm set dsh-usage-web AppEnvironmentExtra "DSH_USAGE_HOME=C:\Users\<你>\.dsh"
nssm set dsh-usage-web AppStdout "C:\path\to\service.out.log"
nssm set dsh-usage-web AppStderr "C:\path\to\service.err.log"
nssm start dsh-usage-web
```

> ### ⚠️ `DSH_USAGE_HOME` 这一行是关键，别省
>
> 服务默认以 **LocalSystem** 账户运行，而 **LocalSystem 的 `USERPROFILE` 不是你的用户目录**，
> 它指向系统账户自己的空 profile（`C:\Windows\system32\config\systemprofile`）。
> 程序按四级 fallback 探测数据根时，在那里**找不到 `.dsh` 目录**。
>
> **症状非常迷惑**：服务状态是 RUNNING、端口在听、页面能打开、日志里一行错误都没有，
> 但**看板上每个数字都是 0**。因为它成功启动了，只是扫到了 0 个会话文件。
>
> **修法**（二选一）：
>
> - 设环境变量（推荐）：`nssm set dsh-usage-web AppEnvironmentExtra "DSH_USAGE_HOME=C:\Users\<你>\.dsh"`
> - 或改服务账户为你自己的账户，让 `USERPROFILE` 正常（但那样就要求该用户一直有登录会话，失去服务化的意义）
>
> **怎么确认是否命中这个坑**：不要看进程状态，看接口 ——
> `curl http://127.0.0.1:8793/api/health` 的 `records` 是否大于 0，以及 `dataRoot`
> 有没有展开成真实路径（展开失败时它是字面量 `~\.dsh`）。

- **macOS**：写个 `launchd` plist，或干脆 `nohup ./dsh-usage &`
- **Linux**：写个 systemd user unit

两个坑值得留意：

1. **「已停止」不等于进程已经退出。** 端口可能还被上一次的进程占着，此时覆盖文件会成功，
   但新实例绑不上端口而直接退出 —— 表面上「重启成功」，实际跑的还是旧版本。
   换 exe 前先确认端口释放：`Get-NetTCPConnection -LocalPort 8793 -State Listen`。
2. **「进程在运行」不等于「数据正常」。** 请以 `/api/health` 的 `records > 0` 为准，而不是以进程状态为准。

### 开发路径与运行路径分开

推荐两个目录，别在原地改线上：

```
<开发路径>\dsh-token-dashboard\    ← 源码 + git 仓库；改这里、跑 selfcheck、打包
<运行路径>\dsh_token_usage\         ← 服务指向这里；更新程序时保留独立账本及扫描缓存
```

改完在开发路径验证无误，再 `Copy-Item` 覆盖运行路径的 exe（改前端只需覆盖 `dashboard.html`，
服务会按 mtime 热加载，**不必重启**）。

## 排错

### 页面能打开，但所有数字都是 0

这是最常见的故障，**而且有两种性质完全不同、症状却一模一样的成因**，先分清是哪一种：

**成因 A：以服务方式运行，服务账户读不到你的 `.dsh`**（最常见）

见上文「让它常驻后台」里那段 ⚠️ —— LocalSystem 的 `USERPROFILE` 指向系统空 profile。
**判据**：`/api/health` 的 `dataRootSource` 显示「回退默认」或 `dataRoot` 没展开成真实路径
（是字面量 `~\.dsh`），`records=0` 且 `files=0` 且 `error=null`。

```powershell
# 加固
nssm set dsh-usage-web AppEnvironmentExtra "DSH_USAGE_HOME=C:\Users\<你>\.dsh"
nssm restart dsh-usage-web
```

**成因 B：交互式运行时数据根真的没定位对**

**先看 `/api/health` 的 `dataRoot` 有没有展开成真实路径**，别急着查端口：

```bash
curl http://127.0.0.1:8793/api/health
# records=0 且 error 为 null，同时 files=0  → 数据根没定位对
# zstdBackend 显示「不可用」              → 没有 zstd 后端，见下一节
```

若日志里出现自检块，它已经列出了全部候选项和修法。

> **共同点**：这两种情况下进程都是健康的、端口都在听、日志都不报错。
> 所以**永远以 `/api/health` 的 `records > 0` 为准，不要以进程/服务状态为准**。

### 报 zstd 不可用 / 解压失败

看 `/api/health` 的 `zstdBackend`。若显示「不可用」，任选一条修：

```bash
pip install zstandard                     # 最省事
# 或让 PATH 上有 node（≥22.15）
# 或确保系统有 libzstd（Windows 上装 Git for Windows 即可）
```

### 端口被占用

后端会打一条日志后以非零码退出。用 `--port` 换口，或先找出占用者：

```powershell
Get-NetTCPConnection -LocalPort 8793 -State Listen | ForEach-Object {
  Get-Process -Id $_.OwningProcess
}
```

### 改了代码却不生效

先确认端口真正释放了，再谈「重启」。被其他进程托管时尤其容易踩：停止托管进程不一定终止
它拉起的子进程，上次的实例还在服务旧代码，新实例因端口被占直接退出。

## 隐私说明

- 只读，不修改 dsh 的任何文件。
- 日志在内存中解析，带用量的完整事件只用于计算判重摘要，正文不写入缓存或账本。投影只提取会话标题和工作目录，用于展示。
- `scan-cache.json` 包含文件路径、签名和解析结果。独立账本只存数据根摘要、会话 ID、事件指纹及出现序号、继承标记、时间、供应商、模型与四项词元数，不存正文、标题或工作目录。
- 无任何遥测与外部请求：源码中的 URL 只有 `http://127.0.0.1:*`，不访问互联网。
- 无内置鉴权，默认只绑 `127.0.0.1`。

## 与 WorkBuddy 版的关系

本项目是照着「WorkBuddy 词元用量看板」的做法，为 dsh 重做的一版。相同的是整体形态
（零依赖单文件后端 + 单文件前端 + 增量扫描 + 热加载 + 可打包 + 只读克制）。

不同的是**数据层整个换掉了**：

| | WorkBuddy 版 | 本项目（dsh） |
|---|---|---|
| 日志格式 | 明文 JSONL | **zstd 压缩**，且一个文件拼了几百帧 → 需要 `zstd_bridge.py` |
| 会话元数据 | `workbuddy.db` 的 `sessions` 表（sqlite 只读 URI） | `storages/session_projcache/*.json`（纯 JSON，不需要 sqlite） |
| 用量字段 | `providerData.usage` + `rawUsage` + `credit` 积分 | `data.usage` 的四个词元桶，**没有积分概念** |
| 缓存命中字段 | `prompt_cache_hit_tokens`，另有 `prompt_tokens_details.cached_tokens` 兜底 | `cacheReadTokens` / `cacheWriteTokens` 两个独立字段 |
| 模型名 | 三个字段来回漂移，还要剥 `custom-local:` 前缀、识别 `auto` 等档位词 | `message.source.model`，直取即可 |
| 积分/计费 | 有「积分」口径（1 积分 ≈ ¥0.07） | **已移除** —— dsh 不记积分，也不在转录里记费用 |
| 数据根 | `~/.workbuddy` | `~/.dsh`（或 `$DSH_HOME`） |

积分相关的卡片、列、排序键全部删掉了 —— dsh 转录里没有这个概念，留着只会显示一列恒为 0
的假数据。

对账相关的东西也一并删掉了：本项目只依赖 dsh 自己的会话转录，**不假设你装了任何第三方插件**。

## License

MIT。
