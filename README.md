# Berry Studio - HarmonyOS 应用

## 项目概述

Berry Studio 是一个基于 HarmonyOS (鸿蒙) 开发的原生应用项目，使用 ArkTS 语言构建。

## 项目信息

- **应用包名**: com.lasting.berry
- **版本**: 1.0.0 (versionCode: 1000000)
- **目标平台**: 手机和平板设备
- **SDK版本**: HarmonyOS 5.1.1(19)
- **开发语言**: ArkTS (基于TypeScript的鸿蒙开发语言)

## 项目结构

```
berry-studio-ohos/
├── AppScope/                    # 应用全局配置
│   ├── app.json5               # 应用基本信息配置
│   └── resources/              # 全局资源文件
├── entry/                      # 主模块
│   ├── src/main/
│   │   ├── ets/               # ArkTS源代码
│   │   │   ├── entryability/   # 应用入口能力
│   │   │   ├── entrybackupability/ # 备份能力
│   │   │   └── pages/          # UI页面
│   │   ├── module.json5        # 模块配置文件
│   │   └── resources/          # 模块资源文件
│   ├── src/test/              # 测试代码
│   └── oh-package.json5       # 模块依赖配置
├── hvigor/                    # 构建配置
├── oh_modules/                # 依赖模块
├── build-profile.json5        # 构建配置文件
├── hvigorfile.ts             # Hvigor构建脚本
└── oh-package.json5          # 项目依赖配置
```

## 核心功能

1. **基础UI展示**: 包含一个简单的"Hello World"页面
2. **交互功能**: 点击文本可将"Hello World"变为"Welcome"
3. **备份能力**: 集成了EntryBackupAbility扩展能力，支持应用数据备份

## 技术特点

- **UIAbility框架**: 使用标准的HarmonyOS UIAbility生命周期管理
- **ArkUI框架**: 采用声明式UI开发范式，使用@Component和@State装饰器
- **构建工具**: Hvigor (鸿蒙专用构建工具)
- **测试集成**: 包含完整的测试框架配置

## 依赖项

### 开发依赖
- **@ohos/hypium**: 1.0.21 - HarmonyOS单元测试框架
- **@ohos/hamock**: 1.0.0 - Mock测试框架

## 开发环境要求

- HarmonyOS SDK 5.1.1(19) 或更高版本
- DevEco Studio (推荐最新版本)
- 支持 HarmonyOS 的开发环境

## 项目状态

这是一个**初始化的鸿蒙应用模板项目**，包含最基础的应用结构和示例代码。适合作为开发新HarmonyOS应用的起点，可在此基础上扩展更多功能。

## 主要文件说明

- `entry/src/main/ets/entryability/EntryAbility.ets`: 应用主入口，管理应用生命周期
- `entry/src/main/ets/pages/Index.ets`: 主页面UI组件
- `entry/src/main/module.json5`: 模块配置，定义应用能力和页面路由
- `AppScope/app.json5`: 应用全局配置信息
- `build-profile.json5`: 构建配置，包含签名和编译选项

## 构建和运行

使用 DevEco Studio 打开项目，选择合适的设备或模拟器即可运行应用。