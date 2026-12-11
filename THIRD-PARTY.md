# 第三方组件与致谢

本文记录神绊MAA 0.5.1 中的组件、资料来源和参考项目。随包许可证位于 `MaaGabu-handycontrols/licenses/`。OCR 资源声明位于 `MaaGabu-handycontrols/Backend/_internal/resource/model/`。

## 随便携包分发的组件

| 项目 | 在神绊MAA中的用途 | 许可与来源 |
| --- | --- | --- |
| MaaFramework 5.16.1 | 使用 MaaFw 的 Python 绑定和独立 Windows DLL，提供识别与操作框架。 | GNU LGPL v3，随包 `MaaFramework-LGPL.md`。 [对应源码与发行版](https://github.com/MaaXYZ/MaaFramework/releases/tag/v5.16.1) · [PyPI 构件](https://pypi.org/project/MaaFw/5.16.1/) |
| MaaCommonAssets | 提供 PP-OCRv3 简体中文检测模型、识别模型和字典。模型文件对应上游固定提交。 | MaaCommonAssets 仓库声明为 MIT，随包 `MaaCommonAssets-LICENSE.txt`。 [上游仓库](https://github.com/MaaXYZ/MaaCommonAssets) · [使用的模型目录](https://github.com/MaaXYZ/MaaCommonAssets/tree/dabcd4681ac990dc4361de26416d986abd80e4aa/OCR/ppocr_v3/zh_cn) |
| PaddleOCR | 上述简中 OCR 模型的上游项目。 | Apache 2.0，随包 `PaddleOCR-LICENSE.txt`。 [PaddleOCR 项目](https://github.com/PaddlePaddle/PaddleOCR) |
| HandyControls 3.6.0 | WPF 桌面界面的控件和主题。 | MIT，随包 `HandyControls-MIT.txt`。 [项目源码](https://github.com/ghost1372/HandyControls) · [NuGet 包](https://www.nuget.org/packages/HandyControls/3.6.0) |
| NumPy 2.2.6 | 处理截图的像素和图像数组。 | BSD 3-Clause。随包 `NumPy.txt` 包含其继承的第三方声明。 [对应版本](https://pypi.org/project/numpy/2.2.6/) |
| OpenCV Python 4.12.0.88 | 通过 `opencv-python-headless` 进行截图缩放、裁剪和图像处理。 | Python 打包脚本 MIT、OpenCV 库 Apache 2.0。随包 `OpenCV-Python.txt` 和 `OpenCV-ThirdParty.txt`。 [对应版本](https://pypi.org/project/opencv-python-headless/4.12.0.88/) |
| StrEnum 0.5.0 | MaaFw 运行依赖。 | MIT，随包 `StrEnum.txt`。 [对应版本](https://pypi.org/project/StrEnum/0.5.0/) |
| CPython 3.12 | 运行任务后端。 | Python 许可及附带声明，随包 `Python.txt`。 [Python 许可证](https://docs.python.org/3.12/license.html) |
| SQLite | 通过 Python 的 `sqlite3` 写入本机战果数据库。 | SQLite 项目声明其发布代码属于公有领域。 [SQLite 版权声明](https://www.sqlite.org/copyright.html) |
| PyInstaller 6.22.3 | 将 Python 后端及依赖打包成 Windows 程序，便携包包含生成的引导程序。 | GPL 2.0 及打包例外，部分文件为 Apache 2.0。具体条款见随包 `PyInstaller.txt`。 [PyInstaller 许可说明](https://pyinstaller.org/en/stable/license.html) |

MaaFw 和 NumPy 等上游构件也带有底层运行库。便携包中可见 ONNX Runtime、DirectML、OpenBLAS 等运行库。其版权和条款以对应上游声明为准。 [MaaFramework 构件](https://pypi.org/project/MaaFw/5.16.1/) · [ONNX Runtime](https://github.com/microsoft/onnxruntime) · [DirectML](https://github.com/microsoft/DirectML) · [OpenBLAS](https://github.com/OpenMathLib/OpenBLAS)

## 运行环境与外部服务

| 项目或服务 | 用途 | 上游 |
| --- | --- | --- |
| .NET 8 Desktop Runtime / WPF | Windows 桌面界面所需运行环境，用户另行安装。 | [Microsoft 下载页](https://dotnet.microsoft.com/zh-cn/download/dotnet/8.0) · [WPF](https://github.com/dotnet/wpf) |
| MuMuPlayer 与 ADB | 用户在 MuMu 运行游戏，助手调用用户本机的 ADB 连接指定实例。 | [MuMu ADB 文档](https://www.mumuplayer.com/help/win/developers-essentials-manual.html) · [Android Debug Bridge](https://developer.android.com/tools/adb) |
| Cravecord Wiki | 猜谜取用 Wiki 公开题库，在本机缓存、查找题目和匹配选项。感谢题目维护者。 | [中文题库](https://cravecord.wiki/quiz/?lang=zh) · [公开题库接口](https://api.cravecord.wiki/api/quizzes) |
| Bark / Finb | 用户启用后，调用 Bark 的 HTTPS 接口发送任务通知。 | [Bark 项目](https://github.com/Finb/Bark) · [推送接口说明](https://github.com/Finb/Bark/blob/master/docs/tutorial.md) |
| GitHub Releases | 托管发行包、校验文件、版本记录与更新清单。 | [神绊MAA 发行页](https://github.com/JinShi69/MaaGabu-Downloads/releases) |

## 界面与流程参考

- [MaaAssistantArknights](https://github.com/MaaAssistantArknights/MaaAssistantArknights) 是早期桌面交互参考。桌面控件和运行框架的实际依赖分别为 HandyControls 和 MaaFramework。
- 早期 Raid 判定移植时参考了《葛卜出击》的历史脚本。此处按应用名称致谢，原作者和可公开访问的来源待核实。
- 《神绊的导师X》的游戏名称、画面和角色归相应权利人。神绊MAA 由独立维护者发布。

如发现来源、许可位置或组件版本有误，可以提供上游链接帮助补正。 [反馈出处](https://github.com/JinShi69/MaaGabu-Downloads/issues/new)
