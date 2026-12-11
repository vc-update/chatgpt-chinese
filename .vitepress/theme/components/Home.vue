<script setup>
const articles = [
  {
    title: "ChatGPT下载官方入口：Windows、Mac、iPhone和Android",
    desc: "核对官网、官方下载页和应用商店开发者，顺便了解网页版与中文版区别。",
    link: "/blog/chatgpt-cn/chatgpt-download-official-web-chinese-guide-2026.html"
  },
  {
    title: "ChatGPT 登录不上怎么办？官方排错指南",
    desc: "按打不开、Access Denied、验证码、一直转圈和登录方式错误逐项排查。",
    link: "/blog/chatgpt-cn/chatgpt-login-troubleshooting-guide-2026.html"
  },
  {
    title: "ChatGPT 国内用户使用指南（2026 完整版）",
    desc: "从官网入口、中文版选择到文件、图片、提示词、隐私和故障排查，建立完整使用流程。",
    link: "/blog/chatgpt-cn/chatgpt-domestic-use-complete-guide-2026-06.html"
  },
  {
    title: "ChatGPT5.5 与 gpt-image-2 指南",
    desc: "整理官网入口、国内使用路径、图像生成能力，以及 GPTCat 和 SnakeGPT 推荐。",
    link: "/blog/chatgpt-cn/chatgpt-official-entry-gpt55-gpt-image2-china-guide-2026-06.html"
  },
  {
    title: "ChatGPT-5.5 中文版使用指南",
    desc: "整理 GPT-5.5 官方信息、国内使用路径、中文版说法和安全核验。",
    link: "/blog/chatgpt-cn/chatgpt-5-5-chinese-guide-2026.html"
  },
  {
    title: "ChatGPT 三端安全选择指南",
    desc: "对比网页版、桌面端和手机 App，整理官方入口、下载核验与常见风险。",
    link: "/blog/chatgpt-cn/chatgpt-web-desktop-mobile-safe-download-guide-2026-06.html"
  },
  {
    title: "ChatGPT 官方入口安全核验清单",
    desc: "从域名、App、账号、付款、隐私和数据输入角度逐项检查。",
    link: "/blog/chatgpt-cn/chatgpt-official-third-party-safety-checklist-2026-06.html"
  },
  {
    title: "ChatGPT官网入口与国内使用指南",
    desc: "整理网页版、APP、打不开排查与第三方平台避坑清单。",
    link: "/blog/chatgpt-cn/chatgpt-official-entry-domestic-guide-2026-06.html"
  },
  {
    title: "ChatGPT 提示词技巧大全",
    desc: "用更清晰的任务、背景和格式要求，提升回答质量。",
    link: "/blog/chatgpt-cn/chatgpt-prompt-guide-2026.html"
  },
  {
    title: "ChatGPT 中文版免费版怎么用",
    desc: "说明免费体验、额度限制、长期使用成本和常见误区。",
    link: "/blog/chatgpt-cn/chatgpt-free-guide-2026.html"
  },
  {
    title: "ChatGPT 国内使用指南",
    desc: "从网络、账号、支付、安全和替代方案角度做新手梳理。",
    link: "/blog/chatgpt-cn/how-to-use-chatgpt-in-china-stable-guide-2026.html"
  }
];

// 首页展示为教程/博客站主题，避免把第三方服务包装成官方入口。
const features = [
  {
    title: "官方入口辨别",
    icon: "🔎",
    desc: [
      { icon: "🌐", text: "优先核对 chatgpt.com、openai.com 和官方应用商店来源" },
      { icon: "🧭", text: "区分 OpenAI 官方页面、ChatGPT 网页版和第三方中文平台" },
      { icon: "⚠️", text: "避免把“中文版”“镜像站”误认为 OpenAI 官方网站" }
    ],
    image: "https://images.unsplash.com/photo-1675557010061-315772f6efef?q=80&w=1000&auto=format&fit=crop"
  },
  {
    title: "网页版与 APP",
    icon: "💻",
    desc: [
      { icon: "🖥️", text: "网页版适合写作、代码、文件分析和跨设备使用" },
      { icon: "📱", text: "移动端适合语音、拍照上传和碎片化提问" },
      { icon: "✅", text: "下载 APP 时应核对开发者信息，避免仿冒安装包" }
    ],
    image: "https://images.unsplash.com/photo-1676299081847-824916de030a?q=80&w=1000&auto=format&fit=crop"
  },
  {
    title: "写作与办公",
    icon: "💼",
    desc: [
      { icon: "📝", text: "适合起草提纲、改写文案、整理会议纪要和生成初稿" },
      { icon: "📊", text: "处理表格、报告和 PPT 时，应保留人工复核流程" },
      { icon: "🧩", text: "把 AI 当作辅助工具，而不是最终事实来源" }
    ],
    image: "https://images.unsplash.com/photo-1664575198308-3959904fa430?q=80&w=1000&auto=format&fit=crop"
  },
  {
    title: "学习与研究",
    icon: "🎓",
    desc: [
      { icon: "📚", text: "可用于概念解释、学习计划、复习卡片和论文结构梳理" },
      { icon: "✏️", text: "学术写作应注明资料来源，避免直接代写或未经核验引用" },
      { icon: "🔍", text: "重要结论需要回到教材、论文和权威资料交叉验证" }
    ],
    image: "https://images.unsplash.com/photo-1678483789107-0029c61fdcca?q=80&w=1000&auto=format&fit=crop"
  },
  {
    title: "提示词方法",
    icon: "🛠️",
    desc: [
      { icon: "🎯", text: "先说明角色、任务、背景，再规定输出格式" },
      { icon: "🧱", text: "复杂任务拆成提纲、初稿、校对、优化几个步骤" },
      { icon: "🔁", text: "通过追问迭代，而不是期待一次生成最终答案" }
    ],
    image: "https://images.unsplash.com/photo-1620712943543-bcc4688e7485?q=80&w=1000&auto=format&fit=crop"
  },
  {
    title: "模型对比",
    icon: "⚙️",
    desc: [
      { icon: "📌", text: "不同模型在写作、代码、长文和多模态任务上各有侧重" },
      { icon: "📅", text: "模型名称、价格和能力会随官方更新变化" },
      { icon: "🧪", text: "本站更关注可复用场景和实测流程，而不是夸大单一模型" }
    ],
    image: "https://images.unsplash.com/photo-1679403766682-3b31efa571a8?q=80&w=1000&auto=format&fit=crop"
  },
  {
    title: "第三方平台避坑",
    icon: "🛡️",
    desc: [
      { icon: "📄", text: "使用前检查服务条款、隐私政策、价格规则和退款说明" },
      { icon: "🚫", text: "警惕共享账号、代充值、永久免费不限量等高风险宣传" },
      { icon: "🔐", text: "不要向不明网站提交官方账号密码或敏感数据" }
    ],
    image: "https://images.unsplash.com/photo-1620266757065-5814239881fd?q=80&w=1000&auto=format&fit=crop"
  },
  {
    title: "安全与隐私",
    icon: "⚠️",
    desc: [
      { icon: "🔒", text: "避免输入身份证、银行卡、密码、私钥和公司机密" },
      { icon: "❓", text: "AI 可能生成不准确内容，医疗、法律、金融等场景需专业核验" },
      { icon: "🧹", text: "定期管理历史记录、授权应用和浏览器插件" }
    ],
    image: "https://images.unsplash.com/photo-1633265486064-086b219458ec?q=80&w=1000&auto=format&fit=crop"
  },
  {
    title: "开发者资料",
    icon: "🔗",
    desc: [
      { icon: "💻", text: "整理 API 入门、文本生成、图像、语音和嵌入等开发主题" },
      { icon: "📘", text: "优先参考官方文档，再结合中文教程理解常见概念" },
      { icon: "🧰", text: "开发环境中不要暴露 API Key、Token 和生产数据库信息" }
    ],
    image: "https://images.unsplash.com/photo-1555066931-4365d14bab8c?q=80&w=1000&auto=format&fit=crop"
  }
];
</script>

<template>
  <div class="home-container">
    
    <div class="global-mesh-bg">
      <div class="mesh-blob blob-1"></div>
      <div class="mesh-blob blob-2"></div>
      <div class="mesh-blob blob-3"></div>
      <div class="mesh-overlay"></div> </div>

    <div class="content-wrapper">
      
      <div class="hero-card">
        <div class="hero-content">
          <h1 class="main-title">
            ChatGPT中文指南
            <div class="animated-text-wrapper">
              <div class="animated-text">
                <span>官网入口怎么辨别</span>
                <span>网页版与 APP 怎么选</span>
                <span>提示词怎么写更清楚</span>
                <span>AI 写作如何复核</span>
                <span>模型对比怎么看</span>
                <span>镜像站如何避坑</span>
                <span>隐私安全要注意什么</span>
                <span>开发者如何入门</span>
                <span>官网入口怎么辨别</span>
              </div>
            </div>
          </h1>
          <p class="sub-text">
            独立的 ChatGPT 中文教程与 AI 工具博客，整理官网入口辨别、网页版使用、提示词、模型对比和第三方平台避坑。<br>
            本站不是 OpenAI 官方网站，内容仅供学习和信息参考。
          </p>
          
          <div class="actions">
            <a href="/blog/" class="btn primary">按问题找教程 →</a>
            <a href="/disclaimer.html" class="btn secondary">查看免责声明</a>
          </div>
          <p class="disclaimer-note">
            第三方入口、镜像站或聚合平台均需用户自行核验服务条款、价格规则与数据安全；请勿在不明网站输入密码、私钥、身份证、银行卡或公司机密。
          </p>
        </div>
      </div>

      <section class="article-section" aria-labelledby="latest-guides">
        <div class="section-kicker">编辑选读</div>
        <h2 id="latest-guides">从真实问题开始阅读</h2>
        <div class="article-grid">
          <a
            v-for="item in articles"
            :key="item.link"
            class="article-card"
            :href="item.link"
          >
            <span>{{ item.title }}</span>
            <p>{{ item.desc }}</p>
          </a>
        </div>
      </section>

      <div class="section-header">
        <h2 class="section-title">
          <span class="gradient-text-blue">入口辨别</span>
          <span class="separator">|</span>
          <span class="gradient-text-purple">使用教程</span>
          <span class="separator">|</span>
          <span class="gradient-text-pink">安全避坑</span>
        </h2>
        <p class="section-sub">
          围绕中文用户最常见的 ChatGPT 使用问题，提供可核验、可执行、不过度承诺的内容整理。
        </p>
      </div>

      <div class="features-grid">
        <div 
          v-for="(item, index) in features" 
          :key="index"
          class="feature-card" 
          :class="{ reverse: index % 2 !== 0 }"
        >
          <div class="text-content">
            <div class="card-header">
              <span class="title-icon">{{ item.icon }}</span>
              <h3>{{ item.title }}</h3>
            </div>
            <ul>
              <li v-for="(line, i) in item.desc" :key="i">
                <span class="li-icon">{{ line.icon }}</span>
                <span>{{ line.text }}</span>
              </li>
            </ul>
          </div>
          <div class="image-content">
            <img :src="item.image" :alt="item.title" loading="lazy">
          </div>
        </div>
      </div>

    </div>
  </div>
</template>

<style scoped>
/* --- 布局容器 --- */
.home-container {
  position: relative;
  width: 100%;
  min-height: 100vh;
  /* 强制溢出隐藏，防止背景光斑撑开滚动条 */
  overflow-x: hidden; 
}

.content-wrapper {
  position: relative;
  z-index: 10; /* 确保内容在背景之上 */
  max-width: 1152px;
  margin: 0 auto;
  padding: 60px 24px 100px;
}

/* --- 1. 全局流光背景 (Mesh Gradient) --- */
.global-mesh-bg {
  position: absolute;
  top: 0; left: 0; right: 0; 
  height: 100%; /* 背景延伸到底部 */
  z-index: 0;
  background-color: #f8fafc; /* 浅灰底色 */
  overflow: hidden;
  pointer-events: none;
}
/* 暗黑模式适配 */
:root.dark .global-mesh-bg {
  background-color: #0f172a;
}

.mesh-blob {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  opacity: 0.6;
  animation: blob-float 10s infinite alternate cubic-bezier(0.4, 0, 0.2, 1);
}

/* 左上角青色光斑 */
.blob-1 {
  width: 600px; height: 600px;
  background: #a7f3d0; /* 青色 */
  top: -200px; left: -200px;
}
:root.dark .blob-1 { background: #059669; opacity: 0.3; }

/* 右上角粉紫色光斑 */
.blob-2 {
  width: 500px; height: 500px;
  background: #fbcfe8; /* 粉色 */
  top: -100px; right: -100px;
  animation-delay: -5s;
}
:root.dark .blob-2 { background: #db2777; opacity: 0.2; }

/* 中间下方的蓝色光斑 */
.blob-3 {
  width: 600px; height: 600px;
  background: #bfdbfe; /* 浅蓝 */
  top: 40%; left: 50%;
  transform: translateX(-50%);
  opacity: 0.4;
}
:root.dark .blob-3 { background: #2563eb; opacity: 0.2; }

/* 磨砂层，让颜色融合更自然 */
.mesh-overlay {
  position: absolute;
  inset: 0;
  backdrop-filter: blur(60px); /* 关键：强力模糊让光斑变成渐变 */
}

@keyframes blob-float {
  0% { transform: translate(0, 0) scale(1); }
  100% { transform: translate(20px, -20px) scale(1.1); }
}


/* --- 2. Hero 悬浮白卡片 --- */
.hero-card {
  position: relative;
  background: rgba(255, 255, 255, 0.9); /* 轻微透明的白色 */
  border-radius: 32px;
  padding: 80px 40px;
  text-align: center;
  box-shadow: 0 20px 60px -12px rgba(0, 0, 0, 0.1);
  border: 1px solid rgba(255,255,255, 0.8);
  margin-bottom: 80px; /* 与下方拉开距离 */
  backdrop-filter: blur(10px);
}
:root.dark .hero-card {
  background: rgba(30, 41, 59, 0.8);
  border-color: rgba(255,255,255,0.1);
}

.main-title {
  font-size: 52px;
  font-weight: 800;
  line-height: 1.1;
  margin-bottom: 30px;
  color: #1e293b;
  letter-spacing: 0;
}
:root.dark .main-title { color: #f1f5f9; }

/* 动画文字修正 */
.animated-text-wrapper { height: 70px; overflow: hidden; display: block; margin-top: 10px; }
.animated-text span { 
  display: block; height: 70px; line-height: 70px; 
  font-size: 52px; 
  /* 渐变色文字 */
  background: -webkit-linear-gradient(120deg, #10b981, #3b82f6);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}
/* 9个词的轮播动画 */
.animated-text { animation: scrollText 18s infinite cubic-bezier(0.68, -0.55, 0.27, 1.55); }
@keyframes scrollText { 0%, 10% { transform: translateY(0); } 11%, 21% { transform: translateY(-70px); } 22%, 32% { transform: translateY(-140px); } 33%, 43% { transform: translateY(-210px); } 44%, 54% { transform: translateY(-280px); } 55%, 65% { transform: translateY(-350px); } 66%, 76% { transform: translateY(-420px); } 77%, 87% { transform: translateY(-490px); } 88%, 98% { transform: translateY(-560px); } 100% { transform: translateY(0); } }

.sub-text { font-size: 20px; color: #64748b; margin-bottom: 32px; line-height: 1.6; }
:root.dark .sub-text { color: #94a3b8; }

.actions { display: flex; gap: 20px; justify-content: center; }
.btn { padding: 14px 28px; border-radius: 10px; font-weight: 600; text-decoration: none !important; transition: transform 0.2s, box-shadow 0.2s; font-size: 16px; }
/* 左边青色按钮 */
.btn.primary { 
  background: linear-gradient(135deg, #10b981, #059669); 
  color: white; 
  box-shadow: 0 10px 20px -5px rgba(16, 185, 129, 0.4);
}
/* 右边粉色按钮 (呼应背景) */
.btn.secondary { 
  background: linear-gradient(135deg, #fce7f3, #fbcfe8); 
  color: #db2777; 
  border: 1px solid rgba(255,255,255,0.5);
}
:root.dark .btn.secondary { background: #334155; color: white; border-color: #475569; }

.btn:hover { transform: translateY(-3px); box-shadow: 0 15px 30px -5px rgba(0,0,0,0.1); }

.disclaimer-note {
  max-width: 760px;
  margin: 22px auto 0;
  padding: 14px 18px;
  border-radius: 12px;
  background: rgba(15, 23, 42, 0.04);
  color: #475569;
  font-size: 14px;
  line-height: 1.7;
}
:root.dark .disclaimer-note { background: rgba(255,255,255,0.06); color: #cbd5e1; }

.article-section {
  margin: 0 0 72px;
}
.section-kicker {
  color: #059669;
  font-size: 14px;
  font-weight: 700;
  margin-bottom: 10px;
  text-align: center;
}
.article-section h2 {
  color: #1e293b;
  font-size: 32px;
  margin: 0 0 26px;
  text-align: center;
  border: none;
}
:root.dark .article-section h2 { color: #f1f5f9; }
.article-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
  gap: 18px;
}
.article-card {
  display: block;
  min-height: 160px;
  padding: 22px;
  border: 1px solid rgba(148, 163, 184, 0.28);
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.78);
  text-decoration: none !important;
  transition: transform 0.2s, box-shadow 0.2s, border-color 0.2s;
}
.article-card span {
  display: block;
  color: #0f172a;
  font-size: 17px;
  font-weight: 700;
  line-height: 1.45;
}
.article-card p {
  color: #64748b;
  font-size: 14px;
  line-height: 1.65;
  margin: 12px 0 0;
}
.article-card:hover {
  border-color: rgba(16, 185, 129, 0.45);
  box-shadow: 0 18px 35px -22px rgba(15, 23, 42, 0.45);
  transform: translateY(-3px);
}
:root.dark .article-card { background: rgba(30, 41, 59, 0.68); border-color: rgba(255,255,255,0.08); }
:root.dark .article-card span { color: #f8fafc; }
:root.dark .article-card p { color: #cbd5e1; }


/* --- 3. 中间标题栏 --- */
.section-header { text-align: center; margin-bottom: 60px; position: relative; }
.section-title { font-size: 36px; font-weight: 800; margin-bottom: 16px; border: none; }

/* 标题渐变色 */
.gradient-text-blue { background: linear-gradient(to right, #3b82f6, #06b6d4); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
.gradient-text-purple { background: linear-gradient(to right, #8b5cf6, #d946ef); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
.gradient-text-pink { background: linear-gradient(to right, #ec4899, #f43f5e); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }

.separator { margin: 0 15px; color: #cbd5e1; font-weight: 300; }
.section-sub { font-size: 18px; color: #64748b; max-width: 700px; margin: 0 auto; }


/* --- 4. 功能卡片网格 --- */
.features-grid { display: flex; flex-direction: column; gap: 40px; }

.feature-card {
  display: flex; align-items: center; gap: 50px;
  background: rgba(255, 255, 255, 0.8); /* 略透明 */
  padding: 40px; 
  border-radius: 24px;
  /* 玻璃拟态边框 */
  border: 1px solid rgba(255, 255, 255, 0.6);
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05), 0 2px 4px -1px rgba(0, 0, 0, 0.03);
  transition: all 0.3s ease;
}
:root.dark .feature-card { background: rgba(30, 41, 59, 0.6); border-color: rgba(255,255,255,0.05); }

.feature-card:hover { 
  transform: translateY(-5px) scale(1.01); 
  background: white;
  box-shadow: 0 20px 40px -5px rgba(0, 0, 0, 0.1); 
}
:root.dark .feature-card:hover { background: #1e293b; }

.feature-card.reverse { flex-direction: row-reverse; }

/* 文本和图片样式 */
.text-content { flex: 1; }
.card-header { display: flex; align-items: center; gap: 16px; margin-bottom: 24px; }
.title-icon { font-size: 36px; background: #f1f5f9; width: 64px; height: 64px; display: flex; align-items: center; justify-content: center; border-radius: 16px; }
:root.dark .title-icon { background: #334155; }
.text-content h3 { font-size: 26px; font-weight: 700; margin: 0; border: none; color: #1e293b; }
:root.dark .text-content h3 { color: #f1f5f9; }

.text-content li { display: flex; align-items: center; gap: 12px; margin-bottom: 12px; font-size: 16px; color: #475569; }
:root.dark .text-content li { color: #cbd5e1; }
/* --- 图片容器修正 --- */
.image-content {
  flex: 1;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
  
  /* 【核心修正 1】强制设定宽高比例 (4:3 是最通用的卡片比例) */
  aspect-ratio: 4 / 3;
  /* 或者是 height: 300px; 如果你想定死高度 */
  
  /* 消除图片底部的微小空隙 */
  display: flex; 
}

.image-content img {
  width: 100%;
  
  /* 【核心修正 2】强制填满容器高度 */
  height: 100%;
  
  /* 【核心修正 3】智能裁剪：保证图片铺满且不变形 (类似手机壁纸模式) */
  object-fit: cover; 
  object-position: center; /* 居中裁剪 */
  
  display: block;
  transition: transform 0.6s;
}

/* 鼠标悬停时的放大效果保持不变 */
.feature-card:hover .image-content img {
  transform: scale(1.05);
}


/* --- 移动端适配 --- */
@media (max-width: 768px) {
  .hero-card { padding: 40px 24px; border-radius: 24px; }
  .main-title { font-size: 32px; line-height: 1.18; margin-bottom: 22px; }
  .animated-text { animation: none; transform: none !important; }
  .animated-text-wrapper { height: auto; margin-top: 14px; overflow: visible; }
  .animated-text span { display: none; font-size: 26px; height: auto; line-height: 1.25; }
  .animated-text span:first-child { display: block; }
  .sub-text { font-size: 17px; line-height: 1.75; }
  
  .feature-card, .feature-card.reverse { flex-direction: column; gap: 24px; padding: 24px; }
  .title-icon { width: 48px; height: 48px; font-size: 24px; }
  .image-content { width: 100%; }
  .actions { flex-direction: column; align-items: stretch; }
  .article-grid { grid-template-columns: 1fr; }
  .article-section h2 { font-size: 26px; }
}
</style>
