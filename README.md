# dsh-remote-workbench

DSH（DeepSeek Harness）宿主机上的**手机远控**插件：把桌面端的会话、文件、提问、实时输出通过一个自带鉴权的 HTTP 接口暴露给手机 App（[dsh-flutter-workbench](https://github.com/ht34robot-173000/dsh-flutter-workbench)）。

不依赖 `dsh-mobile-plus`，自带配对鉴权、会话 API、文件管理器全读写。

## 接口一览

全部挂在 `/rw` 前缀下，除 `/rw/pair/accept` 外都要带设备 cookie（`deviceId.sign`，HMAC 签名）。

| 分类 | 路由 |
|---|---|
| 配对 | `pair/new`（仅回环）· `pair/info`（仅回环）· `pair/endpoint`（仅回环）· `pair/accept` · `pair/list` · `pair/revoke` |
| 会话 | `session.list` · `session.history` · `session.prompt` · `session.steer` · `session.steerPending` · `session.steerRecall` · `session.cancel` · `session.create` · `session.rename` · `session.archive` · `session.models` · `session.image` · `session.live`（SSE） |
| 文件 | `fs.list` · `fs.read` · `fs.write` · `fs.raw` · `fs.download` · `fs.upload` · `fs.mkdir` · `fs.touch` · `fs.remove` · `fs.move` · `fs.copy` · `fs.ticket` |
| 账号 | `account.overview` · `account.state` · `account.profile` · `account.balance` |
| 系统 | `system.restart` · `system.restartStatus` |

鉴权细节见 `index.js` 顶部注释；`/rw/pair/*` 里带「仅回环」的三条做了三重校验（代理头 + Host 白名单 + socket 地址），局域网/公网都打不开，扫码也必须走回环。

## 安装

```powershell
# 在 profile 目录里 link（开发态）
dsh plugin --profile <名字> add link:F:/path/to/host-plugin-dsh-remote-workbench
```

或把目录放进 profile 的 `node_modules` 并在 `package.json` 的 `dependencies` 里写 `link:`。

## 手机连不上？按这两段查

**① 公网能不能到宿主**

```powershell
curl.exe -s -o NUL -w "%{http_code}" https://<你的域名>/rw/api/state
```

| 返回 | 含义 |
|---|---|
| `530` | 隧道没连上（cloudflared 没跑，或跑的是一条 quick tunnel 而不是命名隧道） |
| `404` | 隧道通了，但**插件根本没挂载** → 看第 ② 步 |
| `401`/`200` | 正常，问题在 App 侧的地址/配对码 |

**② 宿主里插件挂了没**

```
plugin_manager list_bundles
```

看 `dsh-remote-workbench` 这一项：

```jsonc
{ "name": "dsh-remote-workbench", "installed": true,
  "error": { "diagnostic": "cannot resolve profile bundle ..." },
  "rows": [] }        // ← rows 为空 = 一行都没插进 Loader 树 = 插件没挂载
```

`rows: []` + `cannot resolve profile bundle` 的最常见原因是 **link 安装的 junction 断了**：

```
node_modules\dsh-remote-workbench  →  F:\某个已经被搬走的老路径     ← 断链
真实路径                              F:\新位置\host-plugin-dsh-remote-workbench
```

> ⚠️ **`Test-Path node_modules\xxx` 对断链 junction 仍然返回 True**（名字在就算在）。
> 判断链接是否可用必须检查目标里的文件：`Test-Path node_modules\xxx\package.json`。

修法（不用重启 DSH）：

```powershell
$nm = "$env:USERPROFILE\.dsh\profiles\<profile>\node_modules"
cmd /c rmdir "$nm\dsh-remote-workbench"          # 只删链接，不删目标
cmd /c mklink /J "$nm\dsh-remote-workbench" "F:\新位置\host-plugin-dsh-remote-workbench"
# 然后热挂载：
#   plugin_manager set_bundle target=dsh-remote-workbench enabled=true
```

## 隧道要常驻（否则关机一次就 530）

cloudflared 在**所有 edge 连接同时掉线后会自己退出**（日志 `no more connections active and exiting`），
关机/断网都算。而 DSH 的生命周期只管它自己那条 quick tunnel，**命名隧道没人负责重启**。

推荐用「开机计划任务 + 看门狗」兜住：

```powershell
# 管理员；每 20 秒检查一次，没有命名隧道就用 token 拉起来
$action    = New-ScheduledTaskAction -Execute "$env:WINDIR\System32\wscript.exe" `
               -Argument '"C:\path\to\tunnel-watchdog.vbs"'
$trigger   = New-ScheduledTaskTrigger -AtStartup
$settings  = New-ScheduledTaskSettingsSet -ExecutionTimeLimit ([TimeSpan]::Zero) `
               -RestartCount 999 -RestartInterval (New-TimeSpan -Minutes 1) `
               -MultipleInstances IgnoreNew -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries
$principal = New-ScheduledTaskPrincipal -UserId 'SYSTEM' -LogonType ServiceAccount -RunLevel Highest
Register-ScheduledTask -TaskName 'DSH Tunnel Watchdog' -Action $action -Trigger $trigger `
  -Settings $settings -Principal $principal -Force
```

看门狗脚本要留意的两件事（都踩过）：

1. **路径写死绝对路径**。以 SYSTEM 运行时 `$env:USERPROFILE` 是
   `C:\Windows\system32\config\systemprofile`，用变量会把 exe / 日志全指错。
2. **`.ps1` 必须带 UTF-8 BOM**（或纯 ASCII）。没有 BOM 又写了中文注释，
   PowerShell 5.1 会按 ANSI 解析、直接报语法错 → 脚本秒退，日志一个字都没有。

## 验证脚本

| 脚本 | 作用 |
|---|---|
| `verify-e2e.mjs` | 配对 → 会话 → 文件 → 打包体积的端到端自检 |
| `verify-fs.mjs` | 文件接口全量（列/读/写/移/删/上传/下载票据） |
| `verify-account.mjs` | 账号与余额接口 |
| `verify-icons.mjs` | 客户端图标字形（几何断言） |
| `measure-gzip-real.mjs` | 响应体 gzip 实测 |

都直接打 `http://127.0.0.1:19387`，需要先在电脑上配对一次拿到设备 cookie。
