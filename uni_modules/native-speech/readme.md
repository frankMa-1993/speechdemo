# native-speech 系统原生实时语音识别 UTS 插件

基于 **Android `android.speech.SpeechRecognizer`** 与 **iOS `Speech` 框架 `SFSpeechRecognizer`** 封装的双端系统原生实时语音识别（边录边转）插件。无需任何云账号 / AppKey，纯系统能力。

## 能力

- 双端统一 API，边录边将语音流实时转写为文字（中间结果 + 最终结果）
- 连续识别：自动规避 Android「非连续设计」与 iOS「1 分钟上限」，回调内自动重启
- 权限检查 / 申请（Android 麦克风；iOS 麦克风 + 语音识别）
- 完整错误回调（错误码 + 可读信息）
- 实时音量回调（Android 提供真实 RMS）

## 平台

| 平台 | 最低版本 |
| --- | --- |
| Android | API 21（Android 5.0） |
| iOS | 13.0 |
| HBuilderX | 3.6.8+ |

> UTS 原生插件必须使用「自定义调试基座」运行，标准基座会提示插件未加载。

## 导入

```js
import {
  isAvailable,
  checkPermission,
  requestPermission,
  startSpeech,
  stopSpeech,
  destroySpeech
} from '@/uni_modules/native-speech'
```

## API

### isAvailable(): boolean
当前设备是否有可用的系统识别服务。

### checkPermission(cb) / requestPermission(cb)
```js
requestPermission((res) => {
  // res: { granted, microphone, speech }
})
```

### startSpeech(options)
```js
startSpeech({
  locale: 'zh-CN',
  continuous: true,
  partialResults: true,
  punctuation: true,
  preferOnDevice: false,
  onStart: (status) => {},                 // status.state: listening / speaking
  onResult: (res) => {},                   // res.text, res.isFinal
  onVolume: (v) => {},                      // 0~1
  onError: (err) => {},                    // err.code, err.message
  onStop: () => {}
})
```

### stopSpeech() / destroySpeech()
停止识别 / 释放资源。**页面卸载、应用切后台时务必调用。**

## 权限配置（manifest.json）

Android：
```
android.permission.RECORD_AUDIO
android.permission.INTERNET
```

iOS（privacyDescription）：
```
NSMicrophoneUsageDescription
NSSpeechRecognitionUsageDescription   // 缺失会崩溃 / 被系统拒绝
```

## 错误码（Android 对齐 SpeechRecognizer）

| code | 含义 |
| --- | --- |
| 1 | 网络超时 |
| 2 | 网络错误 |
| 3 | 音频录制错误 |
| 5 | 客户端错误 |
| 6 | 无语音输入超时 |
| 7 | 未识别到语音 |
| 8 | 识别服务繁忙 |
| 9 | 权限不足 |
| -1 | 设备无可用识别服务 |
| -2 ~ -5 | 启动/会话/引擎初始化失败 |
| -100 | 当前平台不支持（H5/小程序） |

> 连续模式下，`ERROR_NO_MATCH(7)` / `ERROR_SPEECH_TIMEOUT(6)` 等静音类错误会被插件内部静默重启，不会回调给上层。
