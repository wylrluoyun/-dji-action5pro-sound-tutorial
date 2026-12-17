# 大疆 Action 5 Pro 提示音替换简明教程

> 适用：DJI Action 5 Pro  设备'system'分为'system_a'和'system_b'。用‘刷机匣’第一次读取分区时会给出提示设备是‘a槽’还是‘b槽’，‘a槽’就回读提取‘system_a’，‘b槽’就回读提取‘system_b’，我的设备在a槽，所以我用‘system_a’演示

> 目标：把 `vendor/etc/sound/` 里的提示音换成自己的音频，文件名不变。  
> ⚠️ 刷机有风险，先备份原始 `system_a.img`、`system_b.img`。

---

## 1. 准备

- 用‘刷机匣’回读（提取）好的镜像：`system_a.img`
- 工具：GeekFlashTool（刷机匣）、7-Zip、Audacity、Python 3

## 2. 看看原提示音

用 7-Zip 直接打开 `system_a.img`，进入 `vendor/etc/sound/` 即可看到  WAV，


倒计时提示音（3 个）
文件名	声道	采样率	位深	时长	码率
countdown.wav	立体声 (2ch)	48 kHz	16 bit	0.14 s	1536 kbps
countdown2.wav	立体声 (2ch)	48 kHz	16 bit	0.5 s	1536 kbps
countdown4.wav	立体声 (2ch)	48 kHz	16 bit	0.875 s	1536 kbps
录制提示音（3 个）
文件名	声道	采样率	位深	时长	码率
rec.wav	立体声 (2ch)	48 kHz	16 bit	0.2 s	1536 kbps
start_rec.wav	立体声 (2ch)	48 kHz	16 bit	0.221 s	1536 kbps
stop_rec.wav	立体声 (2ch)	48 kHz	16 bit	0.521 s	1536 kbps
拍照 / 连拍提示音（7 个）
文件名	声道	采样率	位深	时长	码率
cap.wav	立体声 (2ch)	48 kHz	16 bit	0.1 s	1536 kbps
capture.wav	立体声 (2ch)	44.1 kHz	24 bit	0.1 s	2116.8 kbps
cap_burst_2p_1s.wav	立体声 (2ch)	44.1 kHz	24 bit	1.0 s	2116.8 kbps
cap_burst_3p_1s.wav	立体声 (2ch)	44.1 kHz	24 bit	1.001 s	2116.8 kbps
cap_burst_5p_1s.wav	立体声 (2ch)	44.1 kHz	24 bit	1.0 s	2116.8 kbps
cap_burst_10p_1s.wav	立体声 (2ch)	44.1 kHz	24 bit	1.0 s	2116.8 kbps
cap_burst_30p_3s.wav	立体声 (2ch)	44.1 kHz	24 bit	3.0 s



用ai批量提取cap.wav, countdown.wav, countdown2.wav, countdown4.wav, rec.wav, start_rec.wav, stop_rec.wav, capture.wav, cap_burst_2p_1s.wav,cap_burst_3p， cap_burst_5p_1s.wav, cap_burst_10p_1s.wav, cap_burst_30p_3s.wa




## 3. 准备替换音频

用 Audacity 导出 WAV，要求 **PCM（Signed）编码、小端**，格式和原文件一致，文件名必须与原img里的文件名一致（ap.wav, countdown.wav, countdown2.wav, countdown4.wav, rec.wav, start_rec.wav, stop_rec.wav, capture.wav, cap_burst_2p_1s.wav, cap_burst_5p_1s.wav, cap_burst_10p_1s.wav, cap_burst_30p_3s.wa）：

| 要替换的文件                                                                                               | 导出格式                    |
| ---------------------------------------------------------------------------------------------------- | ----------------------- |
| `capture.wav`、`cap_burst_2p/3p/5p/10p_1s.wav`、`cap_burst_30p_3s.wav`                                 | 44100 Hz / 24 bit / 立体声 |
| `cap.wav`、`countdown.wav`、`countdown2.wav`、`countdown4.wav`、`rec.wav`、`start_rec.wav`、`stop_rec.wav` | 48000 Hz / 16 bit / 立体声 |
如果导出失败，可以直接用ai修改：**PCM（Signed）编码、小端**

> 不要用 MP3/OGG/浮点 WAV；时长建议 1 秒左右，太长可能叠音。

## 4. 写入镜像

用ai把你把替换后的音频文件打包进入system_a.img，要求各个文件地址必须与原文件一致

## 5. 检查

# 7-Zip 能正常打开并解出刚替换的文件

- 解出来的文件用播放器试听，确认是新音频；
- 镜像大小必须仍是 原img文件大小，精确到kb，如果不一样用ai帮你。

## 6. 刷回设备

1. 把改好的 `system_a.img` 放到回读目录，覆盖原来的 `system_a.img`；
2. 设备重启，开机测试提示音。
