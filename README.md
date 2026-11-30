# 视频通话 · dsh-videocall

给 DSH 一条**局域网里的浏览器视频通道**：手机打开一条链接，就能和自己的助手视频——一边是皮套（OBS 虚拟摄像头 → VTube Studio），一边是你的真实摄像头。插件自己起一个只绑本机的服务，不碰 DSH 主端口。

## 它能做什么

- 手机 ↔ 电脑双向视频 + 音频，信令走 SSE + POST，零额外依赖。
- **皮套出镜**：把 OBS 的虚拟摄像头当成一路「摄像头」，设备名关键字 `avatarMatch`（默认 `obs`）可配。
- **声音不用虚拟声卡**：用 Web Audio 造音轨，零驱动。
- **看一眼**：低档持续抽帧（默认 160×120 / 1 fps / JPEG 55），需要细节时按需拉一帧高清（`highWidth`，默认 1280）。
- **常驻房**：链接存 `~/.dsh/dsh-videocall/room.json`，插件重启后复用；令牌默认 7 天。
- **网络档案**：记住去过的网络（名字 + IP），换网加一条、更新证书就行，下次回到这个网络不用再配。
- **内嵌面板**：左侧栏「视频通话」入口，整页挂在 `main` 槽。
- **公网三条路**：Cloudflare Quick Tunnel / 自建 frp / 花生壳一类的 TCP 隧道，填 `publicBaseUrl` 就行，不用改代码。

### 工具

| 工具 | 做什么 |
| --- | --- |
| `videocall_room` | 返回常驻通话房的链接；传 `label` 则另开一间临时房。 |
| `videocall_status` | 端口、房间、对端是否在线、最近一帧的时间与尺寸。 |
| `videocall_look` | 把最新一帧抽出来存成 DSH 图片附件交给模型；没开抽帧就直说没画面。 |
| `videocall_ping` | 往通话页推一条系统提示（≤120 字），用于「我连上了」「稍等」这类人工提示。 |
| `videocall_stop` | 关掉通话服务并结束所有房间（插件仍在，下次重载再起）。 |
| `videocall_netcheck` | 列出本机所有 IPv4、当前监听地址、是否 HTTPS、手机该开哪个地址、隧道状态。换网络后跑一次就知道还连不连得上。 |
| `videocall_tunnel` | `start` / `stop` / `status`：公网隧道的开关与状态。 |

## 装之前要知道

- **需要浏览器 + 摄像头**：手机端要一个现代浏览器（iOS Safari / Android Chrome 都行），摄像头和麦克风权限要手动给。
- **必须 HTTPS**：浏览器只在安全上下文里给摄像头，所以局域网访问走**自签证书**。手机第一次打开会警告，点「高级 → 继续前往」即可，这一步躲不掉。
- **证书绑的是 IP**：首次启动按当前 IP 自动生成（`tools/make-cert.ps1`，纯 .NET，不动系统证书库），SAN 里带 `127.0.0.1`、`localhost`、`dsh-videocall.local` 和所有档案 IP。换了网络 IP 变了，要在面板里点「更新证书」再重载插件；用域名访问（比如 frp 的域名）会报「证书与域名不符」。
- **默认只绑回环** `127.0.0.1:8790`，不暴露到公网；端口被占会自动往后挪。
- **`lanMode` 开关会把服务开到 `0.0.0.0`**：默认 `false`（只绑回环）。改成 `true` 后监听 `0.0.0.0` + HTTPS，**同一局域网里知道地址和令牌的人都能连进来**（包括摄像头画面）。只在临时给手机看的时候开，看完关掉。
- **只在 Windows 上完整可用**：皮套那一路依赖 OBS 的 DirectShow 虚拟摄像头。通话本身是 WebRTC，其它系统缺的是「出镜」这一段。
- **同一校园网常连不上**：很多学校开了客户端隔离，设备之间禁止互访，软件层无解。
- **对称 NAT 下 P2P 可能失败**：需要 TURN，本版留了配置位（`turnUrl` / `turnUser` / `turnCredential`），没内置服务器。
- **公网不是开箱即用**：`cloudflared` **不随包**（约 55 MB），要自己下；国内网络到 Cloudflare 经常不通，先 `videocall_tunnel status` 看 `lastError`。
- **令牌在 URL 里**：会进浏览器历史；常驻房令牌默认 7 天，过期要重新拿链接。
- **管理端点只认本机**：面板里的改配置、更新证书这些操作，局域网里的别人和公网都调不动。
- 装完要**重启 DSH**，左侧栏入口和 7 个工具才会出现。

## 和谁一起用

| 插件 | 为什么 |
| --- | --- |
| `dsh-whale-gaze` | 两者都吃摄像头：gaze 常开看画面，videocall 通话时要独占摄像头。同一台机器上先关 gaze 再开通话，否则会有一边拿不到画面。 |
| `dsh-whale-sight` | 通话抽帧只给你 1 fps 的低清快照；想看对方录下来的整段视频，交给 sight 按帧读。 |
| `dsh-shiori-bridge` | 通话时把 `videocall_status` 的「对端在线」转给另一个会话，它就知道你现在在通话，不会在这时候派重活。 |

## 需要额外装的软件

通话本身只要浏览器 + 摄像头。下面这些只在你要「皮套出镜」或「公网访问」时才需要：

### OBS Studio（皮套出镜必需）

把 VTube Studio 的窗口当成一路摄像头。虚拟摄像头是 OBS 自带的组件。

- 下载：<https://obsproject.com/download>
- 装完第一次用，要**以管理员身份**运行一次 `OBS安装目录\core\win-dshow\data\virtualcam-install.bat` 注册驱动；
- OBS 里加「窗口采集」抓 VTS 窗口 → 点「启动虚拟摄像机」；
- 验证：随便开一个摄像头测试页，设备列表里应出现 `OBS Virtual Camera`。

### VTube Studio（要皮套才需要）

- 下载：<https://denchisoft.com/>（Steam 上也有）
- 让皮套窗口出现在 OBS 的采集源里即可，videocall 不直接连它。

### cloudflared（只在用公网隧道时）

- 下载：<https://github.com/cloudflare/cloudflared/releases>（单文件 `cloudflared.exe`）
- 放到插件目录的 `bin\` 下，或在面板「路径设置 → cloudflared 路径」里填绝对路径；
- 不装也能用局域网，只是 `videocall_tunnel start` 会报找不到程序。

## 安装

### 一键包（Windows）

1. 解压本压缩包到任意目录；
2. 双击 `install.cmd`；
3. 想先看它要做什么，就在 PowerShell 里跑 `.\install.ps1 -DryRun`（不会改任何东西）。

脚本会自动找 `dsh` 命令、校验 SHA256、备份 profile 的 `package.json`，再装进 `desktop` profile。装完**重启 DSH**。

### npm

```powershell
dsh plugin --profile desktop add dsh-videocall@0.2.1
```

## 卸载

```powershell
dsh plugin --profile desktop remove dsh-videocall
```

`~/.dsh/dsh-videocall/`（房间、网络档案、证书、帧）不会被删，想清就手动删。

## 许可

MIT © 2026 Lh1314-China。问题请走 [Issues](https://github.com/Lh1314-China/dsh-videocall/issues)。
