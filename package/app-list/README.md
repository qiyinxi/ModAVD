# 应用列表桌面（app-list launcher）

实例里的桌面：只有一页，按名字排好的全部应用网格（图标 + 名字）。开机、按主页键都直接是这一页；从应用返回回到这里，在这一页按返回不会关掉它。没有时钟页、搜索、小部件和设置。随整包放在 `components\com.modavd.applist_<versionCode>.apk`，管理器首次开机时装上并设为主页；以前用 µLauncher 的老实例，下次开机时自动换过来（ModAVD/ModAVD#385）。

基于 MIT 许可的 [android-app-list](https://github.com/alexeygrigorev/android-app-list)，只用 Android SDK，不含第三方库。

## 编译

需要 Android SDK 的 build-tools 36.1.0、platforms\android-36 和 JDK 17 以上，不用 Gradle：

```powershell
pwsh -NoProfile -File package\app-list\build.ps1 -SdkRoot <SDK 根目录>
```

不给 `-KeyStore` 时用开发密钥（第一次自动生成在 `build\keys\`）。随包的那份由维护者用 ModAVD 的正式密钥签名（和宿主输入法同一把），签好的 APK 的 SHA-256 固定在 `tools/pubrel/config/components.SHA256SUMS.txt`。内容改了要把 `AndroidManifest.xml` 的 `versionCode` 加一，同时改管理器 `internal/root/root.go` 的 `LauncherAPKName`、`LauncherAPKSize`。

---

# App list launcher

The instance's home screen: a single page with a grid of every app (icon and name), sorted by name. Starting the instance and pressing Home both land on it; leaving an app comes back to it, and Back on it does nothing. No clock page, search, widgets or settings. It ships as `components\com.modavd.applist_<versionCode>.apk`; the manager installs it on the first boot and makes it home, and older instances that use µLauncher switch at their next start (ModAVD/ModAVD#385).

Based on the MIT-licensed [android-app-list](https://github.com/alexeygrigorev/android-app-list); it uses only the Android SDK and contains no third-party libraries.

Build with Android SDK build-tools 36.1.0, platforms\android-36 and JDK 17 or newer (no Gradle): `pwsh -NoProfile -File package\app-list\build.ps1 -SdkRoot <SDK root>`. Without `-KeyStore` a development key is generated in `build\keys\`. The shipped APK is signed by the maintainer with ModAVD's release key (the same as the host input method's) and its SHA-256 is pinned in `tools/pubrel/config/components.SHA256SUMS.txt`. When the code changes, raise `versionCode` in `AndroidManifest.xml` and update `LauncherAPKName` and `LauncherAPKSize` in the manager's `internal/root/root.go`.
