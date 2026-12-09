# HushBar
接管免打扰模式下的状态栏app小图标
# Hush Bar · 静隐

[![LSPosed](https://img.shields.io/badge/LSPosed-v2.2.2%2B-blue)](https://github.com/LSPosed/LSPosed)
[![Android](https://img.shields.io/badge/Android-17%20(API%2037)-brightgreen)](https://developer.android.com/about/versions/17)
[![License](https://img.shields.io/badge/License-GPL--3.0-orange)](LICENSE)

免打扰开启时，静默隐藏状态栏（及锁屏）的应用通知图标。

*Hide status bar notification icons automatically when Do Not Disturb (DND) is enabled.*

---

## 功能 / Features

- ✅ 免打扰开启 → 隐藏状态栏左侧的应用通知图标；关闭 → 自动恢复
- ✅ 三种免打扰档位均生效（完全静音 / 仅闹钟 / 仅优先打扰）
- ✅ AOD（息屏显示）图标不受影响
- ✅ 无界面、零常驻进程、零额外开销
- ✅ 事件驱动（ContentObserver），不轮询

## 原理 / How it works

Hook SystemUI 的 `NotificationIconsInteractor.access$shouldShowNotificationIcon`——这是「单个通知是否在状态栏显示图标」的最终布尔判断。

当**免打扰开启**且**非 AOD 模式**（`showAmbient == false`，即状态栏 / 锁屏）时，强制返回 `false`，图标从一开始就不进入渲染列表。

免打扰状态通过监听 `Settings.Global` 的 `zen_mode` 判断，用 `ContentObserver` 事件驱动 + 内存缓存，仅在状态变化时更新一次，无轮询开销。

## 兼容性 / Compatibility

| 项目 | 值 |
|---|---|
| 设备 | OnePlus 13（PJZ110） |
| 系统 | ColorOS 17（Android 17 / SDK 37） |
| 框架 | LSPosed 2.2.2+（Zygisk） |
| 权限 | Root |

> ⚠️ 本模块针对 ColorOS 17 定制，hook 了具体类名 / 方法名。ColorOS 大版本升级后类名可能变化，需重新适配。

## 安装 / Installation

1. 从 [Releases](../../releases) 下载 `HushBar.apk` 并安装
2. 打开 LSPosed 管理器 → 模块 → 启用 **Hush Bar**
3. 作用域勾选「系统界面（SystemUI）」
4. 重启手机（或重启 SystemUI）

## 构建 / Build

依赖：JDK 17、Android build-tools 34（`d8` / `apksigner`）、platform-37 `android.jar`。

```bash
# 1. 编译 Xposed 桩（仅编译期使用，不打包进 dex）
javac -cp android.jar -d build/stub-classes $(find stub -name '*.java')
jar cf build/stub.jar -C build/stub-classes .

# 2. 编译模块入口
javac -cp "android.jar:build/stub.jar" -d build/classes $(find src -name '*.java')

# 3. 转 dex（只打包入口类，不含桩）
d8 --release --lib android.jar --output build/dex $(find build/classes -name '*.class')

# 4. 打包资源与 manifest
aapt2 link -o app-unsigned.apk -I android.jar --manifest AndroidManifest.xml -A assets

# 5. 加入 dex 并签名
zip -j app-unsigned.apk build/dex/classes.dex
apksigner sign --ks keystore.jks --out HushBar.apk app-unsigned.apk
