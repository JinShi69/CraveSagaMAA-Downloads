# 神绊MAA · Crave Saga MAA

神绊MAA 是 Windows 上用于 MuMu《神绊的导师X》的独立助手。支持 Raid 援助与自发、副本 ×4、关卡跳过、猜谜查题和本地看板。

[下载最新版本](https://github.com/JinShi69/CraveSagaMAA-Downloads/releases/latest) · [使用指南](docs/usage.md) · [Bark 配置教程](docs/bark.md) · [第三方组件与致谢](THIRD-PARTY.md) · [隐私与诊断](docs/privacy.md) · [反馈问题](https://github.com/JinShi69/CraveSagaMAA-Downloads/issues/new)

## 安装与首次连接

1. 安装 [.NET 8 Desktop Runtime（Windows x64）](https://dotnet.microsoft.com/zh-cn/download/dotnet/8.0)。
2. 在发行页的 **Assets** 下载 `CraveSagaMAA-<版本>-win64.zip`，完整解压后启动 `CraveSagaMAA.Handy.exe`。保留旁边的 `Backend` 文件夹。
3. 在 MuMu 中运行游戏并保持竖屏。进入助手的「设置」，选择 MuMu 的 `adb.exe`，填写当前实例的 ADB 地址，再点「测试连接」。
4. 在「任务」选择模式和资源用量，按使用指南打开相应游戏页面，再点「开始任务」。

便携包附有离线使用指南和第三方许可文件。当前发行包尚未进行 Windows 代码签名。

## 能做什么

| 功能 | 用途 |
| --- | --- |
| Raid 援助 | 筛选活动与常驻场次，可启用 RP 补给。 |
| Raid 自发 | 活动可逐档刷取。常驻可选属性，全部难度优先完成限次关卡，再刷召唤材料关卡。NORMAL 单独选择。 |
| 副本与关卡跳过 | 支持副本 ×4 循环，以及按预算消耗跳过券和普通体力药水。 |
| 猜谜 | 识别画面或按关键词找题，答案由玩家在游戏内选择。 |
| 看板与通知 | 本机查看胜利统计。可选 Bark 推送任务自动结束或异常。 |

## 更新与校验

0.5.1 及更早版本请从发行页手动下载 0.5.2。退出旧版后启动新版，设置、看板和日志会迁移到新数据目录。此后可在「设置 → 检查更新」下载后续版本。结束任务后将新版本解压到单独的目录，保留旧目录可供回退。

程序会在下载后核对 SHA-256。通过浏览器下载的 ZIP 可用 PowerShell 的 `Get-FileHash -Algorithm SHA256` 计算哈希，与同版本的 `.sha256` 附件比对。 [查看发行记录](https://github.com/JinShi69/CraveSagaMAA-Downloads/releases)

## 排障反馈

提交问题时请写明软件版本、MuMu 实例情况、任务模式、故障时间和复现步骤。优先从「日志 → 导出诊断包」获取可分享的排障信息。分享截图前请遮盖账号、游戏 ID 和余额。 [提交问题](https://github.com/JinShi69/CraveSagaMAA-Downloads/issues/new)

## 致谢

感谢 MaaFramework、MaaCommonAssets、PaddleOCR、HandyControls 与 Cravecord Wiki 的维护者和贡献者。界面设计曾参考 MaaAssistantArknights。依赖版本、资源用途、上游链接及许可文件位置见 [第三方组件与致谢](THIRD-PARTY.md)。
