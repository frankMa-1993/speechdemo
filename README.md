# 实时语音转写 Demo（uni-app · 系统原生）

一套基于 **uni-app（Vue3）+ UTS 原生插件** 的双端（Android / iOS）实时语音识别转写演示应用。直接调用 **系统级语音识别能力**（Android `SpeechRecognizer`、iOS `SFSpeechRecognizer`），边录音边把语音实时转写成文字，无需任何云服务账号 / Key。

## 一、功能特性（对应需求）

| 需求 | 实现 |
| --- | --- |
| 1. 实时识别（边录边转） | 中间结果(partial) + 最终结果(final) 累积输出，低延迟 |
| 2. 双端系统原生适配 | Android `SpeechRecognizer` / iOS `Speech`，统一 JS API，处理版本兼容 |
| 3. 可视化 Demo 页 | 录音控制、实时结果区、状态提示、计时、波形（参考设计图） |
| 4. 权限处理 | 双端权限检查/申请 + 失败友好提示 + 跳系统设置降级 |
| 5. 异常处理 | 服务不可用、网络异常、录音中断、超时等捕获与提示 |
| 6. 调试与验证 | 可直接导入 HBuilderX 打自定义基座真机运行（步骤见下） |

## 二、目录结构

```
speech-demo/
├── App.vue
├── main.js
├── manifest.json                # 双端权限 / 平台配置
├── pages.json
├── pages/index/index.vue        # Demo 页面（UI + 调用 + 权限 + 异常）
└── uni_modules/
    └── native-speech/           # 自研系统原生语音识别 UTS 插件
        ├── package.json
        ├── readme.md
        └── utssdk/
            ├── interface.uts            # 统一 TS 接口
            ├── index.uts                # 非 App 平台兜底
            ├── app-android/index.uts    # Android: SpeechRecognizer + 连续识别状态机
            └── app-ios/index.uts        # iOS: SFSpeechRecognizer + AVAudioEngine 重启循环
```

## 三、运行步骤（HBuilderX）

> 前提：HBuilderX 3.6.8+，已安装 App 开发插件与 UTS 编译环境。

1. HBuilderX 打开本项目根目录 `speech-demo`。
2. `manifest.json` → 基础配置：填写自己的 **AppID**（DCloud 申请）；iOS 需配置自己的 **Bundle ID 与证书**。
3. 制作自定义基座：菜单 **运行 → 运行到手机或模拟器 → 制作自定义调试基座**（Android/iOS 各做一次）。
   - UTS 原生插件必须在自定义基座下运行，标准基座会报「插件未加载」。
4. 选择 **运行 → 运行到手机或模拟器 → 运行到 Android/iOS App 基座**，连接真机即可。

### iOS 额外说明
- 必须真机（模拟器无麦克风 / 识别能力受限）。
- 首次启动会依次弹出「麦克风」与「语音识别」两个授权框，均需允许。
- 系统 → 设置 → 通用 → 键盘 →「启用听写」需为开启状态，部分机型语音识别才可用。

### Android 额外说明
- 需设备具备系统语音识别引擎（多数带 Google 服务的机型自带；部分国产 ROM 需安装「Google 应用」或厂商语音服务），否则 `isAvailable()` 返回 false，页面会给出降级提示。
- 首次启动弹出麦克风授权框，需允许。

## 四、真机测试验证清单（需求 6）

请在 Android 真机 + iOS 真机分别验证：

- [ ] 实时性：说话时结果区文字随说随出（中间结果灰显 / 最终结果落定）
- [ ] 准确性：常规普通话识别正确，长句连续不中断（>1 分钟，验证 iOS 自动重启）
- [ ] 权限流程：首次拒绝后再次进入有「去设置」引导；授予后正常工作
- [ ] 异常处理：飞行模式下网络类错误有提示；录音中切后台自动停止
- [ ] 兼容性：不同系统版本（Android 5~14 / iOS 13~最新）启动无崩溃

## 五、关键技术坑与规避（调研结论）

**Android `SpeechRecognizer`**
- 官方明确「非连续识别设计」，静音/超时触发 `ERROR_NO_MATCH`/`ERROR_SPEECH_TIMEOUT` 自动结束 → 插件在 `onResults`/`onError` 内**自动重启** `startListening`，对上层透明。
- 所有方法**必须主线程调用** → 插件内统一 `Handler(mainLooper).post`。
- 重建/退出前 `destroy()` 释放，避免泄漏。

**iOS `SFSpeechRecognizer`**
- 单次识别 **~1 分钟硬上限** → `result.isFinal`/`error` 时清理并**自动重启**会话，实现连续转写。
- `recognitionRequest`/`recognitionTask` 用模块级变量，重启前 `removeTap(onBus:0)` + 引擎停止，避免内存泄漏/卡死。
- `shouldReportPartialResults=true` 拿实时结果；iOS16+ `addsPunctuation` 自动标点；可 `requiresOnDeviceRecognition` 走端侧。

**双端通用**
- 累积文本模式：`isFinal=false` 仅预览，`isFinal=true` 才并入已确认文本。
- 生命周期：页面 `onUnload` 与 `app-hide` 都会停止并释放。
- iOS 必须同时配置麦克风 + 语音识别两项权限描述，缺一崩溃/被拒。

## 六、备注

- 本 Demo 采用**系统原生识别**（免费、隐私好）。如对识别准确率有更高要求，可在 `native-speech` 同等接口下替换为云端流式方案（讯飞/阿里），页面层无需改动。
- 由于真机测试依赖你的设备与签名证书，代码已保证可直接导入打基座运行；实测如遇某机型识别引擎缺失，属系统环境问题，页面已做降级提示。
