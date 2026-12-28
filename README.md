# ColorOS 相机工具箱 (ColorOS Camera Toolkit)

一个独立的 LSPosed 模块，面向 ColorOS 16 相机（`com.oplus.camera`），测试环境：OnePlus Ace 5 / ColorOS 16.0.0.205 / 相机 6.020.951 / OPCameraPro 4.0.04。

- 包名：`io.github.tsangasuna.cameratoolkit`
- 作用域：`com.oplus.camera`（「相册」`com.coloros.gallery3d` 仅用于实验性的哈苏 vendor tag hook，可选）
- 不修改相机 APK、不重打包，只在运行时 hook 相机进程。

## 功能

### 1. 自动 HDR 持续关闭（可开关，默认开）

相机启动时会把 HDR 模式重置为 `auto`（`CameraSettingsConfig.parseDefaultMenuSettingConfigMap()` 里 `pref_camera_hdr_mode_key_default_back_camera = "auto"`）。模块做四层处理：

1. `CameraSettingsConfig.getOptionKeyDefaultValue("pref_camera_hdr_mode_key", isFront)` → 返回 `off`；
2. 启动时 `DataManager.g(v8.a.h, "off")` 强写一次；
3. 持续守卫：
   - `DataManager.g/h`（写）：HDR 键一律改成 `off`
   - `DataManager.c/b`（读）：HDR 键一律返回 `off`
   - `j6.y.onResume`（相机 Activity 父类）：每次回到相机重新强写 `off`
4. 这样即使 OPCameraPro 点「应用」或开启哈苏引导时把相机偏好写回 `auto`，HDR 仍保持关闭。

### 2. 拍照图片质量（滑块 30–100，默认 90）

- 相机所有 JPEG 质量设置点都走 `CameraConfig.j(default, "com.oplus.jpeg.quality.value")`。
- 模块 hook `CameraConfig.j(int, String)`，返回用户选择的质量。
- JPEG 与 HEIF（高效图片存储）都生效；下限 30（再低会明显损坏画质）。
- 实况照片内嵌视频、普通视频不受此滑块影响（码率独立）。

## 安装

1. 从 [Releases](../../releases) 或 Actions 构建产物下载 `ColorOSCameraToolkit.apk` 安装。
   - 如果 LSPosed 仓库已上架，也可直接在 LSPosed 管理器的「仓库」里搜索安装。
2. 在 LSPosed 管理器中启用「ColorOS 相机工具箱」，作用域勾选「相机」（`com.oplus.camera`）。
   - 「相册」（`com.coloros.gallery3d`）只在想试用实验性哈苏 vendor tag hook 时勾选，不勾不影响 HDR/质量功能。
3. 首次启用模块需要重启手机。
4. 打开「ColorOS 相机工具箱」App，按需开关自动 HDR 关闭 / 调整图片质量；修改后下次启动相机生效。

> 从旧包名 `com.tsang.cameratoolkit` 迁移：新包名是独立应用，需要卸载旧版模块、在 LSPosed 中启用新模块并重新勾选作用域；滑块质量需要重新设置（默认 90）。

## 诊断日志

每次相机/相册进程启动时，模块会记录每个 hook 是 `OK` 还是 `FAIL <异常原因>`，并写入状态文件（相册进程单独一个文件，不会覆盖相机进程）：

- 相机进程：`/storage/emulated/0/Android/data/io.github.tsangasuna.cameratoolkit/files/hook_status.txt`
- 相册进程：`/storage/emulated/0/Android/data/io.github.tsangasuna.cameratoolkit/files/hook_status_gallery.txt`

内容包含时间、设备/系统、模块与相机版本、各 hook 状态（如 `hdrDefaultHook=OK`、`jpegQualityHook=OK`、`dataManager.g=FAIL java.lang.NoSuchMethodError: ...`、`resumeGuard=OK on j6.y`）、`enforceHdrOff` 与启动强制结果，以及 HDR 读写守卫触发计数（`hdrWriteGuards` / `hdrReadGuards`）。同时会在 LSPosed 日志里以 `[CameraToolkit]` 标签打印一次汇总。状态文件在每次相机 `onResume` 时刷新。

## 兼容性 / 已知限制

- 仅适配 ColorOS 16 相机 6.020.951（OnePlus Ace 5）；类名/方法找不到时该 hook 会记录 `FAIL` 原因并跳过，不影响相机正常使用（看上面的诊断日志）。
- 与 OPCameraPro 4.0.04 共存测试过：照片板块「拍照与画质」10 项逐项开启正常，其余照片分类抽测正常；「哈苏界面与水印」在更新后的相机上不再崩溃，但只会把相机 UI 换成哈苏主题，不会套哈苏水印、相册水印列表也没有哈苏分组（模块里的相册 vendor tag hook 尚未解决该问题，属于实验性代码）。
- 图片质量只作用于静态照片（JPEG/HEIF），不压缩实况内嵌视频和普通视频。

## 构建

GitHub Actions：push 或手动触发 `Build APK` workflow，产物在 Artifacts。

本地构建（无 Gradle）：

```bash
# 需要 JDK 17+ 与 Android SDK（ANDROID_HOME 指向 SDK 根目录，含 build-tools 与 platforms）
bash scripts/build.sh
```

## 目录

- `src/io/github/tsangasuna/cameratoolkit/` 模块代码（`XposedEntry` 为 LSPosed 入口，`MainActivity` 为设置页，`PrefsProvider` 为配置读取 provider）
- `stubs/` Xposed API 编译桩（仅编译期使用，不打包）
- `assets/xposed_init` 模块入口声明
- `signing/` 固定签名 keystore（用于覆盖升级）
- `scripts/build.sh` aapt2 + javac + d8 + apksigner 构建脚本
- `SUMMARY` LSPosed 模块仓库展示用的一句话简介

## LSPosed 模块仓库

本模块已按 [Xposed-Modules-Repo](https://github.com/Xposed-Modules-Repo) 要求使用 `io.github.tsangasuna.cameratoolkit` 包名提交，仓库地址：https://github.com/Xposed-Modules-Repo/io.github.tsangasuna.cameratoolkit

- 首次发布：`2-1.1`（versionCode 2 / versionName 1.1）；当前发布：`3-1.2`（versionCode 3 / versionName 1.2，新增 hook 诊断日志与状态文件）
- 在仓库描述设置完成后的 3 个工作日内会出现在 LSPosed 管理器「仓库」中，届时可直接搜索「ColorOS 相机工具箱」安装/更新。
- 本仓库（源码）与模块仓库（仅 README/SUMMARY/Release APK，不放源码）保持同步更新。
