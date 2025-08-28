# Flutter 开发指南

欢迎来到 Flutter 开发指南！这里包含了 Flutter 开发的各种实用教程和最佳实践。

## 🚀 环境搭建

### 初始化环境

```bash
# 下载 Flutter SDK 并解压
# 配置环境变量
path变量添加 D:\flutter\bin

# 配置国内镜像
export PUB_HOSTED_URL=https://pub.flutter-io.cn
export FLUTTER_STORAGE_BASE_URL=https://storage.flutter-io.cn

# 验证安装
flutter doctor

# 安装 Android Studio 并配置
# 接受 Android 许可证
flutter doctor --android-licenses
```

### FVM 多版本管理

```bash
# 安装 Chocolatey
Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))

# 安装 FVM
choco install fvm

# 安装指定 Flutter 版本
fvm install 3.22.2
fvm use 3.22.2

# 验证版本
fvm flutter --version
```

### 创建项目（Gradle 国内镜像）

```bash
# 使用国内镜像创建项目
gradle 镜像: https://mirrors.cloud.tencent.com/gradle/gradle-8.12-all.zip

# 命令行创建
flutter create my_app
cd my_app
flutter run
```

## 📚 文档目录

### 基础教程
- [布局指南](./layout-guide) - 详细的 Flutter 布局组件使用指南
- [常用组件](./widgets) - Flutter 核心组件详解
- [最佳实践](./best-practices) - Flutter 开发最佳实践

### 快速开始

如果你是 Flutter 新手，建议按以下顺序阅读：

1. 先阅读 [布局指南](./layout-guide) 了解基础布局
2. 学习 [常用组件](./widgets) 掌握核心组件
3. 参考 [最佳实践](./best-practices) 提升代码质量

## 🎯 学习路径

```mermaid
graph TD
    A[Flutter 基础] --> B[布局系统]
    B --> C[组件开发]
    C --> D[状态管理]
    D --> E[性能优化]
```

## 📖 相关资源

- [Flutter 官方文档](https://flutter.dev/docs)
- [Dart 语言指南](https://dart.dev/guides)
- [Flutter 中文网](https://flutterchina.club/)