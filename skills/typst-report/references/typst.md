# Typst 写作与交付

需要编写 `.typ`、处理图表与引用，或检查编译结果时读取。

## 轻量写作

优先复用项目已有模板、样式、导入和编译方式。正文尽量使用标记语法，只有在图表、布局或重复组件需要时再引入函数。不要把写一份报告扩展成设计一套排版框架。

Typst 标题使用 `= 标题` 和 `== 小节`，加粗使用 `*重点*`，强调使用 `_强调_`，行内代码使用反引号。行内公式写作 `$x^2$`，独立公式写作 `$ x^2 $`。不要将 Markdown 的 `# 标题`、`**加粗**`、管道表格或 YAML frontmatter 直接搬进 `.typ`。[语法文档](https://typst.app/docs/reference/syntax/)

## 表格、图与交叉引用

精确比较使用原生 `table`；需要编号、图注和引用时，用 `figure` 包装表格、图像或包生成的内容，并在正文中通过标签引用。[表格文档](https://typst.app/docs/reference/model/table/) · [figure 文档](https://typst.app/docs/reference/model/figure/)

下面是一个不依赖外部文件或 package 的语法示例：

```typ
#set text(lang: "zh")

= 分析问题示例

#figure(
  table(
    columns: (auto, 1fr),
    table.header([*对象*], [*需要回答的问题*]),
    [项目], [哪些边界影响扩展？],
    [实验], [哪些比较改变判断？],
  ),
  caption: [不同分析对象对应的问题示例。],
) <questions>

@questions 用于说明如何组织比较，不代表固定报告结构。
```

图注应帮助理解图中关系，不只是重复标题。已有图像通过 `image` 嵌入；绘图和代码增强工具按需查阅 [packages.md](packages.md)。

## 数据与来源

通过 Typst 的数据读取功能加载结果，让正文、表格和图复用同一来源。复杂清洗与统计可以留在分析脚本中，Typst 负责表达；不要为了“纯 Typst”重复实现已有分析。[数据读取文档](https://typst.app/docs/reference/data-loading/) · [JSON 文档](https://typst.app/docs/reference/data-loading/json/)

普通链接写作 `#link("https://typst.app")[Typst 文档]`。学术引用可以复用现有 `.bib` 或 Hayagriva 文件，通过 `#bibliography("references.bib")` 加载，并用 `@citation-key` 引用真实条目。代码与实验来源可以直接说明文件路径、符号或运行标识，不必伪装成学术文献。[参考文献文档](https://typst.app/docs/reference/model/bibliography/)

## 编译与检查

环境提供 Typst CLI 时，可按项目约定编译；最简单的调用是：

```sh
typst compile report.typ report.pdf
```

编译成功后，在具备查看能力时检查实际页面，尤其是图例与标签、代码换行、图表裁切和引用是否可读。中文缺字时检查环境中的可用字体，不假定某个字体已经安装。需要查询命令时使用 `typst help`。[CLI 文档](https://github.com/typst/typst#usage)

交付报告源文件及其实际依赖，能生成时附上 PDF。无法编译或无法检查渲染结果时分别说明，不把语法检查当作视觉验证。

## 思路来源

借鉴 [typst-markup](https://raw.githubusercontent.com/Auda29/typst_skill/main/typst-markup/SKILL.md) 的简单标记、复用已有项目设置、按需查阅语法，以及可用时编译的工作方式。
