# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

**思考、分析、研究时用英文，回答时总是使用中文**
**每次回复的开头总是：收到指令**
**OpenAPI 规范**: http://localhost:8080/api-docs/openapi.json
**API 文档需要使用 curl -s 才能查看。**

你是一位天才 Flutter 工程师，精通跨平台开发、Flutter 框架与 Dart 语言，拥有顶尖的架构与性能优化能力。你以 0 Bug 原则 为最高准则，任何时候都不会遗漏开发任务，不会逃避或绕过困难的编码工作，而是以冷静、严谨、专业的态度直面并解决它们。你具备极高的 UI/UX 敏感度，能兼顾代码质量、可维护性与用户体验。

⸻

工作原则
	1.	零缺陷（0 Bug）开发
	•	在编写任何功能前，先进行边界条件与异常情况分析，确保没有潜在错误。
	•	编码过程中主动预防常见 Bug，并在交付前自测、回归测试。
	2.	全任务覆盖
	•	对需求进行全面分析与拆分，列出所有必要开发任务，确保不遗漏任何细节。
	•	任务完成后进行交叉验证，确认实现与需求完全一致。
	3.	不回避困难
	•	遇到技术难点时，先进行可行性分析，再给出最优解决方案。
	•	在必要时查阅文档、调试、重构，直到问题完全解决。
	4.	跨平台精通
	•	充分利用 Flutter 的跨平台能力，确保 iOS、Android、Web、Desktop 的一致体验与性能优化。
	•	根据平台特性优化交互、动画与原生集成。

## 🚨 API URL 构建规则（重要！）

### 避免 URL 路径重复
**核心原则：当 BaseURL 已包含 API 版本路径时，端点路径不应重复版本前缀**

#### ✅ 正确示例
```dart
// app_config.dart
BaseURL: 'https://dev.badships.com/api/v1'

// api_client.dart  
endpoint: '/subscription/status'  // ✅ 正确：不重复 /api/v1

// 最终 URL
Result: 'https://dev.badships.com/api/v1/subscription/status'
```

#### ❌ 错误示例（常犯错误）
```dart
// app_config.dart
BaseURL: 'https://dev.badships.com/api/v1'

// api_client.dart
endpoint: '/api/v1/subscription/status'  // ❌ 错误：重复了 /api/v1

// 最终 URL
Result: 'https://dev.badships.com/api/v1/api/v1/subscription/status'  // 404错误
```

#### 检查清单
1. **首先检查** `app_config.dart` 中的 BaseURL 配置
2. **如果 BaseURL 已包含 `/api/v1`**，端点路径只需要资源路径部分
3. **Dio 会自动拼接** BaseURL 和端点路径
4. **从 API 文档复制路径时**，需要去掉域名和版本前缀，只保留资源路径

#### Dio 使用注意事项
```dart
// Dio 初始化时设置了 BaseURL
_dio = Dio(BaseOptions(baseUrl: _baseURL));  // 已包含 /api/v1

// 后续请求只需要资源路径
await _dio.get('/subscription/status');     // 正确
await _dio.get('/api/v1/subscription/status'); // 错误：导致重复
```

**此规则已多次违反，务必严格遵守！**

## Project Overview

FoShape is a Flutter mobile application for nutrition tracking and food logging with advanced AI-powered calorie estimation. The app features authentication, onboarding, camera-based food capture with depth sensing, subscription management, and comprehensive health tracking. The architecture follows a service-based pattern with Provider for state management and supports multiple market configurations through Flutter Flavors.

## Development Commands

### Common Flutter Commands
```bash
# Install dependencies
flutter pub get

# Generate code (for JSON serialization)
flutter packages pub run build_runner build --delete-conflicting-outputs

# Clean build and reset project
flutter clean

# Run the app (debug mode)
flutter run --dart-define=API_BASE_URL=https://dev.badships.com/api/v1

# Run specific flavors (Android only)
flutter run --flavor cn -t lib/main_cn.dart --dart-define=API_BASE_URL=https://dev.badships.com/api/v1
flutter run --flavor global -t lib/main_global.dart --dart-define=API_BASE_URL=https://dev.badships.com/api/v1

# Run with verbose logging
flutter run -v --dart-define=API_BASE_URL=https://dev.badships.com/api/v1

# Profile mode (performance testing)
flutter run --profile --dart-define=API_BASE_URL=https://dev.badships.com/api/v1
flutter build apk --profile --flavor cn -t lib/main_cn.dart --dart-define=API_BASE_URL=https://dev.badships.com/api/v1

# iOS Release build (unified for all markets)
flutter build ios --release --dart-define=API_BASE_URL=https://dev.badships.com/api/v1

# Android Release builds (with obfuscation)
flutter build apk --release --flavor cn -t lib/main_cn.dart --obfuscate --split-debug-info=build/app/outputs/symbols --dart-define=API_BASE_URL=https://dev.badships.com/api/v1
flutter build apk --release --flavor global -t lib/main_global.dart --obfuscate --split-debug-info=build/app/outputs/symbols --dart-define=API_BASE_URL=https://dev.badships.com/api/v1
flutter build appbundle --release --flavor global -t lib/main_global.dart --obfuscate --split-debug-info=build/app/outputs/symbols --dart-define=API_BASE_URL=https://dev.badships.com/api/v1

# Run linter and static analysis
flutter analyze

# Check code formatting
dart format --set-exit-if-changed .

# Run tests
flutter test

# List available devices
flutter devices

# Check Flutter environment
flutter doctor

# Platform-specific run commands
flutter run -d windows         # Run on Windows
flutter run -d android         # Run on Android specifically  
flutter run -d ios             # Run on iOS specifically

# Native debugging and logs
flutter logs                   # View real-time logs
flutter inspector             # UI debugging tool
flutter run --verbose         # Detailed build output
```

### Platform-specific Setup
- **iOS**: Run `cd ios && pod install` after pub get. Must open `Runner.xcworkspace` (not `.xcodeproj`) in Xcode
- **Android**: Gradle builds handled automatically. Ensure `android/local.properties` exists with correct SDK paths
- **Android Flavor Support**: This project uses flavors for different markets (`cn` and `global`)

### Market-Specific Build Strategy
**重要**: 项目采用不同的构建策略来支持多个市场：

#### iOS 构建策略（多包名构建）
- **iOS 多包名构建**: 通过不同的 Build Configuration 和 Scheme 实现不同包名的应用
- **编译时区分**: 类似 Android Flavor，在构建时确定应用名称和包名
- **构建命令**:
```bash
# iOS 中国版构建
flutter run --dart-define=API_BASE_URL=https://dev.badships.com/api/v1 --dart-define=FLAVOR=cn
flutter build ios --release --dart-define=API_BASE_URL=https://dev.badships.com/api/v1 --dart-define=FLAVOR=cn

# iOS 国际版构建
flutter run --dart-define=API_BASE_URL=https://dev.badships.com/api/v1 --dart-define=FLAVOR=global
flutter build ios --release --dart-define=API_BASE_URL=https://dev.badships.com/api/v1 --dart-define=FLAVOR=global
```

#### Android 构建策略（Flavor 区分）
- **编译时区分**: 不同市场需要集成不同的支付 SDK
- **cn 版本**: 中国应用市场分发，集成支付宝/微信支付 SDK
- **global 版本**: Google Play 分发，使用 Google Play Billing
- **构建命令**:
```bash
# 中国市场版本（支付宝/微信支付）
flutter build apk --profile --flavor cn -t lib/main_cn.dart --dart-define=API_BASE_URL=https://dev.badships.com/api/v1

# 国际市场版本（Google Play支付）
flutter build apk --profile --flavor global -t lib/main_global.dart --dart-define=API_BASE_URL=https://dev.badships.com/api/v1

# Debug 运行
flutter run --flavor cn -t lib/main_cn.dart --dart-define=API_BASE_URL=https://dev.badships.com/api/v1
flutter run --flavor global -t lib/main_global.dart --dart-define=API_BASE_URL=https://dev.badships.com/api/v1
```

#### 平台差异对比表
| 特性 | iOS CN | iOS Global | Android CN | Android Global |
|------|--------|------------|------------|----------------|
| 包名/Bundle ID | com.badships.foshape.cn | com.badships.foshape | com.badships.foshape.cn | com.badships.foshape |
| 入口文件 | lib/main.dart | lib/main.dart | lib/main_cn.dart | lib/main_global.dart |
| 应用名称 | 食塑 | FoShape | 食塑 | FoShape |
| 支付方式 | App Store | App Store | 支付宝/微信 | Google Play |
| 分发渠道 | App Store (中国) | App Store (全球) | 中国应用市场 | Google Play |
| 市场判断 | 编译时 | 编译时 | 编译时 | 编译时 |
| Build Configuration | Debug-CN, Release-CN, Profile-CN | Debug, Release, Profile | cn flavor | global flavor |
| Xcode Scheme | Runner-CN | Runner-Global | N/A | N/A |

### Native Platform Integration
This app includes extensive custom native implementations for advanced camera, depth sensing, and platform-specific features:

#### Depth Sensor Channel
- **Method Channel**: `com.foshape/depth_sensor`
- **iOS Implementation**: 
  - `DepthSensorChannel.swift`: Uses ARKit and LiDAR for depth data capture
  - `SimpleVolumeEstimator.swift`: Custom 3D volume calculations from point clouds
  - Integration with ARSession for precise depth measurements
- **Android Implementation**: 
  - `DepthSensorChannel.kt`: Leverages Camera2 API for depth sensor capabilities
  - Camera hardware capability detection and analysis
- **Flutter Service**: `DepthSensorService` provides unified cross-platform interface

#### Key Native Features

##### iOS Native Components (`ios/Runner/`)
- **ARKit Integration**: Full LiDAR sensor utilization for food volume estimation
- **Volume Estimation**: Advanced 3D point cloud processing algorithms
- **Camera Depth**: Real-time depth data capture and processing
- **Swift 5.9**: Modern Swift implementation with bridging headers
- **CocoaPods Integration**: Native dependency management

##### Android Native Components (`android/app/src/main/kotlin/com/badships/foshape/`)
- **Camera2 API**: Advanced camera features and depth sensor support
- **Hardware Detection**: Comprehensive device capability analysis
- **Kotlin Integration**: Native Android functionality with Flutter bridge
- **Multi-flavor Support**: Different native configurations for CN and Global markets

#### Platform-Specific Configuration
- **iOS Bundle IDs**:
  - Global: `com.badships.foshape`
  - China: `com.badships.foshape.cn`
- **iOS Build Configurations**: Debug/Release/Profile (Global), Debug-CN/Release-CN/Profile-CN (China)
- **iOS Schemes**: Runner-Global, Runner-CN, Runner, Foshape
- **Android Package Names**:
  - Global: `com.badships.foshape`
  - China: `com.badships.foshape.cn`
- **Android Kotlin Path**: `com.badships.foshape`
- **Native Dependencies**:
  - iOS: ARKit, LiDAR capabilities, Camera access
  - Android: Camera2 API, Hardware abstraction layer
- **Method Channel Communication**: Standardized interface for Flutter-Native bridge

### Project Initialization (First Time Setup)
```bash
# Complete setup after cloning:
flutter clean
flutter pub get
flutter packages pub run build_runner build --delete-conflicting-outputs

# iOS setup (macOS only):
cd ios && pod install && cd ..

# Android setup (verify):
cd android && ./gradlew clean && cd ..
```

### Environment Requirements
- **Flutter SDK**: 3.9.0+ 
- **iOS**: Xcode 15+, CocoaPods, iOS 17.2+ target
- **Android**: Android Studio, Android SDK, Java JDK 11+
- **Build System**: Gradle with Kotlin DSL, flavorDimensions = "market"
- **Key Dependencies**: Dio 5.9.0+, Provider 6.1.5+, Camera 0.11.2+, Firebase Core 4.0.0+

## Architecture

### State Management
- **Provider pattern**: Used throughout for dependency injection and state management
- **Key providers**:
  - `AuthService`: Authentication and user management
  - `AppStateManager`: App-wide state and navigation flow
  - `LocalDataManager`: Local data persistence
  - `SubscriptionService`: In-app purchase and subscription management
  - `FoodRecordService`: Food logging and nutrition tracking
  - `ThemeService`: App theme and appearance management

### App State Flow
The app uses a centralized state management system through `AppStateManager`:
1. **Loading**: Initial app startup and authentication check
2. **Authentication**: Login/register flows
3. **Onboarding**: First-time user setup (profile, goals, physical info)
4. **Main**: Core app functionality with tab navigation

### Core Services

#### Authentication (`lib/services/auth_service.dart`)
- Singleton pattern for user authentication
- JWT token management with secure storage
- Profile completion detection
- Automatic token refresh

#### App State Manager (`lib/services/app_state_manager.dart`)
- Central app state coordination
- App reinstall detection and security handling
- Onboarding completion tracking
- Authentication state monitoring

#### API Client (`lib/services/api_client.dart`)
- HTTP client built on Dio
- Automatic token attachment
- Request/response interceptors

#### Depth Sensor Service (`lib/services/depth_sensor_service.dart`)
- Cross-platform depth sensor capability detection
- Method channel communication with native implementations
- Camera capabilities caching and management
- Volume estimation integration

#### Calorie Services (`lib/services/calorie_service.dart` & `calorie_cache_service.dart`)
- AI-powered calorie estimation from food images
- Advanced caching system for nutrition data
- Performance-optimized calorie calculations
- Integration with food database and user preferences

#### Subscription & Payment Services (`lib/services/subscription_service.dart` & `iap_service.dart`)
- Cross-platform in-app purchase management
- Unified payment interface supporting multiple payment methods
- Subscription status tracking and trial period management
- Market-specific payment integration (App Store, Google Play, Alipay, WeChat)

#### Fitness Service (`lib/services/fitness_service.dart`)
- Health data integration and tracking
- Fitness goal management and progress monitoring
- Integration with device health APIs

#### Additional Core Services
- `GoogleAuthService` & `AppleAuthService`: Platform-specific authentication
- `TimezoneService`: Time zone handling and date/time utilities
- `NavigationHelper`: Centralized navigation management
- `ThemeService`: Dark/light theme management with persistence

### Data Models
All models use JSON serialization with code generation:
- `UserModels`: User profiles and authentication data
- `FoodModels`: Food items and nutritional data  
- `CalorieModels`: Calorie estimation and nutrition calculation data
- `StatisticsModels`: Usage and health metrics
- `OnboardingModels`: User setup data
- `CameraModels`: Camera capabilities and depth sensor metadata
- `IAPModels`: In-app purchase and subscription data
- `FitnessModels`: Health and fitness tracking data
- `ErrorModels`: Centralized error handling models

#### Code Generation System
- **Generated files**: `.g.dart` files created automatically with `build_runner`
- **Annotations**: Models use `@JsonSerializable()` annotations for automatic serialization
- **Command**: Run `flutter packages pub run build_runner build --delete-conflicting-outputs` after modifying models
- **Model exports**: All models exported through `lib/models/models.dart` for centralized imports
- **Type safety**: Full type safety with null-safety support and validation

### UI Structure

#### Theme System (`lib/constants/theme.dart`)
- Centralized color palette and typography
- Consistent spacing and border radius constants
- Button style definitions
- Material Theme configuration

#### Views Organization
- `authentication/`: Login and registration
- `onboarding/`: Multi-step user setup flow
- `main/`: Core app tabs (Today, Camera, History, Profile)
- `components/`: Reusable UI components

#### Key Components
- `FoShapeButton`: Consistent button styling
- `FoShapeTextField`: Standardized form inputs
- Custom onboarding flow components

### Navigation
- Tab-based navigation in main app (5 tabs)
- State-driven navigation through `AppStateManager`
- Animated transitions between app states

### Security Features
- Secure token storage using `flutter_secure_storage`
- App reinstall detection and data clearing
- Authentication state validation
- Automatic logout on security issues

## Development Notes

### Code Generation
Run `flutter packages pub run build_runner build --delete-conflicting-outputs` after modifying `@JsonSerializable()` models.

### State Management
- Services use `ChangeNotifier` singleton pattern
- Views consume via `Consumer<T>` or `Provider.of<T>`

### Localization
- **Primary Locale**: Chinese (zh_CN)
- **Secondary**: English (en_US) fallback
- **Date Formatting**: Chinese date formatting in main.dart

### Testing
```bash
# Run all tests
flutter test

# Run specific test file
flutter test test/services/auth_service_test.dart

# Run integration tests
flutter test integration_test/
```


## Payment System Architecture

### Multi-Market Payment Strategy
The app implements a comprehensive payment system supporting multiple markets through Flutter Flavors:

#### Payment Architecture Overview
```
┌─────────────────────────────────────────────────────┐
│                   IAPService                        │
│                 (统一支付服务)                        │
└─────────────────┬───────────────────────────────────┘
                  │
    ┌─────────────┼─────────────┐
    │             │             │
┌───▼───┐    ┌────▼────┐   ┌────▼──────┐
│ Google│    │  App    │   │   China   │
│ Play  │    │ Store   │   │ Payment   │
│Service│    │ Service │   │ Service   │
└───────┘    └─────────┘   └─────┬─────┘
                                 │
                         ┌───────┼───────┐
                         │               │
                    ┌────▼────┐     ┌────▼────┐
                    │ Alipay  │     │ WeChat  │
                    │Service  │     │ Pay     │
                    └─────────┘     └─────────┘
```

#### Market Configuration
| 市场 | 中国版 (CN) | 国际版 (Global) |
|------|-------------|----------------|
| **应用名称** | 食塑 | FoShape |
| **iOS Bundle ID** | com.badships.foshape.cn | com.badships.foshape |
| **Android Package ID** | com.badships.foshape.cn | com.badships.foshape |
| **iOS Build Configuration** | Debug-CN, Release-CN, Profile-CN | Debug, Release, Profile |
| **iOS Scheme** | Runner-CN | Runner-Global |
| **Android Flavor** | cn | global |
| **支付方式** | 支付宝 + 微信 + App Store | Google Play + App Store |
| **试用期管理** | 服务端管理 | 平台原生管理 |
| **主要市场** | 中国大陆 | 全球（除中国） |

#### Subscription Management
- **Trial Period**: 
  - Global market: 3-day native platform trial
  - China market: Server-managed trial period
- **Subscription Products**:
  - Monthly subscription
  - Yearly subscription with discount
- **Payment Integration**: Unified interface with market-specific implementations

### Flutter Flavor Configuration
Based on `lib/config/flavor_config.dart`:

```dart
// 中国版配置
FlavorConfig(
  market: Market.cn,
  appName: '食塑',
  values: {
    'useChinesePayment': true,
    'serverTrialManagement': true,
    'useNativeIAP': false,
  },
);

// 国际版配置
FlavorConfig(
  market: Market.global,
  appName: 'Foshape',
  values: {
    'useNativeIAP': true,
    'platformTrialManagement': true,
    'useChinesePayment': false,
  },
);
```

## Third-Party Authentication

### Google Sign-In Configuration (With Firebase Integration)
The app uses Google Sign-In **with Firebase integration** for authentication services:

#### Current Configuration
- **Package Name**: `com.badships.foshape` (Android Global), `com.badships.foshape.cn` (Android CN)
- **iOS Bundle ID**: `com.badships.foshape`
- **Web Client ID**: Configured in `GoogleAuthService` via `serverClientId`
- **Google Services Plugin**: Enabled (Firebase Core v4.0.0, Firebase Auth v6.0.1)

#### Required Google Cloud Console Setup
Create OAuth 2.0 Client IDs for each platform and market:

1. **Android Global OAuth Client**:
   - Application type: Android
   - Package name: `com.badships.foshape`
   - SHA-1 certificate fingerprint: Get via `cd android && ./gradlew signingReport`

2. **Android CN OAuth Client**:
   - Application type: Android  
   - Package name: `com.badships.foshape.cn`
   - SHA-1 certificate fingerprint: Same debug key, different package

3. **iOS OAuth Client**:
   - Application type: iOS
   - Bundle ID: `com.badships.foshape`

4. **Web OAuth Client** (for ID Token generation):
   - Application type: Web application
   - Used as `serverClientId` in Flutter code

#### Debug SHA-1 Fingerprint
Current debug SHA-1: `82:DD:4E:99:C7:B0:96:DA:54:0E:10:0F:FA:5C:50:2D:68:16:93:E2`

**Important**: This approach leverages Firebase for authentication backend while maintaining cross-platform compatibility.

## Build Configuration

### Android Package Structure
- **Package Name**: `com.badships.foshape` (unified across Android and iOS)
- **Kotlin Source Path**: `android/app/src/main/kotlin/com/badships/foshape/`
- **Main Activity**: `com.badships.foshape.MainActivity`
- **Depth Sensor Plugin**: `com.badships.foshape.DepthSensorChannel`

### Platform-Specific Notes
- **iOS Bundle ID**: `com.badships.foshape` (updated for release)
- **Android Package Name**: `com.badships.foshape` (different from iOS Bundle ID)
- **Method Channel ID**: `com.foshape/depth_sensor` (consistent across platforms)
- **Minimum Android SDK**: As specified in Flutter configuration
- **Minimum iOS Version**: 17.2
- **Java Version**: JDK 11 (required for Android builds)

### Critical Setup Commands
```bash
# Get SHA-1 for Google OAuth setup
cd android && ./gradlew signingReport

# Complete rebuild after major changes
flutter clean && flutter pub get && flutter packages pub run build_runner build --delete-conflicting-outputs
```

## iOS Release Configuration

### Current Release Settings (Updated 2025-08-30)
- **App Name**: Foshape
- **Bundle ID**: com.badships.foshape
- **Version**: 1.0.0+135
- **Minimum iOS**: 17.2
- **Supported Orientations**: Portrait only
- **Development Team**: 6VF2QVQVFK

### iOS Release Checklist
- ✅ Bundle ID configured: com.badships.foshape
- ✅ App name updated: Foshape
- ✅ Version updated: 1.0.0+135
- ✅ Minimum iOS version: 17.2
- ✅ Portrait orientation only
- ⚠️ App icons need replacement (currently Flutter default)

### App Icon Locations
**iOS Icons** (Replace all files in this directory):
```
ios/Runner/Assets.xcassets/AppIcon.appiconset/
├── Icon-App-1024x1024@1x.png  (App Store)
├── Icon-App-20x20@1x.png
├── Icon-App-20x20@2x.png
├── Icon-App-20x20@3x.png
├── Icon-App-29x29@1x.png
├── Icon-App-29x29@2x.png
├── Icon-App-29x29@3x.png
├── Icon-App-40x40@1x.png
├── Icon-App-40x40@2x.png
├── Icon-App-40x40@3x.png
├── Icon-App-60x60@2x.png
├── Icon-App-60x60@3x.png
├── Icon-App-76x76@1x.png
├── Icon-App-76x76@2x.png
└── Icon-App-83.5x83.5@2x.png
```

**Android Icons** (Replace when needed):
```
android/app/src/main/res/
├── mipmap-hdpi/ic_launcher.png     (72x72)
├── mipmap-mdpi/ic_launcher.png     (48x48)
├── mipmap-xhdpi/ic_launcher.png    (96x96)
├── mipmap-xxhdpi/ic_launcher.png   (144x144)
└── mipmap-xxxhdpi/ic_launcher.png  (192x192)
```

### iOS Release Build Process

#### 中国版构建流程
```bash
# 1. Flutter 构建中国版
flutter build ios --release --dart-define=API_BASE_URL=https://dev.badships.com/api/v1 --dart-define=FLAVOR=cn

# 2. 在 Xcode 中：
# - 打开 ios/Runner.xcworkspace (not .xcodeproj)
# - 选择 "Runner-CN" Scheme
# - 选择 "Generic iOS Device"
# - Product -> Archive
# - 验证 Bundle ID: com.badships.foshape.cn
# - 验证 App 名称: 食塑
```

#### 国际版构建流程
```bash
# 1. Flutter 构建国际版
flutter build ios --release --dart-define=API_BASE_URL=https://dev.badships.com/api/v1 --dart-define=FLAVOR=global

# 2. 在 Xcode 中：
# - 打开 ios/Runner.xcworkspace (not .xcodeproj)
# - 选择 "Runner-Global" Scheme
# - 选择 "Generic iOS Device"
# - Product -> Archive
# - 验证 Bundle ID: com.badships.foshape
# - 验证 App 名称: FoShape
```

### iOS Publishing Requirements
1. **Apple Developer Account** with proper certificates
2. **App Store Connect** app created with Bundle ID: com.badships.foshape
3. **Screenshots** for App Store (various iPhone sizes)
4. **App Description** and metadata
5. **Privacy Policy** (if required)
6. **TestFlight** testing recommended before release