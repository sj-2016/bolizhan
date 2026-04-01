diff --git a/C:\Users\ctczc\Desktop\玻璃展PPT\docs\superpowers\plans\2026-04-01-cbma-expo-stage.md b/C:\Users\ctczc\Desktop\玻璃展PPT\docs\superpowers\plans\2026-04-01-cbma-expo-stage.md
new file mode 100644
--- /dev/null
+++ b/C:\Users\ctczc\Desktop\玻璃展PPT\docs\superpowers\plans\2026-04-01-cbma-expo-stage.md
@@ -0,0 +1,413 @@
+# CBMA 展会动态舞台页 Implementation Plan
+
+> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
+
+**Goal:** 构建一个适用于展会大屏、视频录制和 PPT 嵌入的单文件 CBMA 动态网页，以三层叙事结构展示数据底座、五元协同理论和价值转化。
+
+**Architecture:** 采用单文件 `HTML + CSS + JS` 的舞台式实现，页面由一个固定画幅容器、四个可轮播场景、共享的品牌头部和控制栏组成。CSS 负责未来工业风视觉和场景动画，JavaScript 负责自动轮播、手动切换、键盘交互和场景状态同步。
+
+**Tech Stack:** HTML5, CSS3, Vanilla JavaScript
+
+---
+
+## File Structure
+
+- Create: `C:\Users\ctczc\Desktop\玻璃展PPT\cbma-expo-stage.html`
+- Create: `C:\Users\ctczc\Desktop\玻璃展PPT\docs\superpowers\plans\2026-04-01-cbma-expo-stage.md`
+- Reference: `C:\Users\ctczc\Desktop\玻璃展PPT\docs\superpowers\specs\2026-04-01-cbma-expo-stage-design.md`
+
+## Task 1: 搭建舞台骨架与品牌框架
+
+**Files:**
+- Create: `C:\Users\ctczc\Desktop\玻璃展PPT\cbma-expo-stage.html`
+- Reference: `C:\Users\ctczc\Desktop\玻璃展PPT\docs\superpowers\specs\2026-04-01-cbma-expo-stage-design.md`
+
+- [ ] **Step 1: 创建基础 HTML 舞台结构**
+
+```html
+<body>
+  <div class="stage-shell" data-scene="0">
+    <div class="ambient-grid"></div>
+    <div class="ambient-beam beam-a"></div>
+    <div class="ambient-beam beam-b"></div>
+    <header class="brand-header">
+      <div>
+        <p class="eyebrow">CBMA DATA ENGINE</p>
+        <h1>中国建材总院 CBMA 数据智能体系</h1>
+      </div>
+      <div class="brand-mark">
+        <span class="brand-core"></span>
+        <strong>中国建材</strong>
+      </div>
+    </header>
+    <main class="scene-track">
+      <section class="scene scene-intro is-active" data-scene-index="0"></section>
+      <section class="scene scene-foundation" data-scene-index="1"></section>
+      <section class="scene scene-synergy" data-scene-index="2"></section>
+      <section class="scene scene-value" data-scene-index="3"></section>
+    </main>
+    <footer class="control-bar"></footer>
+  </div>
+</body>
+```
+
+- [ ] **Step 2: 写入主视觉样式变量和 16:9 舞台约束**
+
+```css
+:root {
+  --bg: #07090d;
+  --panel: rgba(17, 22, 29, 0.72);
+  --panel-strong: rgba(27, 33, 43, 0.9);
+  --line: rgba(255, 255, 255, 0.14);
+  --line-strong: rgba(255, 95, 76, 0.45);
+  --text: #f3f2ef;
+  --muted: #a4acb9;
+  --red: #d71920;
+  --red-soft: #ff5f4c;
+  --silver: #d7dbe4;
+  --glow: 0 0 24px rgba(215, 25, 32, 0.35);
+  --scene-duration: 8200ms;
+}
+
+body {
+  margin: 0;
+  min-height: 100vh;
+  display: grid;
+  place-items: center;
+  background:
+    radial-gradient(circle at top, rgba(215, 25, 32, 0.16), transparent 34%),
+    linear-gradient(135deg, #06070a 0%, #0b1017 45%, #090a0f 100%);
+  color: var(--text);
+  font-family: "Microsoft YaHei", "PingFang SC", sans-serif;
+  overflow: hidden;
+}
+
+.stage-shell {
+  position: relative;
+  width: min(100vw, calc(100vh * 16 / 9));
+  aspect-ratio: 16 / 9;
+  overflow: hidden;
+  border: 1px solid rgba(255, 255, 255, 0.08);
+  background: linear-gradient(180deg, rgba(9, 12, 18, 0.95), rgba(7, 9, 13, 0.98));
+}
+```
+
+- [ ] **Step 3: 运行文件检查，确保 HTML 文件可被浏览器直接打开**
+
+Run: `Get-Item 'C:\Users\ctczc\Desktop\玻璃展PPT\cbma-expo-stage.html'`
+Expected: 输出新建文件路径和文件属性
+
+- [ ] **Step 4: Commit**
+
+```bash
+git add C:\Users\ctczc\Desktop\玻璃展PPT\cbma-expo-stage.html C:\Users\ctczc\Desktop\玻璃展PPT\docs\superpowers\plans\2026-04-01-cbma-expo-stage.md
+git commit -m "feat: scaffold cbma expo stage page"
+```
+
+## Task 2: 实现场景 1 和场景 2 的舞台叙事
+
+**Files:**
+- Modify: `C:\Users\ctczc\Desktop\玻璃展PPT\cbma-expo-stage.html`
+
+- [ ] **Step 1: 写入开场场景与数据底座场景的结构**
+
+```html
+<section class="scene scene-intro is-active" data-scene-index="0">
+  <div class="intro-copy">
+    <p class="scene-kicker">DATA-INFRA / THEORY / VALUE</p>
+    <h2>从 CBMA 数据底座出发，驱动五元协同与价值转化</h2>
+    <p class="scene-summary">面向展会大屏与视频演示的多层次数据智能舞台</p>
+  </div>
+  <div class="intro-orbit">
+    <span class="orbit-ring"></span>
+    <span class="orbit-core">CBMA</span>
+  </div>
+</section>
+
+<section class="scene scene-foundation" data-scene-index="1">
+  <div class="foundation-platform">
+    <div class="platform-title">
+      <span>CBMA 数据底座</span>
+      <strong>采 · 融 · 知 · 用</strong>
+    </div>
+    <div class="foundation-cards">
+      <article class="foundation-card">科技数据集</article>
+      <article class="foundation-card">双碳数据集</article>
+      <article class="foundation-card">工业实证数据集</article>
+      <article class="foundation-card">模型计算数据集</article>
+    </div>
+  </div>
+</section>
+```
+
+- [ ] **Step 2: 写入对应样式与“升起式”动效**
+
+```css
+.scene {
+  position: absolute;
+  inset: 0;
+  padding: 8.5rem 4.5rem 5.5rem;
+  opacity: 0;
+  transform: translateY(4%);
+  transition: opacity 720ms ease, transform 720ms ease;
+  pointer-events: none;
+}
+
+.scene.is-active {
+  opacity: 1;
+  transform: translateY(0);
+  pointer-events: auto;
+}
+
+.foundation-platform {
+  position: absolute;
+  left: 3rem;
+  right: 3rem;
+  bottom: 2.5rem;
+  padding: 1.8rem 2rem 2.2rem;
+  border-radius: 2rem 2rem 1rem 1rem;
+  background: linear-gradient(180deg, rgba(215, 25, 32, 0.16), rgba(18, 23, 31, 0.92));
+  border: 1px solid rgba(255, 95, 76, 0.4);
+  box-shadow: 0 24px 60px rgba(0, 0, 0, 0.45), inset 0 1px 0 rgba(255, 255, 255, 0.08);
+}
+
+.scene-foundation.is-active .foundation-platform {
+  animation: platform-rise 1s cubic-bezier(.16, 1, .3, 1) both;
+}
+
+@keyframes platform-rise {
+  from { opacity: 0; transform: translateY(60px) scale(.97); }
+  to { opacity: 1; transform: translateY(0) scale(1); }
+}
+```
+
+- [ ] **Step 3: 手动打开页面，确认前两幕已能切换显示**
+
+Run: `Get-Content 'C:\Users\ctczc\Desktop\玻璃展PPT\cbma-expo-stage.html' -TotalCount 80`
+Expected: 输出包含 `scene-intro` 和 `scene-foundation` 结构
+
+- [ ] **Step 4: Commit**
+
+```bash
+git add C:\Users\ctczc\Desktop\玻璃展PPT\cbma-expo-stage.html
+git commit -m "feat: add intro and foundation scenes"
+```
+
+## Task 3: 实现场景 3 和场景 4 的内容与视觉闭环
+
+**Files:**
+- Modify: `C:\Users\ctczc\Desktop\玻璃展PPT\cbma-expo-stage.html`
+
+- [ ] **Step 1: 写入五元协同和价值转化场景结构**
+
+```html
+<section class="scene scene-synergy" data-scene-index="2">
+  <div class="synergy-engine">
+    <button class="synergy-node is-current" data-node="学科">学科</button>
+    <button class="synergy-node" data-node="配方">配方</button>
+    <button class="synergy-node" data-node="工艺">工艺</button>
+    <button class="synergy-node" data-node="装备">装备</button>
+    <button class="synergy-node" data-node="验证">验证</button>
+    <div class="engine-core">五元协同</div>
+  </div>
+  <aside class="synergy-panel"></aside>
+</section>
+
+<section class="scene scene-value" data-scene-index="3">
+  <div class="value-grid">
+    <article class="value-card">研发提速</article>
+    <article class="value-card">模型预测</article>
+    <article class="value-card">标准支撑</article>
+    <article class="value-card">工程服务</article>
+  </div>
+</section>
+```
+
+- [ ] **Step 2: 写入节点布局、连线动画和成果卡片动画**
+
+```css
+.synergy-engine {
+  position: relative;
+  width: 38rem;
+  height: 38rem;
+}
+
+.synergy-node {
+  position: absolute;
+  width: 7rem;
+  height: 7rem;
+  border-radius: 50%;
+  border: 1px solid rgba(255, 95, 76, 0.45);
+  background: rgba(21, 26, 34, 0.88);
+  color: var(--text);
+}
+
+.engine-core {
+  position: absolute;
+  inset: 50% auto auto 50%;
+  transform: translate(-50%, -50%);
+  width: 11rem;
+  height: 11rem;
+  display: grid;
+  place-items: center;
+  border-radius: 50%;
+  background: radial-gradient(circle, rgba(255, 95, 76, 0.38), rgba(215, 25, 32, 0.12));
+  box-shadow: var(--glow);
+}
+
+.value-card {
+  min-height: 9rem;
+  padding: 1.5rem;
+  border-radius: 1.25rem;
+  background: linear-gradient(180deg, rgba(31, 37, 47, 0.88), rgba(13, 17, 24, 0.92));
+  border: 1px solid rgba(255, 255, 255, 0.12);
+}
+```
+
+- [ ] **Step 3: 检查结构中包含四幕和五元节点**
+
+Run: `Select-String -Path 'C:\Users\ctczc\Desktop\玻璃展PPT\cbma-expo-stage.html' -Pattern 'scene-value|synergy-node|五元协同'`
+Expected: 至少返回 3 处匹配结果
+
+- [ ] **Step 4: Commit**
+
+```bash
+git add C:\Users\ctczc\Desktop\玻璃展PPT\cbma-expo-stage.html
+git commit -m "feat: add synergy and value scenes"
+```
+
+## Task 4: 加入自动轮播、手动控制与状态同步
+
+**Files:**
+- Modify: `C:\Users\ctczc\Desktop\玻璃展PPT\cbma-expo-stage.html`
+
+- [ ] **Step 1: 写入控制栏结构**
+
+```html
+<footer class="control-bar">
+  <button class="nav-button" data-action="prev" aria-label="上一幕">‹</button>
+  <div class="scene-dots">
+    <button class="scene-dot is-current" data-target="0" aria-label="切换到第 1 幕"></button>
+    <button class="scene-dot" data-target="1" aria-label="切换到第 2 幕"></button>
+    <button class="scene-dot" data-target="2" aria-label="切换到第 3 幕"></button>
+    <button class="scene-dot" data-target="3" aria-label="切换到第 4 幕"></button>
+  </div>
+  <button class="nav-button" data-action="next" aria-label="下一幕">›</button>
+</footer>
+```
+
+- [ ] **Step 2: 写入自动轮播和手动交互脚本**
+
+```html
+<script>
+  const scenes = [...document.querySelectorAll('.scene')];
+  const dots = [...document.querySelectorAll('.scene-dot')];
+  const stage = document.querySelector('.stage-shell');
+  let activeScene = 0;
+  let autoplayTimer = null;
+
+  function renderScene(index) {
+    activeScene = (index + scenes.length) % scenes.length;
+    stage.dataset.scene = String(activeScene);
+    scenes.forEach((scene, idx) => scene.classList.toggle('is-active', idx === activeScene));
+    dots.forEach((dot, idx) => dot.classList.toggle('is-current', idx === activeScene));
+  }
+
+  function startAutoplay() {
+    clearInterval(autoplayTimer);
+    autoplayTimer = window.setInterval(() => renderScene(activeScene + 1), 8200);
+  }
+
+  document.addEventListener('click', (event) => {
+    const button = event.target.closest('[data-action], [data-target]');
+    if (!button) return;
+    if (button.dataset.action === 'prev') renderScene(activeScene - 1);
+    if (button.dataset.action === 'next') renderScene(activeScene + 1);
+    if (button.dataset.target) renderScene(Number(button.dataset.target));
+    startAutoplay();
+  });
+
+  document.addEventListener('keydown', (event) => {
+    if (event.key === 'ArrowLeft') renderScene(activeScene - 1);
+    if (event.key === 'ArrowRight') renderScene(activeScene + 1);
+    startAutoplay();
+  });
+
+  renderScene(0);
+  startAutoplay();
+</script>
+```
+
+- [ ] **Step 3: 运行脚本存在性检查**
+
+Run: `Select-String -Path 'C:\Users\ctczc\Desktop\玻璃展PPT\cbma-expo-stage.html' -Pattern 'startAutoplay|renderScene|scene-dot'`
+Expected: 返回脚本函数和控制元素的匹配结果
+
+- [ ] **Step 4: Commit**
+
+```bash
+git add C:\Users\ctczc\Desktop\玻璃展PPT\cbma-expo-stage.html
+git commit -m "feat: add scene controls and autoplay"
+```
+
+## Task 5: 做展会化润色并执行本地验证
+
+**Files:**
+- Modify: `C:\Users\ctczc\Desktop\玻璃展PPT\cbma-expo-stage.html`
+
+- [ ] **Step 1: 补充背景细节与视频录屏友好动效**
+
+```css
+.ambient-grid::before {
+  content: "";
+  position: absolute;
+  inset: 0;
+  background-image:
+    linear-gradient(rgba(255, 255, 255, 0.05) 1px, transparent 1px),
+    linear-gradient(90deg, rgba(255, 255, 255, 0.05) 1px, transparent 1px);
+  background-size: 4rem 4rem;
+  mask-image: linear-gradient(180deg, rgba(255,255,255,.9), transparent 92%);
+}
+
+.stage-shell::after {
+  content: "";
+  position: absolute;
+  inset: 0;
+  background:
+    linear-gradient(180deg, transparent, rgba(255, 255, 255, 0.03) 48%, transparent),
+    repeating-linear-gradient(180deg, rgba(255, 255, 255, 0.02) 0 1px, transparent 1px 4px);
+  mix-blend-mode: screen;
+  pointer-events: none;
+}
+```
+
+- [ ] **Step 2: 执行静态检查与关键文案检查**
+
+Run: `Select-String -Path 'C:\Users\ctczc\Desktop\玻璃展PPT\cbma-expo-stage.html' -Pattern 'CBMA 数据底座|采 · 融 · 知 · 用|价值转化|中国建材总院'`
+Expected: 返回 4 组核心文案匹配
+
+- [ ] **Step 3: 执行最终文件验证**
+
+Run: `Get-Item 'C:\Users\ctczc\Desktop\玻璃展PPT\cbma-expo-stage.html' | Select-Object FullName,Length,LastWriteTime`
+Expected: 返回最终 HTML 文件信息，文件大小明显大于初始空文件
+
+- [ ] **Step 4: Commit**
+
+```bash
+git add C:\Users\ctczc\Desktop\玻璃展PPT\cbma-expo-stage.html
+git commit -m "feat: finalize cbma expo stage experience"
+```
+
+## Self-Review
+
+- Spec coverage: 四个场景、三层结构、自动轮播、手动控制、16:9 画幅、红灰科技感都已覆盖到任务中。
+- Placeholder scan: 计划中未保留 TBD、TODO 或“稍后实现”描述。
+- Type consistency: 统一使用 `scene`、`scene-dot`、`renderScene`、`startAutoplay` 等命名，没有前后不一致问题。
+
+Plan complete and saved to `docs/superpowers/plans/2026-04-01-cbma-expo-stage.md`. Two execution options:
+
+**1. Subagent-Driven (recommended)** - I dispatch a fresh subagent per task, review between tasks, fast iteration
+
+**2. Inline Execution** - Execute tasks in this session using executing-plans, batch execution with checkpoints
+
+Which approach?
