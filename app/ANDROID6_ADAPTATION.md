# CatTV 低版本适配说明

## 改造目标

将 CatTV 从 minSdk 24（Android 7.0）降到 minSdk 21（Android 5.0），并增加 x86 架构支持。

## 为什么最低 Android 5.0

| 依赖 | 最低 API | 说明 |
|------|---------|------|
| Jetpack Compose | 21（5.0） | UI 框架，整个 App 界面都是 Compose 写的，无法再降 |
| Media3 播放器 | 19（4.4） | 播放器满足 4.4，但 UI 不行 |
| Java 8 字节码 | ART 运行时（5.0+） | 4.4 用 Dalvik 不支持 |

**Android 4.4（API 19）不可行**：Compose 要求 API 21+，降到 4.4 需要把整个 UI 层从 Compose 重写为 XML 布局，等于重写 App。

## 改动文件

### 1. app/build.gradle.kts
- `minSdk`: 24 → **21**（Android 5.0）
- `abiFilters`: 加了 **x86** 和 **x86_64**（原只有 arm64-v8a）
- Java 兼容性: VERSION_21 → **VERSION_1_8**
- Kotlin JVM target: JVM_21 → **JVM_1_8**

### 2. gradle/libs.versions.toml
- `minSdk`: "24" → **"21"**

### 3. jniLibs
- 新建了 `x86/` 和 `x86_64/` 空目录
- 原生库只有 arm64-v8a 版本，x86 设备网盘下载功能不可用，视频播放不受影响

### 4. .github/workflows/build.yml
- 新增 GitHub Actions 自动编译脚本，push 到 main 分支自动出 APK

## 怎么获得 APK

### 方式一：GitHub Actions（推荐）

1. 在 GitHub 上 fork `cx342662/CatTV` 到你自己的账号
2. 把改好的文件替换上去（3 个文件）：
   - `app/build.gradle.kts`
   - `gradle/libs.versions.toml`
   - `.github/workflows/build.yml`
3. push 到 main 分支
4. GitHub Actions 自动编译，Actions 页面下载 APK artifact

### 方式二：Android Studio 本地编译

1. 用 Android Studio 打开 `CatTV-main` 文件夹
2. Gradle 同步 → Build → Generate Signed APK

## 最低系统支持

| 系统 | 可用性 |
|------|--------|
| Android 5.0+（API 21+） | ✅ 可用 |
| Android 4.4（API 19） | ❌ Compose 不支持 |
| Android 4.0（API 14） | ❌ Compose + ART 都不支持 |

> AI生成
