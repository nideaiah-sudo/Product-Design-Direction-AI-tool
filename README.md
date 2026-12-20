# <img src="./挥爪.gif" width="72" alt="猫教授挥爪" align="middle"> 造物猫 AI（MechCat AI）

**AI 智能工程制图助手 · Creo Parametric 8 · 开发中**

同一个外壳，打样时需要说清楚哪一面朝下打印，交给 CNC 加工时则要明确孔位、基准和公差。造物猫 AI 从这个差异出发，让工程师按制造工艺选择图纸要表达的内容。

> 本节展示独立项目的研发进展。仓库内现有代码与下方安装说明对应 [标准件生成 AI 工具](#标准件生成-ai-工具)。

## 已在 Creo 8 验证的流程

- **模型出图**　从 Creo 内嵌面板读取零件参数，选择图幅和比例，生成关联原模型、可继续编辑的 DRW。
- **标注与复核**　在外壳样件上生成四个视图，显示三个外形驱动尺寸。重新打开图纸后核对标题栏，尺寸所指边线仍需工程师确认。
- **交付文件**　编辑并保存 DRW 后，按需导出 PDF 或同时导出 PDF 和 DXF。另支持批量处理 STEP 文件。

## V2.0 规划 · 先做 3D 打印打样图

设计师选定打印底面后，计划用一张图回答三个问题。

| 打样时要确认什么 | 图纸如何表达 |
| --- | --- |
| 零件长什么样？ | 第三角法六视图，加两个互补的轴测图，展示正反面结构 |
| 整体有多大？ | 默认只标总长、总宽、总高，按需补充关键配合尺寸 |
| 应该怎样摆放？ | 标出打印底面和方向，列明材料、颜色、数量及外观要求 |

后续将为 CNC、钣金和注塑分别设计出图规则。AI 功能计划从解析自然语言需求、提示缺失参数和解释打印方向建议开始。尺寸取自 CAD 模型，关键工艺由工程师确认。

---

# 标准件生成 AI 工具

> 离线可用的螺丝 STEP 生成器：PDF 规格书 → 内六角杯头螺丝 STEP。

## 功能

- 从 PDF 规格书自动提取参数（如 M5x12 螺丝）
- 从螺丝照片 OCR 自动识别参数（如 M1.4*5）
- 根据 ISO / DIN / GB 标准尺寸补全缺失参数
- 支持多种头型：内六角杯头、十字盘头、十字圆头、十字沉头
- 支持多种尾部：平尾、尖尾
- 用 CadQuery 生成带真实三角螺纹的 STEP 文件
- 支持命令行批量生成
- 支持 tkinter 图形界面操作
- 可打包为独立 exe，离线运行

## 目录结构

```
D:\000a\standard-parts-ai
├── src\standard_parts_ai\     # Python 包
│   ├── __main__.py              # 入口：CLI/GUI 路由
│   ├── cli.py                   # 命令行入口
│   ├── app.py                   # tkinter GUI
│   ├── models.py                # 数据模型
│   ├── pdf_parser.py            # PDF 规格书解析
│   ├── standards.py             # ISO 标准表
│   └── generators.py            # CadQuery STEP 生成
├── tests\                       # 单元测试
├── requirements.txt             # Python 依赖
├── build_exe.py                 # PyInstaller 打包脚本
└── README.md                    # 本文件
```

## 安装

```bash
cd D:\000a\standard-parts-ai
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

## 使用方式

### 1. 图形界面（默认）

```bash
python -m standard_parts_ai
```

双击运行打包后的 `dist\standard-parts-ai\standard-parts-ai.exe` 也可打开 GUI。

### 2. 命令行

```bash
# 单个 PDF 生成
python -m standard_parts_ai "Z:\项目文件\seeed标准库\自做\规格书\326010708_Screw;内六角杯头螺丝-304不锈钢-M5x12mm_表面钝化.pdf" --out-dir "Z:\项目文件\seeed标准库\自做\STEP"

# 图片识别生成（支持 jpg/png/bmp 等）
python -m standard_parts_ai "Z:\项目文件\seeed标准库\自做\图片\M1.4x5.jpg" --out-dir "Z:\项目文件\seeed标准库\自做\STEP"

# 批量生成
python -m standard_parts_ai "Z:\项目文件\seeed标准库\自做\规格书\*.pdf" --out-dir "Z:\项目文件\seeed标准库\自做\STEP"

# 手动模式（无需 PDF）
python -m standard_parts_ai --thread M5 --pitch 0.8 --length 12 --out-dir "Z:\项目文件\seeed标准库\自做\STEP"

# 指定头型、驱动、尾部
python -m standard_parts_ai --thread M5 --length 12 --head-type pan --drive-type cross --tail-type sharp --out-dir "Z:\项目文件\seeed标准库\自做\STEP"
```

支持的 `--head-type`：`socket`（内六角杯头）、`pan`（盘头）、`round`（圆头）、`countersunk`（沉头）
支持的 `--drive-type`：`hex`（内六角）、`cross`（十字）
支持的 `--tail-type`：`flat`（平尾）、`sharp`（尖尾）

## 打包为 exe

```bash
python build_exe.py
```

打包完成后，产物位于 `dist\standard-parts-ai\standard-parts-ai.exe`，连同同目录下的 `_internal` 文件夹一起拷贝到目标机器，双击即可离线运行。

> 注意：本工具使用 onedir 模式打包，`standard-parts-ai.exe` 与 `_internal` 文件夹必须放在同一目录下。

## 依赖

- Python 3.9+
- CadQuery >= 2.4.0
- PyPDF2 >= 3.0.0
- PyInstaller >= 6.0（仅打包需要）

## 联系我们

如果你在使用过程中遇到问题，或有任何功能建议，欢迎通过以下方式联系：

- **提交 Issue**：在 [Issues](../../issues) 页面提交 Bug 报告、功能建议或提问。
- **发送邮件**：[wxndxc@qq.com](mailto:wxndxc@qq.com)

我们会尽快回复。
