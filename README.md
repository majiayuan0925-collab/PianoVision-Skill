# PianoVision-Skill · 钢琴演奏视频生成

**把钢琴谱或 MIDI 交给 Agent，生成一支带琴声的钢琴演奏视频。**

PianoVision 面向音乐视频创作者。五线谱和简谱跟着琴声滚动，半透明 3D 双手在琴键上同步落指，镜头轻轻跟随双手移动。延音踏板用「踩」「松」标出时机。你可以先试听一段、挑一帧做封面，再导出 1080p、60 帧的完整视频和独立音轨。

## 下载哪一个文件

| 点击文件名下载 | 用途 |
| --- | --- |
| **[PianoVision.zip](https://github.com/majiayuan0925-collab/PianoVision-Skill/releases/download/v1.0.0/PianoVision.zip)** | **必需**。约 331 MiB，包含 Skill、渲染脚本、双手模型和 351 段钢琴采样。 |
| **[PianoVision.html](https://github.com/majiayuan0925-collab/PianoVision-Skill/releases/download/v1.0.0/PianoVision.html)** | **可选**。下载后用浏览器打开，查看演示、预览背景裁切、调整配色，保存外观助手并复制制作指令。 |

安装请选 **PianoVision.zip**。GitHub 绿色「Code」按钮下的「Download ZIP」和 [v1.0.0 发行页](https://github.com/majiayuan0925-collab/PianoVision-Skill/releases/tag/v1.0.0)中的「Source code」只包含仓库文件。

## 有声演示

**《双手换拍练习》** · 默认样式「湖光夜色」 · 17 秒 · 1080p 60 帧 · 立体声

点击播放。如果没有听到琴声，请点击播放器右下角的喇叭图标取消静音。

https://github.com/user-attachments/assets/1363be4f-9765-49aa-bedb-216a6a98ed14

## 从乐谱到成片

### 1. 安装一次

解压 PianoVision.zip，把整个 **pianovision** 文件夹放进 Agent 的 **skills** 目录。确认路径以 **skills/pianovision/SKILL.md** 结尾，然后重启 Agent。支持快捷调用的 Agent 可以直接输入 **$pianovision**。

推荐使用 64 位 Windows 和 Python 3.12。默认渲染需要支持 OpenGL 4.3、CUDA 互操作、NVENC 和 NVDEC 的 NVIDIA 显卡。首次使用时，把下面这句话发给 Agent。

> 请为 $pianovision 准备运行依赖并做环境自检，确认钢琴采样、双手动画、显卡渲染和视频编解码是否正常。

### 2. 附上乐谱，先做 15 秒样片

优先选择带左右手分谱的 MusicXML、MXL，或双手分轨的 MIDI。印刷五线谱图片和扫描版 PDF 可用 Audiveris 识别后校对。数字简谱截图需要先转写、核对。

> 用 $pianovision 把这份乐谱的前 15 秒做成视频，按原谱速度演奏，保留踏板提示。给我一段有声样片和第 8 秒的高清定帧。

### 3. 换背景、调颜色

默认是湖光夜色，左手暖金、右手淡紫。喜欢这个样式，可以直接跳到第 4 步。

用浏览器打开 **PianoVision.html**，点击顶部的 **「换图配色」**，将外观助手 **pianovision_style.py** 保存到项目文件夹。

1. **换背景**。选择自己的横图或纯色底，预览上半屏的裁切效果。背景区为 1920 × 512，图片会等比缩放并居中裁切。建议把想保留的景物放在画面中央的横带内。
2. **改颜色**。点击「左手提示」「右手提示」的色块，或直接填色号。这两项控制乐谱和琴键的高亮。要改变半透明手掌本身的颜色，请调「双手材质」。谱面颜色、音符和指尖光晕也能单独调整。
3. **把样式交给 Agent**。点击「复制制作指令」，把指令粘贴到对话里，同时附上外观助手和乐谱。**如果用了自己的背景图，还要附上原图**，网页选图只在本机预览。

例如，想把湖景换成晚霞，可以这样说。

> 请用 pianovision_style.py 基于已安装的 $pianovision 新建「晚霞」样式。上半屏换成我发的横图，亮度设为 0.45，关闭星点、流星和水光。左手提示用青绿 #46E4CD，右手提示用樱粉 #FF80AC，手掌颜色不变，光晕保留 60%。先给我一张双手同时落键的定帧。

自定义样式保存在独立目录里。要恢复湖光夜色，告诉 Agent「这次用 PianoVision 的原版入口，按默认样式导出」即可。

### 4. 导出全曲

> 沿用刚才确认的乐谱、速度和画面样式，渲染整首曲子。给我 1080p、60 帧的横屏 MP4、独立 WAV 音轨和一张适合做封面的高清定帧。

每次制作都会新建输出目录。乐谱缺少指法或踏板标记时，程序可能会推算。交付前，建议重点检查大跳、交叉手和密集和弦的片段。

<details>
<summary>手动安装与自检</summary>

在 pianovision 目录中打开 PowerShell，依次运行以下命令。

```powershell
.\scripts\piano.cmd --prepare-gpu
.\scripts\piano.cmd --doctor
```

第一条命令按需安装依赖，第二条离线检查采样和显卡通道。显卡驱动需另行安装。要识别印刷五线谱，还需安装 Audiveris。更多说明见安装包中的 references/runtime.md。

</details>

<details>
<summary>钢琴音源与安装包校验</summary>

钢琴录音来自 [Versilian Community Sample Library 的 Grand Piano, Steinway B](https://github.com/sgossner/VCSL/tree/c1ea7bcc3c7309650ab0da9d15c9cd1fbc4a4c7e/Chordophones/Zithers/Grand%20Piano%2C%20Steinway%20B)，采用 [CC0](https://creativecommons.org/publicdomain/zero/1.0/deed.zh-hans) 授权。演奏与录音署名见[官方手册第 16 页](https://versilian-studios.com/wp-content/uploads/2023/08/joachimpiano_manual.pdf#page=16)。钢琴型号仅用于说明采样来源，PianoVision 与钢琴品牌无隶属或合作关系。其他素材来源见安装包中的 assets/credits.txt。

PianoVision.zip 共 347,482,053 字节。在下载目录打开 PowerShell，运行下方命令，将结果与后面的 SHA-256 校验值比对。

```powershell
Get-FileHash .\PianoVision.zip -Algorithm SHA256
```

```text
1caae6977c400a07cc663ff090be588633025bd4641984360a457d9f152667af
```

</details>
