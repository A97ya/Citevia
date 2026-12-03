# Citevia

Citevia 是面向论文写作的 Windows 桌面参考文献管理工具，支持文献检索与信息核对、项目文献库、自定义参考文献格式，以及 Microsoft Word 引用插入与管理。

## 下载与安装

[下载 Citevia 最新正式版](https://github.com/A97ya/Citevia/releases/latest)

- Windows 安装包：在最新发布页下载以 `ReferenceStudio-Setup-` 开头的 Windows 安装包。
- 升级前保存并关闭 Word，退出 Citevia，再运行安装包覆盖升级，无须先卸载。
- 也可以在已安装软件的“设置 → 检查更新”中获取维护版本。
- 安装包未进行商业代码签名，请核对下载来源和发布页提供的 SHA-256。

## 主要功能

- 按 DOI 或论文标题批量导入，查看不同来源的文献信息与差异。
- 按论文项目管理文献库，保留文献、格式与项目设置。
- 自定义参考文献样例、作者规则、字体与段落排版，并复用期刊格式模板。
- 在 Microsoft Word 中插入和管理引用，支持重复引用编号复用、编号更新与分区参考文献。
- 支持在 Word 中直接 Delete 删除完整角标、整条参考文献或整块列表，下次插入或更新时同步删除并重新编号。
- Word 侧栏与桌面 Word 页面可设置 0–2 cm 悬挂缩进，支持跟随项目，也可分别为主文及补充材料设置。
- 数字书目编号使用统一制表位，多行作者正文对齐；数字上标范围连接符使用一致的西文字体。

## 4.4 文献数据更新

新增团队作者识别、同一 DOI 的完整页码补全、期刊名称编码修复及跨学科期刊缩写目录。旧条目需在文献详情点击“重新联网核验”；人工修改过的条目需确认新结果。无法确认的页码或文章号仍需核对原文。

4.4 安装包通过自动化与包内运行环境检查，尚未完成实际安装和 Word 端完整验收。[4.4 更新说明](https://github.com/A97ya/Citevia/releases/tag/v4.4-build.1)

## 4.3 升级提示

旧文稿需在升级后，对主文和使用过的补充材料分别执行一次“更新引用”并保存，以应用排版修正，并解除旧版引用和书目控件的删除锁定。Word 文档整体只读或受保护的限制不会被绕过。未运行 Citevia 时，删除操作不会实时同步其他位置或自动编号。

在 Word 侧栏取消“跟随项目”，输入悬挂缩进数值后点击“更新引用”；0 表示不悬挂缩进。手动修改过的参考文献段落继续优先保留，也可在 Word 中直接调整。

[4.3 更新说明](https://github.com/A97ya/Citevia/releases/tag/v4.3-build.1) | [4.2 历史版本](https://github.com/A97ya/Citevia/releases/tag/v4.2-build.1) | [4.2 图文说明书](https://github.com/A97ya/Citevia/releases/download/v4.2-build.1/Citevia-4.2-Manual.pdf)（说明书不含 4.3 新增缩进控件）

多来源信息一致不等于绝对无误。正式投稿前，请核对原文与目标期刊要求；操作重要文稿前，请自行保留副本。

## 更新渠道与兼容性

正式项目和后续发布统一使用 [A97ya/Citevia](https://github.com/A97ya/Citevia)。旧仓库地址仅保留为旧版兼容更新通道；升级后使用新渠道。历史版本请从本仓库的 [Releases](https://github.com/A97ya/Citevia/releases) 查看。

为保持覆盖升级与现有文献库兼容，安装包文件名及部分内部标识保留 `ReferenceStudio`。产品名称和对外展示统一为 **Citevia**。

## 源代码与问题反馈

完整应用源码随正式版本提供，请下载同一发布页中以 `ReferenceStudio-Source-` 开头的 ZIP 文件。GitHub 自动生成的 “Source code” 压缩包仅对应当前仓库文件，不等同于完整应用源码包。

[报告问题或建议](https://github.com/A97ya/Citevia/issues)时，请说明软件版本、复现步骤和错误提示，不要上传密码、令牌或未经处理的私人论文内容。
