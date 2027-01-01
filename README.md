# GoGitHub

一个 Windows 托盘小工具：按 `Ctrl+Alt+G` 叫出 GitHub。**如果已经开着，就直接把那个窗口顶到最前面，不重新加载。**

Rust 写的，零第三方依赖，单个 exe，不用装任何运行库。

---

## 它到底省了什么

打开 GitHub 慢，通常是四个环节叠起来的：找入口 → 解析域名 → 握手 → 下载页面。点鼠标去打开浏览器是第一个环节。

| 环节 | 普通做法的代价 | 这个工具的做法 |
| --- | --- | --- |
| 找入口 | 切浏览器 → 新建标签 → 点书签，3~5 次操作 | 一个热键 / 双击托盘 |
| 域名解析 | 首次冷解析实测可到 1700 ms | 后台每 40 秒预热 11 个域名，常态 0~1 ms |
| 重复加载 | 每次都要重下页面 | 已有窗口直接切换，进程数不变 |
| 线路本身 | 跨境带宽波动，实测 100~900 KB/s 来回跳 | **改不了，也不假装能改** |

它不代理、不加速、不走任何中转，只是把本地能省的那几段省掉。

## 功能

- **全局热键** `Ctrl+Alt+G`：叫出 GitHub。热键被占用时自动回退注册方式，并提示你双击托盘用。
- **秒切已有窗口**：枚举可见顶层窗口，标题含 `GitHub` 且进程属于浏览器白名单（Edge / Chrome / Firefox / Brave / Opera / Vivaldi / 360 等），然后把它顶到前台。切换失败有三层兜底（`AttachThreadInput` → 模拟 Alt 解锁前台锁 → `SetWindowPos` 置顶）。
- **双击托盘图标**：同热键。
- **右键托盘菜单**：首页 / Trending / 我的 Star / 「已开着就切过去」开关 / 开机自启 / 线路体检 / 关于 / 退出。
- **DNS 预热**：后台线程每 40 秒对 11 个 GitHub 相关域名做一次解析，结果写进系统 DNS 缓存。
- **线路体检**：用系统自带 `curl.exe` 采集 DNS、TCP、TLS、首字节、下载速度，给一段人话结论。
- **开机自启**：走系统计划任务（登录后延迟 5 秒、管理员权限），**不弹 UAC**。

## 实测

同一台机器、同一时段，Windows 11：

| 项目 | 结果 |
| --- | --- |
| 热键注册 | 成功（管理员环境下） |
| 秒切已有窗口 | 从别的前台窗口切到 GitHub 窗口，0.4 秒内到位 |
| 切换是否重载 | Edge 进程数 10 → 10，零新加载 |
| DNS 预热 | 61~78 ms，11/11 域名全通 |
| 单实例 | 第二次启动 454 ms 内自动退出 |
| 常驻开销 | 内存 10.8 MB，4 线程 |

一次真实体检输出：

```
体检时间：2027-01-01 11:40:36

1. DNS 解析 github.com：20 ms（结果 20.247.166.64）
2. TCP 连接 443 端口：119 ms
3. TLS 握手：141 ms
4. 打开 github.com 首页（HTTP 200）：
   首字节：397 ms
   下载：521 KB，用时 1.62 s，速度约 322 KB/s

结论：
· DNS 只要 20 ms，解析这一关没问题。
· 下载速度约 322 KB/s，中等偏慢，能开但图片要多等一会儿。
```

## 用法

常驻托盘后：

| 操作 | 效果 |
| --- | --- |
| `Ctrl+Alt+G` | 叫出 GitHub（已开着就切过去） |
| 双击托盘图标 | 同上 |
| 右键托盘图标 | 打开菜单 |

也可以当命令行工具用（适合做快捷方式、绑到别的工具上）：

```text
GoGitHub.exe              常驻托盘
GoGitHub.exe open         叫出首页
GoGitHub.exe trending     Trending
GoGitHub.exe stars        我的 Star
GoGitHub.exe speed        体检，结果写到 %TEMP%\gogithub-speed.log
GoGitHub.exe --selftest   自检，结果写到 %TEMP%\gogithub-selftest.log
```

命令行方式不会留下常驻进程：已有实例在跑时，新进程会把它叫出来，然后自己退出（实测 454 ms）。

## 两个细节

**为什么用计划任务，而不用注册表 Run 项**

`HKCU\...\Run` 启动的进程是普通权限。要管理员权限就得给 exe 加 `requireAdministrator`，结果每次双击都弹 UAC。用计划任务（`ONLOGON` + `RunLevel=Highest`），登录后静默启动，权限到位，一次都不弹。

**为什么浏览器不由程序直接拉起**

程序以管理员权限常驻，直接 `ShellExecute` 打开网址会让浏览器也继承管理员权限——浏览器以管理员跑是个实打实的安全风险。所以改成经 `explorer.exe` 转发，浏览器回到普通权限。实测 9 个 msedge 进程全部是中等完整性。

## 构建

需要：Rust stable（MSVC 后端）、MSVC 的 `link.exe`、Windows SDK（提供 `kernel32.lib` 等和 `rc.exe`）。

仓库里没有 `Cargo.toml`——项目零依赖，直接用 `rustc` 编译单文件即可：

```powershell
# 1. 图标 + 版本资源
rc.exe /nologo /fo app.res app.rc

# 2. 编译（体积优先）
rustc.exe --edition 2021 `
  -C panic=abort -C opt-level=z -C lto=fat -C codegen-units=1 `
  -C strip=symbols -C debuginfo=0 `
  -C link-arg=app.res -C link-arg=/OPT:REF -C link-arg=/OPT:ICF `
  main.rs -o GoGitHub.exe
```

如果 `rustc` 报找不到 `link.exe` 或 `kernel32.lib`，手动补环境变量：

```powershell
$env:PATH = "<MSVC>\bin\Hostx64\x64;<SDK>\bin\<ver>\x64;" + $env:PATH
$env:LIB  = "<MSVC>\lib\x64;<SDK>\Lib\<ver>\um\x64;<SDK>\Lib\<ver>\ucrt\x64"
```

`build-rust.ps1` 把上面的步骤包好了，加 `-Deploy` 还能顺手替换已部署的 exe 并重启托盘程序（需管理员）。

## 项目结构

```text
main.rs       全部逻辑，约 1000 行，零依赖
app.rc        exe 图标 + 版本信息
app.ico       多尺寸图标（16/32/48/256）
app.res       rc.exe 编译产物
```

## 说明与边界

- 只支持 Windows（大量直接调用 user32 / shell32）。
- 不支持代理、VPN、镜像、加速；不修改任何系统网络配置，唯一的环境改动是你主动开启的开机自启计划任务。
- 体检里的速度数字是真实下载速度，随线路波动，同一分钟内测两次都可能差几倍——这不是工具的误差。
- 体积 330 KB，比同类 .NET 小工具大（静态链接了 Rust 运行库，换来不依赖任何运行环境）。
- 托盘图标若没显示，点任务栏的 `^` 展开隐藏区。
