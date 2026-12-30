# DirtyFragX · 自选管理器优化版

基于 `dugongzi/DirtyFragX` @ `342e227`（v2.1.0）的增量优化分支。
提权链与 jni 源码沿用上游；包名改为 `com.zitan.dirtyfragx`，8 个 `dfroot-*.ko` 已按新包名重编，
去掉了开屏自动检查更新与公告弹窗，默认语言改为简体中文。

## 这版改了什么

| 来源 | 内容 |
|---|---|
| SukiSU Nova 扫不到 | `ExploitRunner.KSUD_SKIP` 补 `libssucore.so`（避免误把 JNI 库当 ksud）；新增可选 `su_manager_lib` 指定改名后的 ksud 文件名 |
| 自选 KSU / 面具 | `MainActivity.showSuManagerPopup()` 列出全部已装应用，按 KSU 系 / 面具 / 其他分组，显示实际选中的 .so 与大小；支持自定义包名 + 自定义 ksud 库名 |
| iQOO Neo8 实机判据 | 新增 `Neo8Preflight.java`，长按「开始运行」做只读预检（vivo vermagic 缺尾串 / dfroot 已 Live / /dev/df 残留 / su 状态） |
| 日志 | `RunActivity.copyLog()` 复制日志时附带 dmesg 相关尾 |
| 公告/更新 | 删除开屏自动检查更新与公告弹窗（`UpdateChecker` 只保留设置页手动「检查更新」）；`notice.json`、`dialog_notice` 等一并删除 |
| 默认语言 | 未设置过 `language` 时默认 `zh`（简体中文），仍可在设置里切换繁中 / English |
| 包名 | `applicationId` 改为 `com.zitan.dirtyfragx`；`lkm/dfroot.c`、`bootstrap.c`、FileProvider authority 同步修改 |
| 其它 | `KNOWN_MANAGERS` 补 MilkSU / Aisupass / SukiSU Nova 候选 |

`ExploitRunner.run()` 的 `su_manager_lib` **留空时走官方逐字节等价的原逻辑**。

## 出包

push 到 `main` 自动触发 `.github/workflows/build.yml`：

- JDK 21 + Android SDK 37 + NDK/CMake
- 直接用仓库里已提交的 8 个 `dfroot-*.ko`（不需要 DDK 容器）
- `./gradlew :app:assembleRelease`
- 产物 `DirtyFragX_优化版.apk` 上传到 Actions Artifact，**并 commit 回仓库根目录**
  （commit 带 `[skip ci]` 防止循环触发）

签名：`app/keystore.jks`，别名与密码均为 `dirtyfrag`（与官方 `build.gradle.kts` 一致）。

## 包名与 LKM（预编译内核来源）

8 个 `app/src/main/jni/ko/dfroot-*.ko` 由 `lkm/dfroot.c` 编译，上游 CI 用
`ghcr.io/ylarod/ddk-min:<kmi>-20260828` 容器矩阵（`make -j` + `llvm-objcopy --strip-unneeded`）产出，
与 `dugongzi/DirtyFragX` 的 build-lkms job 一致；`make` 目标里的 `DDK_IMAGE/DDK_RELEASE` 就是这两个值。

包名硬编码点（改包名必须全改，否则 LKM 会去 exec 旧包名的绝对路径）：

- `app/build.gradle.kts`：`applicationId`（`namespace`/Java 包名仍为 `df.root`）
- `lkm/dfroot.c`：`static const char bootstrap[] = "/data/user_de/0/<包名>/bootstrap"`
- `app/src/main/jni/bootstrap.c`：`KSUD_STAGE`、`PREFS_PATH`（`/data/user_de/0/<包名>/...`）
- `app/src/main/AndroidManifest.xml`：FileProvider `android:authorities="${applicationId}.fileprovider"`
- `tools/配套工具/PickerActivity.java`：`DF_PKG` 与 prefs 路径

重编 LKM：`make`（需要 podman + 上述 DDK 镜像），或对每个 KMI 在 DDK 容器里 `cd lkm && make -j $(nproc)` 后
`llvm-objcopy --strip-unneeded -R .comment -R .note.gnu.build-id -R .note.gnu.property -R .note.Linux -R .note.GNU-stack -R .BTF -R .BTF.base -R .llvm_addrsig -R .hyp.* dfroot.ko`。

## 用法

1. 安装 APK（包名 `com.zitan.dirtyfragx`，与官方 `df.root` 不同，可共存）。**本版用自己仓库的 keystore 签名，与官方 Release 签名不同，覆盖安装同名包会报签名冲突**；如装过旧版 `df.root`，先 `adb uninstall df.root`。
2. 点「SU 管理器」卡 → 在分组列表里选你的管理器，或填包名 + ksud 库名
   - SukiSU Ultra / Nova 常见：`com.sukisu.ultra` + `libBugly_Native.so`
   - 若库名每次构建随机化，用 `tools/配套工具/SU管理器自选与诊断.apk` 扫描真实文件名（该预编译 APK 仍按旧包名 `df.root` 打包；源码 `PickerActivity.java` 已改新包名，需自行重编）
3. 长按「开始运行」看运行前预检（只读，不拦截）
4. 运行后点复制日志，会带上 dmesg 相关尾

## 已知边界

- LKM 源码在 `lkm/dfroot.c`，bootstrap 绝对路径 `/data/user_de/0/<包名>/bootstrap` 写死在其中
  （`bootstrap.c` 的 `KSUD_STAGE` / `PREFS_PATH` 同样写死包名）。改包名后 8 个 `dfroot-*.ko`
  必须用 `make`（`ghcr.io/ylarod/ddk-min:<kmi>-20260828` 容器）重编，仓库已提交重编后的 ko。
- vivo / iQOO Neo8 内核要求 `5.10.246-gki-g8c3d0d7851ff … vivo aarch64`，
  仓库内置 8 个 ko 是标准 GKI `5.10.252-dirty … aarch64`，缺 `vivo` 尾串，
  `insmod` 会被拒 → 表现为 TIMEOUT。APK 层改不了，需同源内核源码重编
  `dfroot-android12-5.10.ko` 并替换。
- 仅用于自有设备；临时 Root 完整重启即失效。
