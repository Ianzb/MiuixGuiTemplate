<!--suppress HtmlDeprecatedAttribute, HtmlDeprecatedTag -->
<div align="center">

# MiuixGuiTemplate

### 基于 Miuix 的 LSPosed 模块模板

[接口文档](docs/API.md) | [原生 Hook 指南](docs/NATIVE_HOOK.md) | [原生 Hook 实现规范](docs/NATIVE_HOOK_SPEC.md) | [二次开发指南](docs/CUSTOMIZE.md) | [模块开发工作流](docs/WORKFLOW.md) | [更新日志](changelog.md)

![Platform](https://img.shields.io/badge/Platform-Android-green)
![LSPosed](https://img.shields.io/badge/LSPosed-libxposed%20102-blue)

</div>

**MiuixGuiTemplate** 是一个开箱即用的 **LSPosed 模块模板**，基于 [libxposed API 102](https://libxposed.github.io/api/index-all.html) 与 [Miuix](https://github.com/compose-miuix-ui/miuix) Compose 组件库，提供一套完整的 Hook 二次封装接口与可复用 UI 组件，帮助你快速构建自己的 Xposed 模块。

<br>

# 功能

- **Hook 封装** — `hookBefore` / `hookAfter` / `hookReplace` / `intercept` / `findAndHook*` / `hookAll*` / `hookClassInitializer` / `invokeOriginal`，统一句柄管理
- **原生 Hook 封装** — `NativeHookHelper` / `BaseNativeHook` / `BaseLoad.initNativeHook`，与 JavaHook 对称的一键接入（声明、加载、开关、安全兜底）；面向 Rust 应用（`flutter_rust_bridge` / 纯 Rust 库），详见[原生 Hook 指南](docs/NATIVE_HOOK.md)，原生实现的行为与安全红线见 [原生 Hook 实现规范](docs/NATIVE_HOOK_SPEC.md)
- **版本 / 设备筛选** — 统一的 `HookVersionGate` 与 `deviceScope`：版本支持 `>` `<`、多重规则（AND/OR），可按 Android / HyperOS / MIUI / 应用版本；设备支持手机 / 平板 / 折叠屏区分，默认各设备通用，并可在设置中手动覆盖当前设备类型
- **安全模式** — 设置页「模块」分区声明安全模式状态并提供入口，二级页逐应用开关安全模式并查看崩溃计数
- **主动申请作用域** — 启用选项时自动为未授权目标申请作用域
- **DexKit 缓存** — 带 JSON 持久化、版本失效校验与文件锁的 DexKit 缓存，支持 Root 清空
- **统一配置系统** — 自定义键名、默认值、持久化、跨进程镜像、JSON 导出导入
- **组件与 Hook 绑定** — 开关 / 箭头 / 下拉 / 滑块 / 复选框 / 单选 / 文本卡片，标题接入全局搜索
- **设备独占控制** — 配置项声明 `deviceScope`（手机 / 平板 / 折叠屏）后，非白名单设备上**禁用灰显不隐藏**，切换「当前设备类型」实时生效；hook 侧同步跳过
- **二级页面模板** — 主导航内打开，宽屏继续显示顶部胶囊或左侧导航；支持独立 Activity 入口
- **应用内检查更新** — 设置页「更新」分区支持启动自动检查与手动检查；发现新版本后展示更新说明、下载百分比和进度条，下载完成后自动打开系统安装界面（仓库地址见 `UpdateChecker.REPO`，需改为自己的仓库）
- **功能标签页** — 以「功能页 + 子页面搜索」的形态内置每种组件类型的示例，便于快速上手
- **两种悬浮底栏** — 设置页可切换 `HyperOS 玻璃`（官方 `GlassNavigationBar`）与 `iOS 液态玻璃`（移植自 miuix 官方示例，镜面折射 + 动态高光），窄屏与未启用侧栏的宽屏生效
- **可切换侧栏** — 宽屏可用 `GlassNavigationRail` 取代底栏，形态可选「顶部胶囊」与「左侧面板」；页面内容按侧栏宽度让位，侧栏玻璃可连续采样页面内容
- **宽屏全局搜索** — 搜索时可操作顶部胶囊或左侧面板，搜索框和结果随导航栏形变调整位置
- **默认外观** — 悬浮底栏、宽屏左侧面板、开启背景模糊
- **渐变模糊统一走 miuix** — 顶栏 / 底栏 / 侧栏的模糊全部由 `drawBackdrop`、`textureBlur`、`progressiveTextureBlur` 与 `BlurDefaults.blurColors` 提供，不再依赖 haze

<br>

# 系统要求

- 已安装 **LSPosed**（支持 libxposed API 102）
- Android 15+（minSdk 35）
- 清空 DexKit 缓存需要 **Root 权限**

<br>

# 构建

```bash
# 克隆项目
git clone https://github.com/Ianzb/MiuixGuiTemplate.git
cd MiuixGuiTemplate

# 设置 JDK 25（CI 使用 temurin 25）和 Android SDK
# app 模块编译目标为 JVM 21，以使用 miuix-nav 的内联路由 API
# 编辑 local.properties 指向你的 SDK 路径
# 需要 Android SDK Platform 37.2（compileSdk = 37 minor 2，miuix AAR 以此编译）

# 构建 Debug APK
./gradlew assembleDebug

# APK 输出位置（仅 arm64-v8a）
# app/build/outputs/apk/debug/app-arm64-v8a-debug.apk
```

## miuix 依赖

OS4 玻璃组件（`miuix-glass`、`miuix-material`、`miuix-icons-symbol`）随 miuix 发布到 Maven Central，本项目直接使用 **0.9.5-rc06**。

```toml
# gradle/libs.versions.toml
miuix = "0.9.5-rc06"
```

`settings.gradle.kts` 只保留 `google()` 与 `mavenCentral()`（已移除 `mavenLocal()`），因此任意机器 / CI 上 `./gradlew assembleDebug` 都能直接解析依赖。

> 二次开发若需要跟随 miuix 主干尚未发版的提交，可以自行在本地 `publishToMavenLocal` 并把 `miuix` 改成对应快照版本号、临时加回 `mavenLocal()`；本项目默认不这样做。

<br>

# 发布与 CI

仓库内置 GitHub Actions 工作流：

- **`.github/workflows/ci.yml`** — 推送到 `main`（改动 `app/**`、`hook/**`、Gradle 文件）或提交 PR 时构建 Debug APK，上传为 Actions Artifacts（保留 7 天）。
- **`.github/workflows/release.yml`** — 推送 `v*.*.*` 标签或手动触发时构建**签名** Release APK，发布到 GitHub Release（Release Notes 取自 `changelog.md` 对应版本段落）并上传 Artifact（保留 30 天）；配置 Telegram 后可自动推送。

## Release 签名配置（二次开发须自行配置）

Release 构建通过 `signingConfigs.release` 读取环境变量（见 `app/build.gradle.kts`），keystore 固定为根目录 `release.keystore`（已加入 `.gitignore`，切勿提交）：

| 环境变量 / Secret | 说明 |
|---|---|
| `KEYSTORE_PASSWORD` | keystore 密码 |
| `KEY_ALIAS` | 密钥别名（未设置时默认 `release`） |
| `KEY_PASSWORD` | 密钥密码 |

**1. 生成本地 keystore**（alias 换成你自己的）：

```bash
keytool -genkeypair -v -keystore release.keystore \
  -alias release -keyalg RSA -keysize 2048 -validity 10000
```

**2. 本地构建签名包**（PowerShell）：

```powershell
$env:KEYSTORE_PASSWORD="你的keystore密码"
$env:KEY_ALIAS="release"
$env:KEY_PASSWORD="你的密钥密码"
./gradlew assembleRelease
# 输出：app/build/outputs/apk/release/app-arm64-v8a-release.apk
```

**3. 配置 GitHub Secrets**（仓库 Settings → Secrets and variables → Actions）：

| Secret | 内容 |
|---|---|
| `KEYSTORE_BASE64` | `release.keystore` 的 Base64：`[Convert]::ToBase64String([IO.File]::ReadAllBytes("release.keystore"))` |
| `KEYSTORE_PASSWORD` | keystore 密码 |
| `KEY_ALIAS` | 密钥别名 |
| `KEY_PASSWORD` | 密钥密码 |
| `CHANNEL_ID` / `BOT_TOKEN` | （可选）Telegram 推送；不需要时删除 `release.yml` 的「上传到Telegram」步骤 |
| `MESSAGE_THREAD_ID` | （可选）多话题群（Forum）指定话题的 `message_thread_id`；不填则发到默认 / General 话题 |
| `TEST_MESSAGE_THREAD_ID` | （可选）测试版推送的话题 `message_thread_id`（同一群的另一个话题），与 `CHANNEL_ID` / `BOT_TOKEN` 配合使用；不填则跳过 CI 的「上传到Telegram」步骤 |

**4. 发布**：手动运行 `Release Build` 工作流并填写版本号（会自动 `versionCode` +1 并提交），或先改好 `versionName` 再推送 `vX.Y.Z` 形式的标签。

> 只开发 / 只构建 Debug 时无需上述配置，`assembleDebug` 不受影响；未放置 `release.keystore` 或未设置环境变量时请勿运行 `assembleRelease`。

<br>

# 快速开始

1. 修改 `app/build.gradle.kts` 与 `settings.gradle.kts` 中的包名 / 应用名。
2. 替换应用图标（`res/drawable/ic_launcher_*.xml` 等）。
3. 修改关于页链接与版权（`strings.xml`）。
4. 在 `:hook` 模块 `META-INF/xposed/scope.list` 中声明作用域包名。
5. 新建 `BaseLoad` 并在 `HookEntryRegistry` 中登记目标包。
6. 新建 `BaseHook` 实现具体 Hook 逻辑。
7. 在 `featureSpecs()`（或自定义注册处）声明 `OptionSpec`，UI 会自动渲染对应组件；子页面功能可用 `HookSubPage` 并入功能页搜索。

> **需要修改的完整清单（图标、链接、模块元数据、Hook、配置项等）见 [二次开发指南](docs/CUSTOMIZE.md)。**

> **实现指定应用的 Hook、或参考其他模块复刻功能时的完整流程（含真机 `adb` 扫描授权、隐私边界与开源合规）见 [模块开发工作流](docs/WORKFLOW.md)。**

详细接口说明见 [接口文档](docs/API.md)。

<br>

# 第三方库

- [miuix](https://github.com/compose-miuix-ui/miuix) — HyperOS 风格 Compose UI 组件库（含 iOS 液态玻璃底栏示例，`component/liquid`）
- [libxposed API](https://github.com/libxposed/api) — 现代 Xposed 模块 API（102）
- [DexKit](https://github.com/LuckyPray/DexKit) — Dex 解析与缓存
- [AndroidX Compose](https://developer.android.com/jetpack/compose) — 声明式 UI 框架

<br>

# 参考与致谢

MiuixGuiTemplate 是个人 Android 模块开发所使用的脚手架模板，开发过程中参考了若干开源项目与其他模块项目，谨向相关作者与贡献者致谢。具体致谢清单统一维护在应用内「关于 → 第三方许可证与致谢」页面，文档不再逐一展开；参考或复刻第三方项目时的合规流程见 [模块开发工作流](docs/WORKFLOW.md)。

<br>

# 使用本模板的项目

基于本模板的衍生项目**无需**在 `README.md` 或应用内「关于」页标注来源。应用内 Logo 下方的 `Based on MiuixGuiTemplate <版本号>` 为**可选项**：保留时建议将版本号更新为所依据的脚手架版本，便于同步脚手架的修复与改进；不保留亦不影响合规。

```text
Based on MiuixGuiTemplate <版本号>
```

当前使用本模板的项目：

| 项目 |
|---|
| [HyperNavBar](https://github.com/HyperNavBar/HyperNavBar) |
| [HyperRefine](https://github.com/Ianzb/HyperRefine) |

开源协议义务已汇总为一张核对清单，见[二次开发指南 · 开源协议与致谢](docs/CUSTOMIZE.md#11-开源协议与致谢必读)。

<br>

# 许可证

本项目以 [GNU Affero General Public License v3.0](LICENSE)（AGPL-3.0）开源。

本仓库同时包含 Apache-2.0 许可的第三方代码（自 [miuix](https://github.com/compose-miuix-ui/miuix) 等引入的文件保留其原始版权与许可声明）。AGPL-3.0 与 GPL-3.0 兼容（AGPL-3.0 §13）；基于本模板的衍生作品须以 AGPL-3.0 授权公开，并保留第三方代码的原始版权与许可声明。
