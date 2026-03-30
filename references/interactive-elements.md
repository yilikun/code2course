# 交互元素参考

课程中所有交互元素类型的实现模式。为每个模块选择最能服务其教学目标的元素。

## 目录
1. [代码 ↔ 白话解释对照块](#代码--白话解释对照块)
2. [多项选择测验](#多项选择测验)
3. [拖拽匹配](#拖拽匹配)
4. [群聊动画](#群聊动画)
5. [消息流 / 数据流动画](#消息流--数据流动画)
6. [交互式架构图](#交互式架构图)
7. [图层切换演示](#图层切换演示)
8. [“找出 Bug”挑战](#找出-bug挑战)
9. [情景测验](#情景测验)
10. [提示框](#提示框)
11. [模式/功能卡片](#模式功能卡片)
12. [流程图](#流程图)
13. [权限/配置徽章](#权限配置徽章)
14. [术语表提示](#术语表提示)
15. [可视化文件树](#可视化文件树)
16. [图标标签行](#图标标签行)
17. [编号步骤卡](#编号步骤卡)

---

## 代码 ↔ 白话解释对照块

这是最重要的教学元素。左侧展示项目中的真实代码，右侧逐行用白话解释它的含义。

**HTML：**
```html
<div class="translation-block animate-in">
  <div class="translation-code">
    <span class="translation-label">代码</span>
    <pre><code>
<span class="code-line"><span class="code-keyword">const</span> response = <span class="code-keyword">await</span> <span class="code-function">fetch</span>(url, {</span>
<span class="code-line">  <span class="code-property">method</span>: <span class="code-string">'POST'</span>,</span>
<span class="code-line">  <span class="code-property">headers</span>: { <span class="code-string">'Authorization'</span>: apiKey }</span>
<span class="code-line">});</span>
    </code></pre>
  </div>
  <div class="translation-english">
    <span class="translation-label">白话解释</span>
    <div class="translation-lines">
      <p class="tl">向这个 URL 发出一个请求，并等待返回结果……</p>
      <p class="tl">这里我们是在发送数据（POST），不是单纯去读取数据（GET）……</p>
      <p class="tl">附带上我们的 API key，这样服务端才知道我们是谁……</p>
      <p class="tl">请求配置到这里结束。</p>
    </div>
  </div>
</div>
```

**CSS：**
```css
.translation-block {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0;
  border-radius: var(--radius-md);
  overflow: hidden;
  box-shadow: var(--shadow-md);
  margin: var(--space-8) 0;
}
.translation-code {
  background: var(--color-bg-code);
  color: #CDD6F4;
  padding: var(--space-6);
  font-family: var(--font-mono);
  font-size: var(--text-sm);
  line-height: 1.7;
  position: relative;
  overflow-x: hidden;  /* 永远不要出现横向滚动条 */
}
.translation-code pre,
.translation-code code {
  white-space: pre-wrap;       /* 长行换行，而不是滚动 */
  word-break: break-word;      /* 必要时允许词内断开 */
  overflow-x: hidden;
}
.translation-english {
  background: var(--color-surface-warm);
  padding: var(--space-6);
  font-size: var(--text-sm);
  line-height: 1.7;
  border-left: 3px solid var(--color-accent);
}
.translation-label {
  position: absolute;
  top: var(--space-2);
  right: var(--space-3);
  font-size: var(--text-xs);
  text-transform: uppercase;
  letter-spacing: 0.1em;
  opacity: 0.5;
}
.translation-english .translation-label {
  color: var(--color-text-muted);
}
/* 响应式：移动端上下堆叠 */
@media (max-width: 768px) {
  .translation-block { grid-template-columns: 1fr; }
  .translation-english { border-left: none; border-top: 3px solid var(--color-accent); }
}
```

**规则：**
- 每一条白话解释对应 1-2 行代码
- 用口语化语言，不要堆技术黑话
- 解释重点放在“为什么”，而不仅仅是“做了什么”——例如“附带上 API key，这样服务端才知道我们是谁”，而不是“设置 Authorization 请求头”

---

## 多项选择测验

用于测试理解，并提供即时反馈。每道题有多个选项、一个正确答案，以及针对该题的解释。

**HTML：**
```html
<div class="quiz-container">
  <div class="quiz-question-block" data-question="q1" data-correct="option-b">
    <h3 class="quiz-question">问题写在这里？</h3>
    <div class="quiz-options">
      <button class="quiz-option" data-value="option-a" onclick="selectOption(this)">
        <div class="quiz-option-radio"></div>
        <span>答案 A</span>
      </button>
      <button class="quiz-option" data-value="option-b" onclick="selectOption(this)">
        <div class="quiz-option-radio"></div>
        <span>答案 B（正确）</span>
      </button>
      <button class="quiz-option" data-value="option-c" onclick="selectOption(this)">
        <div class="quiz-option-radio"></div>
        <span>答案 C</span>
      </button>
    </div>
    <div class="quiz-feedback" id="q1-feedback"></div>
  </div>

  <button class="quiz-check-btn" onclick="checkQuiz('section-id')">检查答案</button>
  <button class="quiz-reset-btn" onclick="resetQuiz('section-id')">再试一次</button>
  <div class="quiz-overall-feedback" id="section-overall"></div>
</div>
```

**JS 模式：**
```javascript
window.selectOption = function(btn) {
  // 取消同级其他选项
  const block = btn.closest('.quiz-question-block');
  block.querySelectorAll('.quiz-option').forEach(o => o.classList.remove('selected'));
  btn.classList.add('selected');
};

window.checkQuiz = function(sectionId) {
  const container = document.querySelector(`#${sectionId} .quiz-container`);
  const questions = container.querySelectorAll('.quiz-question-block');
  let correct = 0;

  questions.forEach(q => {
    const selected = q.querySelector('.quiz-option.selected');
    const feedback = q.querySelector('.quiz-feedback');
    const correctValue = q.dataset.correct;

    if (!selected) {
      feedback.textContent = '先选一个答案！';
      feedback.className = 'quiz-feedback show warning';
      return;
    }

    if (selected.dataset.value === correctValue) {
      correct++;
      selected.classList.add('correct');
      feedback.innerHTML = '<strong>没错！</strong> ' + getExplanation(q, true);
      feedback.className = 'quiz-feedback show success';
    } else {
      selected.classList.add('incorrect');
      // 高亮正确答案
      q.querySelector(`[data-value="${correctValue}"]`).classList.add('correct');
      feedback.innerHTML = '<strong>还差一点。</strong> ' + getExplanation(q, false);
      feedback.className = 'quiz-feedback show error';
    }

    // 禁止继续修改
    q.querySelectorAll('.quiz-option').forEach(o => o.disabled = true);
  });
};
```

**测验状态 CSS：**
```css
.quiz-option {
  display: flex; align-items: center; gap: var(--space-3);
  padding: var(--space-3) var(--space-4);
  border: 2px solid var(--color-border);
  border-radius: var(--radius-sm);
  background: var(--color-surface);
  cursor: pointer; width: 100%;
  transition: border-color var(--duration-fast), background var(--duration-fast);
}
.quiz-option:hover { border-color: var(--color-accent-muted); }
.quiz-option.selected { border-color: var(--color-accent); background: var(--color-accent-light); }
.quiz-option.correct { border-color: var(--color-success); background: var(--color-success-light); }
.quiz-option.incorrect { border-color: var(--color-error); background: var(--color-error-light); }
.quiz-option-radio {
  width: 18px; height: 18px; border-radius: 50%;
  border: 2px solid var(--color-border);
  transition: all var(--duration-fast);
}
.quiz-option.selected .quiz-option-radio {
  border-color: var(--color-accent);
  background: var(--color-accent);
  box-shadow: inset 0 0 0 3px white;
}
.quiz-feedback {
  max-height: 0; overflow: hidden; opacity: 0;
  transition: max-height var(--duration-normal), opacity var(--duration-normal);
}
.quiz-feedback.show { max-height: 200px; opacity: 1; padding: var(--space-3); margin-top: var(--space-2); border-radius: var(--radius-sm); }
.quiz-feedback.success { background: var(--color-success-light); color: var(--color-success); }
.quiz-feedback.error { background: var(--color-error-light); color: var(--color-error); }
```

---

## 拖拽匹配

用于把概念和描述配对。支持鼠标（HTML5 Drag API）和触摸。

**HTML：**
```html
<div class="dnd-container">
  <div class="dnd-chips">
    <div class="dnd-chip" draggable="true" data-answer="actor-a">角色 A</div>
    <div class="dnd-chip" draggable="true" data-answer="actor-b">角色 B</div>
    <div class="dnd-chip" draggable="true" data-answer="actor-c">角色 C</div>
  </div>
  <div class="dnd-zones">
    <div class="dnd-zone" data-correct="actor-a">
      <p class="dnd-zone-label">角色 A 的描述</p>
      <div class="dnd-zone-target">拖到这里</div>
    </div>
    <!-- 更多区域 -->
  </div>
  <button onclick="checkDnD()">检查匹配</button>
  <button onclick="resetDnD()">重置</button>
</div>
```

**JS（鼠标 + 触摸）：**
```javascript
// 鼠标：HTML5 Drag API
chips.forEach(chip => {
  chip.addEventListener('dragstart', (e) => {
    e.dataTransfer.setData('text/plain', chip.dataset.answer);
    chip.classList.add('dragging');
  });
  chip.addEventListener('dragend', () => chip.classList.remove('dragging'));
});

zones.forEach(zone => {
  const target = zone.querySelector('.dnd-zone-target');
  target.addEventListener('dragover', (e) => { e.preventDefault(); target.classList.add('drag-over'); });
  target.addEventListener('dragleave', () => target.classList.remove('drag-over'));
  target.addEventListener('drop', (e) => {
    e.preventDefault();
    target.classList.remove('drag-over');
    const answer = e.dataTransfer.getData('text/plain');
    const chip = document.querySelector(`[data-answer="${answer}"]`);
    target.textContent = chip.textContent;
    target.dataset.placed = answer;
    chip.classList.add('placed');
  });
});

// 触摸：自定义实现（HTML5 拖拽在移动端不可用）
chips.forEach(chip => {
  chip.addEventListener('touchstart', (e) => {
    e.preventDefault();
    const touch = e.touches[0];
    const clone = chip.cloneNode(true);
    clone.classList.add('touch-ghost');
    clone.style.cssText = `position:fixed; z-index:1000; pointer-events:none;
      left:${touch.clientX - 40}px; top:${touch.clientY - 20}px;`;
    document.body.appendChild(clone);
    chip._ghost = clone;
    chip._answer = chip.dataset.answer;
  }, { passive: false });

  chip.addEventListener('touchmove', (e) => {
    e.preventDefault();
    const touch = e.touches[0];
    if (chip._ghost) {
      chip._ghost.style.left = (touch.clientX - 40) + 'px';
      chip._ghost.style.top = (touch.clientY - 20) + 'px';
    }
    // 高亮手指下方区域
    const el = document.elementFromPoint(touch.clientX, touch.clientY);
    zones.forEach(z => z.querySelector('.dnd-zone-target').classList.remove('drag-over'));
    if (el && el.closest('.dnd-zone-target')) {
      el.closest('.dnd-zone-target').classList.add('drag-over');
    }
  }, { passive: false });

  chip.addEventListener('touchend', (e) => {
    if (chip._ghost) { chip._ghost.remove(); chip._ghost = null; }
    const touch = e.changedTouches[0];
    const el = document.elementFromPoint(touch.clientX, touch.clientY);
    if (el && el.closest('.dnd-zone-target')) {
      const target = el.closest('.dnd-zone-target');
      target.textContent = chip.textContent;
      target.dataset.placed = chip._answer;
      chip.classList.add('placed');
    }
  });
});
```

---

## 群聊动画

iMessage/微信风格的聊天界面，用来表现组件之间“互相说话”。消息逐条出现，并带输入中动画。

**HTML：**
```html
<div class="chat-window">
  <div class="chat-messages" id="chat-messages">
    <div class="chat-message" data-msg="0" data-sender="actor-a" style="display:none">
      <div class="chat-avatar" style="background: var(--color-actor-1)">A</div>
      <div class="chat-bubble">
        <span class="chat-sender" style="color: var(--color-actor-1)">角色 A</span>
        <p>嘿，后台，我需要这个条目的数据。</p>
      </div>
    </div>
    <!-- 更多消息... -->
  </div>

  <div class="chat-typing" id="chat-typing" style="display:none">
    <div class="chat-avatar" id="typing-avatar">?</div>
    <div class="chat-typing-dots">
      <span class="typing-dot"></span>
      <span class="typing-dot"></span>
      <span class="typing-dot"></span>
    </div>
  </div>

  <div class="chat-controls">
    <button onclick="playChatNext()">下一条消息</button>
    <button onclick="playChatAll()">全部播放</button>
    <button onclick="resetChat()">重新播放</button>
    <span class="chat-progress">0 / N 条消息</span>
  </div>
</div>
```

**JS：**
```javascript
let chatIndex = 0;
const chatMessages = document.querySelectorAll('#chat-messages .chat-message');

// 角色颜色/头像映射
const actors = {
  'actor-a': { initials: 'A', color: 'var(--color-actor-1)' },
  'actor-b': { initials: 'B', color: 'var(--color-actor-2)' },
  'actor-c': { initials: 'C', color: 'var(--color-actor-3)' },
};

window.playChatNext = function() {
  if (chatIndex >= chatMessages.length) return;
  const msg = chatMessages[chatIndex];
  const sender = msg.dataset.sender;

  // 用正确头像显示“输入中”
  const typing = document.getElementById('chat-typing');
  const avatar = document.getElementById('typing-avatar');
  avatar.textContent = actors[sender].initials;
  avatar.style.background = actors[sender].color;
  typing.style.display = 'flex';

  setTimeout(() => {
    typing.style.display = 'none';
    msg.style.display = 'flex';
    msg.style.animation = 'fadeSlideUp 0.3s var(--ease-out)';
    chatIndex++;
    updateChatProgress();
  }, 800);
};

window.playChatAll = function() {
  const interval = setInterval(() => {
    if (chatIndex >= chatMessages.length) { clearInterval(interval); return; }
    playChatNext();
  }, 1200);
};
```

**输入点 CSS：**
```css
.typing-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--color-text-muted);
  animation: typingBounce 1.2s infinite ease-in-out;
}
```
