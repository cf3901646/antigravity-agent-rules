---
trigger: model_decision
description: 文档排版、字体渲染与学术报告生成硬性规约。在生成或修改 Word (.docx)、PPT (.pptx)、PDF、Matplotlib 数据可视化图表或排查字体缺失/中英文混排/版面溢出时强制遵守。
---

# 文档排版、跨语言字体渲染与学术报告生成硬性规约

在生成任何报告文档（.docx/.pptx/.pdf）或数据可视化图表时，严格遵守以下防字体回退、防版面溢出与防乱码工程红线：

## 一、 Word 文档 (.docx) 中英双层字体强绑定机制
1. **OpenXML 东亚字体显式声明（杜绝等线回退）**：
   - `python-docx` 的 `run.font.name` 仅修改西文字体。所有包含中文字符的 Run，必须显式向底层 `<w:rFonts>` 注入 `w:eastAsia` 属性；
   - 必须通过以下标准化辅助函数或等效逻辑设置字体：
     ```python
     from docx.oxml.ns import qn

     def set_dual_font(run, ascii_font='Times New Roman', eastasia_font='宋体'):
         rPr = run._r.get_or_add_rPr()
         rFonts = rPr.get_or_add_rFonts()
         rFonts.set(qn('w:ascii'), ascii_font)
         rFonts.set(qn('w:hAnsi'), ascii_font)
         rFonts.set(qn('w:eastAsia'), eastasia_font)
         rFonts.set(qn('w:cs'), ascii_font)
     ```
2. **标准学术与工程报告字体搭配标准**：
   - **正文与表格文本**：中文字体「宋体」，西文字体「Times New Roman」，小四号（12 pt），行距 1.25 倍；
   - **各级标题**：中文字体「黑体」，西文字体「Times New Roman」，大纲级别 1-3 分别对应小二（18 pt）、三号（16 pt）、四号（14 pt）加粗；
   - **代码与终端命令**：中文字体「宋体」，西文字体「Consolas」，五号/小五号（9-10 pt）。

## 二、 版心几何边界与图片防溢出红线
1. **标准 A4 页面参数规范**：
   - 纸张尺寸：A4（210mm × 297mm）；
   - 标准页边距：上/下 1.0 英寸（72 pt / 25.4 mm），左/右 1.25 英寸（90 pt / 31.7 mm）；
   - 版心净可用宽度：严格等于 **415.3 pt（约 5.77 英寸）**。
2. **图片最大尺寸硬性拦截**：
   - 插入正文的所有插图、实验结果图表，宽度必须显式限制在 **5.7 英寸以内（`width <= Inches(5.7)`）**；
   - 严禁直接使用 6.0 英寸以上图片，杜绝破坏右侧页边距对称性。

## 三、 代码块与终端命令容器化规约
1. **呼出框（Callout Table）标准化容器**：
   - 严禁正文大段裸排代码，必须包裹在 1×1 表格容器内；
   - **背景填充**：浅灰背景色 `#F7F8FA`；
   - **边框配置**：左侧为 `#0969DA` 高亮蓝条（宽度 24 即 3 pt），上、右、下为 `#D0D7DE` 细灰边框（宽度 4 即 0.5 pt）；
   - **段落间距**：固定行距 1.15 倍，段前段后 2 pt，防止行距撕裂。

## 四、 表格排版与列宽固化
1. **表头与对齐视觉规范**：
   - 表头必须配置浅灰底色（`#E9ECEF`），文字加粗且水平/垂直居中；
   - 数据单元格必须居中或按数字右对齐。
2. **列宽绝对固化**：
   - 必须显式遍历为每一列单元格赋值绝对宽度（`cell.width = Inches(...)`），严禁放任 Word 根据内容自动浮动挤压。

## 五、 Matplotlib / Seaborn 科学可视化中文防乱码红线
1. **强制全局中文字体栈声明**：
   - 凡涉及中文轴标签、标题、图例的可视化脚本，必须在绘图前显式声明字体栈与负号修复：
     ```python
     import matplotlib.pyplot as plt
     plt.rcParams['font.sans-serif'] = ['SimHei', 'Microsoft YaHei', 'DejaVu Sans', 'Arial']
     plt.rcParams['axes.unicode_minus'] = False
     ```
   - 严禁裸调用绘图导致字符被渲染为方块豆腐块（`□`）。
