# 公式与图表规范（按需参考）

> **加载时机**：仅当本次输入包含数学公式、推导、复杂表格、流程图/时序图/结构图，或需对附件截图做「重绘 vs 搬运」分流时读取。无公式与复杂图表时无需读取。
> 能原生渲染的内容一律写成代码，不搬运截图（可检索、可缩放、主题自适应）。

## 1. 公式（LaTeX）

- 行内用 `$...$`；独立公式一律三行块（`$$` 独占首尾行）：

$$
\because 688 \overset{12} \longmapsto {\color{Red} 700} \overset{14} \longmapsto 714
$$

- **禁用场景**：禁止进 callout（`> [!Note]` / `> $...$`）、禁止进代码块、禁止用行内 `$` 写整段推导。
- 多步推导拆成多个独立公式块，块间用一句话说明依据；关键步骤用箭头标注变化量、局部标色（克制使用）。
- 多行对齐用 `\begin{aligned}...\end{aligned}`（在 `=` 前写 `&`）；分段函数用 `\begin{cases}`：

$$
\text{cwnd}_{k+1} =
\begin{cases}
2 \cdot \text{cwnd}_k, & \text{cwnd}_k < \text{ssthresh} \\[4pt]
\text{cwnd}_k + 1, & \text{cwnd}_k \ge \text{ssthresh}
\end{cases}
$$

- **语法避坑**：`$` 后不紧跟空格；中文必须包 `\text{}`；禁写 `[[`（连续下标用 `{}_{a}{}_{b}`）。
- **标题禁写 LaTeX 变量**（用中文名，如 `拥塞窗口随 RTT 的变化`）。
- **数学变量统一用 LaTeX**（如 $cwnd$、$n$），行内代码 `` `...` `` 仅用于代码标识符。
- 附件仅提供公式截图且无文本式子时，自行写出 LaTeX，原图不进 `image/`。

## 2. 图表选型

| 内容特征 | 载体 | 理由 |
|------|------|------|
| 2–3 维对照、参数清单、简单映射 | md 原生表格 | 纯文本、可 diff、窄屏横向滚动 |
| 需合并单元格、跨列分组、格内换行或着色 | HTML `<table>` | 支持 `rowspan` / `colspan` 与 `<br>` |
| 坐标轴、几何关系、设备剖面、内存布局、精确定位连线 | `<svg>` | 布局精确可控 |
| 小图标、状态灯、符号示意 | 内联 `<svg>` | 跨平台一致，跟随主题色 |
| 流程、时序、状态迁移、类图、ER、甘特 | Mermaid 代码块 | 改节点只改文本，自动布局 |

取舍判据：**后续会改 → Mermaid；不改但位置须精确 → SVG；纯线性几步操作 → 有序列表**。

通用要求：
- HTML 标签与代码块**前后各留一个空行**；`<table>` **内部不留空行**。
- `<svg>` 用 `viewBox` + `width="100%"`（禁写死像素宽），配色优先使用 Obsidian 主题变量（`var(--text-normal)`、`var(--background-secondary)`、`var(--interactive-accent)`、`var(--text-muted)`）。
- 图内只放标签与关键数字，长解释写在正文。
- Mermaid 节点文本含括号、冒号、斜杠、中文标点时加引号：`A["初始化 (init)"]`。

## 3. 骨架示例

写入笔记时**去掉外层 ```` ``` ```` 围栏**，直接裸放并前后留空行。

HTML 表格：

````html
<table>
  <thead>
    <tr><th rowspan="2">层级</th><th colspan="2">职责</th></tr>
    <tr><th>读</th><th>写</th></tr>
  </thead>
  <tbody>
    <tr><td>L1 缓存</td><td>命中即返回</td><td>写穿到 L2</td></tr>
  </tbody>
</table>
````

SVG：

````html
<svg viewBox="0 0 320 100" width="100%" role="img" aria-label="请求经网关分发到两个服务">
  <rect x="10" y="30" width="80" height="40" rx="6" fill="var(--background-secondary)" stroke="var(--text-muted)"/>
  <text x="50" y="55" text-anchor="middle" font-size="13" fill="var(--text-normal)">客户端</text>
  <line x1="90" y1="50" x2="150" y2="50" stroke="var(--text-muted)" stroke-width="1.5"/>
  <text x="120" y="42" text-anchor="middle" font-size="12" fill="var(--text-muted)">HTTP</text>
</svg>
````

Mermaid：

````markdown
```mermaid
flowchart LR
  A["请求"] --> B{"鉴权"}
  B -- 通过 --> C["业务处理"]
  B -- 拒绝 --> D["401"]
```
````

## 4. 落盘校验清单

- `$$` 独占首尾行且成对；公式内无裸中文、无行内代码、无 `==`。
- 扫描控制字符：检查 `\text`、`\neq`、`\rightarrow` 等反斜杠是否被误转义为 `<TAB>` 或换行（如 `$<TAB>ext{MSS}$`）。
- `<table>`、`<svg>`、Mermaid 代码块前后均留空行，`<table>` 内部无空行。
- Mermaid 含特殊标点的节点文本已加引号；SVG 为 `viewBox` + `width="100%"`。
