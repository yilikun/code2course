# 设计系统参考

课程使用的完整 CSS 设计令牌。将整个 `:root` 代码块复制到课程 HTML 中，并根据项目气质调整强调色。

## 目录
1. [配色方案](#配色方案)
2. [排版](#排版)
3. [间距与布局](#间距与布局)
4. [阴影与层次](#阴影与层次)
5. [动画与过渡](#动画与过渡)
6. [导航与进度](#导航与进度)
7. [模块结构](#模块结构)
8. [响应式断点](#响应式断点)
9. [滚动条与背景](#滚动条与背景)

---

## 配色方案

```css
:root {
  /* --- 背景 --- */
  --color-bg:             #FAF7F2;       /* 温暖的米白，像旧纸张 */
  --color-bg-warm:        #F5F0E8;       /* 更暖一点，用于模块交替背景 */
  --color-bg-code:        #1E1E2E;       /* 代码块使用的深靛灰 */
  --color-text:           #2C2A28;       /* 易读的深炭灰 */
  --color-text-secondary: #6B6560;       /* 次级暖灰色文本 */
  --color-text-muted:     #9E9790;       /* 时间戳、标签等更弱文本 */
  --color-border:         #E5DFD6;       /* 柔和暖边框 */
  --color-border-light:   #EEEBE5;       /* 更浅的边框 */
  --color-surface:        #FFFFFF;       /* 卡片表面 */
  --color-surface-warm:   #FDF9F3;       /* 偏暖的卡片表面 */

  /* --- 强调色（按项目调整——只选一种醒目颜色） ---
     默认：朱红。也可选：珊瑚 (#E06B56)、青蓝 (#2A7B9B)、
     琥珀 (#D4A843)、森林绿 (#2D8B55)。避免紫色渐变。 */
  --color-accent:         #D94F30;
  --color-accent-hover:   #C4432A;
  --color-accent-light:   #FDEEE9;
  --color-accent-muted:   #E8836C;

  /* --- 语义色 --- */
  --color-success:        #2D8B55;
  --color-success-light:  #E8F5EE;
  --color-error:          #C93B3B;
  --color-error-light:    #FDE8E8;
  --color-info:           #2A7B9B;
  --color-info-light:     #E4F2F7;

  /* --- 角色颜色（分配给主要组件） ---
     每个主要“角色”都应该有独立颜色，
     用于聊天气泡、图示和高亮。 */
  --color-actor-1:        #D94F30;       /* 朱红 */
  --color-actor-2:        #2A7B9B;       /* 青蓝 */
  --color-actor-3:        #7B6DAA;       /* 柔和紫梅色 */
  --color-actor-4:        #D4A843;       /* 金黄 */
  --color-actor-5:        #2D8B55;       /* 森林绿 */
}
```

**规则：**
- 偶数模块使用 `--color-bg`，奇数模块使用 `--color-bg-warm`（交替背景能带来视觉节奏）
- 角色颜色之间要足够区分，也要和强调色区分开
- 代码块始终使用 `--color-bg-code`，并搭配浅色文字

---

## 排版

```css
:root {
  /* --- 字体 ---
     标题：粗、几何感强、有个性。不要用 Inter/Roboto/Arial。
     正文：可读性高，同时有辨识度。不要只用系统字体。
     等宽：适合开发场景，字符要清晰易分辨。 */
  --font-display:  'Bricolage Grotesque', Georgia, serif;
  --font-body:     'DM Sans', -apple-system, sans-serif;
  --font-mono:     'JetBrains Mono', 'Fira Code', 'Consolas', monospace;

  /* --- 字号比例（1.25） --- */
  --text-xs:   0.75rem;    /* 12px — 标签、徽章 */
  --text-sm:   0.875rem;   /* 14px — 次级文本、代码 */
  --text-base: 1rem;       /* 16px — 正文 */
  --text-lg:   1.125rem;   /* 18px — 导语段落 */
  --text-xl:   1.25rem;    /* 20px — 屏幕标题 */
  --text-2xl:  1.5rem;     /* 24px — 子模块标题 */
  --text-3xl:  1.875rem;   /* 30px — 模块副标题 */
  --text-4xl:  2.25rem;    /* 36px — 模块标题 */
  --text-5xl:  3rem;       /* 48px — 首页主标题 */
  --text-6xl:  3.75rem;    /* 60px — 模块编号 */

  /* --- 行高 --- */
  --leading-tight:  1.15;  /* 标题 */
  --leading-snug:   1.3;   /* 小标题 */
  --leading-normal: 1.6;   /* 正文 */
  --leading-loose:  1.8;   /* 更舒展的阅读体验 */
}
```

**Google Fonts 链接（放进 `<head>`）：**
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,400;12..96,600;12..96,700;12..96,800&family=DM+Sans:ital,opsz,wght@0,9..40,300;0,9..40,400;0,9..40,500;0,9..40,600;0,9..40,700;1,9..40,400;1,9..40,500&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
```

**规则：**
- 模块编号：`--text-6xl`、display 字体、字重 800、颜色为 `--color-accent` 且透明度 15%
- 模块标题：`--text-4xl`、display 字体、字重 700
- 屏幕标题：`--text-xl` 或 `--text-2xl`、display 字体、字重 600
- 正文：`--text-base` 或 `--text-lg`、body 字体、`--leading-normal`
- 代码：`--text-sm`、mono 字体
- 标签/徽章：`--text-xs`、mono 字体、全大写、字间距 0.05em

---

## 间距与布局

```css
:root {
  --space-1:  0.25rem;   /* 4px */
  --space-2:  0.5rem;    /* 8px */
  --space-3:  0.75rem;   /* 12px */
  --space-4:  1rem;      /* 16px */
  --space-5:  1.25rem;   /* 20px */
  --space-6:  1.5rem;    /* 24px */
  --space-8:  2rem;      /* 32px */
  --space-10: 2.5rem;    /* 40px */
  --space-12: 3rem;      /* 48px */
  --space-16: 4rem;      /* 64px */
  --space-20: 5rem;      /* 80px */
  --space-24: 6rem;      /* 96px */

  --content-width:     800px;   /* 标准阅读宽度 */
  --content-width-wide: 1000px; /* 用于双栏布局 */
  --nav-height:        50px;
  --radius-sm:  8px;
  --radius-md:  12px;
  --radius-lg:  16px;
  --radius-full: 9999px;
}
```

**模块布局：**
```css
.module {
  min-height: 100dvh;       /* 回退：100vh */
  scroll-snap-align: start;
  padding: var(--space-16) var(--space-6);
  padding-top: calc(var(--nav-height) + var(--space-12));
}
.module-content {
  max-width: var(--content-width);
  margin: 0 auto;
}
```

---

## 阴影与层次

```css
:root {
  --shadow-sm:  0 1px 2px rgba(44, 42, 40, 0.05);
  --shadow-md:  0 4px 12px rgba(44, 42, 40, 0.08);
  --shadow-lg:  0 8px 24px rgba(44, 42, 40, 0.1);
  --shadow-xl:  0 16px 48px rgba(44, 42, 40, 0.12);
}
```

请使用带暖调的 RGBA（44, 42, 40），绝不要使用纯黑色阴影。

---

## 动画与过渡

```css
:root {
  --ease-out:    cubic-bezier(0.16, 1, 0.3, 1);
  --ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);
  --duration-fast:   150ms;
  --duration-normal: 300ms;
  --duration-slow:   500ms;
  --stagger-delay:   120ms;
}
```

**滚动触发显现模式：**
```css
.animate-in {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity var(--duration-slow) var(--ease-out),
              transform var(--duration-slow) var(--ease-out);
}
.animate-in.visible {
  opacity: 1;
  transform: translateY(0);
}

/* 子元素交错出现 */
.stagger-children > .animate-in {
  transition-delay: calc(var(--stagger-index, 0) * var(--stagger-delay));
}
```

**JS 交错设置：**
```javascript
document.querySelectorAll('.stagger-children').forEach(parent => {
  Array.from(parent.children).forEach((child, i) => {
    child.style.setProperty('--stagger-index', i);
  });
});
```

**Intersection Observer（触发显现）：**
```javascript
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      observer.unobserve(entry.target); // 只播放一次动画
    }
  });
}, { rootMargin: '0px 0px -10% 0px', threshold: 0.1 });

document.querySelectorAll('.animate-in').forEach(el => observer.observe(el));
```

---

## 导航与进度

**HTML 结构：**
```html
<nav class="nav">
  <div class="progress-bar" role="progressbar" aria-valuenow="0"></div>
  <div class="nav-inner">
    <span class="nav-title">课程标题</span>
    <div class="nav-dots">
      <button class="nav-dot" data-target="module-1" data-tooltip="模块 1 名称"
              role="tab" aria-label="模块 1"></button>
      <!-- 每个模块一个 -->
    </div>
  </div>
</nav>
```

**进度条（尽量 CSS 实现，必要时 JS 兜底）：**
```javascript
function updateProgressBar() {
  const scrollTop = window.scrollY;
  const scrollHeight = document.documentElement.scrollHeight - window.innerHeight;
  const progress = (scrollTop / scrollHeight) * 100;
  progressBar.style.width = progress + '%';
}
window.addEventListener('scroll', () => {
  requestAnimationFrame(updateProgressBar);
}, { passive: true });
```

**导航点状态：**
- 默认：`border: 2px solid var(--color-text-muted)`，中心为空
- 当前：`border-color: var(--color-accent)`，中心填充，并有轻微发光阴影
- 已访问：`background: var(--color-accent)`，实心填充

**键盘导航：**
```javascript
document.addEventListener('keydown', (e) => {
  if (['INPUT', 'TEXTAREA'].includes(e.target.tagName)) return;
  if (e.key === 'ArrowDown' || e.key === 'ArrowRight') { nextModule(); e.preventDefault(); }
  if (e.key === 'ArrowUp' || e.key === 'ArrowLeft') { prevModule(); e.preventDefault(); }
});
```

---

## 模块结构

**每个模块的 HTML 模板：**
```html
<section class="module" id="module-N" style="background: var(--color-bg or --color-bg-warm)">
  <div class="module-content">
    <header class="module-header animate-in">
      <span class="module-number">0N</span>
      <h1 class="module-title">模块标题</h1>
      <p class="module-subtitle">一句话说明这个模块会教什么</p>
    </header>

    <div class="module-body">
      <section class="screen animate-in">
        <h2 class="screen-heading">屏幕标题</h2>
        <p>内容……</p>
        <!-- 交互元素、代码翻译等 -->
      </section>

      <section class="screen animate-in">
        <!-- 下一屏 -->
      </section>
    </div>
  </div>
</section>
```

---

## 响应式断点

```css
/* 平板 */
@media (max-width: 768px) {
  :root {
    --text-4xl: 1.875rem;
    --text-5xl: 2.25rem;
    --text-6xl: 3rem;
  }
  .translation-block { grid-template-columns: 1fr; } /* 代码/解释上下堆叠 */
  .pattern-cards { grid-template-columns: 1fr 1fr; }
}

/* 手机 */
@media (max-width: 480px) {
  :root {
    --text-4xl: 1.5rem;
    --text-5xl: 1.875rem;
    --text-6xl: 2.25rem;
  }
  .module { padding: var(--space-8) var(--space-4); }
  .pattern-cards { grid-template-columns: 1fr; }
  .flow-steps { flex-direction: column; }
  .flow-arrow { transform: rotate(90deg); }
}
```

---

## 滚动条与背景

```css
/* 自定义滚动条 */
::-webkit-scrollbar { width: 6px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb {
  background: var(--color-border);
  border-radius: var(--radius-full);
}

/* 轻微氛围背景 */
body {
  background: var(--color-bg);
  background-image: radial-gradient(
    ellipse at 20% 50%,
    rgba(217, 79, 48, 0.03) 0%,
    transparent 50%
  );
}

/* 页面滚动设置 */
html {
  scroll-snap-type: y proximity;
  scroll-behavior: smooth;
}
```

---

## 代码块全局规则

课程中的所有代码块——无论是翻译块中的代码、独立片段还是测验挑战——都必须自动换行，绝不能出现横向滚动条。这是教学工具，不是 IDE。

```css
pre, code {
  white-space: pre-wrap;       /* 长行自动换行 */
  word-break: break-word;      /* 必要时允许单词中间断开 */
  overflow-x: hidden;          /* 绝不出现横向滚动条 */
}
/* 隐藏代码容器滚动条 */
.translation-code::-webkit-scrollbar,
pre::-webkit-scrollbar {
  display: none;
}
```

代码片段必须是**从真实代码库中原样复制**的——绝不能修改、裁剪或简化。正确做法是挑选那些天然短小（5-10 行）且能清楚说明概念的片段。如果确实需要展示更长内容，那就完整展示，换行 CSS 会负责可读性。

---

## 语法高亮（受 Catppuccin 启发）

适用于深色 `--color-bg-code` 背景上的代码块：

```css
.code-keyword  { color: #CBA6F7; }  /* 紫色 — if、else、return、function */
.code-string   { color: #A6E3A1; }  /* 绿色 — "字符串" */
.code-function { color: #89B4FA; }  /* 蓝色 — 函数名 */
.code-comment  { color: #6C7086; }  /* 柔和灰 — // 注释 */
.code-number   { color: #FAB387; }  /* 桃色 — 数字 */
.code-property { color: #F9E2AF; }  /* 黄色 — 对象键 */
.code-operator { color: #94E2D5; }  /* 青色 — =、=>、+ 等 */
.code-tag      { color: #F38BA8; }  /* 粉色 — HTML 标签 */
```
