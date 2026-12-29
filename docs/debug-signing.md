# Debug 签名（共享调试密钥）

## 目的

让任何机器、任何克隆出来的仓库在执行 `:app:assembleDebug` 时，都使用同一把密钥签名 debug APK，从而与根目录已核验的基线 `app-debug.apk` 保持相同的签名证书，便于覆盖安装和升级调试。

## 结论

- 根目录 `app-debug.apk` 的签名证书来自本机默认调试密钥 `~/.android/debug.keystore`，不是发布密钥。
- 该密钥已**原样复制**到 `app/debug.keystore` 并纳入 Git 跟踪；`app/build.gradle.kts` 将 `debug` build type 及 Android 默认的 `debug` signingConfig 指向仓库内这份密钥文件。
- `release` build type 未配置签名，行为保持不变。

## 密钥信息

| 项目 | 值 |
| --- | --- |
| 仓库路径 | `app/debug.keystore` |
| 格式 | PKCS12 |
| 别名 | `androiddebugkey` |
| 条目类型 | `PrivateKeyEntry` |
| store 密码 / key 密码 | `android` / `android`（Android 调试密钥公开的默认口令） |
| 密钥算法 | RSA 2048，`SHA256withRSA` |
| 证书主题 / 颁发者 | `C=US, O=Android, CN=Android Debug` |
| 有效期 | 2026-05-26 00:05:42 至 2056-05-18 00:05:42（Asia/Singapore） |
| 证书 SHA-256 | `b8849d6e0146f3fa8c95e5911f444372b6693162142e1aa93d1700a2da3be088` |
| 证书 SHA-1 | `bcad307d6222f4e00930fae0745d4bc9fdfb6ace` |
| 密钥库文件 SHA-256 | `7df79c2cb269376f0672284a40f642d1ec6c02cad1b6758f0e2c4059f8e8dc95` |

证书 SHA-256 与 `docs/apk-signature.txt` 中记录的 `app-debug.apk` 签名证书一致。

## 配置位置

`app/build.gradle.kts` 的 `android { ... }` 块内：

```kotlin
signingConfigs {
    getByName("debug") {
        storeFile = rootProject.file("app/debug.keystore")
        storePassword = "android"
        keyAlias = "androiddebugkey"
        keyPassword = "android"
    }
}

buildTypes {
    getByName("debug") {
        signingConfig = signingConfigs.getByName("debug")
    }
}
```

`.gitignore` 排除 `*.jks` 与 `*.keystore`，仅用 `!app/debug.keystore` 放行这份刻意公开的调试密钥，防止发布密钥等被误提交。

## 验证记录（2026-12-30）

- 复制前后与源文件的 SHA-256 比对：`app/debug.keystore` 与本机 `~/.android/debug.keystore` 完全一致（`7df79c2c…e8dc95`，2618 字节）。
- `.\gradlew.bat :app:signingReport --console=plain`：`debug` 与 `debugAndroidTest` 的 `Config: debug`、`Store: …\app\debug.keystore`、`Alias: androiddebugkey`，证书 SHA-256 为 `b8849d6e…3be088`；`release` 为 `Config: null`。
- `.\gradlew.bat :app:assembleDebug --console=plain`：`BUILD SUCCESSFUL`（47 个任务：10 个执行、37 个最新），产物 `app/build/outputs/apk/debug/app-debug.apk` 的 SHA-256 为 `ea2bd6eb875a3071b88e3541a53f402b92f73f81b76d9580f6a2b025f926b3d8`，与改动前本机构建产物一致。
- `apksigner verify --verbose --print-certs app/build/outputs/apk/debug/app-debug.apk`：`Verifies`，v1、v2 签名均为 `true`，单签名者，证书 SHA-256 为 `b8849d6e…3be088`，与根目录基线 `app-debug.apk` 的签名证书一致。
- 根目录 `app-debug.apk` 未被覆盖或改动，SHA-256 仍为 `ead4d9eff8c98ac1dc0d97fe6009e04635e2a64b900ed953541cc50446b9ed69`；本机 `~/.android/debug.keystore` 的 SHA-256 与修改时间也保持不变，说明构建实际读取的是仓库内的密钥。

原始验证日志位于 `.tmp/20261230-debug-signing/`（未跟踪）。

## 安全边界

这份密钥提交到公开仓库后即视为公开：任何人都可以取得私钥并签名 APK。它只适合 debug 构建与调试分发，**不得用于 release、正式分发或任何需要证明发布者身份的场景**。如需发布签名，请另行妥善保管 release 密钥，不要提交到本仓库。
