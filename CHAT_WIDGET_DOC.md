# Vercel 版本聊天助手面板 - 代码说明文档

## 文件结构

聊天助手由以下三个文件组成，均位于 `vercel-app/public/` 目录下：

| 文件 | 作用 |
|------|------|
| `chat-widget.css` | 聊天面板的所有样式 |
| `chat-widget.js` | 聊天面板的所有交互逻辑 |
| `assets/bot.png` | AI助手头像图片 |
| `assets/user.png` | 用户头像图片 |

HTML页面通过以下两行引入：

```html
<link rel="stylesheet" href="/chat-widget.css">
<script src="/chat-widget.js"></script>
```

---

## chat-widget.css 完整代码

```css
/* Chat widget CSS - injected into original HTML pages */
.chat-toggle {
  position: fixed; right: 18px; bottom: 18px; z-index: 40;
  display: flex; align-items: center; gap: 8px;
  background: #000; color: #fff; border: 1px solid #fff;
  border-radius: 999px; padding: 8px 16px 8px 8px;
  font: 600 14px/1 var(--sans,Inter,Arial,sans-serif);
  cursor: pointer; box-shadow: 0 6px 20px rgba(0,0,0,.35);
}
.chat-toggle:hover { background: #c8102e; }
.chat-toggle i {
  width: 30px; height: 30px; border-radius: 50%;
  background: #c8102e; display: grid; place-items: center;
  font: normal 700 12px/1 Arial;
}
.chat-toggle:hover i { background: #000; }
@media (max-width:700px){
  .chat-toggle{right:14px;bottom:14px;width:52px;height:52px;padding:0;justify-content:center;font-size:0;gap:0}
  .chat-toggle i{width:46px;height:46px;font-size:15px}
}

.chat-panel {
  position: fixed; right: 24px; bottom: 90px; z-index: 9998;
  width: 380px; max-width: calc(100vw - 48px);
  height: 520px; max-height: calc(100vh - 120px);
  background: #fff; border-radius: 16px;
  box-shadow: 0 8px 32px rgba(0,0,0,0.2);
  display: none; flex-direction: column; overflow: hidden;
  font-family: 'Inter', Helvetica, Arial, sans-serif;
}
.chat-panel.open { display: flex; }

.chat-header {
  display: flex; align-items: center; gap: 10px;
  background: #000; color: #fff; padding: 12px 16px; flex-shrink: 0;
}
.chat-header img { width: 34px; height: 34px; border-radius: 50%; }
.chat-header b { font: 600 1rem/1.1 'Lora', Georgia, serif; }
.chat-header span { font: 400 .72rem/1.2 'Inter', sans-serif; color: #cfcac6; }
.chat-header .close-btn { margin-left: auto; background: none; border: none; color: #fff; font-size: 20px; cursor: pointer; padding: 4px 8px; }

.chat-body { flex: 1; overflow-y: auto; padding: 12px 16px 12px 32px; background: #14090e; }

.chat-msg { display: flex; gap: 10px; margin-bottom: 10px; align-items: flex-end; }
.chat-msg.user { flex-direction: row-reverse; }
.chat-msg .avatar { width: 30px; height: 30px; border-radius: 50%; overflow: hidden; flex-shrink: 0; background: #fff; }
.chat-msg .avatar img { width: 100%; height: 100%; object-fit: cover; }
.chat-msg .bubble {
  max-width: 75%; padding: 8px 12px;
  border-radius: 14px 14px 14px 4px;
  font: 400 .85rem/1.5 'Inter', sans-serif;
  background: #fff; color: #000;
  box-shadow: 0 1px 3px rgba(0,0,0,0.3);
}
.chat-msg.user .bubble { background: #c8102e; color: #fff; border-radius: 14px 14px 4px 14px; }
.chat-msg.user .bubble a { color: #fff; }
.chat-msg .bubble a { color: #c8102e; text-decoration: underline; }

.chat-input-area { flex-shrink: 0; padding: 10px 12px; background: #fff; border-top: 1px solid #e0e0e0; display: flex; gap: 8px; }
.chat-input-area textarea {
  flex: 1; border: 1px solid #1a1a1a; border-radius: 10px;
  padding: 8px 12px; font: 400 .85rem/1.4 'Inter', sans-serif;
  resize: none; height: 40px; max-height: 80px;
}
.chat-input-area button {
  background: #c8102e; color: #fff; border: none; border-radius: 50%;
  width: 36px; height: 36px; cursor: pointer; font-size: 16px; flex-shrink: 0;
}
.chat-input-area button:hover { background: #000; }
.chat-input-area button:disabled { opacity: 0.4; cursor: not-allowed; }
```

### 样式说明

| 选择器 | 说明 |
|--------|------|
| `.chat-toggle` | 浮动入口按钮，固定在右下角，黑色胶囊形+红色圆形图标 |
| `.chat-toggle i` | 红色圆形图标区域，内含SVG聊天气泡图标 |
| `.chat-panel` | 聊天面板容器，固定定位，默认隐藏(`display:none`)，添加`.open`类后显示 |
| `.chat-header` | 面板顶部标题栏，黑色背景，含bot头像、标题、关闭按钮 |
| `.chat-body` | 消息内容滚动区域，深色背景(`#14090e`)，左侧32px内边距为头像留空间 |
| `.chat-msg` | 单条消息行，flex布局，头像和气泡底部对齐 |
| `.chat-msg.user` | 用户消息行，`row-reverse`使头像在右、气泡在左 |
| `.chat-msg .avatar` | 30x30px圆形头像容器，白色背景 |
| `.chat-msg .bubble` | 消息气泡，最大宽度75%，白色背景 |
| `.chat-msg.user .bubble` | 用户消息气泡，红色背景(`#c8102e`)，白色文字 |
| `.chat-input-area` | 底部输入区域，白色背景，含textarea和发送按钮 |

---

## chat-widget.js 完整代码

```javascript
/* Chat widget JS - injected into original HTML pages */
(function() {
  var botAvatarUrl = '/assets/bot.png';
  var userAvatarUrl = '/assets/user.png';
  var chatOpen = false;
  var messages = [];
  var loading = false;

  function createWidget() {
    var toggle = document.createElement('button');
    toggle.className = 'chat-toggle';
    toggle.id = 'chatToggle';
    toggle.title = 'Ask the Guide';
    toggle.innerHTML = '<i><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2" stroke-linejoin="round"><path d="M4 5h16v11H9l-5 4z"/></svg></i>Ask the Guide';
    toggle.onclick = toggleChat;

    var panel = document.createElement('div');
    panel.className = 'chat-panel';
    panel.id = 'chatPanel';
    panel.innerHTML =
      '<div class="chat-header">' +
        '<img src="' + botAvatarUrl + '" alt="">' +
        '<div><b>RBO Cinema Guide</b><span>AI assistant</span></div>' +
        '<button class="close-btn" onclick="document.getElementById(\'chatPanel\').classList.remove(\'open\');document.getElementById(\'chatToggle\').innerHTML=\'<i><svg width=\\\'18\\\' height=\\\'18\\\' viewBox=\\\'0 0 24 24\\\' fill=\\\'none\\\' stroke=\\\'#fff\\\' stroke-width=\\\'2\\\' stroke-linejoin=\\\'round\\\'><path d=\\\'M4 5h16v11H9l-5 4z\\\'/></svg></i>Ask the Guide\'">×</button>' +
      '</div>' +
      '<div class="chat-body" id="chatBody">' +
        '<div class="chat-msg">' +
          '<div class="avatar"><img src="' + botAvatarUrl + '" alt=""></div>' +
          '<div class="bubble">Hi, I\'m the RBO Cinema Guide, an AI assistant that recommends productions showing in cinemas and finds screenings near you. I can\'t book tickets, but I\'ll link you to the cinema.<br><br>Try asking:<br>- Which production suits me?<br>- How long is it?<br>- Where can I watch it?</div>' +
        '</div>' +
      '</div>' +
      '<div class="chat-input-area">' +
        '<textarea id="chatInput" placeholder="Ask about a production or screening" rows="1"></textarea>' +
        '<button id="chatSend">➤</button>' +
      '</div>';

    document.body.appendChild(toggle);
    document.body.appendChild(panel);

    var input = document.getElementById('chatInput');
    var sendBtn = document.getElementById('chatSend');

    input.addEventListener('keydown', function(e) {
      if (e.key === 'Enter' && !e.shiftKey) {
        e.preventDefault();
        sendChat();
      }
    });
    sendBtn.addEventListener('click', sendChat);
  }

  function toggleChat() {
    var panel = document.getElementById('chatPanel');
    var toggle = document.getElementById('chatToggle');
    chatOpen = !chatOpen;
    if (chatOpen) {
      panel.classList.add('open');
      toggle.innerHTML = '<i><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2" stroke-linejoin="round"><path d="M4 5h16v11H9l-5 4z"/></svg></i>×';
    } else {
      panel.classList.remove('open');
      toggle.innerHTML = '<i><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2" stroke-linejoin="round"><path d="M4 5h16v11H9l-5 4z"/></svg></i>Ask the Guide';
    }
  }

  function escapeHtml(s) {
    return s.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
  }

  function scrollToBottom() {
    var body = document.getElementById('chatBody');
    if (body) body.scrollTop = body.scrollHeight;
  }

  function sendChat() {
    var input = document.getElementById('chatInput');
    var text = input.value.trim();
    if (!text || loading) return;

    input.value = '';
    messages.push({ role: 'user', content: text });

    var body = document.getElementById('chatBody');
    var userMsg = document.createElement('div');
    userMsg.className = 'chat-msg user';
    userMsg.innerHTML = '<div class="avatar"><img src="' + userAvatarUrl + '" alt=""></div><div class="bubble">' + escapeHtml(text) + '</div>';
    body.appendChild(userMsg);
    scrollToBottom();

    loading = true;
    var loadMsg = document.createElement('div');
    loadMsg.className = 'chat-msg';
    loadMsg.id = 'loadingMsg';
    loadMsg.innerHTML = '<div class="avatar"><img src="' + botAvatarUrl + '" alt=""></div><div class="bubble">Checking the guide…</div>';
    body.appendChild(loadMsg);
    scrollToBottom();

    fetch('/api/chat', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ messages: messages.map(function(m) { return { role: m.role, content: m.content }; }) })
    }).then(function(r) { return r.json(); }).then(function(data) {
      var lm = document.getElementById('loadingMsg');
      if (lm) lm.remove();
      var reply = data.reply || 'Sorry, I could not process your request.';
      messages.push({ role: 'assistant', content: reply });
      var botMsg = document.createElement('div');
      botMsg.className = 'chat-msg';
      botMsg.innerHTML = '<div class="avatar"><img src="' + botAvatarUrl + '" alt=""></div><div class="bubble">' + escapeHtml(reply).replace(/\n/g, '<br>') + '</div>';
      body.appendChild(botMsg);
      scrollToBottom();
    }).catch(function() {
      var lm = document.getElementById('loadingMsg');
      if (lm) lm.remove();
      var errMsg = document.createElement('div');
      errMsg.className = 'chat-msg';
      errMsg.innerHTML = '<div class="avatar"><img src="' + botAvatarUrl + '" alt=""></div><div class="bubble">Sorry, I could not connect. Please try again.</div>';
      body.appendChild(errMsg);
      scrollToBottom();
    }).finally(function() {
      loading = false;
    });
  }

  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', createWidget);
  } else {
    createWidget();
  }
})();
```

### JS逻辑说明

| 函数 | 说明 |
|------|------|
| `createWidget()` | 创建聊天按钮(`#chatToggle`)和聊天面板(`#chatPanel`)，注入DOM，绑定输入事件 |
| `toggleChat()` | 切换面板显示/隐藏，更新按钮图标和文字 |
| `escapeHtml(s)` | HTML转义，防止XSS |
| `scrollToBottom()` | 滚动消息区域到底部 |
| `sendChat()` | 发送用户消息：添加用户消息(含`user.png`头像)→显示加载提示→调用`/api/chat`→显示AI回复(含`bot.png`头像) |

### 消息DOM结构

**Bot消息（助手回复）：**
```html
<div class="chat-msg">
  <div class="avatar"><img src="/assets/bot.png" alt=""></div>
  <div class="bubble">回复内容</div>
</div>
```
头像在左，气泡在右（正常flex-row方向）。

**User消息（用户提问）：**
```html
<div class="chat-msg user">
  <div class="avatar"><img src="/assets/user.png" alt=""></div>
  <div class="bubble">提问内容</div>
</div>
```
头像在右，气泡在左（`flex-direction: row-reverse`）。

### API接口

聊天请求发送至 `/api/chat`，格式：

```json
{
  "messages": [
    {"role": "user", "content": "用户提问内容"},
    {"role": "assistant", "content": "AI回复内容"}
  ]
}
```

响应格式：

```json
{
  "reply": "AI回复内容"
}
```

---

## HTML页面集成方式

在 `nutcracker-cinema-desktop.html` 和 `nutcracker-cinema-mobile.html` 的 `<head>` 中引入CSS：

```html
<link rel="stylesheet" href="/chat-widget.css">
```

在 `</body>` 前引入JS：

```html
<script src="/chat-widget.js"></script>
```

JS会自动创建聊天按钮和面板，无需在HTML中手动添加任何聊天相关元素。