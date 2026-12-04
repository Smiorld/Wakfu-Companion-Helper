# 沃土伴侣 Helper

Windows 托盘程序。Helper 只读本机日志，不下载、缓存或更新网页前端。浏览器直接打开 GitHub Pages 或 Oracle。

## 使用

- 双击 `WakfuCompanion.exe`。浏览器会并行测试两个站点，GitHub Pages 在限定时间内可达则优先打开，否则尝试 Oracle。
- 右键托盘图标可以指定打开 GitHub Pages、指定打开 Oracle，或查看两个站点的连通性测试。测试不会自动换站。
- 第一次打开站点时，Chrome 或 Edge 可能要求允许访问本机。请允许该站连接 Helper。手动访问官网时，可用「连接本机 Helper」连接。已连接的标签页按 F5 不会切站。
- 日志默认位于 `%AppData%\zaap\gamesLogs\wakfu\logs`。找不到时，可以在托盘选择包含 `wakfu.log` 和 `wakfu_chat.log` 的目录。
- 两个网站的浏览器存储相互独立，切站不会同步追踪器或设置，可以使用网页已有的导入导出功能。

## 打包和发布

在仓库根目录运行 `.\build-portable.ps1`。如需同源调试，使用 `dotnet run -- --site <前端仓库的 public 目录>`。调试还支持 `--headless`、`--logs <目录>` 和 `--state <目录>`。

从 [GitHub Releases](https://github.com/Smiorld/Wakfu-Companion-Helper/releases/latest) 下载 Windows x64 ZIP，解压后运行 `WakfuCompanion.exe`。便携版自带 .NET，无需安装运行库或重启。网站由[沃土伴侣主仓库](https://github.com/Smiorld/Wakfu-Companion)独立发布。

Helper 运行时可用 `node browser-launch-smoke.mjs` 检查选站、配对和回环接口。

发布时更新 `WakfuCompanion.csproj` 的 `Version`，提交后推送同版本的 `vX.Y.Z` tag。GitHub Actions 会检查 tag 是否匹配，构建便携包并发布 ZIP 和 SHA-256。网页的本机读取协议版本独立管理，发行版本变化不要求同步升级协议。

Helper 只在回环地址监听。指定站点的探测只返回协议和 Helper 版本，不返回日志或路径。跨源日志请求仍须携带该进程生成的站点专属配对凭证。游戏日志由网页在用户电脑上解析，Helper 不把原始日志发往镜像服务器。

## 清理

退出托盘程序后运行 `WakfuCompanionCleanup.exe`，可清除目录偏好、旧版网页缓存和临时运行库。游戏日志不会删除。网页设置可以在对应站点的浏览器设置中单独清除。
