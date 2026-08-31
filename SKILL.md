---
name: kasadin-html
description: Create or edit reader-facing single-page HTML share documents with restrained powder-blue (#6E8FB6) color, subtle grid texture, realistic UI mockups, and concise 2–3-screen storytelling. Use for product introductions, feature demos, skill showcases, and lightweight proposals; do not use for application interfaces, API references, or slide decks. Only triggers when explicitly named.
---

# kasadin-html

制作给人滚动阅读的单页 HTML 分享文档。页面接近白色，只让淡蓝（粉雾蓝）出现在纸张底色、卡片表面、重点标记和关键操作上；信息层级与拟真界面比装饰更重要。

## 设计结果

- 读者在 2–3 屏内明白「这是什么、怎么用、能得到什么」。
- 正文默认 16px、行高 1.85；任何可读文字都不得小于 14px。
- 页面最多 4–5 个模块。超过时优先删重复内容，不缩字号。
- 以近白底、深灰字和粉雾蓝为主；品牌色、状态色只在语义确有需要时出现。
- 输出完整 `.html` 文件，交付时 CSS 内联，不依赖构建工具。

## 粉雾蓝（唯一主题色）

本 Skill 只保留一档淡蓝：`powder / 粉雾蓝`。配色系统在 [assets/kasadin-html.css](assets/kasadin-html.css) 的 `:root` 变量里定义，不要临时只改一个色值——背景、边框、强调、插画底板与高亮是一组变量，必须成组使用才能维持同一明度关系：

```text
--c-accent        #6E8FB6   主强调（按钮、步骤节点、状态）
--c-accent-strong #45698F   深强调（白字放这里才够对比）
--c-accent-soft   #E7EFF9   浅强调（标签底、选中态）
--c-illo          #DCEAF8   插画底板
--c-hl            #C9DDF3   荧光笔高亮
--c-bg            #FBFCFF   页面底色（接近白）
--c-surface       #F3F7FC   卡片表面（浅灰蓝）
--c-border        #E1E9F3   边框
```

## 使用设计系统

基础样式位于 [assets/kasadin-html.css](assets/kasadin-html.css)。生成页面时以内置 class 组合版式，并把实际用到的 CSS 内联到 `<style>`。

```text
布局: .kasadin-page, .kasadin-section, .kasadin-grid-2/3/4, .kasadin-flex, .kasadin-flex-col
背景: .kasadin-bg-grid, .kasadin-bg-gradient
排版: .kasadin-h1, .kasadin-h2, .kasadin-h3, .kasadin-body, .kasadin-caption, .kasadin-mono, .kasadin-hl
卡片: .kasadin-card, .kasadin-card-flat, .kasadin-card-elevated
模块: .kasadin-module, .kasadin-module-dark
拟真界面: .kasadin-chat, .kasadin-platform-card, .kasadin-terminal
标签和状态: .kasadin-tag, .kasadin-status, .kasadin-pill
流程: .kasadin-steps, .kasadin-step, .kasadin-step-num, .kasadin-step-connector
插画容器: .kasadin-illo, .kasadin-illo-pop, .kasadin-dots
```

先复用现有 class，只在内容确实需要时添加页面级样式。页面级样式也应使用现有颜色变量，不另造相近蓝色。

## 内容与结构

每一块内容必须回答：看完以后，读者能做什么或明白什么？

默认节奏：

1. Hero：一句话说明是什么、解决什么问题。
2. 流程总览：3–5 步，让读者先看到全局。
3. 核心演示：用聊天、表单、终端或产品卡片模拟真实使用。
4. 补充结果：只展示前面没有说明的收益、状态或对比。
5. 收尾：下一步怎么用。

这只是节奏，不是强制模板。内容不足时宁可少一个模块。

删掉文件树、内部架构、生成日志、模型选择、重复卖点和读者不需要操作的配置。标题要具体，不使用「强大的」「高效的」「一键式」等空泛形容。

## 用界面展示，而不是解释界面

能画成拟真 UI 的内容，不再写一段说明：

- 操作过程用 `.kasadin-chat` 或 `.kasadin-steps`。
- 已填好的结果用 `.kasadin-platform-card`、表单字段或状态标签。
- 命令、自动化结果才使用 `.kasadin-terminal`；面向普通读者时不要为了“技术感”硬放终端。

模拟界面用 HTML/CSS 构造，不把大段截图当作主要内容。拟真 UI 中的字段、标签和状态仍不得低于 14px。

## 淡蓝使用纪律

- 85–90% 画面保持近白、深灰和浅灰蓝。
- 常驻蓝色统一服务于高亮、插画底板、主操作和步骤节点。
- 一个模块最多一处荧光笔高亮；大面积高饱和蓝会破坏“轻微淡蓝”的气质。
- 同一份文档除主蓝外，最多再出现 1 个非状态色相。
- 文字对比优先。淡蓝只做背景时使用深色文字；白字只放在 `--c-accent` 或更深的 `--c-accent-strong` 上。

## 插画

插画只用于解释抽象概念或形成 Hero 焦点；已有拟真 UI 的模块不再叠加插画。建议使用黑白墨线、规则半调网点和一处淡蓝色块，避免渐变插画、彩色卡通堆叠和复杂背景。

透明插画放入 `.kasadin-illo` 或 `.kasadin-illo-pop`，不要直接漂在白底上。整份文档通常 0–2 张插画已经足够。

## 交付检查

打开最终 HTML 并检查桌面和窄屏布局：

- 没有小于 14px 的文字。
- 没有横向溢出、遮挡或被裁掉的关键信息。
- 总长不超过 3 屏，模块不超过 5 个。
- 所有蓝色来自 `:root` 的同一组变量。
- 页面离线打开仍完整可读。

这套结构参考 `oil-html` 的内容优先、拟真 UI 和单页设计方法，样式代码基于其 MIT 许可版本改造；粉雾蓝配色系统、命名和设计纪律为本 Skill 的独立设定。
