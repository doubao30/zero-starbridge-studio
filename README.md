# Zero StarBridge Studio · 星桥工坊

> **格式无界 · 创意有声** —— 全能格式转换、本地离线 OCR 与影音剪辑工作台  
> 作者：**zero** · 当前版本：**v1.2.0（Zero Edition）** · Build 2026.12.27

![Zero StarBridge Studio 图标](docs/screenshots/logo.png)

- GitHub 仓库：<https://github.com/doubao30/zero-starbridge-studio>
- Gitee 仓库：<https://gitee.com/zeroapp/zero-starbridge-studio>
- GitHub Releases：<https://github.com/doubao30/zero-starbridge-studio/releases>
- Gitee Releases：<https://gitee.com/zeroapp/zero-starbridge-studio/releases>
- 联系邮箱：**z18126222832@iCloud.com**

## 一、软件简介

**Zero StarBridge Studio（Zero 星桥工坊）** 是一个“文件资源管理器 + 两个正方形软件入口”结构的桌面工具：

1. **格式转换**：文档、演示文稿、表格、PDF、图片、电子书、音频、视频八大类混合添加、自动分类、按类选择目标格式，不限制并发数量地同时转换；默认 GPU+CPU 协同，可在设置中一键“禁用显卡加速”。
2. **音频剪辑与视频剪辑**：波形选区提取音频、增益/响度标准化/淡入淡出/格式码率；视频比例适配（16:9 / 9:16 / 1:1 / 4:3 / 3:4 / 21:9）、裁剪填满或留黑边、SRT/VTT 字幕编辑与烧录、**提取 BGM 为 MP3**。
3. **本地离线 OCR**：只使用内置 RapidOCR（PP-OCRv4 + ONNX Runtime），检测/方向分类/识别三个默认模型随安装包一起提供，下载即用，无需联网、不需要 API Key，文件不会上传。
4. **PDF → PPT**：每页按清晰度（120–300 DPI）渲染为高清截图完整写入幻灯片，图片与版式原样保留；该页 OCR 文字写入幻灯片备注，方便复制与检索。

### 离线边界（v1.2.0）

| 功能 | 是否联网 |
|---|---|
| 格式转换、PDF 截图、OCR 识别、音频剪辑、视频剪辑、字幕、BGM 提取 | **完全离线，本机处理，不发起任何网络请求** |
| OCR 模型 | 已随安装包/APK 内置，**不需要下载模型** |
| 启动自动检查更新 / 设置页“立即检查更新” | **仅此功能联网**：读取 Gitee / GitHub 的 Release 信息 |
| 下载更新包 | 仅点击“立即更新”后联网：Gitee 优先，失败自动回退 GitHub |
| Android 版 | Manifest **无 INTERNET 权限**，从系统层面保证完全离线 |

## 二、下载（Release 四件套）

每个新版本的 Gitee 与 GitHub Release 保持同步，v1.2.0 包含以下四个文件：

| 文件 | 说明 |
|---|---|
| `ZeroStarBridgeStudio-v1.2.0-Windows-Portable.exe` | **微软便携版**：双击即运行，免安装；启动时自动检查更新，新版便携包下载到当前 exe 所在文件夹 |
| `ZeroStarBridgeStudio-v1.2.0-Windows-Setup.exe` | **微软安装版**：向导式安装到当前用户目录，自动创建桌面与开始菜单快捷方式；启动时自动检查更新，下载新版安装包后自动打开安装程序完成覆盖升级 |
| `ZeroStarBridgeStudio-v1.2.0-Android.apk` | **安卓版**：Android 7.0+，包名 `com.starbridge.studio`，纯本地 OCR，无网络权限 |
| `ZeroStarBridgeStudio-v1.2.0-Source.zip` | **完整源码**：包含桌面端、Android 工程、测试、构建脚本、文档与截图 |

历史版本（v1.0.0、v1.1.0）也已归档到两个平台的 Releases；各版本按当时实际交付的文件上传。

## 三、界面预览（全部为真实运行截图）

| 工作台首页（文件资源管理器 + 两个正方形入口） |
|---|
| ![工作台首页](docs/screenshots/01_home.png) |

| 格式转换（全选后展开目标格式/清晰度/压缩/OCR） | 音频剪辑（波形选区、增益、标准化、淡入淡出） |
|---|---|
| ![格式转换](docs/screenshots/02_converter.png) | ![音频剪辑](docs/screenshots/03_audio.png) |

| 视频剪辑（比例、画面适配、字幕、BGM） | 设置（自动更新、仓库、GPU 加速、本地 OCR） |
|---|---|
| ![视频剪辑](docs/screenshots/04_video.png) | ![设置](docs/screenshots/05_settings.png) |

| 帮助（联系邮箱、快速上手、格式支持矩阵） | 转换记录 |
|---|---|
| ![帮助](docs/screenshots/06_help.png) | ![转换记录](docs/screenshots/07_history.png) |

| 启动自动检查更新：新版本提示框（显示本次更新内容） |
|---|
| ![自动更新弹窗](docs/screenshots/08_update_dialog.png) |

## 四、真实使用示例

### 示例 1：混合文件一次添加、自动分类再按需选择

在“格式转换”页点击“添加文件”或“添加文件夹”，一次放入 8 个示例文件（`sample.docx`、`sample.md`、`sample.pptx`、`sample.xlsx`、`sample.pdf`、`sample.mp3`、`sample.mp4`、`scan.png`）后：

- 软件自动分为 **8 个文件 / 7 种类型**：文档（DOCX/MD）、演示文稿（PPTX）、表格（XLSX）、PDF 文档、图片、音频、视频；
- 顶部“全选（全部类型）”可一键全选，也可单独勾选某一类或某一个文件；
- 截图中执行计划实时显示：文档 2 个 → PDF、演示文稿 1 个 → PDF、表格 1 个 → PDF、PDF 文档 1 个 → PPTX、图片 1 个 → PDF、音频 1 个 → MP3、视频 1 个 → MP4；
- 勾选后“开始转换”下方才展开目标格式、转换清晰度、压缩输出体积、OCR 识别模式与加速模式；输出自动追加 `_转换` 并规避重名，不覆盖原文件。

![混合文件自动分类示例](docs/screenshots/02_converter.png)

### 示例 2：PDF 转 PPT（每页截图原样保留，文字进备注）

在“PDF 文档”分类把目标格式选为 `PPTX`，清晰度选“高清 180 DPI”或更高，点击“开始转换”。每一页 PDF 会按所选 DPI 渲染为整页高清截图写入 PPTX 幻灯片，图片、表格与版式保持原样；该页的本地 OCR 文字自动写入幻灯片备注，便于复制与检索。PDF 转 DOCX / Markdown / TXT / PNG / JPG / XLSX 同样走本地渲染 + 离线 OCR。

### 示例 3：音频提取与视频剪辑

- **音频剪辑**：添加 `sample.mp3` 后，在波形上拖动选区或微调起止时间（截图示例 00.00–05.00 秒），可选 MP3 / WAV / FLAC / AAC / M4A / OGG，设置码率、采样率、声道、音量增益（示例 +0.0 dB）、-16 LUFS 响度标准化与淡入淡出，点击导出即可。
- **视频剪辑**：添加 `sample.mp4` 后，可裁剪起止时间、选择 7 种画面比例、裁剪填满或留黑边、设置输出分辨率与画质；在“字幕与 BGM”中导入 SRT 并烧录到画面，或一键**提取 BGM 为 MP3**。

![音频剪辑示例](docs/screenshots/03_audio.png)

![视频剪辑示例](docs/screenshots/04_video.png)

### 示例 4：启动自动检查更新

便携版或安装版每次启动约 1.5 秒后自动查询 Gitee 与 GitHub 的最新 Release；若发现更高版本，弹出如下窗口并显示 Release 中的更新内容。点击“立即更新”后优先从 Gitee 下载，失败自动回退 GitHub：

- 便携版：下载 `…-Windows-Portable.exe` 到当前软件所在文件夹（不可写时回退“下载”文件夹），询问后可立即运行新版；
- 安装版：下载 `…-Windows-Setup.exe` 到“下载”文件夹，自动打开安装程序并提示完成重装升级。

![自动更新弹窗示例](docs/screenshots/08_update_dialog.png)

## 五、功能清单

### 1. 格式转换支持矩阵

| 输入分类 | 支持输入 | 可转换目标 |
|---|---|---|
| 文档 | DOCX · DOC · ODT · RTF · TXT · MD · HTML · TEX | PDF · DOCX · PPTX · MD · TXT · HTML |
| 演示文稿 | PPTX · PPT · ODP | PDF · PPTX · PNG · JPG |
| 表格 | XLSX · XLS · CSV · TSV · ODS | PDF · XLSX · CSV · HTML · MD · DOCX |
| PDF 文档 | PDF | PPTX · DOCX · MD · TXT · PNG · JPG · XLSX |
| 图片 | PNG · JPG · WEBP · BMP · TIFF · GIF | PDF · DOCX · PPTX · TXT · MD · PNG · JPG · WEBP |
| 电子书 | EPUB | PDF · DOCX · MD · TXT · HTML · EPUB |
| 音频 | MP3 · WAV · FLAC · M4A · AAC · OGG · WMA · OPUS · AIFF | MP3 · WAV · FLAC · AAC · M4A · OGG |
| 视频 | MP4 · MOV · MKV · AVI · WEBM · FLV · WMV · M4V · TS · MPG | MP4 · MKV · MOV · WEBM · AVI · GIF · MP3 · WAV · M4A |

- 文件夹**只读取第一层，不访问子目录**；重复文件自动去重；不覆盖原文件。
- 清晰度：标准 120 DPI / 高清 180 DPI / 超清 240 DPI / 极致 300 DPI。
- 压缩输出 + 质量滑杆（30%–100%）。
- 高保真路径：Windows 检测到 Microsoft Office（PowerShell COM）或 WPS（KWPS/KET/KWPP）时优先调用原生导出；否则走内置排版/渲染引擎。Linux 上额外支持 LibreOffice。

### 2. 本地离线 OCR

- 引擎：RapidOCR（PP-OCRv4 + ONNX Runtime），只在本机推理，**不联网、不上传、不需要 API Key**。
- 模型随安装包内置：检测 `ch_PP-OCRv4_det`、方向分类 `ch_ppocr_mobile_v2.0_cls`、文字识别 `ch_PP-OCRv4_rec` 与 `config.yaml` 已打入 exe；首次识别无需下载。
- 输出带坐标行框并按阅读顺序排序；PDF→PPT 时文字写入每页备注；OCR 失败只记录警告，不影响整份转换。

### 3. 音视频剪辑

- **音频剪辑**：波形可视化、拖动选区、起点/终点微调、试听、播放头；MP3/WAV/FLAC/AAC/M4A/OGG 输出；码率 128k–320k、采样率、声道；增益 -12～+12 dB；EBU R128 -16 LUFS 响度标准化；淡入/淡出。
- **视频剪辑**：QtMultimedia 预览 + 首帧封面兜底；起止裁剪；7 种比例；裁剪填满或留黑边；分辨率原始/720P/1080P/2K/4K；三档画质（CRF 19/23/28）；中文字幕样式并烧录；导入/导出 SRT/VTT；**提取 BGM 为 MP3**。
- **GPU 加速**：默认检测 NVENC / Intel QSV / AMD AMF，可用则 GPU+CPU 协同；运行期硬件编码失败自动以 CPU 重试；设置中可勾选“禁用显卡加速”。

### 4. 界面与交互

- 默认约 **1240×800**，**屏幕居中、非全屏**；左侧深海军蓝导航栏 + 顶部面包屑 + 右侧工作区，类似 Windows 文件资源管理器。
- 首页含两个**正方形入口磁贴**：“格式转换”和“音频剪辑与视频剪辑”，带悬停上浮、阴影加深与页面淡入过渡。
- 中央长方形拖放区：“拖入文件或点击添加文件夹”。
- 右侧顶部独立的珊瑚橙渐变 **“开始转换”** 按钮；不限制并发数量。
- 帮助页原样包含：**有问题请联系我的邮箱：z18126222832@iCloud.com。**

## 六、运行方式与自行构建

### A. Windows 便携版 / 安装版

- 便携版：双击 `ZeroStarBridgeStudio.exe` 即可，无需安装 Python；设置与历史保存在 `%APPDATA%\StarBridgeStudio\`；默认输出到 `文档\星桥工坊\输出`。
- 安装版：双击 `…-Windows-Setup.exe`，按向导安装到 `%LOCALAPPDATA%\Programs\ZeroStarBridgeStudio`，自动创建桌面与开始菜单快捷方式，并写入 `install_info.json` 供自动更新识别版本形态。
- 系统要求：Windows 10 / 11（64 位）。

### B. 从源码运行

要求 Python 3.11 或 3.12（64 位）。

```bash
python -m pip install -r requirements.txt
python -m starbridge
```

常用命令行参数：

| 参数 | 作用 |
|---|---|
| `--version` | 输出版本号 |
| `--self-test-report report.json [--full]` | 无界面自检并写 JSON 报告 |
| `--screenshot-dir DIR --demo-dir DIR` | 自动遍历全部页面截图后退出（开发验证用） |

自行打包：

```bat
py -3.11 -m venv .venv-build
call .venv-build\Scripts\activate
pip install -r requirements-build.txt
pyinstaller --clean --noconfirm build\StarBridgeStudio.spec
makensis build\installer.nsi
```

### C. Android 版（APK）

- 安装包：`ZeroStarBridgeStudio-v1.2.0-Android.apk`（约 55 MB，包名 `com.starbridge.studio`，versionName 1.2.0 / versionCode 10200，minSdk 24，targetSdk 34）。
- 品牌：应用名“Zero 星桥工坊”，首页副标题“Zero StarBridge Studio · 作者 zero”，使用带 `zero` 字样的新版图标。
- 纯本地 OCR：内置 ML Kit 中文离线模型，下载即用；Manifest 无 `INTERNET` 与 `ACCESS_NETWORK_STATE` 权限。
- 支持格式转换、PDF→PPTX（每页整页图片+OCR 备注）、音频剪辑、视频剪辑（比例 / 字幕 / 提取 BGM 为 MP3）等。
- 详见 `docs/Android版说明.md`。

## 七、自动更新机制

- 仓库地址已写入 `starbridge/__init__.py`：`GITHUB_OWNER = "doubao30"`、`GITEE_OWNER = "zeroapp"`、`REPO_NAME = "zero-starbridge-studio"`。
- 启动后后台同时请求：
  - GitHub：`https://api.github.com/repos/doubao30/zero-starbridge-studio/releases/latest`
  - Gitee：`https://gitee.com/api/v5/repos/zeroapp/zero-starbridge-studio/releases/latest`
- 比较版本号取较高者；同一版本合并两个平台的资产，下载链接按 **Gitee 优先、GitHub 回退** 排序；下载过程校验 HTTP 内容类型、文件长度与 `MZ` 文件头，失败自动切换下一个链接。
- 更新弹窗展示 Release 正文（更新内容）；“立即更新”根据当前是便携版还是安装版选择匹配的资产。
- 安装版识别：exe 同目录存在 `install_info.json` 且 `"edition":"installer"`（NSIS 安装脚本自动写入）。
- 启动环境变量：`STARBRIDGE_SKIP_UPDATE_CHECK=1` 可跳过本次启动检查（开发/截图用）。

## 八、版本规则

- 当前为 **v1.2.0**（Zero 品牌、全界面优化、自动更新、Windows 安装版）。
- 以后**每次修改都递增版本号**：新增功能/明显体验改进次版本 +1（如 `1.2.0 → 1.3.0`）；仅修复问题修订号 +1（如 `1.2.0 → 1.2.1`）；架构级大改主版本 +1。
- 每次同步更新：`starbridge/__init__.py`、`build/version_info.txt`、`CHANGELOG.md`、`README.md`、`docs/`、Android `build.gradle` 与 `installer.nsi`，并重新打包四件套、上传双平台 Release。

## 九、项目结构

```
starbridge/                  桌面端应用源码
  __init__.py                品牌、版本、仓库地址、联系邮箱
  main.py                    入口、自检、截图
  core/updater.py            自动更新：双平台 Release 检查、Gitee 优先下载、回退
  core/                      转换、OCR、音频、视频核心
  ui/update_dialog.py        更新提示框、下载进度与安装拉起
  ui/                        工作台、格式转换、影音工坊、设置、帮助、记录
  assets/                    logo.png / logo.ico / 贴图
android/                     Android 工程（v1.2.0）
build/                       PyInstaller spec、version_info.txt、installer.nsi
tests/                       pytest 回归测试（含 tests/test_updater.py）
scripts/                     Windows 打包 / 源码启动脚本
docs/                        开发文档、使用手册、版本规划、各界面截图
release/                     发布文件（四件套）
references/github/           GitHub 参考仓库清单与说明
```

## 十、测试

```bash
QT_QPA_PLATFORM=offscreen STARBRIDGE_SKIP_UPDATE_CHECK=1 python -m pytest tests -q
```

- `tests/test_core.py`：非递归文件夹、Markdown 多格式输出、PDF→PPTX 截图与 OCR 备注、图片 OCR、纯本地 OCR、音频/视频核心。
- `tests/test_ui.py`：窗口、入口、分类、全选展开设置、GPU 开关、帮助邮箱、历史、影音控件。
- `tests/test_updater.py`：版本比较、双平台 Release 合并与 Gitee 优先、回退下载、便携版/安装版资产选择、保存目录、安装版识别。

## 十一、许可与第三方

- 本项目以 **AGPL-3.0** 发布（见 `LICENSE`）；完整第三方依赖与参考仓库见 `THIRD_PARTY_NOTICES.md` 与 `references/github/REFERENCES.md`。
- FFmpeg 由 `imageio-ffmpeg` 提供；本项目不修改 FFmpeg 源码，遵守其 LGPL/GPL 条款。

## 十二、联系与反馈

**有问题请联系我的邮箱：z18126222832@iCloud.com。**

反馈时请附：Windows/Android 版本、输入文件类型、任务行的错误提示与大致操作步骤。