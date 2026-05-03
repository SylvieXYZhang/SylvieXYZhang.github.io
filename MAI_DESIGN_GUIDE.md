# MAI 风格个人主页设计指南

> **设计理念**：温暖、优雅、专业的AI产品经理个人品牌展示  
> **风格定位**：现代东方美学 × 专业科技感 × 温暖人文关怀  
> **适用场景**：个人作品集、专业简历网站、产品经理展示页

---

## 📐 设计系统概览

### 核心设计原则
1. **温暖而不失专业**：使用暖色调营造亲和力，同时保持专业感
2. **优雅而不繁琐**：简洁的布局，精致的细节
3. **中西融合**：中文使用衬线字体（宋体），英文使用衬线字体（Times New Roman）
4. **沉浸式体验**：全屏滚动设计，每次只展示一个核心内容模块

---

## 🎨 配色方案（Color Palette）

### 主色调：温暖奶油色系

```css
:root {
  /* 背景色 */
  --color-cream: #faf8f3;           /* 主背景 - 温暖奶油白 */
  --color-cream-dark: #f5f0e6;      /* 卡片/区域背景 - 深奶油色 */
  --color-warm-white: #fffdf9;      /* 高光/强调背景 */
  
  /* 强调色 - 金色系 */
  --color-gold: #c9a962;            /* 主强调色 - 温暖金色 */
  --color-gold-dark: #a08339;       /* 深金色（悬停、激活状态）*/
  
  /* 文字色 - 深灰/炭灰色系 */
  --color-charcoal: #2d2d2d;        /* 主文字 - 深炭灰 */
  --color-charcoal-light: #4a4a4a;  /* 副标题文字 */
  --color-gray: #7a7a7a;            /* 辅助文字/说明文字 */
}
```

### 配色使用规则

| 元素 | 颜色变量 | Hex Code | 使用场景 |
|------|----------|----------|----------|
| 页面背景 | `--color-cream` | #faf8f3 | 全局背景色 |
| 卡片/模块背景 | `--color-cream-dark` | #f5f0e6 | 教育、联系等区块背景 |
| 主标题 | `--color-charcoal` | #2d2d2d | H1、H2标题 |
| 正文 | `--color-charcoal-light` | #4a4a4a | 段落文字、描述 |
| 辅助文字 | `--color-gray` | #7a7a7a | 标签、说明、时间 |
| 强调/链接 | `--color-gold` | #c9a962 | 按钮、图标、链接 |
| 悬停状态 | `--color-gold-dark` | #a08339 | 交互反馈 |

### 渐变效果（装饰性）

```css
/* 页面背景装饰性光晕 */
.glow-1 {
  background: #c9a962;
  opacity: 0.2;
  filter: blur(72px);
}

.glow-2 {
  background: #d4b896;
  opacity: 0.15;
  filter: blur(96px);
}
```

---

## 🔤 字体系统（Typography）

### 字体家族

```css
/* 中文主字体 */
font-family: 'Noto Serif SC', serif;

/* 英文主字体 */
font-family: 'Times New Roman', Georgia, serif;

/* 等宽字体（代码、数字） */
font-family: 'JetBrains Mono', 'Courier New', monospace;
```

### Google Fonts 引入

```html
<!-- 在 index.html 中引入 -->
<link href="https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@300;400;500;600;700&display=swap" rel="stylesheet" />
```

### 字体层级（Font Scale）

| 元素 | Tailwind Class | 移动端 | 桌面端 | 字重 | 应用场景 |
|------|---------------|--------|--------|------|----------|
| H1 超大标题 | `text-3xl md:text-5xl lg:text-6xl` | 30px | 48px / 60px | Bold | 主页姓名 |
| H2 大标题 | `text-2xl md:text-3xl lg:text-4xl` | 24px | 30px / 36px | Bold | 模块标题 |
| H3 中标题 | `text-xl md:text-2xl` | 20px | 24px | Semibold | 子项目标题 |
| 正文（大） | `text-base md:text-xl lg:text-2xl` | 16px | 20px / 24px | Regular | 重要描述 |
| 正文（标准） | `text-base` | 16px | 16px | Regular | 段落文字 |
| 正文（小） | `text-sm md:text-base` | 14px | 16px | Regular | 辅助说明 |
| 标签/说明 | `text-xs md:text-sm` | 12px | 14px | Medium | 标签、时间 |

### 字体样式规则

```css
/* 标题行高 */
h1, h2, h3 {
  line-height: 1.2;
}

/* 正文行高 */
p, li {
  line-height: 1.6;
  letter-spacing: 0.01em; /* 轻微字距增加可读性 */
}

/* 英文字体类 */
.font-en {
  font-family: 'Times New Roman', Georgia, serif;
}
```

---

## 📏 布局系统（Layout）

### 两种布局模式

#### 1. 全屏滚动版（默认 `/`）

**特点**：
- 每个模块占据100vh（全屏高度）
- CSS Scroll Snap 实现平滑滚动
- 顶部进度条显示当前位置（1/6, 2/6...）
- 侧边导航快速跳转

**技术实现**：
```css
.scroll-container {
  height: 100vh;
  overflow-y: scroll;
  scroll-snap-type: y mandatory;
  scroll-behavior: smooth;
}

.scroll-section {
  height: 100vh;
  scroll-snap-align: start;
  scroll-snap-stop: always;
}
```

**模块顺序**：
1. Hero（首页）- 个人信息、头像、学校、公司
2. About（核心能力）- 核心竞争力展示
3. Projects（项目经历）- 项目卡片列表
4. Value（价值主张）- 独特价值展示
5. Education（教育背景）- 学历信息
6. Contact（联系方式）- 联系方式

#### 2. 桌面传统版（`/desktop`）

**特点**：
- 传统连续滚动
- 固定顶部导航栏
- 适合大屏幕浏览
- 左右布局（Hero区域）

### 容器宽度

```css
/* 全屏滚动版 */
max-width: 1280px (max-w-5xl)
padding: 24px (px-6) 移动端
padding: 24px (px-6) 桌面端

/* 桌面版 */
max-width: 1536px (max-w-7xl)
padding: 32px (px-8)
```

### 间距系统（Spacing）

```css
/* 模块间距 */
section margin-bottom: 64px (mb-16)

/* 卡片内边距 */
padding: 20px md:32px (p-5 md:p-8)

/* 元素间距 */
gap: 12px md:24px (gap-3 md:gap-6)
```

---

## 🎭 组件设计（Components）

### 1. 导航栏（Navigation）

#### 顶部进度条（TopBar）
```jsx
<div className="fixed top-0 left-0 right-0 z-50 glass">
  <div className="flex justify-between items-center px-6 py-3">
    <span>首页</span>
    <span>1/6</span>
    <button>EN / 中文</button>
  </div>
</div>
```

**样式特点**：
- 毛玻璃效果（backdrop-filter: blur）
- 金色下边框
- 字体大小：12px / 14px
- 高度：52px

#### 侧边导航（Side Navigation）
```jsx
<nav className="fixed right-6 top-1/2 -translate-y-1/2">
  {sections.map(section => (
    <button className={currentSection === section.id ? 'active' : ''}>
      {section.label}
    </button>
  ))}
</nav>
```

**交互状态**：
- 默认：灰色圆点
- 激活：金色圆点 + 文字标签显示
- 悬停：文字标签淡入

### 2. 卡片（Cards）

#### 玻璃态卡片
```css
.glass {
  background: rgba(255, 255, 255, 0.6);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(201, 169, 98, 0.2);
  border-radius: 16px;
}
```

#### 项目卡片
```jsx
<div className="glass rounded-2xl p-6 hover-lift transition-all duration-300">
  <img className="rounded-xl mb-4" />
  <h3 className="text-xl font-bold mb-2">{title}</h3>
  <p className="text-gray mb-4">{description}</p>
  <button className="btn-primary">查看详情</button>
</div>
```

**悬停效果**：
```css
.hover-lift:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 24px rgba(201, 169, 98, 0.15);
}
```

### 3. 按钮（Buttons）

#### 主要按钮
```jsx
<button className="px-5 py-2.5 rounded-full bg-[#c9a962] text-white hover:bg-[#a08339] transition-colors">
  联系我
</button>
```

#### 次要按钮
```jsx
<button className="px-5 py-2.5 rounded-full border-2 border-[#c9a962] text-[#a08339] hover:bg-[#c9a962] hover:text-white transition-all">
  查看详情
</button>
```

### 4. 标签（Tags）

```jsx
/* 技能标签 */
<span className="px-3 py-1 rounded-lg text-xs bg-[rgba(201,169,98,0.1)] text-[#4a4a4a]">
  Python
</span>

/* 荣誉标签 */
<span className="px-3 py-1 rounded-full text-sm bg-[rgba(184,134,11,0.15)] text-[#b8860b]">
  🏆 国家奖学金
</span>
```

### 5. 头像（Avatar）

```jsx
<div className="w-32 h-32 rounded-full p-1 border-2 border-[#c9a962]">
  <img className="w-full h-full rounded-full object-cover" />
</div>
```

### 6. 学校Logo显示

```jsx
<div className="flex items-center gap-4">
  {education.map(edu => (
    <div className="flex items-center gap-2">
      <img src={edu.logo} className="w-10 h-10 object-contain" />
      <span className="text-sm text-[#4a4a4a]">{edu.school}</span>
    </div>
  ))}
</div>
```

---

## ✨ 动画与交互（Animations）

### 页面加载动画

```css
/* 淡入动画 */
@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

.fade-in {
  animation: fadeIn 0.6s ease-out;
}

/* 上滑动画 */
@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.slide-up {
  animation: slideUp 0.6s ease-out;
}

/* 错开动画 */
.stagger-1 { animation-delay: 0.1s; }
.stagger-2 { animation-delay: 0.2s; }
.stagger-3 { animation-delay: 0.3s; }
.stagger-4 { animation-delay: 0.4s; }
.stagger-5 { animation-delay: 0.5s; }
```

### 交互反馈

```css
/* 悬停上浮 */
.hover-lift {
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.hover-lift:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 24px rgba(201, 169, 98, 0.15);
}

/* 按钮缩放 */
.hover-scale:hover {
  transform: scale(1.05);
}

/* 图标旋转 */
.icon-rotate:hover {
  transform: rotate(15deg);
}
```

### 背景装饰动画

```css
/* 光晕脉动 */
@keyframes pulse {
  0%, 100% { opacity: 0.2; }
  50% { opacity: 0.3; }
}

.animate-pulse {
  animation: pulse 3s ease-in-out infinite;
}

/* 错开脉动 */
.animate-pulse[style*="animation-delay: 1s"] {
  animation-delay: 1s;
}
```

---

## 🎯 关键模块设计

### Hero Section（首页）

**布局**：
- 垂直居中
- 内容居中对齐
- 背景装饰性光晕

**内容层级**：
1. 头像（顶部）
2. 姓名（超大标题）
3. 职位标签
4. 个人简介（Tagline）
5. 学校Logo + 名称
6. 过往公司列表
7. 联系方式图标
8. 向下滚动提示

**关键样式**：
```css
background: #faf8f3;
min-height: calc(100vh - 52px); /* 减去顶部栏高度 */
display: flex;
align-items: center;
justify-content: center;
```

### Core Competencies（核心能力）

**布局**：
- 3列网格布局（桌面）
- 单列布局（移动端）

**卡片结构**：
- 图标（顶部）
- 标题
- 副标题（斜体）
- 描述段落
- 引用块（可选）
- 指标数据（可选）

### Project Gallery（项目经历）

**布局**：
- 2列网格布局（桌面）
- 单列布局（移动端）

**卡片设计**：
- 封面图（16:9比例）
- 项目标题
- 公司/角色/时间
- 简介
- 标签列表
- "查看详情"按钮

### Education Section（教育背景）

**卡片布局**：
```
[校徽图标] [学校信息]
           - 学校名称 + 学位标签
           - 专业 | 时间 | GPA | 排名
           - 荣誉标签（可选）
           - 课程标签列表
```

---

## 📱 响应式设计（Responsive Design）

### 断点系统

```css
/* Tailwind 默认断点 */
sm: 640px   /* 小型设备 */
md: 768px   /* 平板 */
lg: 1024px  /* 桌面 */
xl: 1280px  /* 大桌面 */
```

### 移动端适配规则

1. **文字大小**：减小1-2个档次
2. **间距**：减少50%左右
3. **网格布局**：改为单列
4. **导航**：侧边导航隐藏，只保留顶部进度条
5. **头像**：从40/48px缩小到24/32px

### 关键响应式类

```jsx
// 头像
className="w-24 md:w-32 lg:w-40"

// 标题
className="text-3xl md:text-5xl lg:text-6xl"

// 间距
className="px-4 md:px-6 py-5 md:py-8"

// 网格
className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4 md:gap-6"
```

---

## 🔧 技术实现细节

### 滚动吸附（Scroll Snap）

```css
/* 容器 */
.scroll-container {
  height: 100vh;
  overflow-y: scroll;
  scroll-snap-type: y mandatory;
  scroll-behavior: smooth;
}

/* 子模块 */
.scroll-section {
  height: 100vh;
  min-height: 100vh;
  scroll-snap-align: start;
  scroll-snap-stop: always;
}
```

### 毛玻璃效果（Glassmorphism）

```css
.glass {
  background: rgba(255, 255, 255, 0.6);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  border: 1px solid rgba(201, 169, 98, 0.2);
}
```

### 自定义滚动条

```css
::-webkit-scrollbar {
  width: 6px;
  height: 6px;
}

::-webkit-scrollbar-track {
  background: transparent;
}

::-webkit-scrollbar-thumb {
  background: #c9a962;
  border-radius: 3px;
}

::-webkit-scrollbar-thumb:hover {
  background: #a08339;
}
```

### 背景网格装饰

```css
.grid-bg {
  background-image: 
    linear-gradient(rgba(201, 169, 98, 0.05) 1px, transparent 1px),
    linear-gradient(90deg, rgba(201, 169, 98, 0.05) 1px, transparent 1px);
  background-size: 50px 50px;
}
```

---

## 🌐 双语切换实现

### Context API

```jsx
// LanguageContext.jsx
export const LanguageContext = createContext();

export const LanguageProvider = ({ children }) => {
  const [language, setLanguage] = useState('zh');
  
  const toggleLanguage = () => {
    setLanguage(prev => prev === 'zh' ? 'en' : 'zh');
  };
  
  return (
    <LanguageContext.Provider value={{ language, toggleLanguage }}>
      {children}
    </LanguageContext.Provider>
  );
};

export const useLanguage = () => useContext(LanguageContext);
```

### 使用方式

```jsx
const { language } = useLanguage();

// 条件渲染
{language === 'zh' ? '核心竞争力' : 'Core Competencies'}

// 数据读取
{language === 'zh' ? project.title : project.titleEn}
```

---

## 📦 文件结构

```
/app/frontend/src/
├── App.js                          # 路由配置
├── index.css                       # 全局样式（MAI风格）
├── contexts/
│   └── LanguageContext.jsx         # 双语Context
├── data/
│   └── mock.js                     # 所有内容数据
├── components/
│   ├── Navigation.jsx              # 侧边导航
│   ├── TopBar.jsx                  # 顶部进度条
│   └── sections/                   # 各个模块组件
│       ├── HeroSection.jsx
│       ├── AboutSection.jsx
│       ├── ProjectGallery.jsx
│       ├── ValueSection.jsx
│       ├── EducationSection.jsx
│       └── ContactSection.jsx
└── pages/
    ├── DesktopLanding.jsx          # 桌面版页面
    └── ProjectDetail.jsx           # 项目详情页
```

---

## 🎨 设计资源

### 颜色取色板

| 颜色名称 | Hex | RGB | 用途 |
|---------|-----|-----|------|
| 奶油白 | #faf8f3 | rgb(250, 248, 243) | 主背景 |
| 深奶油 | #f5f0e6 | rgb(245, 240, 230) | 卡片背景 |
| 温暖金 | #c9a962 | rgb(201, 169, 98) | 强调色 |
| 深金色 | #a08339 | rgb(160, 131, 57) | 悬停态 |
| 炭灰 | #2d2d2d | rgb(45, 45, 45) | 主文字 |
| 浅炭灰 | #4a4a4a | rgb(74, 74, 74) | 副文字 |
| 灰色 | #7a7a7a | rgb(122, 122, 122) | 辅助文字 |

### 字体CDN

```html
<!-- Noto Serif SC -->
<link href="https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@300;400;500;600;700&display=swap" rel="stylesheet" />
```

---

## ✅ 设计检查清单

### 视觉一致性
- [ ] 所有标题使用 Chivo/Noto Serif SC 字体
- [ ] 英文内容使用 Times New Roman
- [ ] 配色严格遵循色板定义
- [ ] 圆角统一使用 8px/12px/16px
- [ ] 间距遵循4px基础网格

### 交互体验
- [ ] 所有按钮有悬停反馈
- [ ] 卡片有上浮动画
- [ ] 滚动流畅，无卡顿
- [ ] 双语切换即时生效
- [ ] 导航准确跳转

### 响应式适配
- [ ] 移动端文字可读（最小14px）
- [ ] 网格布局在小屏幕变单列
- [ ] 图片在移动端正常加载
- [ ] 触摸区域足够大（最小44x44px）

### 性能优化
- [ ] 图片使用WebP格式
- [ ] 字体文件异步加载
- [ ] CSS动画使用transform而非position
- [ ] 避免布局抖动（预留空间）

---

## 🚀 快速复用步骤

1. **复制配色变量**：将CSS变量复制到 `index.css`
2. **引入字体**：在 `index.html` 添加Google Fonts链接
3. **应用全局样式**：复制全局样式到 `index.css`
4. **复用组件样式类**：`.glass`, `.hover-lift`, `.grid-bg` 等
5. **调整配色**：根据需要微调金色色值
6. **适配内容**：更新 `mock.js` 中的数据

---

## 📝 更新日志

### v1.0 (2024-12)
- 初始MAI风格设计
- 实现全屏滚动 + 桌面版双布局
- 完成中英双语切换
- 添加学校logo展示
- 优化教育背景模块

---

## 🤝 致谢

**设计灵感来源**：
- MAI（Make AI）品牌设计
- 中国传统配色美学
- 现代扁平化设计趋势

**字体选择理念**：
- 中文：思源宋体变体（Noto Serif SC）- 优雅、专业
- 英文：Times New Roman - 经典、可读性强

---

© 2024 MAI Style Design Guide | Created for Personal Portfolio
