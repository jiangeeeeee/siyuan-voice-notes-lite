# 🎙️ 思源语音 Lite

听课时记下了“第二种解法”，一周后却忘了老师在哪一分钟开始讲。把课程录音和同名 SRT 或 VTT 字幕一起导入思源，搜索“解法”，点一句结果就能从那一刻重听。只有录音时，也可以边听边记，给讲到例题的地方加个时间标签。

## 把录音和现成字幕放在一起

在文档上方的声波菜单里录音或导入文件。录线上会议时，设备支持的情况下可以同时录系统声音和麦克风。录音面板的圆角柱条显示最近几秒的音量，停下来听课时，基线仍然可见。

打开录音会自动生成波形。点字幕可回听，点发言人姓名可改名。字幕没有标人时，可以手动指定哪一段是谁说的。校对后可导出逐字稿，也可以备份语音块的数据。Lite 随包提供播放器、录音和字幕编辑工具，安装时无需下载语音模型。

## 查原话、删选段、引用到正文

- **查一句话。** 输入两个字，预览会列出匹配的字幕或批注，右侧显示时间和发言人。点结果即可跳到原音并定位字幕。想缩小范围时，选择一位发言人，或在起止时间框中输入时、分、秒。
- **删掉一段录音。** 按住 Ctrl（Mac 用 ⌘）拖选波形，或勾选带时间的语段，点「删除选中语音」。播放器会拼接剩余音频，后续字幕、人物标注和时间标签会一起前移。刚删错时，在播放器内按 Ctrl+Z 或 ⌘Z 可恢复原音和标注。删除的撤销记录保存在本次插件会话内。
- **把原话留在正文里。** 使用 Pro 时，在正文放好光标，再选择音频范围并点「插入双链」。引用指向原语音块并记录起止时间，重开笔记仍可回到这段原音。若编辑器没有可用光标，引用会插在语音块下方。

## 版本与权限

| 功能 | Lite Free | Full Free |
| --- | --- | --- |
| 录音、导入音频和字幕、手工校对、人物改名、标签和导出 | 支持 | 支持 |
| 两字搜索预览、按人或时间筛选、选段删除与撤销 | 支持 | 支持 |
| 边转写边校对、选区重转、可选 Paraformer 三语模型 | — | 支持 |
| ERes2Net 分段识别、声纹保存与跨录音匹配 | — | 支持 |

两版都可用 Pro 开启原音双链、正文与音频同步、专业词库批量纠错，以及可试听接合处的多段裁剪。同一工作空间只需启用一个版本。

适用于思源 3.8.9 及以上。[下载 Lite 0.9.2](https://github.com/jiangeeeeee/siyuan-voice-notes-lite/releases/download/v0.9.2/package.zip) · [Full](https://github.com/jiangeeeeee/siyuan-voice-notes) · [安装与版本切换](INSTALL.md)

## 操作演示

以下动图录自较早版本，按钮位置以当前播放器为准。

![导入音频和字幕](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes-lite@9ee74b340d2fc1d8f922ea37599c3b5c27223950/docs/demos/import.gif)

<details>
<summary>查看更多操作动图</summary>

![放大时间轴](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes-lite@933f00094bfd98d629a62d954350eb673010efbc/docs/demos/zoom.gif)

![录下线上会议](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes-lite@v0.9.0/docs/demos/meeting-lite.gif)

![打开录音面板](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes-lite@v0.8.5/docs/demos/record-lite.gif)

[早期版本的同一操作](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes-lite@v0.8.5/docs/demos/import.gif)

![打开语音块菜单](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes-lite@v0.8.5/docs/demos/menu-lite.gif)

![给一个时刻加标签](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes-lite@v0.8.5/docs/demos/mark.gif)

![试听裁剪后的接合处](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes-lite@v0.8.5/docs/demos/trim.gif)

![随录音记正文笔记](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes-lite@v0.8.5/docs/demos/sync.gif)

![在正文引用原音](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes-lite@v0.8.5/docs/demos/link.gif)

![校对一句字幕](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes-lite@v0.8.5/docs/demos/edit-lite.gif)

![给一句话加批注](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes-lite@v0.8.5/docs/demos/annotate.gif)

![更正发言人姓名](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes-lite@v0.8.5/docs/demos/speaker.gif)

![预览词库替换](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes-lite@v0.8.5/docs/demos/vocab.gif)

![导出逐字稿](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes-lite@v0.8.5/docs/demos/export-lite.gif)

![备份语音块数据](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes-lite@v0.8.5/docs/demos/backup.gif)

</details>
