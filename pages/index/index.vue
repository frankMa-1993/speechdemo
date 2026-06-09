<template>
	<view class="page">
		<!-- 自定义导航栏 -->
		<view class="navbar" :style="{ paddingTop: statusBarHeight + 'px' }">
			<view class="navbar-inner">
				<view class="nav-title-wrap">
					<text class="nav-title">{{ title }}</text>
					<text class="nav-edit">✎</text>
				</view>
				<text class="nav-close" @tap="onClose">✕</text>
			</view>
		</view>

		<!-- 元信息行：日期 | 时长 | 状态 -->
		<view class="meta-row">
			<text class="meta-item">{{ dateText }}</text>
			<text class="meta-sep">|</text>
			<text class="meta-item">{{ durationText }}</text>
			<text class="meta-sep">|</text>
			<text class="meta-item" :class="stateClass">{{ stateText }}</text>
		</view>

		<!-- 实时识别结果区 -->
		<scroll-view class="result-area" scroll-y :scroll-top="scrollTop" scroll-with-animation>
			<text v-if="displayText.length > 0" class="result-text">{{ displayText }}</text>
			<text v-else class="result-placeholder">点击下方按钮开始录音，语音将实时转写为文字…</text>
		</scroll-view>

		<!-- 底部控制区 -->
		<view class="footer" :style="{ paddingBottom: safeBottom + 'px' }">
			<!-- 状态 + 计时 + 波形 -->
			<view class="status-bar">
				<view class="status-pill" :class="{ active: isRecording }">
					<text class="pill-text">{{ pillText }}</text>
				</view>
				<text class="time-text">{{ durationText }} / {{ maxDurationText }}</text>
				<view class="wave">
					<view v-for="(h, i) in waveBars" :key="i" class="wave-bar"
						:style="{ height: h + 'rpx' }"></view>
				</view>
			</view>

			<!-- 按钮行 -->
			<view class="btn-row">
				<text class="side-btn" @tap="onCancel">取消</text>

				<view class="record-btn" :class="{ recording: isRecording }" @tap="toggleRecord">
					<view v-if="!isRecording" class="rec-dot"></view>
					<view v-else class="rec-pause">
						<view class="pause-bar"></view>
						<view class="pause-bar"></view>
					</view>
				</view>

				<text class="side-btn" :class="{ disabled: displayText.length === 0 }" @tap="onFinish">完成</text>
			</view>
		</view>
	</view>
</template>

<script>
	// 引入系统原生语音识别 UTS 插件
	import {
		startSpeech,
		stopSpeech,
		destroySpeech,
		requestPermission,
		checkPermission,
		isAvailable
	} from '@/uni_modules/native-speech'

	const MAX_DURATION = 30 * 60 // 最长录音 30 分钟（秒）

	export default {
		data() {
			return {
				title: '新录音',
				statusBarHeight: 20,
				safeBottom: 0,

				isRecording: false,
				// 已确认文本（isFinal 累积）
				confirmedText: '',
				// 当前句中间结果预览
				partialText: '',

				duration: 0, // 秒
				timer: null,

				// 识别状态：idle / requesting / listening / speaking / error / stopped
				state: 'idle',
				errorMsg: '',

				waveBars: [6, 6, 6, 6, 6, 6, 6, 6, 6, 6],
				waveTimer: null,

				scrollTop: 0
			}
		},
		computed: {
			displayText() {
				return this.confirmedText + this.partialText
			},
			dateText() {
				const d = new Date()
				const hh = ('0' + d.getHours()).slice(-2)
				const mm = ('0' + d.getMinutes()).slice(-2)
				return `今天 ${hh}:${mm}`
			},
			durationText() {
				return this.formatTime(this.duration)
			},
			maxDurationText() {
				return this.formatTime(MAX_DURATION)
			},
			pillText() {
				return this.isRecording ? '录音中' : '已停止'
			},
			stateText() {
				switch (this.state) {
					case 'requesting': return '权限申请中'
					case 'listening': return '聆听中'
					case 'speaking': return '识别中'
					case 'error': return '异常'
					case 'stopped': return '已停止'
					default: return '待开始'
				}
			},
			stateClass() {
				if (this.state === 'error') return 'state-error'
				if (this.state === 'listening' || this.state === 'speaking') return 'state-active'
				return ''
			}
		},
		onLoad() {
			const sys = uni.getSystemInfoSync()
			this.statusBarHeight = sys.statusBarHeight || 20
			this.safeBottom = (sys.safeAreaInsets && sys.safeAreaInsets.bottom) ? sys.safeAreaInsets.bottom : 0

			// 应用切后台时停止录音，释放资源
			uni.$on('app-hide', this.handleAppHide)
		},
		onUnload() {
			this.cleanup()
			uni.$off('app-hide', this.handleAppHide)
		},
		methods: {
			formatTime(sec) {
				const m = Math.floor(sec / 60)
				const s = sec % 60
				return ('0' + m).slice(-2) + ':' + ('0' + s).slice(-2)
			},

			handleAppHide() {
				if (this.isRecording) {
					this.stopRecording()
					uni.showToast({ title: '已切到后台，录音已停止', icon: 'none' })
				}
			},

			toggleRecord() {
				if (this.isRecording) {
					this.stopRecording()
				} else {
					this.startRecording()
				}
			},

			async startRecording() {
				// 1. 检测系统识别能力
				let available = false
				try {
					available = isAvailable()
				} catch (e) {
					available = false
				}
				if (!available) {
					this.showError('当前设备不支持系统语音识别，或缺少系统识别引擎/Google 语音服务')
					return
				}

				// 2. 权限流程
				this.state = 'requesting'
				const ok = await this.ensurePermission()
				if (!ok) return

				// 3. 启动识别
				this.partialText = ''
				this.errorMsg = ''
				this.state = 'listening'
				this.isRecording = true
				this.startTimer()
				this.startWave()

				startSpeech({
					locale: 'zh-CN',
					continuous: true,
					partialResults: true,
					punctuation: true,
					preferOnDevice: false,
					onStart: (status) => {
						this.state = status.state === 'speaking' ? 'speaking' : 'listening'
					},
					onResult: (res) => {
						if (res.isFinal) {
							// 最终结果累积，并补一个空格便于阅读
							this.confirmedText += res.text
							this.partialText = ''
						} else {
							this.partialText = res.text
						}
						this.scrollToBottom()
					},
					onVolume: (v) => {
						this.updateWaveByVolume(v)
					},
					onError: (err) => {
						this.handleRecognizeError(err)
					},
					onStop: () => {
						// 原生侧确认停止
					}
				})
			},

			stopRecording() {
				try {
					stopSpeech()
				} catch (e) {}
				this.isRecording = false
				this.state = 'stopped'
				this.stopTimer()
				this.stopWave()
				// 收尾：把残留中间结果并入已确认
				if (this.partialText.length > 0) {
					this.confirmedText += this.partialText
					this.partialText = ''
				}
			},

			async ensurePermission() {
				// 先查，再按需申请
				const checkRes = await this.promisifyCheck()
				if (checkRes.granted) return true

				const reqRes = await this.promisifyRequest()
				if (reqRes.granted) return true

				// 权限失败的友好提示与降级
				let msg = '需要麦克风权限才能进行语音识别'
				if (!reqRes.speech) {
					msg = '需要「语音识别」权限，请在系统设置中开启后重试'
				} else if (!reqRes.microphone) {
					msg = '需要「麦克风」权限，请在系统设置中开启后重试'
				}
				this.state = 'error'
				this.isRecording = false
				uni.showModal({
					title: '权限申请失败',
					content: msg,
					confirmText: '去设置',
					cancelText: '知道了',
					success: (r) => {
						if (r.confirm) {
							// 引导用户到系统设置
							// #ifdef APP-PLUS
							this.openAppSetting()
							// #endif
						}
					}
				})
				return false
			},

			promisifyCheck() {
				return new Promise((resolve) => {
					try {
						checkPermission((res) => resolve(res))
					} catch (e) {
						resolve({ granted: false, microphone: false, speech: false })
					}
				})
			},
			promisifyRequest() {
				return new Promise((resolve) => {
					try {
						requestPermission((res) => resolve(res))
					} catch (e) {
						resolve({ granted: false, microphone: false, speech: false })
					}
				})
			},

			openAppSetting() {
				// #ifdef APP-PLUS
				const platform = uni.getSystemInfoSync().platform
				if (platform === 'ios') {
					plus.runtime.openURL('app-settings:')
				} else {
					const main = plus.android.runtimeMainActivity()
					const Intent = plus.android.importClass('android.content.Intent')
					const Settings = plus.android.importClass('android.provider.Settings')
					const Uri = plus.android.importClass('android.net.Uri')
					const intent = new Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS)
					const uri = Uri.fromParts('package', main.getPackageName(), null)
					intent.setData(uri)
					main.startActivity(intent)
				}
				// #endif
			},

			handleRecognizeError(err) {
				// 网络/服务不可用等错误的友好处理
				const code = err.code
				const message = err.message || '识别异常'
				this.errorMsg = message

				// 网络类错误：提示但保持录音状态由原生侧自行重启
				const networkCodes = [2, 1] // ERROR_NETWORK / ERROR_NETWORK_TIMEOUT (Android)
				if (networkCodes.indexOf(code) >= 0) {
					this.state = 'error'
					uni.showToast({ title: '网络异常，正在重试…', icon: 'none' })
					return
				}

				// 严重错误：停止并提示
				this.state = 'error'
				this.isRecording = false
				this.stopTimer()
				this.stopWave()
				try { stopSpeech() } catch (e) {}
				uni.showModal({
					title: '识别服务异常',
					content: message + '（错误码 ' + code + '）',
					showCancel: false
				})
			},

			showError(msg) {
				this.state = 'error'
				this.errorMsg = msg
				uni.showModal({ title: '提示', content: msg, showCancel: false })
			},

			// ====== 计时 ======
			startTimer() {
				this.duration = 0
				this.stopTimer()
				this.timer = setInterval(() => {
					this.duration++
					if (this.duration >= MAX_DURATION) {
						this.stopRecording()
						uni.showToast({ title: '已达最长录音时长', icon: 'none' })
					}
				}, 1000)
			},
			stopTimer() {
				if (this.timer) {
					clearInterval(this.timer)
					this.timer = null
				}
			},

			// ====== 波形 ======
			startWave() {
				this.stopWave()
				this.waveTimer = setInterval(() => {
					// iOS 无硬件音量回调时，监听态下做轻量动画
					if (this.isRecording) {
						this.waveBars = this.waveBars.map(() => 6 + Math.random() * 22)
					}
				}, 150)
			},
			stopWave() {
				if (this.waveTimer) {
					clearInterval(this.waveTimer)
					this.waveTimer = null
				}
				this.waveBars = [6, 6, 6, 6, 6, 6, 6, 6, 6, 6]
			},
			updateWaveByVolume(v) {
				// Android 真实音量驱动波形
				const base = 6
				const max = 28
				const bars = []
				for (let i = 0; i < this.waveBars.length; i++) {
					const jitter = (Math.random() * 0.4 + 0.8)
					bars.push(base + v * max * jitter)
				}
				this.waveBars = bars
			},

			scrollToBottom() {
				this.$nextTick(() => {
					this.scrollTop = 999999 + Math.random()
				})
			},

			// ====== 按钮 ======
			onCancel() {
				if (this.isRecording) this.stopRecording()
				this.confirmedText = ''
				this.partialText = ''
				this.duration = 0
				this.state = 'idle'
				uni.showToast({ title: '已取消', icon: 'none' })
			},
			onFinish() {
				if (this.displayText.length === 0) {
					uni.showToast({ title: '暂无转写内容', icon: 'none' })
					return
				}
				if (this.isRecording) this.stopRecording()
				uni.setClipboardData({
					data: this.displayText,
					success: () => {
						uni.showToast({ title: '转写结果已复制', icon: 'success' })
					}
				})
			},
			onClose() {
				this.cleanup()
				uni.showToast({ title: '已关闭录音', icon: 'none' })
			},

			cleanup() {
				this.stopTimer()
				this.stopWave()
				try { destroySpeech() } catch (e) {}
				this.isRecording = false
			}
		}
	}
</script>

<style>
	.page {
		display: flex;
		flex-direction: column;
		height: 100vh;
		background-color: #ffffff;
	}

	/* 导航栏 */
	.navbar {
		background-color: #ffffff;
	}
	.navbar-inner {
		height: 88rpx;
		display: flex;
		align-items: center;
		justify-content: center;
		position: relative;
	}
	.nav-title-wrap {
		display: flex;
		align-items: center;
	}
	.nav-title {
		font-size: 36rpx;
		font-weight: 600;
		color: #1a1a1a;
	}
	.nav-edit {
		font-size: 28rpx;
		color: #999;
		margin-left: 12rpx;
	}
	.nav-close {
		position: absolute;
		right: 32rpx;
		font-size: 36rpx;
		color: #999;
	}

	/* 元信息 */
	.meta-row {
		display: flex;
		align-items: center;
		padding: 16rpx 32rpx 24rpx;
	}
	.meta-item {
		font-size: 24rpx;
		color: #999;
	}
	.meta-sep {
		font-size: 24rpx;
		color: #ddd;
		margin: 0 16rpx;
	}
	.state-active {
		color: #07c160;
	}
	.state-error {
		color: #fa5151;
	}

	/* 结果区 */
	.result-area {
		flex: 1;
		padding: 0 32rpx;
		overflow: hidden;
	}
	.result-text {
		font-size: 32rpx;
		line-height: 56rpx;
		color: #333;
	}
	.result-placeholder {
		font-size: 30rpx;
		line-height: 52rpx;
		color: #bbb;
	}

	/* 底部 */
	.footer {
		border-top: 1rpx solid #f0f0f0;
		background-color: #ffffff;
		padding-top: 24rpx;
	}
	.status-bar {
		display: flex;
		align-items: center;
		justify-content: center;
		padding: 8rpx 32rpx 28rpx;
	}
	.status-pill {
		background-color: #f2f2f2;
		border-radius: 24rpx;
		padding: 6rpx 20rpx;
	}
	.status-pill.active {
		background-color: #ffeaea;
	}
	.pill-text {
		font-size: 24rpx;
		color: #888;
	}
	.status-pill.active .pill-text {
		color: #fa5151;
	}
	.time-text {
		font-size: 28rpx;
		color: #333;
		margin: 0 20rpx;
	}
	.wave {
		display: flex;
		align-items: center;
		height: 32rpx;
	}
	.wave-bar {
		width: 5rpx;
		margin: 0 2rpx;
		background-color: #c8c8c8;
		border-radius: 4rpx;
	}

	/* 按钮 */
	.btn-row {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 12rpx 64rpx 32rpx;
	}
	.side-btn {
		font-size: 32rpx;
		color: #333;
		width: 120rpx;
		text-align: center;
	}
	.side-btn.disabled {
		color: #ccc;
	}
	.record-btn {
		width: 120rpx;
		height: 120rpx;
		border-radius: 50%;
		background-color: #fa5151;
		display: flex;
		align-items: center;
		justify-content: center;
		box-shadow: 0 6rpx 20rpx rgba(250, 81, 81, 0.4);
		border: 8rpx solid #ffffff;
	}
	.record-btn.recording {
		background-color: #fa5151;
	}
	.rec-dot {
		width: 44rpx;
		height: 44rpx;
		border-radius: 50%;
		background-color: #ffffff;
	}
	.rec-pause {
		display: flex;
		align-items: center;
		justify-content: center;
	}
	.pause-bar {
		width: 10rpx;
		height: 40rpx;
		background-color: #ffffff;
		margin: 0 5rpx;
		border-radius: 3rpx;
	}
</style>
