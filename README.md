# 小米电视 APK 打包说明

这个项目把 `todo-board.html` 打包成 Android TV APK，适合小米电视 75 英寸 4K 横屏展示。

## 项目结构

- `todo-board.html`：原始 HTML，方便继续在浏览器里预览和修改。
- `app/src/main/assets/todo-board.html`：APK 内实际加载的 HTML。
- `app/src/main/java/com/company/todoboard/MainActivity.java`：Android TV WebView 壳。

## 打包步骤

1. 安装 Android Studio。
2. 用 Android Studio 打开当前目录：`/Users/fcy_mac/Desktop/apk`。
3. 等待 Gradle Sync 完成。如果提示安装 Android SDK 或 Gradle，按 Android Studio 提示安装。
4. 点击菜单 `Build > Build Bundle(s) / APK(s) > Build APK(s)`。
5. 构建完成后，APK 通常在：

   `app/build/outputs/apk/debug/app-debug.apk`

## 安装到小米电视

### 方式一：U 盘安装

1. 把 `app-debug.apk` 拷贝到 U 盘。
2. U 盘插到小米电视。
3. 在电视文件管理器里打开 APK。
4. 如果提示禁止安装，去设置里允许“未知来源应用”。

### 方式二：ADB 安装

1. 小米电视打开开发者模式和 USB/网络调试。
2. 电脑执行：

   ```bash
   adb connect 电视IP地址
   adb install -r app/build/outputs/apk/debug/app-debug.apk
   ```

## 电视遥控器操作

- 打开应用后自动全屏展示看板。
- 按遥控器 `菜单键` 或 `设置键` 打开管理面板。
- 管理面板打开时，按 `返回键` 关闭管理面板。
- 页面仍支持键盘按 `A` 打开管理面板，按 `Esc` 关闭。

## 注意事项

- APK 已固定横屏、全屏，并保持屏幕常亮。
- 如果页面填写了远程 API 地址，APK 已开启网络权限。
- 如果 API 是 `http://` 明文地址，当前配置也允许访问。
- 修改根目录的 `todo-board.html` 后，需要同步复制到 `app/src/main/assets/todo-board.html` 再重新打包。
