<!-- Copyright 2026 Hubbertt. All Rights Reserved. -->

# AdvancedLatexRenderer

## English

`AdvancedLatexRenderer` is an offline LaTeX rendering plugin for Unreal Engine 5.

It converts LaTeX input into MicroTeX-authored layout plus Blend2D texture output, resolves layout metrics required by the host UI, and keeps its own managed font and raster path so it can ship independently. Optional SVG markup export remains available as an auxiliary/debug surface, but the production rendering path is texture-first. The plugin is intended for formula rendering workflows in UMG, Slate, and higher-level content systems.

### Modules

- `LatexTextCore`: text shaping and font lookup support used by the formula pipeline
- `LatexRenderShared`: shared interop contracts and lightweight transport types
- `LatexRenderBackend`: MicroTeX integration and backend-facing formula payload/raster generation
- `LatexRenderCore`: main runtime service, capability queries, request normalization, and texture output orchestration
- `LatexUMG`: UMG-facing APIs and Blueprint integration
- `LatexUMGEditor`: editor-only provider details integration
- `LatexUMGEditorTests`: editor automation coverage for runtime and diagnostics bridges

### Coupling Model

`AdvancedLatexRenderer` is independently shippable and usable on its own.

It owns LaTeX parsing, managed font fallback, and the local Blend2D texture path. The runtime contract is texture-first and texture-only.

### Public Integration Surface

Primary external entry points:

- `FLatexRenderCore`
- `ULatexBlueprintAPI`

When `AdvancedMarkdownFlow` is present, `AdvancedLatexRenderer` can also act as a standard Markdown provider contributor:

- runtime: LaTeX rendering remains behind the Markdown tag-provider contract
- editor: `LatexUMGEditor` contributes LaTeX-specific parameter rows into Markdown's provider shell through Markdown's reflected details bridge instead of a compile-time module dependency

The current LaTeX sample registration shape is:

- `TagName = "latex"`
- `ProviderName = "AdvancedLatexRenderer.Details"`
- the reflected registration carries `ULatexMarkdownProviderSettings` as the provider-owned settings object class
- property rows are surfaced in provider-contract order through `UMarkdownFlowDetailsBridge::RegisterRendererPropertyExtension(...)`, with optional property-presentation metadata registered alongside them

Future custom-tag providers can follow the same pattern without introducing a third shared plugin.

Recommended APIs for external use:

- Capability queries: `FLatexRenderCore::GetRuntimeCapabilities()`
- Output checks: `FLatexRenderCore::IsOutputModeSupported(...)`
- Render requests: `FLatexRenderCore::RenderSync(...)`, `RenderAsync(...)`, `Precache(...)`
- Optional markup export: `FLatexRenderCore::ExportSvgStringSync(...)`
- Signature and normalization helpers: `FLatexRenderCore::BuildRequestSignature(...)`, `NormalizeInteropRenderRequestDescriptor(...)`

### Output Model

Current production-facing output mode is `Texture`.

LaTeX rendering now draws directly through MicroTeX + Blend2D and produces authoritative texture pixels plus layout metrics in one path.

### Provider Layering

When integrated with MarkdownFlow, the layering is:

- Markdown shell / layout engine
- LaTeX provider-facing integration contract
- `AdvancedLatexRenderer` internal backend implementation

MarkdownFlow should not depend on the internal Blend2D or MicroTeX details. It only consumes standard request, measure, render, and editor-extension outputs.

### Managed Fonts

The plugin now ships a controlled TeX-oriented font manifest and fallback chain inside its own package so that formula rendering remains stable when the plugin is distributed alone.

- Official managed families include the shipped Computer Modern / math symbol set such as `cmr10`, `cmmi10`, `cmsy10`, `cmex10`, `cmss10`, `cmtt10`, `cmbx10`, and related variants
- Generic requests such as `regular`, `serif`, `sans-serif`, `monospace`, `math`, and `symbol` are normalized onto the managed fallback chain first
- Runtime aliases registered by the host are loaded ahead of unmanaged fallback and can be used to introduce additional font files without modifying the plugin package
- Chinese characters inside MicroTeX text segments can be routed through a runtime alias named `AdvancedLatexRenderer.DocumentText` so they use the host document font instead of math fonts
- External fonts outside the managed set are supported on a best-effort basis only; if they do not provide compatible glyph coverage or metrics, the plugin falls back to the managed chain instead of promising identical typography
- The current source tree already bundles the managed TeX font files under `Resources/Fonts/...`, and the `DocumentText` aliases activate when the matching bundled files are present beside the plugin

### Platform Notes

- `AdvancedLatexRenderer.uplugin` currently exposes the runtime modules to `Win64`, `Mac`, `IOS`, and `Android` so project-level cross-platform compilation and packaging can resolve the plugin consistently.
- `Win64` and `Android` remain the currently re-validated release targets in this repository.
- `Texture` output is compiled directly from the source-managed `Blend2D` tree; no prebuilt runtime `.lib` is required in the plugin package.
- The Android path has now been verified through a local end-to-end project build, including native arm64 compile, `libUnreal.so` link, and APK packaging.
- `Mac` and `IOS` are kept enabled for project compilation/package workflows, but this README does not elevate them into a separate marketplace-style validation promise.

### Installation

1. Copy `AdvancedLatexRenderer` into the project `Plugins` directory.
2. Regenerate project files if needed.
3. Build the host project in Unreal Engine 5.7.
4. Enable the plugin in the Unreal Editor.
5. If you want Chinese document-text fallback, optionally ship matching files under `Resources/Fonts/DocumentText`; the runtime aliases are registered only when those files exist.

### Support

- Packaged documentation entry point: `README.md`
- Support contact: `hubertwei97@gmail.com`
- Fill `MarketplaceURL` in `AdvancedLatexRenderer.uplugin` only after the final Fab listing is created.

### Third-Party Software

The active source-build path currently depends on:

- `MicroTeX`
- `tinyxml2`
- `stb`
- `Blend2D`

`AsmJit` may still appear in `ThirdPartyNotices.txt` because upstream Blend2D carries it for JIT-capable builds, but the current packaged runtime path keeps `BL_BUILD_NO_JIT=1`, so JIT is not part of the active shipping pipeline.

`LatexTextCore` also links Unreal Engine-supplied `HarfBuzz`, `FreeType2`, `ICU`, `zlib`, and `UElibPNG`. These libraries are not vendored into the plugin root and remain governed by the Unreal Engine distribution that provides them.

The repository preserves the relevant bundled-font license texts under `Resources/Fonts/...`. `Resources/Fonts/DocumentText/*.ttf` is now physically present in the source tree, so the related runtime aliases can participate in packaged builds.

See `ThirdPartyNotices.txt` for license texts and preservation requirements.

### Warning Governance

- `LatexRenderBackend.Build.cs` keeps module-wide compatibility switches only because first-party glue and vendored sources still share one compile carrier.
- First-party code should remain warning-clean; new suppressions should be localized to the specific vendor file or pragma site whenever possible.
- The warning governance summary is intentionally kept in this README instead of a second release-facing root document.

### Scope

This plugin is responsible for:

- offline LaTeX formula parsing and direct texture rasterization
- formula layout metrics
- Blueprint and runtime service entry points for formula rendering

This plugin is not intended to provide:

- Markdown document parsing
- general-purpose SVG parsing or presentation
- browser-style HTML or document rendering
- project-specific content management logic

### Packaging Guidance

The formal Fab deliverable is the `AdvancedLatexRenderer` plugin root only.

Keep `Source/...`, `Resources/...`, `README.md`, `LICENSE`, `CHANGELOG.md`, `ThirdPartyNotices.txt`, and `Config/FilterPlugin.ini`.

Do not ship repository-level `MDLatex.uproject`, `BuildValidation`, host projects, or transient build outputs as part of the plugin package.

### Documentation

- Descriptor: `AdvancedLatexRenderer.uplugin`
- Packaging filter: `Config/FilterPlugin.ini`
- Backend build policy: `Source/LatexRenderBackend/LatexRenderBackend.Build.cs`
- Core service: `Source/LatexRenderCore/Public/LatexRenderCoreService.h`
- Blueprint API: `Source/LatexUMG/Public/LatexBlueprintAPI.h`
- Font inventory and license mapping: `ThirdPartyNotices.txt`
- Document-text font license: `Resources/Fonts/DocumentText/OFL.txt`
- Changelog: `CHANGELOG.md`
- Third-party notices: `ThirdPartyNotices.txt`
- License: `LICENSE`

## 中文

`AdvancedLatexRenderer` 是一个面向 Unreal Engine 5 的离线 LaTeX 渲染插件。

它负责把 LaTeX 输入转换为 `MicroTeX + Blend2D` 纹理输出与宿主界面所需的布局指标，并保有自身的受控字体链，因此可以独立发行和单独使用。可选的 SVG markup 导出仍然保留为辅助/调试接口，但正式渲染主路径是 texture-first。插件主要面向 UMG、Slate 以及更上层内容系统中的公式渲染场景。

### 模块

- `LatexTextCore`：公式链路所需的文本 shaping 与字体查找支持
- `LatexRenderShared`：共享的互操作契约与轻量传输类型
- `LatexRenderBackend`：MicroTeX 集成与面向后端的公式 payload / 纹理生成
- `LatexRenderCore`：主运行时服务、能力查询、请求归一化与输出编排
- `LatexUMG`：面向 UMG 的接口与 Blueprint 集成
- `LatexUMGEditor`：编辑器侧 provider details 集成
- `LatexUMGEditorTests`：运行时与诊断桥接相关的编辑器自动化覆盖

### 耦合模型

`AdvancedLatexRenderer` 可以独立发行、独立启用、独立使用。

它自身负责 LaTeX 解析、受控字体 fallback，以及本地 texture 栅格输出；SVG markup 导出仅作为辅助接口保留。当前正式运行时契约是 texture-only。

### 对外公开接口

主要对外入口：

- `FLatexRenderCore`
- `ULatexBlueprintAPI`

当项目同时安装 `AdvancedMarkdownFlow` 时，`AdvancedLatexRenderer` 也可以作为标准 Markdown provider 贡献方参与接入：

- runtime：LaTeX 渲染继续收敛在 Markdown 的 tag-provider 契约之后
- editor：`LatexUMGEditor` 通过 Markdown 提供的反射 details bridge，把 LaTeX 专属参数行注入 Markdown 的 provider 壳子，而不是直接编译依赖 Markdown 模块

当前 LaTeX 样板的注册形态为：

- `TagName = "latex"`
- `ProviderName = "AdvancedLatexRenderer.Details"`
- 反射注册载荷携带 `ULatexMarkdownProviderSettings` 作为 provider-owned settings object class
- 通过 `LatexMarkdownProviderContract` 提供有序属性列表与属性展示描述，并由 `UMarkdownFlowDetailsBridge::RegisterRendererPropertyExtension(...)` 注入 Markdown 壳子

未来任何自定义 tag provider 都可以沿用这套模式，而不需要引入第三个共享插件。

建议对外优先使用：

- 能力查询：`FLatexRenderCore::GetRuntimeCapabilities()`
- 输出模式判断：`FLatexRenderCore::IsOutputModeSupported(...)`
- 渲染请求：`FLatexRenderCore::RenderSync(...)`、`RenderAsync(...)`、`Precache(...)`
- 复用型 SVG 导出：`FLatexRenderCore::ExportSvgStringSync(...)`
- 签名与归一化辅助：`FLatexRenderCore::BuildRequestSignature(...)`、`NormalizeInteropRenderRequestDescriptor(...)`

### 输出模型

当前正式接入输出模式为：

- `Texture`

当前生产链路以 `Texture` 为主；若保留兼容枚举或调试链路，也不改变 provider 决定真实后端与最终交付数据格式这一原则。

### Provider 分层

当它与 MarkdownFlow 组合使用时，推荐分层为：

- Markdown 壳层 / 排版引擎
- LaTeX provider-facing 标准接入契约
- `AdvancedLatexRenderer` 内部 backend 实现

MarkdownFlow 不应依赖 Blend2D 或 MicroTeX 的内部细节；它只消费标准 request、measure、render 和 editor-extension 输出。

### 受控字体

插件现在在自身包内维护了一套 TeX 导向的受控字体 manifest 与 fallback 顺序，用于保证单独发行时公式排版仍然稳定。

- 官方受控字体集合包括随包的 Computer Modern / 数学符号字体，例如 `cmr10`、`cmmi10`、`cmsy10`、`cmex10`、`cmss10`、`cmtt10`、`cmbx10` 及其相关变体
- `regular`、`serif`、`sans-serif`、`monospace`、`math`、`symbol` 等通用家族名会先归一到受控 fallback 链
- 宿主运行时注册的字体别名会优先参与解析，可在不改插件包的情况下接入额外字体文件
- 官方受控集合之外的外部字体仅提供 best-effort 支持；若字形覆盖或度量不兼容，插件会回退到受控链，而不是承诺完全一致的排版结果
- 当前源码树已经在 `Resources/Fonts/...` 下随包保留受控 TeX 字体与相关许可证文本；`DocumentText` 的字体别名会在对应随包字体文件存在时参与运行时解析

### 平台说明

- `AdvancedLatexRenderer.uplugin` 当前已向 `Win64`、`Mac`、`IOS`、`Android` 暴露运行时模块，以保证项目级跨平台编译与打包链路能稳定解析插件
- `Win64` 与 `Android` 仍然是本仓库里已经重新完成验证的正式发行目标
- `Texture` 输出现在直接由源码形态的 `Blend2D` 参与 UBT 编译，插件包内不需要预置运行时 `.lib`
- Android 路线现已完成一次本地端到端实证构建，覆盖了 `arm64` 原生编译、`libUnreal.so` 链接以及 APK 打包
- `Mac`、`IOS` 当前保留为项目编译/打包可用目标，但这里暂不把它们写成独立的 marketplace 式正式验证承诺

### 安装方式

1. 将 `AdvancedLatexRenderer` 复制到项目的 `Plugins` 目录
2. 按需要重新生成工程文件
3. 在 Unreal Engine 5.7 下编译宿主项目
4. 在 Unreal Editor 中启用本插件
5. 如需中文文本段字体回退，可额外随插件分发 `Resources/Fonts/DocumentText` 中的字体文件；只有这些文件实际存在时，对应运行时别名才会启用

### 支持方式

- 随包文档入口：`README.md`
- 支持联系方式：`hubertwei97@gmail.com`
- `AdvancedLatexRenderer.uplugin` 中的 `MarketplaceURL` 应在最终 Fab listing 创建后再回填

### 第三方软件

当前实际源码构建主路径依赖：

- `MicroTeX`
- `tinyxml2`
- `stb`
- `Blend2D`

`AsmJit` 仍可能出现在 `ThirdPartyNotices.txt` 中，因为上游 Blend2D 会为支持 JIT 的构建形态保留相关许可证；但当前打包路径启用了 `BL_BUILD_NO_JIT=1`，JIT 不属于正式出货运行时链路。

`LatexTextCore` 还会链接 Unreal Engine 自带的 `HarfBuzz`、`FreeType2`、`ICU`、`zlib` 与 `UElibPNG`。这些库不随插件根目录单独 vendor，而是继续受提供它们的 Unreal Engine 发行版约束。

仓库在 `Resources/Fonts/...` 下保留了已随包字体对应的许可证文本。`Resources/Fonts/DocumentText/*.ttf` 现已在源码树中实际存在，因此相关运行时字体别名也能够参与正式打包链路。

许可证全文与保留要求见 `ThirdPartyNotices.txt`。

### Warning 治理

- `LatexRenderBackend.Build.cs` 目前仍保留少量模块级兼容开关，因为第一方 backend glue 与仓库内第三方源码还共用同一个编译承载层。
- 第一方代码应继续保持 warning-clean；若新增 warning，优先在具体 vendor 文件或局部 pragma 处收敛，而不是继续扩大模块级关闭范围。
- 这部分 warning 治理摘要直接保留在本 README 中，不再额外分拆成第二份发行根目录文档。

### 职责边界

本插件负责：

- 离线 LaTeX 公式解析
- 公式布局指标计算
- Blend2D 纹理输出
- 可选的 SVG markup 导出接口
- 公式渲染所需的 Blueprint 与运行时服务入口

本插件不负责：

- Markdown 文档解析
- 通用 SVG 解析
- 浏览器式 HTML 或文档渲染
- 项目私有内容管理逻辑

### 打包建议

Fab 正式交付物只包含 `AdvancedLatexRenderer` 插件根目录本身。

正式发版时保留 `Source/...`、`Resources/...`、`README.md`、`LICENSE`、`CHANGELOG.md`、`ThirdPartyNotices.txt` 与 `Config/FilterPlugin.ini`。

不要把仓库级 `MDLatex.uproject`、`BuildValidation`、历史 HostProject 或瞬时构建产物打进插件发行包。

### 相关文件

- 描述文件：`AdvancedLatexRenderer.uplugin`
- 打包过滤规则：`Config/FilterPlugin.ini`
- Backend 构建策略：`Source/LatexRenderBackend/LatexRenderBackend.Build.cs`
- 核心服务：`Source/LatexRenderCore/Public/LatexRenderCoreService.h`
- Blueprint 接口：`Source/LatexUMG/Public/LatexBlueprintAPI.h`
- 字体清单与许可证映射：`ThirdPartyNotices.txt`
- 正文字体许可证：`Resources/Fonts/DocumentText/OFL.txt`
- 更新记录：`CHANGELOG.md`
- 第三方声明：`ThirdPartyNotices.txt`
- 许可证：`LICENSE`
