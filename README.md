# JLU-Beamer-Theme

吉林大学 16:9 LaTeX Beamer 演示文稿模板，支持 `XeLaTeX` 编译，适用于学术汇报、开题报告和毕业答辩。

## 效果预览

| 封面 | 目录页 |
| :---: | :---: |
| ![封面](assets/preview_cover.png) | ![目录页](assets/preview_toc.png) |

| 章节页 | 正文页 |
| :---: | :---: |
| ![章节页](assets/preview_section.png) | ![正文页](assets/preview_content.png) |

| 公式与分栏 | 表格与引用 |
| :---: | :---: |
| ![公式与分栏](assets/preview_math.png) | ![表格与引用](assets/preview_table.png) |

## 说明

- 16:9 宽屏，默认主色为吉大蓝 `#184299`（`RGB 24, 66, 153`），可在导言区修改；
- 封面和章节页背景使用中心校区鼎新楼实拍图后期处理，左上角为校徽与书法体校名；
- 右侧校徽水印仅出现在目录页（`\tocframe`），正文页只保留浅色底纹；
- 字体使用思源黑体（`Noto Sans CJK SC` / `Source Han Sans CN`），数学公式保留衬线字体；
- 主题文件 `beamerthemejlu.sty` 内置在项目根目录，本地和 Overleaf 均可直接编译。

## 文件结构

```text
JLU-Beamer-Theme/
├── main.tex                  # 示例主文件
├── beamerthemejlu.sty        # 主题样式文件
├── media/
│   ├── jlu-badge.png         # 左上角校徽与校名
│   ├── jlu-logo.pdf          # 目录页右侧校徽水印
│   ├── jlu-paint-cover.jpg   # 封面与章节页背景（鼎新楼）
│   └── jlu-paint-base.jpg    # 正文页浅色底纹
└── assets/                   # 预览图
```

## 使用方法

### Overleaf

1. 导入本仓库或上传压缩包；
2. 点击左上角 **Menu**，将 **Compiler** 设为 **`XeLaTeX`**，**Main document** 保持为 `main.tex`；
3. 点击 **Recompile** 编译。

### 本地编译

安装 TeX Live（含 `xelatex`、`ctex`）及思源黑体后，在项目根目录执行：

```bash
latexmk -xelatex main.tex
```

或连续运行两次：

```bash
xelatex main.tex && xelatex main.tex
```

## 常用配置

在 `main.tex` 导言区的 `\usetheme[...]{jlu}` 中修改参数：

| 参数 / 命令 | 默认值 | 用途 |
| :--- | :--- | :--- |
| `themeHex` | `184299` | 16 进制主色（也可用 `\setjlucolor{R,G,B}` 设置 RGB） |
| `lbadge` | `jlu-badge.png` | 封面和章节页左上角标识 |
| `rbadge` | 无 | 可选，封面和章节页右上角学院/课题组徽标 |
| `logobg` / `logobg.op` | `jlu-logo.pdf` / `0.08` | 目录页右侧校徽水印及透明度 |
| `mainbg` / `mainbg.op` | `jlu-paint-cover.jpg` / `0.28` | 封面和章节页背景图及透明度 |
| `basebg` / `basebg.op` | `jlu-paint-base.jpg` / `0.92` | 正文和目录页底纹及透明度 |
| `\tocframe[标题]` | `目录` | 插入目录页 |
| `\thankyouframe[副标题]{主标题}` | 无 | 插入致谢页（不会加入目录） |

## 备注

本模板中的校徽、校名与校园图片素材仅限学习与学术交流使用。
