# GameHanFont

在线预览与下载：<https://kiler398.github.io/GameHanFont/>

**网站：** 在线试字、字符查询与下载见 GitHub Pages（仓库根目录 `index.html`）。

面向复古游戏汉化的中文点阵字库。小尺寸全部使用原生点阵字形，不做矢量缩放。

字形以 Fusion Pixel（缝合像素）、ChillBitmap（寒蝉点阵体）、Vonwaon Bitmap（凤凰点阵体）、GNU Unifont、Noto Sans CJK SC（思源黑体）等开源字体为基础，由作者针对游戏场景整理、补全符号并持续修正。上游版权与授权见 [`LICENSES/`](LICENSES/)，每个字的来源见各尺寸的 `provenance.tsv`。

![all sizes](preview/all-sizes.png)

## 本版修正

![v0.2 changes](preview/v0.2.0-changes.png)

上行为旧版，下行为新版（仅列出改动过的字）。完整记录见 [CHANGELOG](CHANGELOG.md)。

## 规格（v0.2.5）

每个尺寸都包含：

- **全角 4437 字**：GB2312 一级汉字 3755 + GB2312 符号区（中文标点、全角英数、假名、希腊/俄文字母、序号、制表符等）
- **半角 95 字**：ASCII 0x20–0x7E，宽度为字高的一半

| 尺寸 | 全角格子 | 字面 | 半角格子 | 字形基础 | 每字 (1bpp) | 全角 BIN |
|---|---|---|---|---|---|---|
| 7px | 8×8 | 7×7 | 4×8 | 寒蝉点阵体 7px | 8 B | 35,496 B |
| 8px | 8×8 | 7×7 | 4×8 | 缝合像素 8px | 8 B | 35,496 B |
| 10px | 10×10 | 9×9 | 5×10 | 缝合像素 10px | 20 B | 88,740 B |
| 12px | 12×12 | 11×11 | 6×12 | 缝合像素 12px | 24 B | 106,488 B |
| 16px | 16×16 | 15×16（近满格） | 8×16 | 凤凰点阵体 16px（半角：GNU Unifont） | 32 B | 141,984 B |
| 8x16 | 8×16 | 7×15（窄体） | 8×16 | 凤凰点阵体 16px 横向压缩（符号：GNU Unifont） | 16 B | 70,992 B |
| 14px | 14×14 | 13×13（黑体） | 7×14 | 思源黑体点阵化（半角：缝合像素 12px） | 28 B | 124,236 B |
| 16px-hei | 16×16 | 15×15（黑体） | 8×16 | 思源黑体点阵化（半角：GNU Unifont） | 32 B | 141,984 B |
| 24x15 | 24×15 | 13×13 黑体居中 | 12×15 | 同 14px 黑体 | 45 B | 199,665 B |

- 7px / 8px / 10px / 12px / 14px / 16px / 16px-hei / 8x16 / 24x15 的汉字右侧都留出 1 像素字距，按格子紧密排列也不会相碰（构建时逐字检查）。
- 16px（凤凰点阵体）字形上下占满 16 行，多行紧密排列时行距建议 +1px。
- 7px 与 8px 都是 8×8 格：7px 笔画更细（寒蝉风格），8px 更方正（黑体风格）。
- 14px / 16px-hei 是纯黑体（横平竖直、无宋体折角），由思源黑体（Noto Sans CJK SC）逐字点阵化：1 像素笔画，适合菜单、UI 和对话。
- 24x15 是宽格：14px 黑体放在 24×15 格中间，适合按 24×15 排字的游戏；半角英数 12×15。
- 8x16 是窄体：汉字只占 8 像素宽，用于原本按 8×16 输出文字、又不方便改成 16×16 的游戏（常见于 NDS、GBA 等）。字面 7×15，右侧一列、底部一行留空；半角英数与汉字同宽。

| 7px | 8px | 10px |
|---|---|---|
| ![](preview/7px-sample.png) | ![](preview/8px-sample.png) | ![](preview/10px-sample.png) |

| 12px | 16px |
|---|---|
| ![](preview/12px-sample.png) | ![](preview/16px-sample.png) |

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
依 OFL 规定，修改后的版本不得使用上游保留字体名称（如 “Fusion Pixel”）。

## 发布网站（GitHub Pages）

仓库根目录即网站：`index.html` + `site/data/`。在仓库 Settings → Pages 选择 “Deploy from a branch”，分支 `main`，目录 `/ (root)` 即可。
部署在 GitHub Pages 时，网站会自动识别仓库地址（GitHub、Issue 按钮直接可用）；部署到其他地方时再改 `index.html` 里的 `CONFIG.repo`。

## 反馈

欢迎提 Issue：字形问题、新增尺寸或字符、字体推荐、主机格式需求，都有对应模板。

## 计划

- 持续人工修正：8×8 级别笔画过密的字、易混淆字
- GB2312 二级汉字
- 20px 以上的矢量生成规格
