# 心晴日记 App

这是一个基于 Capacitor 的双端项目，适合继续接入 Appflow 或其他云构建服务。

## 项目结构

- `src/`: Web 源码
- `dist/`: 构建产物
- `android/`: Android 原生工程
- `ios/`: iOS 原生工程
- `scripts/build.mjs`: 轻量构建脚本

## 已完成

- 心情记录主页
- 每日小事记录簿
- 照片上传、压缩、预览、本地保存
- Capacitor 双端工程初始化
- Android 与 iOS 资源同步

## 常用命令

```bash
npm install
npm run build
npm run sync
npm run sync:android
npm run sync:ios
```

## 云打包建议

如果不想在本机安装 Android Studio 或 Xcode，推荐把这个项目上传到 Git 仓库后接入云构建。

推荐顺序：

1. 先把项目推到 GitHub
2. 接入 Ionic Appflow 或其他云构建服务
3. 优先产出 Android 包
4. 再配置 Apple 签名信息做 iOS 构建

更详细的步骤见 `CLOUD_BUILD.md`。

## 当前状态

- Web 构建已验证通过
- Android `cap sync` 已完成
- iOS `cap sync` 已完成
- 本机暂未检测到 Android SDK
- Windows 不能直接产出 iOS `ipa`
