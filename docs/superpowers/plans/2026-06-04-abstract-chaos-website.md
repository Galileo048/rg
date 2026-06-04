# 抽象混沌博物馆 — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 构建一个充满恶搞交互和网络梗的单页brutalist风格个人网站

**Architecture:** 单HTML文件，所有CSS/JS内联。9个展区从上到下排列，每个展区是一个独立的抽象体验。使用CSS Grid布局，纯色撞击，零圆角。

**Tech Stack:** HTML5 + CSS3 + Vanilla JavaScript（零外部依赖）

---

## 文件结构

```
D:\pythonapp\hahah\
├── index.html                    # 唯一的文件，所有内容在这里
└── docs\superpowers\plans\
    └── 2026-06-04-abstract-chaos-website.md  # 本计划
```

---

## Task 1: HTML骨架 + Brutalist CSS基础

**Files:**
- Create: `D:\pythonapp\hahah\index.html`

- [ ] **Step 1: 创建HTML骨架和完整CSS**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>欢迎来到我的网站 // Museum of Chaos</title>
    <style>
        /* ===== RESET ===== */
        * { margin: 0; padding: 0; box-sizing: border-box; }

        /* ===== BRUTALIST DESIGN SYSTEM ===== */
        :root {
            --red: #FF0000;
            --blue: #0000FF;
            --yellow: #FFFF00;
            --black: #000000;
            --white: #FFFFFF;
            --border: 4px solid var(--black);
            --font: 'Courier New', Courier, monospace;
        }

        body {
            font-family: var(--font);
            background: var(--white);
            color: var(--black);
            line-height: 1.4;
            cursor: crosshair;
            overflow-x: hidden;
        }

        /* 零圆角、零过渡、零阴影 */
        * {
            border-radius: 0 !important;
            transition: none !important;
            box-shadow: none !important;
        }

        /* ===== SECTIONS ===== */
        .section {
            border-bottom: var(--border);
            padding: 60px 40px;
            position: relative;
        }

        .section-title {
            font-size: 14px;
            font-weight: 900;
            text-transform: uppercase;
            letter-spacing: 2px;
            margin-bottom: 24px;
            padding: 8px 16px;
            background: var(--yellow);
            display: inline-block;
            border: var(--border);
        }

        /* ===== NAVBAR ===== */
        .navbar {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            height: 60px;
            background: var(--black);
            color: var(--white);
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 20px;
            z-index: 1000;
            border-bottom: var(--border);
        }

        .nav-brand {
            font-size: 24px;
            font-weight: 900;
            color: var(--white);
            text-decoration: none;
            letter-spacing: -2px;
        }

        .nav-brand span { color: var(--red); }

        .nav-links {
            display: flex;
            gap: 0;
            list-style: none;
        }

        .nav-links a {
            padding: 20px 24px;
            color: var(--white);
            text-decoration: none;
            font-size: 14px;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 1px;
            border-left: 2px solid var(--white);
        }

        .nav-links a:hover { background: var(--red); }

        /* ===== HERO ===== */
        .hero {
            min-height: 100vh;
            padding-top: 60px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            border-bottom: var(--border);
            background: var(--black);
            color: var(--white);
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: 'CHAOS';
            position: absolute;
            font-size: 200px;
            font-weight: 900;
            color: var(--white);
            opacity: 0.03;
            letter-spacing: -10px;
            white-space: nowrap;
        }

        .hero-title {
            font-size: clamp(48px, 8vw, 96px);
            font-weight: 900;
            line-height: 0.9;
            letter-spacing: -4px;
            margin-bottom: 24px;
            position: relative;
            z-index: 1;
        }

        .hero-title .red { color: var(--red); }
        .hero-title .blue { color: var(--blue); }
        .hero-title .yellow {
            background: var(--yellow);
            color: var(--black);
            padding: 0 8px;
            display: inline;
        }

        .hero-subtitle {
            font-size: 18px;
            font-weight: 700;
            margin-bottom: 40px;
            position: relative;
            z-index: 1;
        }

        .hero-btn {
            padding: 20px 40px;
            font-size: 20px;
            font-weight: 900;
            font-family: var(--font);
            cursor: pointer;
            background: var(--red);
            color: var(--white);
            border: 4px solid var(--white);
            text-transform: uppercase;
            letter-spacing: 2px;
            position: relative;
            z-index: 1;
        }

        .hero-btn:hover {
            background: var(--yellow);
            color: var(--black);
            border-color: var(--yellow);
        }

        /* ===== QR CODE SECTION ===== */
        .qr-section {
            display: grid;
            grid-template-columns: 1fr 1fr;
            min-height: 80vh;
        }

        .qr-left {
            padding: 80px 60px;
            border-right: var(--border);
            display: flex;
            flex-direction: column;
            justify-content: center;
        }

        .qr-title {
            font-size: 48px;
            font-weight: 900;
            line-height: 1;
            margin-bottom: 24px;
            letter-spacing: -2px;
        }

        .qr-desc {
            font-size: 18px;
            line-height: 1.6;
            margin-bottom: 32px;
        }

        .qr-right {
            background: var(--yellow);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 60px 40px;
        }

        .qr-code {
            width: 250px;
            height: 250px;
            background: var(--white);
            border: 8px solid var(--black);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            position: relative;
        }

        .qr-code::after {
            content: '';
            position: absolute;
            top: 15px;
            left: 15px;
            right: -15px;
            bottom: -15px;
            border: 4px dashed var(--red);
        }

        .qr-pattern {
            width: 180px;
            height: 180px;
            background: repeating-conic-gradient(
                var(--black) 0% 25%, var(--white) 0% 50%
            ) 50% / 20px 20px;
            opacity: 0.8;
        }

        .qr-label {
            margin-top: 16px;
            font-size: 14px;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        .qr-result {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0,0,0,0.9);
            color: var(--white);
            z-index: 2000;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 40px;
        }

        .qr-result.show { display: flex; }

        .qr-result-text {
            font-size: 36px;
            font-weight: 900;
            margin-bottom: 24px;
            max-width: 600px;
        }

        .qr-result-sub {
            font-size: 18px;
            opacity: 0.7;
            margin-bottom: 40px;
        }

        .qr-close-btn {
            padding: 16px 32px;
            font-size: 16px;
            font-weight: 900;
            font-family: var(--font);
            cursor: pointer;
            background: var(--red);
            color: var(--white);
            border: 4px solid var(--white);
            text-transform: uppercase;
        }

        /* ===== MEME WALL ===== */
        .meme-wall {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
        }

        .meme-card {
            border-right: var(--border);
            border-bottom: var(--border);
            padding: 40px 30px;
            text-align: center;
            cursor: pointer;
            position: relative;
            overflow: hidden;
        }

        .meme-card:nth-child(3n) { border-right: none; }

        .meme-emoji {
            font-size: 80px;
            margin-bottom: 16px;
            display: block;
        }

        .meme-name {
            font-size: 20px;
            font-weight: 900;
            text-transform: uppercase;
            margin-bottom: 8px;
        }

        .meme-quote {
            font-size: 14px;
            color: #666;
            line-height: 1.5;
        }

        .meme-card:nth-child(odd) { background: var(--black); color: var(--white); }
        .meme-card:nth-child(odd) .meme-quote { color: #999; }

        .meme-card:hover {
            background: var(--red) !important;
            color: var(--white) !important;
        }

        .meme-card:hover .meme-quote { color: var(--white) !important; }

        .meme-hidden {
            display: none;
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: var(--red);
            color: var(--white);
            justify-content: center;
            align-items: center;
            font-size: 24px;
            font-weight: 900;
            padding: 20px;
            text-align: center;
        }

        .meme-card:hover .meme-hidden { display: flex; }

        /* ===== ERROR GALLERY ===== */
        .error-gallery {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
        }

        .error-card {
            border-right: var(--border);
            border-bottom: var(--border);
            padding: 60px 30px;
            text-align: center;
        }

        .error-card:nth-child(3n) { border-right: none; }

        .error-code {
            font-size: 72px;
            font-weight: 900;
            line-height: 1;
            margin-bottom: 16px;
        }

        .error-msg {
            font-size: 16px;
            margin-bottom: 24px;
            line-height: 1.5;
        }

        .error-btn {
            padding: 12px 24px;
            font-size: 14px;
            font-weight: 900;
            font-family: var(--font);
            cursor: pointer;
            background: var(--white);
            color: var(--black);
            border: var(--border);
            text-transform: uppercase;
        }

        .error-btn:hover { background: var(--yellow); }

        .error-card:nth-child(1) { background: var(--red); color: var(--white); }
        .error-card:nth-child(2) { background: var(--blue); color: var(--yellow); }
        .error-card:nth-child(3) { background: var(--yellow); color: var(--black); }

        /* ===== ABSTRACT FORM ===== */
        .form-section {
            display: grid;
            grid-template-columns: 1fr 1fr;
        }

        .form-left {
            padding: 80px 60px;
            border-right: var(--border);
        }

        .form-right {
            background: var(--black);
            color: var(--white);
            padding: 80px 60px;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }

        .form-group {
            margin-bottom: 24px;
        }

        .form-label {
            display: block;
            font-size: 12px;
            font-weight: 900;
            text-transform: uppercase;
            letter-spacing: 2px;
            margin-bottom: 8px;
        }

        .form-input {
            width: 100%;
            padding: 16px;
            font-size: 16px;
            font-family: var(--font);
            border: var(--border);
            background: var(--white);
            color: var(--black);
        }

        .form-input::placeholder { color: #999; }

        .form-submit {
            padding: 20px 40px;
            font-size: 16px;
            font-weight: 900;
            font-family: var(--font);
            cursor: pointer;
            background: var(--red);
            color: var(--white);
            border: 4px solid var(--red);
            text-transform: uppercase;
            letter-spacing: 2px;
            width: 100%;
        }

        .form-submit:hover { background: var(--black); border-color: var(--black); }

        .form-message {
            display: none;
            margin-top: 24px;
            padding: 16px;
            border: var(--border);
            font-weight: 700;
        }

        .form-message.show { display: block; }

        /* ===== FOOTER ===== */
        .footer {
            padding: 40px;
            background: var(--black);
            color: var(--white);
            text-align: center;
        }

        .footer-brand {
            font-size: 24px;
            font-weight: 900;
            letter-spacing: -1px;
            margin-bottom: 16px;
        }

        .footer-brand span { color: var(--red); }

        .footer-text {
            font-size: 12px;
            text-transform: uppercase;
            letter-spacing: 1px;
            opacity: 0.5;
            margin-bottom: 16px;
        }

        .footer-secret {
            font-size: 11px;
            opacity: 0.3;
            margin-top: 24px;
        }

        /* ===== ANIMATIONS ===== */
        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-5px) rotate(-2deg); }
            75% { transform: translateX(5px) rotate(2deg); }
        }

        @keyframes flicker {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.5; }
        }

        @keyframes spin {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }

        .shake { animation: shake 0.5s ease-in-out; }
        .flicker { animation: flicker 0.3s ease-in-out infinite; }

        /* ===== MOBILE ===== */
        @media (max-width: 768px) {
            .section { padding: 40px 20px; }
            .qr-section { grid-template-columns: 1fr; }
            .qr-left { border-right: none; border-bottom: var(--border); }
            .meme-wall { grid-template-columns: 1fr; }
            .meme-card { border-right: none !important; }
            .error-gallery { grid-template-columns: 1fr; }
            .error-card { border-right: none !important; }
            .form-section { grid-template-columns: 1fr; }
            .form-left { border-right: none; border-bottom: var(--border); }
            .nav-links { display: none; }
        }
    </style>
</head>
<body>
    <!-- Content will be added in subsequent tasks -->
    <noscript>
        <div style="padding: 40px; text-align: center; font-family: monospace;">
            <h1>⚠️ JavaScript 已禁用</h1>
            <p>这个网站需要JavaScript才能正常运行。请启用JavaScript后刷新页面。</p>
            <p>或者，你可以直接享受这个静态的、毫无乐趣的页面。</p>
        </div>
    </noscript>

    <script>
        // JavaScript will be added in subsequent tasks
    </script>
</body>
</html>
```

- [ ] **Step 2: 在浏览器中打开验证**

Run: 在浏览器中打开 `D:\pythonapp\hahah\index.html`
Expected: 看到一个空白页面，带有交叉光标，左上角无内容（navbar和section尚未添加）

- [ ] **Step 3: Commit**

```bash
cd D:/pythonapp/hahah
git init
git add index.html
git commit -m "feat: add HTML skeleton with brutalist CSS foundation"
```

---

## Task 2: Hero区 — 标题轰炸

**Files:**
- Modify: `D:\pythonapp\hahah\index.html` (body标签内)

- [ ] **Step 1: 在body标签内、noscript之后、script之前添加Hero区HTML**

```html
    <!-- NAVBAR -->
    <nav class="navbar">
        <a href="#" class="nav-brand">CHAOS<span>.</span></a>
        <ul class="nav-links">
            <li><a href="#hero">首页</a></li>
            <li><a href="#qr">捐款</a></li>
            <li><a href="#meme">梗图</a></li>
            <li><a href="#errors">错误</a></li>
        </ul>
    </nav>

    <!-- HERO -->
    <section class="hero" id="hero">
        <h1 class="hero-title">
            <span class="red">欢迎</span><br>
            <span class="blue">来到</span><br>
            <span class="yellow">我的网站</span>
        </h1>
        <p class="hero-subtitle" id="hero-subtitle">你来错地方了</p>
        <button class="hero-btn" id="hero-btn">进入混沌 →</button>
    </section>
```

- [ ] **Step 2: 在script标签内添加Hero区JavaScript**

```javascript
        // ===== HERO SECTION =====
        const heroSubtitles = [
            '你来错地方了',
            '请立即关闭',
            '你确定要继续吗？',
            '这里没有你想要的东西',
            '回头是岸',
            '你已经无法离开了',
            '继续滚动？你确定？',
            '前方高能预警'
        ];

        const heroSubtitle = document.getElementById('hero-subtitle');
        const heroBtn = document.getElementById('hero-btn');

        // 随机选择副标题
        heroSubtitle.textContent = heroSubtitles[Math.floor(Math.random() * heroSubtitles.length)];

        // 按钮点击效果 — 全屏闪烁
        heroBtn.addEventListener('click', function() {
            document.body.style.animation = 'flicker 0.1s ease-in-out 5';
            setTimeout(() => {
                document.body.style.animation = '';
                alert('你点击了按钮。但什么也不会发生。');
            }, 500);
        });
```

- [ ] **Step 3: 在浏览器中打开验证**

Run: 在浏览器中打开 `D:\pythonapp\hahah\index.html`
Expected: 看到黑底白字的Hero区，大标题"欢迎来到我的网站"，副标题随机显示一条，点击按钮后页面闪烁并弹出alert

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add Hero section with random subtitle and flicker effect"
```

---

## Task 3: 虚假充值二维码

**Files:**
- Modify: `D:\pythonapp\hahah\index.html` (body标签内)

- [ ] **Step 1: 在Hero section之后添加二维码区HTML**

```html
    <!-- QR CODE -->
    <section class="qr-section" id="qr">
        <div class="qr-left">
            <span class="section-title">捐款通道</span>
            <h2 class="qr-title">扫码支持<br>站长吃饭</h2>
            <p class="qr-desc">
                您的每一分钱都将用于购买服务器和咖啡。<br>
                当然，也可能是奶茶。或者薯片。
            </p>
            <p class="qr-desc" style="font-size: 14px; color: #666;">
                ⚠️ 警告：此二维码可能导致您的财产损失（理论上）
            </p>
        </div>
        <div class="qr-right">
            <div class="qr-code" id="qr-code">
                <div class="qr-pattern"></div>
            </div>
            <p class="qr-label">扫码付款 // SCAN TO PAY</p>
        </div>
    </section>

    <!-- QR RESULT OVERLAY -->
    <div class="qr-result" id="qr-result">
        <div class="qr-result-text" id="qr-result-text"></div>
        <div class="qr-result-sub" id="qr-result-sub"></div>
        <button class="qr-close-btn" id="qr-close-btn">关闭</button>
    </div>
```

- [ ] **Step 2: 在script标签内添加二维码JavaScript**

```javascript
        // ===== QR CODE SECTION =====
        const qrCode = document.getElementById('qr-code');
        const qrResult = document.getElementById('qr-result');
        const qrResultText = document.getElementById('qr-result-text');
        const qrResultSub = document.getElementById('qr-result-sub');
        const qrCloseBtn = document.getElementById('qr-close-btn');

        const qrOutcomes = [
            {
                text: '付款成功！¥0.01',
                sub: '操作失败：余额不足（你的余额是 ¥0.00）',
                delay: 1500
            },
            {
                text: '正在处理...',
                sub: '系统繁忙，请稍后再试（其实永远不会好）',
                delay: 3000
            },
            {
                text: '恭喜你成为第10000位扫码用户！',
                sub: '假的。你是第 ' + Math.floor(Math.random() * 100 + 1) + ' 位。',
                delay: 2000
            },
            {
                text: '⏳',
                sub: '正在连接银行...连接超时：银行说不认识你',
                delay: 5000
            },
            {
                text: '你真的扫了？？？',
                sub: '我是认真的。你真的扫了这个二维码。',
                delay: 0
            },
            {
                text: '正在验证身份...',
                sub: '验证失败：系统检测到你不是人类（恭喜）',
                delay: 4000
            }
        ];

        let lastOutcome = -1;

        qrCode.addEventListener('click', function() {
            // 随机选择结局，避免连续重复
            let outcome;
            do {
                outcome = Math.floor(Math.random() * qrOutcomes.length);
            } while (outcome === lastOutcome);
            lastOutcome = outcome;

            const o = qrOutcomes[outcome];

            // 第一阶段：显示初始文本
            qrResultText.textContent = o.text;
            qrResultSub.textContent = '';
            qrResult.classList.add('show');

            // 第二阶段：延迟后显示反转文本
            if (o.delay > 0) {
                setTimeout(() => {
                    qrResultText.textContent = '❌ ' + o.text;
                    qrResultSub.textContent = o.sub;
                }, o.delay);
            } else {
                qrResultSub.textContent = o.sub;
            }
        });

        qrCloseBtn.addEventListener('click', function() {
            qrResult.classList.remove('show');
            qrCode.querySelector('.qr-pattern').style.background =
                'repeating-conic-gradient(#999 0% 25%, #ccc 0% 50%) 50% / 20px 20px';
            qrCode.querySelector('.qr-pattern').style.opacity = '0.5';
        });
```

- [ ] **Step 3: 在浏览器中打开验证**

Run: 在浏览器中打开 `D:\pythonapp\hahah\index.html`
Expected: 滚动到二维码区，看到黄底的二维码卡片。点击二维码后全屏显示付款结果，几秒后反转。关闭后二维码变灰。

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add fake QR code payment with 6 random outcomes"
```

---

## Task 4: 网络梗墙

**Files:**
- Modify: `D:\pythonapp\hahah\index.html` (body标签内)

- [ ] **Step 1: 在二维码区之后添加梗墙HTML**

```html
    <!-- MEME WALL -->
    <section class="section">
        <span class="section-title">互联网文化遗产 // Internet Heritage</span>
        <div class="meme-wall">
            <!-- 科比 -->
            <div class="meme-card">
                <span class="meme-emoji">🏀</span>
                <div class="meme-name">科比·布莱恩特</div>
                <div class="meme-quote">"你见过凌晨四点的洛杉矶吗？"</div>
                <div class="meme-hidden">MAMBA OUT 🐍</div>
            </div>

            <!-- 张雪峰 -->
            <div class="meme-card">
                <span class="meme-emoji">📚</span>
                <div class="meme-name">张雪峰</div>
                <div class="meme-quote">"你如果不好好上学，你就只能上北大。"</div>
                <div class="meme-hidden">这句是我编的 🎓</div>
            </div>

            <!-- 孙笑川 -->
            <div class="meme-card">
                <span class="meme-emoji">🐕</span>
                <div class="meme-name">孙笑川</div>
                <div class="meme-quote">"带带弟弟，带带弟弟。"</div>
                <div class="meme-hidden">狗头保命 🐶</div>
            </div>

            <!-- 周杰伦 -->
            <div class="meme-card">
                <span class="meme-emoji">🎤</span>
                <div class="meme-name">周杰伦</div>
                <div class="meme-quote">"哎呦，不错哦。"</div>
                <div class="meme-hidden">但这个网站不不错 🎵</div>
            </div>

            <!-- 李云龙 -->
            <div class="meme-card">
                <span class="meme-emoji">⚔️</span>
                <div class="meme-name">李云龙</div>
                <div class="meme-quote">"二营长，你他娘的意大利炮呢？"</div>
                <div class="meme-hidden">开炮！💥</div>
            </div>

            <!-- 达芬奇 -->
            <div class="meme-card">
                <span class="meme-emoji">🎨</span>
                <div class="meme-name">达芬奇</div>
                <div class="meme-quote">"Simplicity is the ultimate sophistication."</div>
                <div class="meme-hidden">这个网站显然不懂这句话 🤷</div>
            </div>
        </div>
    </section>
```

- [ ] **Step 2: 在script标签内添加梗墙悬停效果**

```javascript
        // ===== MEME WALL =====
        const memeCards = document.querySelectorAll('.meme-card');
        memeCards.forEach(card => {
            card.addEventListener('mouseenter', function() {
                // 随机抖动效果
                this.style.animation = 'shake 0.5s ease-in-out';
                setTimeout(() => {
                    this.style.animation = '';
                }, 500);
            });
        });
```

- [ ] **Step 3: 在浏览器中打开验证**

Run: 在浏览器中打开 `D:\pythonapp\hahah\index.html`
Expected: 6个梗图卡片，黑白交替。鼠标悬停时显示红色覆盖层和隐藏文字，同时卡片抖动。

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add meme wall with Kobe, Zhang Xuefeng, Sun Xiaochuan and hover effects"
```

---

## Task 5: 错误页面画廊

**Files:**
- Modify: `D:\pythonapp\hahah\index.html` (body标签内)

- [ ] **Step 1: 在梗墙之后添加错误画廊HTML**

```html
    <!-- ERROR GALLERY -->
    <section class="section">
        <span class="section-title">错误博物馆 // Error Museum</span>
        <div class="error-gallery">
            <div class="error-card">
                <div class="error-code">404</div>
                <div class="error-msg">页面不存在<br>但你存在，这就够了</div>
                <button class="error-btn" onclick="alert('这是另一个错误页面')">返回首页</button>
            </div>
            <div class="error-card">
                <div class="error-code">500</div>
                <div class="error-msg">服务器内部错误<br>其实服务器也不想工作</div>
                <button class="error-btn" onclick="alert('服务器正在摸鱼')">重试</button>
            </div>
            <div class="error-card">
                <div class="error-code">彩蛋</div>
                <div class="error-msg">恭喜你找到了彩蛋！<br>这是你应得的 🎉</div>
                <button class="error-btn" onclick="this.textContent='你已经得到了'">领取奖励</button>
            </div>
        </div>
    </section>
```

- [ ] **Step 2: 在浏览器中打开验证**

Run: 在浏览器中打开 `D:\pythonapp\hahah\index.html`
Expected: 三个错误卡片，红蓝黄背景。前两个按钮弹alert，第三个按钮改变文字。

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add error page gallery with easter egg"
```

---

## Task 6: 抽象表单

**Files:**
- Modify: `D:\pythonapp\hahah\index.html` (body标签内)

- [ ] **Step 1: 在错误画廊之后添加表单HTML**

```html
    <!-- ABSTRACT FORM -->
    <section class="form-section" id="form">
        <div class="form-left">
            <span class="section-title">联系表单</span>
            <h2 style="font-size: 48px; font-weight: 900; line-height: 1; margin-bottom: 24px; letter-spacing: -2px;">
                给我发消息
            </h2>
            <p style="font-size: 16px; line-height: 1.6; margin-bottom: 24px;">
                填写下面的表单，我会在某个平行宇宙回复你。
            </p>
            <p style="font-size: 14px; color: #666;">
                ⚠️ 注意：所有验证都是荒诞的。不要认真。
            </p>
        </div>
        <div class="form-right">
            <form id="chaos-form">
                <div class="form-group">
                    <label class="form-label">你的人生意义</label>
                    <input type="text" class="form-input" placeholder="输入你的人生意义..." id="form-meaning">
                </div>
                <div class="form-group">
                    <label class="form-label">你的邮箱（必须是QQ邮箱）</label>
                    <input type="text" class="form-input" placeholder="example@qq.com" id="form-email">
                </div>
                <div class="form-group">
                    <label class="form-label">你想说什么</label>
                    <input type="text" class="form-input" placeholder="随便说点什么..." id="form-message">
                </div>
                <button type="submit" class="form-submit">发送消息 →</button>
            </form>
            <div class="form-message" id="form-msg"></div>
        </div>
    </section>
```

- [ ] **Step 2: 在script标签内添加表单JavaScript**

```javascript
        // ===== ABSTRACT FORM =====
        const chaosForm = document.getElementById('chaos-form');
        const formMsg = document.getElementById('form-msg');

        const validationErrors = [
            '错误：人生意义不存在',
            '错误：你的人生意义太短了，至少要写一篇论文',
            '错误：系统检测到你在思考人生，请先付思考费 ¥99.99',
            '错误：你的邮箱不是QQ邮箱（其实我们不接受任何邮箱）',
            '错误：你发送的内容包含违禁词：「的」「了」「是」',
            '错误：系统正在维护，请在公元3000年后重试',
            '错误：你发送的消息已被隔壁老王签收',
            '错误：消息已发送！（并没有）',
            '验证成功！你是人类吗？\n\n请选择：1+1=? \nA) 2 \nB) 11 \nC) 1 \nD) 鱼',
            '验证失败：你滑得太快了（虽然你根本没滑）'
        ];

        chaosForm.addEventListener('submit', function(e) {
            e.preventDefault();
            const error = validationErrors[Math.floor(Math.random() * validationErrors.length)];
            formMsg.textContent = error;
            formMsg.style.background = 'var(--yellow)';
            formMsg.style.color = 'var(--black)';
            formMsg.classList.add('show');

            // 3秒后隐藏
            setTimeout(() => {
                formMsg.classList.remove('show');
            }, 3000);
        });
```

- [ ] **Step 3: 在浏览器中打开验证**

Run: 在浏览器中打开 `D:\pythonapp\hahah\index.html`
Expected: 左右分栏的表单区。填写内容并提交后，随机显示一条荒诞的错误消息。

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add abstract form with absurd validation messages"
```

---

## Task 7: 滚动触发效果

**Files:**
- Modify: `D:\pythonapp\hahah\index.html` (script标签内)

- [ ] **Step 1: 在script标签末尾添加滚动效果**

```javascript
        // ===== SCROLL EFFECTS =====
        let lastScrollY = 0;
        let ticking = false;

        const scrollEffects = [
            // 效果0: 背景色随机切换
            function() {
                const colors = ['#FF0000', '#0000FF', '#FFFF00', '#000000'];
                document.body.style.backgroundColor =
                    colors[Math.floor(Math.random() * colors.length)];
                setTimeout(() => {
                    document.body.style.backgroundColor = '';
                }, 2000);
            },
            // 效果1: 所有h2元素随机偏移
            function() {
                const h2s = document.querySelectorAll('h2');
                h2s.forEach(h2 => {
                    const offset = Math.floor(Math.random() * 40 - 20);
                    h2.style.transform = `translateX(${offset}px)`;
                });
                setTimeout(() => {
                    document.querySelectorAll('h2').forEach(h2 => {
                        h2.style.transform = '';
                    });
                }, 1500);
            },
            // 效果2: 随机位置插入大emoji
            function() {
                const emojis = ['🎉', '💀', '🤡', '👻', '🔥', '💀', '🌈', '🦄'];
                const emoji = document.createElement('div');
                emoji.textContent = emojis[Math.floor(Math.random() * emojis.length)];
                emoji.style.cssText = `
                    position: fixed;
                    top: ${Math.random() * 80 + 10}%;
                    left: ${Math.random() * 80 + 10}%;
                    font-size: 80px;
                    z-index: 9999;
                    pointer-events: none;
                `;
                document.body.appendChild(emoji);
                setTimeout(() => emoji.remove(), 2000);
            },
            // 效果3: body filter invert
            function() {
                document.body.style.filter = 'invert(1)';
                setTimeout(() => {
                    document.body.style.filter = '';
                }, 1500);
            }
        ];

        let effectIndex = 0;

        function onScroll() {
            lastScrollY = window.scrollY;

            if (!ticking) {
                window.requestAnimationFrame(function() {
                    // 滚动超过500px后触发效果
                    if (lastScrollY > 500) {
                        effectIndex = (effectIndex + 1) % scrollEffects.length;
                        scrollEffects[effectIndex]();
                    }
                    ticking = false;
                });
                ticking = true;
            }
        }

        window.addEventListener('scroll', onScroll, { passive: true });
```

- [ ] **Step 2: 在浏览器中打开验证**

Run: 在浏览器中打开 `D:\pythonapp\hahah\index.html`
Expected: 向下滚动超过500px后，每滚动一段距离触发一个随机效果（颜色变化、元素偏移、emoji出现、颜色反转）。

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add scroll-triggered effects with requestAnimationFrame throttling"
```

---

## Task 8: 页脚 + 最终打磨

**Files:**
- Modify: `D:\pythonapp\hahah\index.html` (body标签内)

- [ ] **Step 1: 在抽象表单之后添加页脚HTML**

```html
    <!-- FOOTER -->
    <footer class="footer">
        <div class="footer-brand">CHAOS<span>.</span></div>
        <div class="footer-text">© 1998-2089 Museum of Chaos. ALL RIGHTS RESERVED. (大概)</div>
        <div class="footer-text">
            <a href="#hero" style="color: var(--white); text-decoration: none; border-bottom: 2px solid var(--red);">
                返回顶部（其实会往下滚）
            </a>
        </div>
        <div class="footer-secret">如果你看到了这里，说明你真的很闲。或者你是个很好的人。或者两者都是。</div>
    </footer>
```

- [ ] **Step 2: 在script标签内添加页脚恶搞**

```javascript
        // ===== FOOTER =====
        const backToTop = document.querySelector('.footer a[href="#hero"]');
        if (backToTop) {
            backToTop.addEventListener('click', function(e) {
                e.preventDefault();
                // 反向操作：向下滚动
                window.scrollBy(0, 500);
            });
        }
```

- [ ] **Step 3: 在浏览器中打开验证**

Run: 在浏览器中打开 `D:\pythonapp\hahah\index.html`
Expected: 页脚显示随机年份，"返回顶部"链接点击后向下滚动。最底部有小字。

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add footer with reversed back-to-top link and hidden message"
```

---

## Task 9: 移动端优化 + 最终测试

**Files:**
- Modify: `D:\pythonapp\hahah\index.html` (CSS部分)

- [ ] **Step 1: 添加移动端媒体查询**

在CSS的 `@media (max-width: 768px)` 块中，确认已包含以下样式（Task 1已添加，此处验证）：

```css
        @media (max-width: 768px) {
            .section { padding: 40px 20px; }
            .qr-section { grid-template-columns: 1fr; }
            .qr-left { border-right: none; border-bottom: var(--border); }
            .meme-wall { grid-template-columns: 1fr; }
            .meme-card { border-right: none !important; }
            .error-gallery { grid-template-columns: 1fr; }
            .error-card { border-right: none !important; }
            .form-section { grid-template-columns: 1fr; }
            .form-left { border-right: none; border-bottom: var(--border); }
            .nav-links { display: none; }
            .hero-title { font-size: 48px; letter-spacing: -2px; }
            .qr-title { font-size: 32px; }
            .qr-code { width: 200px; height: 200px; }
            .qr-pattern { width: 140px; height: 140px; }
        }
```

- [ ] **Step 2: 全流程测试**

在浏览器中打开 `D:\pythonapp\hahah\index.html`，手动测试以下流程：

1. ✅ 页面加载正常，brutalist风格
2. ✅ Hero区标题和随机副标题显示正确
3. ✅ 点击"进入混沌"按钮触发闪烁和alert
4. ✅ 二维码点击触发全屏弹窗，显示随机结局
5. ✅ 关闭弹窗后二维码变灰
6. ✅ 梗墙悬停显示隐藏文字和抖动效果
7. ✅ 错误画廊按钮功能正常
8. ✅ 表单提交显示随机荒诞错误
9. ✅ 滚动超过500px触发随机效果
10. ✅ 页脚"返回顶部"链接向下滚动
11. ✅ 移动端（768px以下）布局自适应

- [ ] **Step 3: Final Commit**

```bash
git add index.html
git commit -m "feat: complete Museum of Chaos - single HTML brutalist abstract website"
```

---

## 完成检查清单

- [ ] 所有9个展区内容完整
- [ ] 虚假二维码有6种随机结局
- [ ] 梗墙有6个人物/梗
- [ ] 滚动效果使用requestAnimationFrame节流
- [ ] 移动端768px断点适配
- [ ] noscript降级方案
- [ ] 所有CSS零圆角、零过渡
- [ ] 单HTML文件，零外部依赖
