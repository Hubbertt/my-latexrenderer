# Advanced Latex Renderer

[English Documentation](#english-documentation) | [中文文档](#中文文档)

---

<h2 id="english-documentation">English Documentation</h2>

### 1. Overview
**Advanced Latex Renderer** is a high-performance, cross-platform LaTeX to `UTexture2D` rendering engine for Unreal Engine. Built on top of **MicroTeX** and **NanoSVG**, it parses LaTeX mathematically and rasterizes it into high-quality, vector-like lossless images completely offline using pure C++.

Unlike traditional WebBrowser-based solutions, this plugin has **zero network dependencies**, **no browser overhead**, and flawlessly integrates with UMG Rich Text natively. 

### 2. Synergy & Soft-Coupling with Advanced Markdown
This plugin works perfectly as a standalone LaTeX engine. However, it is structurally **soft-coupled** with our other plugin, **Advanced Markdown**. 
* If you install both plugins, `Advanced Markdown` will automatically detect the LaTeX decorator and render math formulas written in Markdown seamlessly. 
* If you only use one, there are **no missing references or crash issues**—formulas will simply fall back to raw text. This is a true plug-and-play architecture.

### 3. Project Settings
You can configure the global behavior of the renderer without modifying C++ code.
**Path:** `Edit -> Project Settings -> Plugins -> Advanced Latex Renderer`
* **Max Svg Cache Size**: The maximum number of rasterized LaTeX `UTexture2D` kept in VRAM (Default: 100). 
  * *Tip:* For PC/Console games heavy on math content, increase this to `300-500` for better performance. For Mobile (Android/iOS), keep it around `50-100` to save memory. The plugin uses a smart LRU cache—when the limit is reached, it safely clears old textures using UE's native Garbage Collection to prevent memory leaks.

### 4. Math Syntax & UMG Tags
If you are using the `Advanced Markdown` plugin alongside this one, you can write math formulas directly using standard Markdown syntax. If used standalone, use the raw Rich Text tags.

* **Inline Math:**
  * **Markdown:** `$ E=mc^2 $`
  * **Raw Tag:** `<latex>E=mc^2</>`
  * *Behavior:* Renders inline, automatically aligning its baseline with the surrounding text.
* **Display / Block Math (Centered):**
  * **Markdown:** `$$\int_0^\infty x^2 dx$$`
  * **Raw Tag:** `<latex display="block">\int_0^\infty x^2 dx</>`
  * *Behavior:* Automatically wraps to a new line and centers the formula within the UI block.
* **Color Inheritance:**
  * Formulas act like chameleons—they automatically inherit the text color of the surrounding UMG Rich Text Block or `<red>...</>` tags.

### 5. Blueprint API Reference (Category: Advanced Latex)
* **Render Latex to Texture (Async)**
  * *Inputs:* `Latex Code` (String), `Text Size` (Float), `Text Color` (LinearColor), `Zoom` (Float).
  * *Outputs:* Returns an execution pin `On Completed` with `FLatexRenderResult`.
  * *Usage:* Best for generating high-quality dynamic formulas at runtime. The heavy pixel rasterization is safely offloaded to a background thread pool, guaranteeing **0ms hitches** on the game thread.
* **Render Latex To Texture Sync**
  * *Outputs:* Instantly returns `FLatexRenderResult`.
  * *Usage:* Synchronous blocking render. Best used in Editor Utility Widgets or loading screens where immediate generation is required.
* **Precache Latex Symbols**
  * *Inputs:* Array of common symbols (e.g., `+`, `-`, `=`, `\pi`).
  * *Usage:* Pre-renders specific symbols into VRAM during loading screens to eliminate micro-stutters upon their first appearance in UI.
* **Clear Svg Texture Cache** / **Clear Specific Svg Cache**
  * *Usage:* Manually and safely unroots cached textures to force garbage collection. Useful when closing a massive UI panel.
* **Set Max Svg Cache Size** / **Get Max Svg Cache Size**
  * *Usage:* Dynamically adjust the VRAM cache capacity at runtime (saves automatically to the project's config).

### 6. Technical Details & Compatibility
* **Supported Engine Version:** Strictly tested and verified for **5.7.4**. 
* **Supported Target Platforms:** Win64, Mac, Android, iOS.
* **Dependencies:** MicroTeX and NanoSVG are fully integrated as static libraries. No additional environment setup or third-party installations are required by the user.

### 7. Installation
1. Close your Unreal Engine editor.
2. Create a `Plugins` folder in your project's root directory (if it doesn't already exist).
3. Drop the `AdvancedLatexRenderer` folder into the `Plugins` directory.
4. Launch the project. When prompted to rebuild missing modules, click "Yes".
5. Ensure the plugin is enabled via `Edit -> Plugins`.

### 8. Support
For bug reports, feature requests, or technical support, please contact:
* **Email / Issue Tracker:** `[Insert Your Email or GitHub/Gitee Link Here]`

---

<br>

<h2 id="中文文档">中文文档</h2>

### 1. 简介
**Advanced Latex Renderer** 是一款专为虚幻引擎打造的高性能、全平台 LaTeX 数学公式渲染插件。它基于纯 C++，在底层利用 **MicroTeX** 与 **NanoSVG** 将 LaTeX 解析并光栅化为高质量、无损的 `UTexture2D`。
本插件**零网络依赖、无内置浏览器开销**，支持跨平台虚拟文件系统（穿透移动端沙盒读取字体），并完美集成于 UMG 富文本组件中。

### 2. 与 Advanced Markdown 的软耦合联动
本插件可以作为独立的数学公式引擎完美运行。同时，它与我们的另一款插件 **Advanced Markdown** 进行了极度优雅的**软耦合设计（Soft-Coupling）**。
* 如果你同时安装了两款插件，Markdown 插件会自动识别并渲染标准 Markdown 文本中的数学公式。
* 如果你拔掉其中任何一款，**绝不会产生引用报错或崩溃**，无法渲染的公式只会平滑回退为普通纯文本。

### 3. 项目全局设置
无需修改 C++ 源码即可控制缓存策略：
**路径:** `编辑 (Edit) -> 项目设置 (Project Settings) -> 插件 (Plugins) -> Advanced Latex Renderer`
* **Max Svg Cache Size (最大缓存数量)**: 显存中保留的最大光栅化公式纹理数量（默认 100）。
  * *建议:* PC 端如果包含大量公式，可调高至 `300-500` 提升性能；移动端建议保持 `50-100` 以节省内存。插件采用智能 LRU 机制安全移除旧纹理，交由引擎 GC 自动回收，彻底杜绝内存泄漏。

### 4. 公式书写规范与底层标签
搭配 `Advanced Markdown` 插件时可直接书写 Markdown 语法；单独使用时请在 UMG 富文本块中使用底层标签：

* **行内公式 (Inline Math):**
  * **Markdown语法:** `$ E=mc^2 $`
  * **底层富文本标签:** `<latex>E=mc^2</>`
  * *排版表现:* 完美融入当前行文本流，并自动计算基线偏移（Baseline）与汉字/英文字母对齐。
* **块级居中公式 (Display / Block Math):**
  * **Markdown语法:** `$$\int_0^\infty x^2 dx$$`
  * **底层富文本标签:** `<latex display="block">\int_0^\infty x^2 dx</>`
  * *排版表现:* 自动换行，并在 UI 控件中居中独立显示。
* **智能变色龙机制:** 公式会自动继承外层富文本（或高亮标签）的颜色，无需手动指定。

### 5. 蓝图 API 详解 (分类目录: Advanced Latex)
* **Render Latex to Texture (Async) / 异步渲染**
  * *输入:* `Latex Code` (字符串), `Text Size` (字号), `Text Color` (颜色), `Zoom` (渲染精度，推荐2.0)。
  * *输出:* 异步引脚 `On Completed` -> `Result` (包含生成纹理与基线的结构体)。
  * *说明:* 运行时动态生成的首选方案。它利用专属后台线程池执行极度消耗 CPU 的像素光栅化操作，并安全返回给主线程，**即使同屏渲染 100 个复杂矩阵也绝对不会卡顿主线程**。
* **Render Latex To Texture Sync / 同步渲染**
  * *说明:* 阻塞主线程瞬间生成公式贴图。适合在 Editor Utility Widgets (编辑器工具) 或游戏 Loading 界面中使用。
* **Precache Latex Symbols / 预热缓存**
  * *说明:* 在游戏加载时提前将常用符号（如 `+`, `-`, `=`, `\pi`）渲染至显存，消除首次排版的微小延迟。
* **Clear Svg Texture Cache / 清空缓存**
  * *说明:* 放弃当前所有缓存贴图的所有权，强迫引擎垃圾回收。适合在关闭长篇阅读器 UI 时调用。
* **Set Max Svg Cache Size / 动态设置缓存上限**
  * *说明:* 蓝图运行时动态修改显存策略（自动保存至本地配置）。

### 6. 技术规格与兼容性
* **支持的引擎版本:** 仅针对 **5.7.4** 版本进行了严格测试与验证。
* **支持的打包平台:** Win64, Mac, Android, iOS。
* **第三方依赖:** MicroTeX 与 NanoSVG 已作为静态库完全内置。用户开箱即用，无需配置任何额外环境或下载外部依赖。

### 7. 安装指南
1. 关闭虚幻引擎编辑器。
2. 如果项目根目录没有 `Plugins` 文件夹，请新建一个。
3. 将 `AdvancedLatexRenderer` 文件夹完整拖入 `Plugins` 目录。
4. 启动项目。如果引擎提示需要重新编译缺失的模块，请点击“是 (Yes)”。
5. 在引擎的 `编辑 (Edit) -> 插件 (Plugins)` 面板中确认该插件已启用。

### 8. 技术支持
如遇 Bug、有功能建议或需要技术支持，请联系：
* **邮箱 / 问题追踪:** `[请在此处填写你的邮箱或 GitHub/Gitee 链接]`