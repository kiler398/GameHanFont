# GameHanFont

**网站：** 在线试字、字符查询与下载见 GitHub Pages（仓库根目录 `index.html`）。

面向复古游戏汉化的中文点阵字库。小尺寸全部使用原生点阵字形，不做矢量缩放。

字形以 Fusion Pixel（缝合像素）、ChillBitmap（寒蝉点阵体）、ISAS 点阵宋体 / 仿宋、ConcisePixel 10、Z Labs Pixel 12px、ZhengGeDianHei 16、GNU Unifont、Noto Sans CJK SC（思源黑体）、LXGW WenKai GB（霞鹜文楷 GB）等开源字体为基础，由作者针对游戏场景整理、补全符号并持续修正。上游版权与授权见 [`LICENSES/`](LICENSES/)，每个字的来源见各尺寸的 `provenance.tsv`。

![all sizes](preview/all-sizes.png)

## 本版修正

![v0.2 changes](preview/v0.2.0-changes.png)

上行为旧版，下行为新版（仅列出改动过的字）。完整记录见 [CHANGELOG](CHANGELOG.md)。

## 规格（v0.2.13）

每个尺寸都包含：

- **全角 7445 字**：GB2312 全部汉字 6763（一级 3755 + 二级 3008）+ GB2312 符号区（中文标点、全角英数、平假名 / 片假名、希腊 / 俄文字母、序号、制表符等）
- 全角按 GB2312 编码顺序排列，前 4437 个是符号区 + 一级字：只需要一级字时，BIN 截取前 4437 × 每字字节数即可，码表同理
- **半角 95 字**：ASCII 0x20–0x7E，宽度为字高的一半

| 尺寸 | 全角格子 | 字面 | 半角格子 | 字形基础 | 每字 (1bpp) | 全角 BIN |
|---|---|---|---|---|---|---|
| 7px | 8×8 | 7×7 | 4×8 | 寒蝉点阵体 7px | 8 B | 59,560 B |
| 8px | 8×8 | 7×7 | 4×8 | 缝合像素 8px | 8 B | 59,560 B |
| 10px | 10×10 | 9×9 | 5×10 | 缝合像素 10px（二级字补：ConcisePixel 10） | 20 B | 148,900 B |
| 10px-bold | 11×10 | 10×10（粗体） | 6×10 | ConcisePixel 10 BoldSP | 20 B | 148,900 B |
| 12px | 12×12 | 11×11 | 6×12 | 缝合像素 12px（二级字补：Z Labs Pixel 12px） | 24 B | 178,680 B |
| 14px | 14×14 | 13×13（黑体） | 7×14 | 思源黑体点阵化（半角：缝合像素 12px） | 28 B | 208,460 B |
| 14px-bold | 14×14 | 13×13（竖笔加粗黑体） | 7×14 | 14px 黑体竖笔加粗 | 28 B | 208,460 B |
| 16px | 16×16 | 15×15（黑体） | 8×16 | 思源黑体点阵化（半角：GNU Unifont） | 32 B | 238,240 B |
| 16px-bold | 16×16 | 15×15（竖笔加粗黑体） | 8×16 | 16px 黑体竖笔加粗 | 32 B | 238,240 B |
| 16px-dianhei | 16×16 | 15×15（点阵黑体） | 8×16 | ZhengGeDianHei 16 | 32 B | 238,240 B |
| 18px | 18×18 | 17×17（黑体） | 9×18 | 思源黑体 Light 点阵化（半角：Noto Sans Mono CJK SC） | 54 B | 402,030 B |
| 18px-bold | 18×18 | 17×17（竖笔加粗黑体） | 9×18 | 18px 竖笔加粗 | 54 B | 402,030 B |
| 20px | 20×20 | 19×19（黑体） | 10×20 | 思源黑体 Light 点阵化（半角：Noto Sans Mono CJK SC） | 60 B | 446,700 B |
| 20px-bold | 20×20 | 19×19（竖笔加粗黑体） | 10×20 | 20px 竖笔加粗 | 60 B | 446,700 B |
| 16px-song | 16×16 | 15×16（粗宋，竖笔 2 像素） | 8×16 | ISAS 16 点阵宋体（半角：GNU Unifont） | 32 B | 238,240 B |
| 16px-fangsong | 16×16 | 15×16（仿宋） | 8×16 | ISAS 16 点阵仿宋（半角：GNU Unifont） | 32 B | 238,240 B |
| 8x16 | 8×16 | 7×15（窄体） | 8×16 | 16px 黑体横向压缩（符号：GNU Unifont） | 16 B | 119,120 B |
| 8x16-bold | 8×16 | 7×15（竖笔加粗窄体） | 8×16 | 8x16 竖笔加粗 | 16 B | 119,120 B |
| 8x14 | 8×14 | 7×13（窄体） | 8×14 | 14px 黑体横向压缩（半角：缝合像素 12px） | 14 B | 104,230 B |
| 8x14-bold | 8×14 | 7×13（竖笔加粗窄体） | 8×14 | 8x14 竖笔加粗 | 14 B | 104,230 B |
| 24px-song | 24×24 | 23×24（宋体） | 12×24 | ISAS 24 点阵宋体（半角：Noto Sans Mono CJK SC 点阵化） | 72 B | 536,040 B |
| 24x15 | 24×15 | 13×13 黑体居中 | 12×15 | 同 14px 黑体 | 45 B | 335,025 B |

- 所有规格的汉字右侧都留出 1 像素字距，按格子紧密排列也不会相碰（构建时逐字检查）。
- 16px-song / 16px-fangsong / 24px-song 字形上下占满格子，多行紧密排列时行距建议 +1px。
- 16px 自 v0.2.7 起为黑体；旧目录 `16px-hei` 已在 v0.2.9 移除，请改用 `16px`。
- 粗体：14px-bold / 16px-bold / 18px-bold / 20px-bold 只把竖笔加粗到 2 像素、横笔保持 1 像素，笔画不糊，适合标题、菜单与对话；10px-bold 是 11×10 格（字面 10×10，右侧留 1 像素）。
- 16px-dianhei 是另一种 16px 黑体：逐像素手工点出的点阵黑体，笔形比 16px 更有“像素味”。
- 7px 与 8px 都是 8×8 格：7px 笔画更细（寒蝉风格），8px 更方正（黑体风格）。
- 16px-song 是 ISAS 粗宋：竖笔 2 像素、横笔 1 像素，适合剧情对话和标题；16px-fangsong 笔画细长，适合信件、旁白。
- 思源黑体点阵化的规格（14 / 16 / 18 / 20px、24x15、8x16、8x14）会自动把被渲染成 2 像素粗的直笔画收成 1 像素，去掉“黑块”；笔画很密的字为了不丢笔画保持原样。
- 14px / 16px 是纯黑体（横平竖直、无宋体折角），由思源黑体（Noto Sans CJK SC）逐字点阵化：1 像素笔画，适合菜单、UI 和对话。
- 24x15 是宽格：14px 黑体放在 24×15 格中间，适合按 24×15 排字的游戏；半角英数 12×15。
- 8x16 是窄体：汉字只占 8 像素宽，用于原本按 8×16 输出文字、又不方便改成 16×16 的游戏（常见于 NDS、GBA 等）。字面 7×15，右侧一列、底部一行留空；半角英数与汉字同宽。

| 7px | 8px | 10px |
|---|---|---|
| ![](preview/7px-sample.png) | ![](preview/8px-sample.png) | ![](preview/10px-sample.png) |

| 12px | 16px |
|---|---|
| ![](preview/12px-sample.png) | ![](preview/16px-sample.png) |

| 16px-song | 16px-fangsong |
|---|---|
| ![](preview/16px-song-sample.png) | ![](preview/16px-fangsong-sample.png) |

| 24px-song |
|---|
| ![](preview/24px-song-sample.png) |

## 大号字体：GameHanFont Sans（黑体）

`dist/sans/` 下是矢量黑体 `GameHanFont-Sans-Regular.otf` / `GameHanFont-Sans-Medium.otf`，基于思源黑体（Noto Sans CJK SC）裁剪到 GB2312 全部 6763 个汉字 + 符号 + 半角英数，字形未改，依 OFL 改名发布。

### 8 倍高清字库图（贴图替换用）

`dist/hd/sans-96x88/` 是给“12×11 格、10×10 字面”的老游戏做 8 倍高清贴图替换用的字库图（如 PS1 游戏配合 DuckStation 纹理替换）：

- 每格 96×88，字面 80×80 位于格子左上角，右侧和底部留白与原版一致
- GameHanFont Sans Medium 84px：思源黑体在这个字号下最大字面正好 80 像素
- 白字透明底、带抗锯齿，配色和阴影按游戏原图另加
- 8 张图，每张 32×32 格，按 GB2312 顺序排列
- 码表 `GameHanFont-Sans-HD96x88.tbl`（GB2312 编码=字，与各点阵规格的全角码表顺序相同）、索引表 `.csv`（字、编码、页、x、y）、`.json`；`GameHanFont-Sans-HD96x88.zip` 一次打包全部
- 网站上可以直接查字：显示所在页、坐标和截取效果
- 其他格子尺寸：字号 ≈ 目标字面 ÷ 0.95（思源黑体常用字的实际字面约为字号的 95%）

## 大号字体：GameHanFont Kai

`dist/kai/` 下是矢量楷体 `GameHanFont-Kai-Regular.ttf` / `GameHanFont-Kai-Medium.ttf`，基于 LXGW WenKai GB（霞鹜文楷 GB）裁剪到 GB2312 全部 6763 个汉字 + 符号 + 半角英数，字形未改。用于现代引擎和大字号场景，可免费商用。依 OFL 规定改名发布。

![kai](preview/kai-sample.png)

## 文件

```
dist/<尺寸>/
  GameHanFont-<尺寸>.ttf                 现代引擎 / 预览用（像素轮廓，请在原生字号或整数倍使用）
  GameHanFont-<尺寸>.bdf                 标准点阵字库，可二次编辑
  GameHanFont-<尺寸>.hex                 码位:点阵十六进制，每行一字，便于版本管理
  GameHanFont-<尺寸>.json                度量信息与 Unicode / GB2312 映射
  GameHanFont-<尺寸>-fullwidth.bin/.tbl  全角字模（GB2312 顺序 A1A1–D7F9）与码表
  GameHanFont-<尺寸>-halfwidth.bin/.tbl  半角字模（ASCII 顺序 20–7E）与码表
  GameHanFont-<尺寸>-*-atlas.png         纹理图集（白字透明底，全角每行 64 字）
glyphs/<尺寸>/
  fullwidth.txt / halfwidth.txt          字形源文件（`.` 空 / `#` 实），人工修正在这里进行
  provenance.tsv                         每个字的来源
charset/                                 字表
```

### BIN 格式

- 1bpp，逐行存储，每行最高位为最左像素，行宽不足 8 的倍数时补齐到整字节，无文件头。
- 全角按 GB2312 编码顺序排列，第 *n* 个字的偏移 = *n* × 每字字节数；码与序号的对应见 `.tbl` / `.json`。
- 需要 2bpp / 4bpp、8×8 分块或其他排列时，请按目标主机自行转换。

## 授权

字库以 [SIL Open Font License 1.1](LICENSE) 发布，可免费用于汉化补丁及商业项目。
再分发时请保留 `LICENSE` 与 `LICENSES/upstream/` 中的版权声明。
依 OFL 规定，修改后的版本不得使用上游保留字体名称（如 “Fusion Pixel”“霞鹜”“LXGW”）。
16px-song / 16px-fangsong / 24px-song 的字形来自 ISAS 点阵字库，再分发时须保留 `LICENSES/upstream/isas/COPYING`；该授权不允许未经书面许可以其机构名义做宣传。

## 发布网站（GitHub Pages）

仓库根目录即网站：`index.html` + `site/data/`。在仓库 Settings → Pages 选择 “Deploy from a branch”，分支 `main`，目录 `/ (root)` 即可。
部署在 GitHub Pages 时，网站会自动识别仓库地址（GitHub、Issue 按钮直接可用）；部署到其他地方时再改 `index.html` 里的 `CONFIG.repo`。

## 反馈

欢迎提 Issue：字形问题、新增尺寸或字符、字体推荐、主机格式需求，都有对应模板。

## 计划

- 持续人工修正：8×8 级别笔画过密的字、易混淆字
