<p align="center">
  <img src="./examples/example.png" width="720" alt="kasadin-html：把功能介绍、产品展示和方案说明制作成可分享的单页 HTML 文档">
</p>

<p align="center">
  一个只在明确点名时启用的 HTML 分享文档 Skill。
</p>

<p align="center">
  <code>Single-page HTML</code> · <code>Powder-blue design system</code> · <code>Explicit opt-in</code> · <code>MIT</code>
</p>

## 它可以完成什么

`kasadin-html` 用于制作面向读者的单页 HTML 文档，适合功能介绍、产品展示和方案说明。它把内容控制在 2–3 屏内，并用拟真 UI、步骤条和少量插画代替重复解释。页面接近白色，只有克制的粉雾蓝出现在卡片表面、重点标记和关键操作上。

| 内容 | 结果 |
| --- | --- |
| 产品或功能材料 | 整理成 4–5 个以内的阅读模块 |
| 过程和操作 | 使用聊天、终端、平台卡片或步骤条展示 |
| 视觉系统 | 近白底、深灰字、轻微网格纹理和粉雾蓝强调 |
| 交付文件 | 完整的单页 HTML，可直接打开和分享 |

上面示例图就是用本 Skill 生成的一页演示（[examples/example.html](examples/example.html)）。

## 适用范围

适合：

- 功能介绍
- Skill 演示
- 产品展示
- 方案说明

不适合：

- API 参考和内部技术文档
- 需要实时数据与表单提交的产品界面
- 16:9 翻页演示或 PowerPoint

## 安装

### Claude Code

```bash
git clone https://github.com/willson-wen/kasadin-html.git ~/.claude/skills/kasadin-html
```

### Codex

```bash
git clone https://github.com/willson-wen/kasadin-html.git ~/.codex/skills/kasadin-html
```

## 使用

这个 Skill 不会因为普通的 HTML 或落地页任务自动触发。请明确点名：

```text
使用 $kasadin-html，把这份产品材料整理成一份可分享的单页 HTML 文档。
```

也可以直接限定内容：

```text
使用 $kasadin-html，制作一份 3 屏以内的功能介绍，重点展示操作流程和最终结果。
```

## 设计约定

- 正文不小于 14px，默认使用 16px 和 1.85 行高。
- 一份文档控制在 2–3 屏、4–5 个模块以内。
- 黑、白、灰为主，粉雾蓝作为唯一的常驻强调色。
- 能用拟真 UI 展示的内容，不再重复编写说明。
- 插画只解释抽象概念，不替代真实产品内容。
- 最终交付完整 HTML，样式直接内联。

## 粉雾蓝配色

唯一主题色为 `powder / 粉雾蓝`，全部色值在 `assets/kasadin-html.css` 的 `:root` 变量中，成组使用以维持同一明度关系：

| 变量 | 色值 | 用途 |
| --- | --- | --- |
| `--c-accent` | `#6E8FB6` | 主强调：按钮、步骤节点、状态 |
| `--c-accent-strong` | `#45698F` | 深强调：白字放这里才够对比 |
| `--c-accent-soft` | `#E7EFF9` | 浅强调：标签底、选中态 |
| `--c-illo` | `#DCEAF8` | 插画底板 |
| `--c-hl` | `#C9DDF3` | 荧光笔高亮 |
| `--c-bg` | `#FBFCFF` | 页面底色（接近白） |
| `--c-surface` | `#F3F7FC` | 卡片表面（浅灰蓝） |
| `--c-border` | `#E1E9F3` | 边框 |

使用纪律：85–90% 画面保持近白、深灰和浅灰蓝；一个模块最多一处荧光笔高亮；同一份文档除主蓝外最多再出现 1 个非状态色相。

## 仓库内容

```text
kasadin-html/
├── SKILL.md
├── README.md
├── LICENSE
├── agents/
│   └── openai.yaml
├── assets/
│   └── kasadin-html.css
└── examples/
    ├── example.html
    └── example.png
```

`SKILL.md` 定义内容和制作规则，`assets/kasadin-html.css` 提供页面、排版、卡片、聊天、平台、终端、步骤和插画容器等基础样式，`examples/` 里是可直接打开的成品示例。

## License

[MIT](LICENSE)。样式方法参考 [oil-html](https://github.com/oil-oil/oil-html)（MIT），粉雾蓝配色与设计纪律为本项目的独立设定。
