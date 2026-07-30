# ppt-extract

双通道 PPT/PDF 内容提取方法论。自动识别输入类型，融合图片通道（OCR）和结构化通道（python-pptx / pdfplumber）重建 PPT 逻辑关系，输出结构化 Markdown 文档。

## 安装 (Claude Code CLI)

```bash
# 1. 克隆仓库
git clone https://github.com/xqfgbc/ppt-extract.git ~/ppt-extract

# 2. 链接到 Claude Code skills 目录
ln -s ~/ppt-extract ~/.claude/skills/ppt-extract

# 3. 一键安装环境依赖
cd ~/ppt-extract && bash setup.sh
```

安装后在 Claude Code 中通过 `/ppt-extract` 或自然语言调用：

```
解析 "xxx.pptx"，提取内容并输出结构化文档
```

## 特性

- **自动识别输入**：根据扩展名自动选择 PPTX 或 PDF 提取策略
- **双通道互补**：图片通道（PNG + OCR）+ 结构化通道（文本坐标 + 表格 + 形状）
- **表格自动检测**：PDF 输入的表格自动识别（pdfplumber），PPTX 输入的表格精确提取（python-pptx）
- **坐标保留**：所有文本附带精确坐标数据，支持空间关系重建
- **中文优先**：输出语言为中文，专业术语保留英文原文

## 快速开始

### 一键安装

```bash
bash setup.sh
```

自动完成：检测环境 → 安装缺失依赖 → 生成 `config.sh`。支持 macOS (brew)、Linux (apt/dnf)。

### 手动安装

**环境依赖：**

| 工具 | 用途 | 安装方式 |
|------|------|----------|
| LibreOffice (≥26.x) | PPTX → PDF 转换 | `brew install --cask libreoffice` |
| pdftoppm (poppler) | PDF → PNG 转换 | `brew install poppler` |
| tesseract (≥5.x) | OCR 文字识别 | `brew install tesseract tesseract-lang` |
| python-pptx | PPTX 结构化提取 | `pip install python-pptx` |
| pdfplumber (≥0.10) | PDF 结构化提取 | `pip install pdfplumber` |
| Pillow | 图片元数据 | `pip install Pillow` |

### 配置

```bash
cp config.example.sh config.sh
# 编辑 config.sh，填入本机实际路径
```

| 配置项 | 说明 | 默认值 |
|--------|------|--------|
| `LIBREOFFICE_PATH` | LibreOffice 安装路径 | `/Applications/LibreOffice.app` |
| `PDFPLUMBER_PYTHON` | 安装了 pdfplumber 的 Python | `python3` |

## 使用

### PPTX 输入

```bash
# 1. 加载配置
source config.sh

# 2. PPTX → PDF（LibreOffice）
"$LIBREOFFICE_PATH/Contents/MacOS/soffice" --headless --convert-to pdf \
  --outdir output/ input.pptx

# 3. PDF → PNG（150 DPI）
pdftoppm -png -r 150 output/input.pdf output/asset/slide

# 4. OCR 识别
tesseract output/asset/slide-01.png output/ocr_slide_01 -l chi_sim+eng

# 5. 结构化提取
python3 extract_pptx.py input.pptx > output/extraction_raw.txt
```

### PDF 输入（已从 PPT 转换）

```bash
# 1. 加载配置
source config.sh

# 2. PDF → PNG（150 DPI，跳过 LibreOffice）
pdftoppm -png -r 150 input.pdf output/asset/slide

# 3. OCR 识别
tesseract output/asset/slide-01.png output/ocr_slide_01 -l chi_sim+eng

# 4. 结构化提取（pdfplumber）
"$PDFPLUMBER_PYTHON" extract_pdf.py input.pdf > output/extraction_raw.txt
```

### 预期输出

```
output/
├── input.md                ← 结构化解析 Markdown
├── input.pdf               ← 中间产物（仅 PPTX 输入）
├── extraction_raw.txt      ← 结构化提取原始输出
└── asset/
    ├── slide-01.png        ← 高清图片 (150 DPI)
    └── slide-02.png ...
```

## 通道对比

| 能力 | PPTX (python-pptx) | PDF (pdfplumber) |
|------|-------------------|-----------------|
| 文本提取 | ✅ 高精度 | ✅ 高精度 |
| 文本坐标 | ✅ EMU级 | ✅ pt级 |
| 形状类型 | ✅ GROUP/LINE/TABLE/PICTURE | ⚠️ 仅 RECT/LINE |
| 连接线 | ✅ 起点+终点 | ❌ |
| 表格提取 | ✅ 精确行列 | ✅ 自动检测 |
| GROUP 递归 | ✅ | N/A |
| 字体信息 | ✅ | ✅ |
| 图片内文字 | ❌ (需 OCR) | ❌ (需 OCR) |

## 文件结构

```
ppt-extract/
├── setup.sh              ← 一键环境安装脚本
├── SKILL.md              ← Claude Code skill 定义文件
├── extract_pptx.py       ← PPTX 结构化提取脚本
├── extract_pdf.py        ← PDF 结构化提取脚本
├── config.example.sh     ← 配置模板（可提交）
├── config.sh             ← 本机配置（不提交，setup.sh 自动生成）
└── .gitignore
```

## 输出文档结构

每页幻灯片包含：
- 标题 + 原始图片引用
- ≤300 字摘要描述
- ≤10 个内容标签
- 结构化内容（表格 / 多级列表）

文档开头包含：
- 总体概要（≤300 字 + ≤10 标签）
- 幻灯片目录表

## License

MIT
