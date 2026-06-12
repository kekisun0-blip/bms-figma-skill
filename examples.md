# BMS 实现示例

## 示例 1：新增数据面板

**需求**：在 Figma BMS 文件中有一个「电池 SOC」面板帧。

**步骤**：

1. 复制 Figma 帧链接，提取 nodeId
2. `get_design_context` 拉取设计 + 截图
3. 在 `index.html` 的 `.bottom-panels` 中添加：

```html
<div class="dv-panel" id="socPanel">
  <svg class="dv-panel-frame" viewBox="0 0 260 180" preserveAspectRatio="none" fill="none" aria-hidden="true">
    <defs>
      <linearGradient id="frameGradSoc" x1="0%" y1="0%" x2="100%" y2="100%">
        <stop offset="0%" stop-color="#6366f1"/>
        <stop offset="55%" stop-color="#7C3AED"/>
        <stop offset="100%" stop-color="#38BDF8"/>
      </linearGradient>
    </defs>
    <path fill="url(#frameGradSoc)" fill-rule="evenodd" d="M206 10 190 0H9L0 9v171h45l4.5-4h161l4.5 4h45V10h-54Zm53 1h-53.287l-16-10H9.414L1 9.414V179h43.62l4.5-4h161.76l4.5 4H259V11Z"/>
  </svg>
  <div class="dv-panel-wrap">
    <div class="dv-panel-title">
      <span class="dv-title-dot"></span>
      电池 SOC
    </div>
    <div class="dv-panel-body">
      <div class="dv-metric-item">
        <div class="dv-metric-icon" data-icon="energy"></div>
        <div class="dv-metric-label">当前 SOC</div>
        <div class="dv-metric-value">
          <span class="num" id="socNum">0</span>
          <span class="unit">%</span>
        </div>
      </div>
      <div class="dv-chart" id="socChart"></div>
    </div>
  </div>
</div>
```

4. 在 `js/panel-animations.js` 注册入场动画
5. 初始化 ECharts 环形图

## 示例 2：从 Figma 同步颜色

Agent 收到 `get_variable_defs` 返回：

```json
{
  "color/primary": "#6366F1",
  "color/surface/glass": "#1014209E"
}
```

映射写入 `css/datav-panels.css`：

```css
:root {
  --dv-primary: #6366F1;
  --dv-glass-bg: rgba(16, 20, 32, 0.62); /* #101420 @ 62% opacity */
}
```

同时更新 [design-tokens.md](design-tokens.md) 表格。

## 示例 3：GSAP 面板入场

```javascript
import gsap from 'gsap';

export function animatePanels(panels) {
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
    panels.forEach(p => { p.style.opacity = '1'; });
    return;
  }
  gsap.fromTo(panels,
    { opacity: 0, y: 24 },
    { opacity: 1, y: 0, duration: 0.6, stagger: 0.12, ease: 'power2.out' }
  );
}
```

## 示例 4：验收对比

实现完成后：

1. `get_screenshot` 获取 Figma 帧截图
2. 浏览器打开 `http://localhost:8765/` 截图
3. 对比：间距、字号、颜色、圆角、渐变方向
4. 差异 > 2px 则调整 CSS

## 反模式（避免）

- ❌ 直接使用 Figma MCP 输出的 Tailwind class
- ❌ 新建 `--bms-*` 变量而不复用 `--dv-*`
- ❌ 用 inline style 代替 CSS 变量
- ❌ 引入 Bootstrap / Ant Design 等 UI 库
- ❌ 在 file:// 协议下测试 ES Module
