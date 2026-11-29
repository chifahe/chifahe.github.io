---
title: 'manga-image-translator 调优实录：把每个环节都测一遍'
date: 2026-11-29 23:30:00
tags:
  - 漫画翻译
  - 折腾
categories:
  - 折腾
---

最近有一本漫画需要翻译。之前用过 manga-image-translator，发现默认参数、模型给出的效果很一般，经常大面积出现黑色的涂抹、错误的修复、文字识别不全等问题，出来的成品只能半猜地看，有时候效果还不如一点点读原文。上网粗略地搜了一下，大家也只是有一个大概的方向，具体的也很少有人细说。自己只是调整分辨率那一栏的话，收益也不是很明显。

于是最近心血来潮，挑了两页比较有代表性的，让 deepseek 针对这两页做了模型选型和参数调优，效果一下子好了很多。所以写篇文章，把结果分享出来，也算做个参考。

<!-- more -->

## 成果展示

先给出结果。

原默认参数（`config_example.json`）：

```json
{
  "filter_text": null,
  "render": {
    "renderer": "default",
    "alignment": "auto",
    "disable_font_border": false,
    "font_size_offset": 0,
    "font_size_minimum": -1,
    "direction": "auto",
    "uppercase": false,
    "lowercase": false,
    "gimp_font": "Sans-serif",
    "no_hyphenation": false,
    "font_color": null,
    "line_spacing": null,
    "font_size": null,
    "rtl": true
  },
  "upscale": {
    "upscaler": "esrgan",
    "revert_upscaling": false,
    "upscale_ratio": null
  },
  "translator": {
    "translator": "openai",
    "target_lang": "ENG",
    "no_text_lang_skip": false,
    "skip_lang": null,
    "gpt_config": null,
    "translator_chain": null,
    "selective_translation": null
  },
  "detector": {
    "detector": "default",
    "detection_size": 2048,
    "text_threshold": 0.5,
    "det_rotate": false,
    "det_auto_rotate": false,
    "det_invert": false,
    "det_gamma_correct": false,
    "box_threshold": 0.7,
    "unclip_ratio": 2.3
  },
  "colorizer": {
    "colorization_size": 576,
    "denoise_sigma": 30,
    "colorizer": "none"
  },
  "inpainter": {
    "inpainter": "lama_large" ,
    "inpainting_size": 2048,
    "inpainting_precision": "bf16"
  },
  "ocr": {
    "use_mocr_merge": false,
    "ocr": "48px",
    "min_text_length": 0,
    "ignore_bubble": 0
  },
  "kernel_size": 3,
  "mask_dilation_offset": 20
}
```

优化后的参数：

```diff
   "render": {
     "gimp_font": "Sans-serif",
     "no_hyphenation": false,
-    "font_color": null,
+    "font_color": "#FFFFFF:000000",
     "line_spacing": null,
     "font_size": null,
-    "rtl": true
+    "rtl": false
   },
   "translator": {
-    "translator": "openai",
-    "target_lang": "ENG",
+    "translator": "sakura",
+    "target_lang": "CHS",
   },
   "inpainter": {
     "inpainter": "lama_large",
-    "inpainting_size": 2048,
+    "inpainting_size": 1280,
     "inpainting_precision": "bf16"
   },
   "ocr": {
     "use_mocr_merge": false,
-    "ocr": "48px",
+    "ocr": "48px_ctc",
     "min_text_length": 0,
     "ignore_bubble": 0,
+    "prob": 0.05
   },
   "kernel_size": 3,
-  "mask_dilation_offset": 20
+  "mask_dilation_offset": 30
```

主要是对 OCR 模型和修复环节做了调整，并选择固定文字颜色。

### 单色背景效果

首先是背景为单色时，这种情况和对话框差不多，背景修复难度较小，主要问题集中在识别上。

![单色背景：原图 / 默认参数 / 优化参数](/img/mit/page5-compare.jpg)

注意到默认参数下有大量未识别和未修复的问题，几乎不具有可读性。

### 复杂背景效果

然后是图片和画面、人物重合的情况。这种情况是修复的重灾区。

![复杂背景：三句对话的原图 / 默认参数 / 优化参数](/img/mit/page22-compare.jpg)

（整张原图就不放出来了）

没有了烦人的黑斑，没有了明显的修复模糊，效果直线上升。

### 不足

虽然效果上来了，但是我这个优化其实放弃了项目中原本根据文字颜色选择翻译文本颜色的功能。因为在复杂背景下，这个选择颜色的功能并不是非常可靠，所以我直接将其禁用了。

另外排版上还有个问题没解决：最左边那列的译文超出检测框，会被画布边缘裁掉，这个得改渲染代码。

当前这个效果对我来说已经足够好了，未来如果有机会再继续优化吧。

## 测试环境

- 项目：[manga-image-translator](https://github.com/zyddnys/manga-image-translator)
- 翻译器：[Sakura Launcher GUI](https://github.com/PiDanShouRouZhouXD/Sakura_Launcher_GUI)，默认参数
- 目标：日文漫画翻中文。两页测试图，一张单色背景，一张文字和人物重叠

---

下面是按照工作过程排序的模型和参数调优排查过程。

## OCR 与检测

同一张单色背景图片，分别替换检测器、OCR 模型、放大、阈值：

| 配置 | 文本区域 | 字数 | 关键内容 | OCR 耗时 |
|---|---|---|---|---|
| 原配置：`48px`、不放大、`detection_size 2048` | 6 | 233 | 8/16 | 5.6s |
| `48px` + ESRGAN 2x + `prob 0.05` | 6 | 260 | 11/16 | 7.0s |
| **`48px_ctc`、不放大、`prob 0.05`** | **7** | **286** | **14/16** | **1.8s** |
| `48px_ctc` + ESRGAN 2x | 7 | 286 | 14/16 | 2.1s |
| `48px_ctc` + `ctd` 检测器 | 8 | 282 | 14/16 | 3.1s |
| `ctd` + `48px` | 7 | 182 | 9/16 | 5.4s |
| `mocr`（manga-ocr） | 8 | 258 | 3/16 | 19~26s |

「关键内容」是根据原文提取的若干关键词，关键词出现就认为该句识别完成。光数字符数是不可靠的——OCR经常把一些画面内容也当文字，误识别的结果也会被记入，导致效果最好的反而落后。

经过测试，`48px_ctc` 的效果最好，效率也最高：字数从 233 涨到 286，关键内容从 8 个涨到 14 个，OCR 耗时从 5.6 秒掉到 1.8 秒。

放大效果在当前样本图片中不明显，`48px_ctc` 下 1x 和 2x 识别结果相同。

`ctd` 能框住页面左侧那排彩色等级格，区分能力比较好，但是正文识别率很低，只有 182。

`mocr` 识别效果很差，把正文认成了诸如あぁっ、んっ、ふぁぁっ…等内容，速度也明显慢。

我把 `prob` 从模型默认的 0.2 放宽到 0.05，避免大量句子被忽略，出现翻译不全的问题。据说调的太低会导致更高概率的误识别，但我这边效果还好，可能是因为本身字体就模糊或者置信度低。

### 关于 `48px` 和 `48px_ctc`

[issue #570](https://github.com/zyddnys/manga-image-translator/issues/570) 里提到，作者重训 `48px` 是因为嫌 `48px_ctc` 不准。

我这边测出来的效果是48px_ctc好用一些，具体原因我也没去分析。

## 修复

检测没什么调优空间，重点是是擦字。擦字用到的模型是 LaMa large。

### 导致黑斑的罪魁祸首：蒙版

原配置是 `mask_dilation_offset: 20` + `kernel_size: 3`，擦完的结果是每列文字的位置各留一条深色污带，还会顺着文字方向延伸。

| 掩码参数 | mask 覆盖率 | mask 内梯度（原图 40） | 目检 |
|---|---|---|---|
| 20 / 3（原） | 24.9% | 3.6 | 文字列位置留下深色污带 |
| 10 / 3 | 23.2% | 5.0 | 污带略窄，仍有 |
| 0 / 3 | 22.1% | 12.3 | 白字残留没擦掉 |
| 20 / 5 | 25.8% | 4.7 | 污带明显变小 |
| **30 / 5（采用）** | **26.6%** | **5.5** | **污带消失，背景纹理自然接续** |
| 30 / 7 | 27.3% | 5.4 | 与 30/5 接近 |
| 40 / 7 | 28.8% | 5.0 | 擦除范围更大，边缘略平 |

「mask 内梯度」是AI用来判断是否擦干净的标准：原图有字的地方梯度高，擦干净之后应该接近平坦，原图 40 左右，擦干净是 1.7–3.3，超过 10 基本说明还有笔画残留。

值得注意的是 `30/5`。它的梯度是 5.5，比 `20/3` 的 3.6 还高，但是肉眼上却是 `30/5` 干净。原因是 `20/3` 的问题不是残留笔画，而是蒙版刚好卡在字形的抗锯齿边缘上，模型把边缘那圈残留的暗色像素当成了上下文，顺着文字列拉出一条暗带，而这块区域本身很平，所以梯度低。`30/5` 把蒙版扩到完全盖住抗锯齿边缘，LaMa 面对的就是一个干净的洞，直接用两侧背景填，所以看起来自然。

注：**`config.json` 里的 `kernel_size` 字段是无效值**，代码只读命令行的 `--kernel-size`。此外，kernel-size的值最小是 1，设为 0 会让 OpenCV 抛异常。

### 修复分辨率：2048 降到 1280

`inpainting_size` 决定送进 LaMa 的最长边。LaMa large 本身是 512px 架构，如果把整页原尺寸喂进去，会导致多出来的像素被浪费。

| inpainting_size | 修复耗时 | 与 2048 的像素差异 |
|---|---|---|
| 2048 | 3.99s | — |
| 1536 | 2.76s | 无差别 |
| **1280** | **1.68s** | 平均 0.93/255，p99 18 |
| 1024 | 1.21s | 角色线稿边缘偶有轻微溢色 |
| 768 | 0.88s | 袖口/白边可见模糊拖影 |
| 512 | 0.57s | 明显糊 |

| 页面 | mask 占比 | mask 外差异 | mask 内均值 / p99 | mask 内梯度（原图 → 2048 → 1280） |
|---|---|---|---|---|
| 文字压在窗帘/书架 | 8.6% | **0.00** | 7.48 / 37 | 51.7 → 3.2 → 2.8 |
| 文字压在红帘 | 8.7% | **0.00** | 4.13 / 28 | 49.5 → 3.3 → 2.8 |
| 文字压在角色/气泡 | 42.1% | **0.00** | 2.22 / 34 | 42.2 → 2.1 → 1.7 |

mask 外逐像素相同，0.00，是因为合成的时候用的是全分辨率 mask，降分辨率只改写被擦掉的那部分，没被擦的角色、线条、网点一个像素都没动。mask 内也没有残留笔画，两个尺寸都擦干净了，1280 的梯度略低说明填充更平滑，而不是更糊。

差异主要在细纹理背景上，如窗帘、网点等。模型本身重构不出高频纹理，与分辨率无关，所以两个尺寸只是糊的形状不一样。

## 排版

| 配置 | 填充色 | 描边 | 观感 |
|---|---|---|---|
| 默认（自动取色） | 沿用原图彩色字 | 自动 | 深色背景上对比度不足，有一页出现「发光白字」几乎看不清 |
| `font_color: "#FFFFFF"` | 白 | **沿用原彩色** | 填充变白但描边发光，仍然发虚 |
| `font_color: "#FFFFFF:000000"` | **白** | **黑** | **清晰，和原书风格一致，采用** |
| `#FFFFFF` + `disable_font_border: true` | 白 | 无 | 亮背景上完全看不见 |

配置语法是 `填充色:描边色`，**只写一个颜色只改填充，描边仍然取原图色**，这会导致几乎无法阅读的发光白字。

## 其他发现

- **`dbconvnext` 检测器是空的**。代码里权重 URL 是个空字符串，release 里的 ckpt 实测 404，作者在 issue #698 回过「测试表现差，不提供支持」。
- **`esrgan` 不是 Real-ESRGAN**。它调的是 ncnn 子进程，只传 `-s` 不传 `-n`，实际跑的是默认的 `realesr-animevideov3`。而且失败时只告警不报错，很容易以为生效了其实被跳过了。
- **`4xultrasharp` 有许可问题**。实际是 4x-UltraSharp，许可 CC-BY-NC-SA-4.0，禁商用，被改名塞进了一个 GPL-3.0 的项目。
- **`mocr` 不是另一个模型**。它的文本来自 pip 的 `manga-ocr`，同目录那个权重只用来估前景背景颜色。
- **`paddle` 和 `sd` 需要额外依赖**。`paddleocr` 和 `diffusers` 都不在默认依赖里，文档里看着像普通选项，实际要自己装。

## 没解决的问题

1. **最左一列译文被裁**。那列检测框只有 94px 宽，译文在竖排下需要两个子列，第二个子列画到框外、超出画布左边，最前面两个字被裁掉。`font_size_offset` 调 -2、-6 都不解决，`disable_font_border` 也无关。这是「文字列数超出检测框宽度」的排版问题，得改渲染代码。
2. **单字误识**。`チート→チリト`、`チャラン→チャランン`。参数无解，需要用字典 `--pre-dict` 写替换规则。
3. **纯色大面积上的修复会抹平**。修复模型对皮肤、头发这类大面积纯色会把字的位置抹平。对于大面积肤色上的长句能看出糊的痕迹。

## 最后

感谢你能看到这里。其实这活干的挺糙的，没有大量样本的实验，也没有深入去研究原理，但我还是希望能用跑分的方式，初步搞出一套还不错的预设，方便不想深究原理的人使用。毕竟一个面向用户的软件还是得开箱即用才能用得爽。