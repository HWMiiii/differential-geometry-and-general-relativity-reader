# 微分几何与广义相对论阅读器

憨味米和 Chat GPT 制作

面向物理系学生及自学者的中文离线阅读 App，按梁灿彬、周彬《微分几何入门与广义相对论》的教材顺序组织。上、中、下三册共 134 个阅读入口，包含两份补讲和附录 A–J。讲解、笔记和习题可在同一页连续阅读。

## 下载 v1.0.0

| 平台 | 成品 | 打开方式 |
| --- | --- | --- |
| Windows 10/11 x64 | [便携版 ZIP · 351.74 MiB](https://github.com/HWMiiii/differential-geometry-and-general-relativity-reader/releases/download/v1.0.0/DGR-Reader-v1.0.0-Windows-x64.zip) | 完整解压，双击“微分几何与广义相对论阅读器.exe”。固定版 WebView2 已随包提供，系统需有 .NET Framework 4.8 或 4.8.1。 |
| Android 8.0 及以上 | [签名 APK · 49.27 MiB](https://github.com/HWMiiii/differential-geometry-and-general-relativity-reader/releases/download/v1.0.0/DGR-Reader-v1.0.0-Android.apk) | 在设备上打开 APK，按系统提示允许本次安装。 |

[完整发行说明](https://github.com/HWMiiii/differential-geometry-and-general-relativity-reader/releases/tag/v1.0.0) · [下载文件的 SHA-256 清单](https://github.com/HWMiiii/differential-geometry-and-general-relativity-reader/releases/download/v1.0.0/SHA256SUMS.txt)

## 使用界面

**Windows 便携版**　展开首页目录可以直接选节。下图右侧是附录 §I.1「主纤维丛」的整节阅读界面，图 I-1 下方可分别查看下册印刷页码和合订 PDF 页码。点击截图可查看大图。

| 从目录选节 | 阅读讲解与原图 |
| --- | --- |
| [![Windows 首页展开上册第 1 章，§1.3 后紧接第一章习题补讲](docs/screenshots/windows-home.png)](docs/screenshots/windows-home.png) | [![Windows 阅读附录 §I.1，图 I-1 的页码链接为下册印 253／PDF 1083](docs/screenshots/windows-reading.png)](docs/screenshots/windows-reading.png) |

**Android 签名版**　以下画面截自 Android 15 模拟器。搜索框里可以直接输入式号，点正文里的公式可查看并复制 LaTeX，点插图可放大查看图注。

| 搜索式号 J-6-11 | 查看公式的 LaTeX | 放大图 1-1「复合映射」 |
| --- | --- | --- |
| [![Android 软键盘输入 J-6-11，搜索结果定位到附录 §J.6](docs/screenshots/android-search.png)](docs/screenshots/android-search.png) | [![Android 公式原文窗口，提供复制 LaTeX 按钮](docs/screenshots/android-latex.png)](docs/screenshots/android-latex.png) | [![Android 查看复合映射原图，图下保留图注](docs/screenshots/android-figure.png)](docs/screenshots/android-figure.png) |

## 怎么读

首页按“册 → 章或附录 → 节”展开。点节名即可阅读，也可直达讲解、笔记或习题。可以按节号、题号、公式编号或词语搜索，点击公式查看和复制 LaTeX，放大原图，展开或收起解答。摘录、截图和打印均可使用。阅读位置、主题、字号和作答保存在本机，学习状态由读者自行确认。

正文、公式、字体、原图与搜索索引均可离线使用，无需安装 Obsidian。回查原书时，可自选对应的三册合订 PDF。例如附录 A 首页对应上册印刷第 419 页、合订 PDF 第 435 页。应用内没有问答或模型服务。

## 版本与校验

Windows 和 Android 的内容修订均为 `DGR-20261207-7c1e049c0f-v1`。应用启动时验证加密内容及签名，也可在阅读器中打开“版本与校验”。Windows EXE 未使用受信任的发布者证书。Android 使用独立的 APK 安装签名，证书 SHA-256 为 `50a591d87949ea1c24a472c1c0747e13e88281550d568e435ceb539080a88ff6`。

Windows 10 22H2 x64 上已从正式 ZIP 解压并逐一打开全部 134 个入口。Android 8.0 与 Android 15 模拟器已验证飞行模式阅读、软键盘搜索、触屏操作、续读、教材授权和精确页定位。两台模拟器打印附录 A 均为 12 页，每页均保留署名。Windows 11、Android 实体手机和物理打印机未实测。

## 署名与来源

梁灿彬、周彬著《微分几何入门与广义相对论》，科学出版社。上册为 2006 年第二版，中册与下册为 2009 年第二版。本阅读器是非官方学习整理，免费学习，请保留“憨味米和 Chat GPT 制作”的署名，请勿冒名或打包售卖。原著、原图及第三方组件的权利归各自权利人。离线加密提高直接拆包和替换内容的成本，运行中的客户端仍可能被逆向或提取。
