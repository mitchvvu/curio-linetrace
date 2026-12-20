# 品牌配色规范

> 本文统一 Curio LineTrace 的品牌主色、渐变与应用内语义色变量，供 UI 开发、图标设计与对外物料共用。

---

## 1. 品牌主色

品牌唯一的强调色是**橙**。深浅两种用法按底色区分，不交叉使用：

| 场景 | 主色 | 配色（背景） | 对比度 | 典型用途 |
| --- | --- | --- | --- | --- |
| 深色界面 | `#FF6A4A` | `#0B0B0B` | 6.95 : 1 | 深色主题的强调色、按钮、选中态 |
| 浅色界面 | `#FF542D` | `#FAFAFA` | 3.07 : 1 | 浅色主题的强调色、按钮、选中态 |

- 3.07 : 1 满足 WCAG AA 对**大号文字与 UI 组件**（≥ 3 : 1）的要求，但不满足正文小字（需 4.5 : 1）。正文、段落标签请使用文本色，不要用主色。
- 不要把深色底的主色放到浅色底上用（`#FF6A4A` on `#FAFAFA` 仅 2.71 : 1）；反之同理。
- 主色上叠加文字时，深色字 `#0B0B0B` 比白色更清晰（`#0B0B0B` on `#FF6A4A` = 6.95 : 1，白色 on `#FF6A4A` = 2.83 : 1）；仅在浅色主色 `#FF542D` 上使用白色文字（3.20 : 1）。

## 2. 渐变

### 2.1 应用内 Logo（橙色三角）

用于界面头部 / 关于页的 SVG Logo，见 [ui.tsx](file:///d:/_Curio/curio-linetrace/src/components/ui.tsx#L24-L28)。

| 位置 | 色值 |
| --- | --- |
| `0` | `#FF8A5C` |
| `0.55` | `#FF6A4A` |
| `1` | `#FF542D` |

线性渐变，方向 `(0,0) → (1,1)`（左上到右下）。

### 2.2 图标背景（橙色圆角三角）

应用图标底色，与 2.1 使用同一条橙色渐变（线性，方向 `(0,0) → (1,1)`）：

| 位置 | 色值 |
| --- | --- |
| `0` | `#FF8A5C` |
| `0.55` | `#FF6A4A` |
| `1` | `#FF542D` |

三角形右下有一个**镂空圆洞**（透明，不填充），用于形成"图形收笔 + 圆点标记"的视觉符号。

### 2.3 图标曲线（白色笔迹）

应用图标中间的曲线为纯白 `#FFFFFF`，圆头端点、无渐变。

图标源文件见 [app-icon.svg](file:///d:/_Curio/curio-linetrace/src-tauri/icons/app-icon.svg)，修改后执行 `npx tauri icon src-tauri/icons/app-icon.svg` 重新生成全部尺寸。

## 3. 应用内语义变量

定义在 [styles.css](file:///d:/_Curio/curio-linetrace/src/styles.css#L1-L74)，浅色为默认主题、深色在 `:root[data-theme="dark"]` 覆盖。

### 3.1 强调色族

| 变量 | 浅色主题 | 深色主题 |
| --- | --- | --- |
| `--accent` | `#FF542D` | `#FF6A4A` |
| `--accent-strong` | `#E63D15` | `#FF9177` |
| `--accent-hover` | `#F0441C` | `#FF7F63` |
| `--accent-soft` | `#FFEFE9` | `#2C1A15` |
| `--accent-border` | `#FFC9B8` | `#4D2A21` |

### 3.2 中性基底

| 变量 | 浅色主题 | 深色主题 |
| --- | --- | --- |
| `--bg` | `#F4F4F7` | `#111114` |
| `--panel` | `#FFFFFF` | `#1B1B1F` |
| `--border` | `#EBEBEF` | `#2A2A31` |
| `--text` | `#17171B` | `#F2F2F4` |
| `--text-2` | `#6E6E79` | `#A3A3AE` |
| `--text-3` | `#A0A0AB` | `#71717C` |

## 4. 使用规范

- 主色只作强调：主按钮、选中态、进度、链接、焦点描边；大面积背景不使用主色。
- 弱化场景用 `--accent-soft` 作底 + `--accent-border` 作边，不用主色降低透明度来实现。
- 深浅主题切换时，强调色必须随底色一起切换（`#FF6A4A` ↔ `#FF542D`），不要只换背景。
- 文档、插图、对外物料中的橙色优先取 `#FF542D`（打印 / 浅底），深底场景取 `#FF6A4A`。

## 5. 代码片段

```css
/* 深色底 */
.panel-dark {
  background: #0b0b0b;
  color: #ff6a4a;
}

/* 浅色底 */
.panel-light {
  background: #fafafa;
  color: #ff542d;
}
```

```svg
<!-- Logo 渐变 -->
<linearGradient id="curio-logo-bg" x1="0" y1="0" x2="1" y2="1">
  <stop offset="0" stop-color="#ff8a5c"/>
  <stop offset="0.55" stop-color="#ff6a4a"/>
  <stop offset="1" stop-color="#ff542d"/>
</linearGradient>
```
