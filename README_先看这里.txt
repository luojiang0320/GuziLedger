谷子小账 2.0 — Android Studio 工程

这是 Android 原生 APK 的可构建工程。应用以 Android Activity + 内置离线 WebView 运行本地记账界面；无需网络即可使用。记录保存在应用 WebView 的本地存储中。

生成 APK：
1. 电脑安装 Android Studio（建议最新版）及 Android SDK Platform 35。
2. Android Studio -> Open，选择本文件夹 GuziLedger。
3. 等待 Gradle 同步完成；若提示安装 SDK Build Tools，请同意安装。
4. 菜单 Build -> Build Bundle(s) / APK(s) -> Build APK(s)。
5. 完成后点击通知中的 locate，APK 通常位于 app/build/outputs/apk/debug/app-debug.apk。
6. 将 APK 传到安卓手机安装。首次安装可能需要允许“安装未知应用”。

注意：
- 本交付是完整 Android Studio 工程 ZIP，不是已经编译签名的 APK。
- 当前执行环境没有 Android SDK、Gradle 和 Android 构建工具，无法在这里真正编译 APK，因此不会把工程 ZIP 冒称为 APK。
- 应用数据保存在本机；卸载应用会清除应用私有数据。请定期在“数据管理”里导出 JSON/CSV。
- 旧版 APK 的历史记录没有自动迁移；如旧应用能导出账目，请先导出，后续可再做格式转换。
