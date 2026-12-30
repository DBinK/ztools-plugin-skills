# 界面样式和主题

> 官方出处：[界面样式和主题](https://docs.z-tools.top/ai-plugin-guide.html#%E7%95%8C%E9%9D%A2%E6%A0%B7%E5%BC%8F%E5%92%8C%E4%B8%BB%E9%A2%98)

ZTools 主窗口可能使用透明或半透明材质。UI 插件不要写死大面积纯白、浅灰或深色背景，优先使用透明背景和 CSS 变量适配主题。

## 推荐全局样式

```css
:root {
  --bg-app: transparent;
  --bg-surface: transparent;
  --bg-hover: rgba(245, 245, 245, 0.7);
  --text-primary: #333333;
  --text-secondary: #666666;
  --border-color: rgba(0, 0, 0, 0.1);
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg-app: transparent;
    --bg-surface: transparent;
    --bg-hover: rgba(50, 50, 70, 0.7);
    --text-primary: #e0e0e0;
    --text-secondary: #a0a0a0;
    --border-color: rgba(255, 255, 255, 0.1);
  }
}

html,
body {
  margin: 0;
  background: transparent;
  color: var(--text-primary);
}
```

## 组件样式规范

- 组件内部统一使用 `var(--bg-app)`、`var(--bg-surface)`、`var(--text-primary)`、`var(--border-color)` 等变量。
- 不要把主要容器写成固定的 `#fff`、`#f4f6fb` 或 `#111827`。
- 如需半透明遮罩，使用 `rgba(...)` 配合 `backdrop-filter`，并为暗色模式单独定义变量。
