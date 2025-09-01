# 赵露思微博时光机 🌸

一个基于 Vue 3 的微博时光机应用，专门展示赵露思的微博动态，采用少女粉配色设计，提供优雅的浏览体验。

## ✨ 功能特性

- 📱 **响应式设计** - 完美适配移动端和桌面端
- 🎨 **少女粉配色** - 柔和的紫粉色系，视觉体验温馨
- 🖼️ **图片展示** - 支持多图展示和大图预览
- 🔄 **无限滚动** - 自动加载更多内容
- 💫 **流畅动画** - 丰富的交互动效
- 🛡️ **容错处理** - 图片加载失败自动降级
- 🔒 **滚动锁定** - 弹窗时防止背景滚动穿透
- ⬆️ **返回顶部** - 便捷的页面导航

## 🛠️ 技术栈

- **前端框架**: Vue 3 (Composition API)
- **构建工具**: Vite
- **路由管理**: Vue Router 4
- **状态管理**: Pinia
- **样式预处理**: Less
- **代码规范**: ESLint + Prettier
- **包管理器**: Bun
- **日期处理**: Day.js

## 📦 安装与使用

### 环境要求

- Node.js >= 20.19.0 或 >= 22.12.0
- Bun (推荐) 或 npm/yarn

### 克隆项目

```bash
git clone <repository-url>
cd zls_wb
```

### 安装依赖

```bash
bun install
```

### 开发环境运行

```bash
bun dev
```

应用将在 `http://localhost:5173` 启动

### 生产环境构建

```bash
bun run build
```

### 预览构建结果

```bash
bun preview
```

### 代码检查和格式化

```bash
# ESLint 检查并自动修复
bun lint

# Prettier 格式化代码
bun run format
```

## 📁 项目结构

```
zls_wb/
├── public/                 # 静态资源
│   ├── data.json          # 本地数据备份
│   └── favicon.ico        # 网站图标
├── src/
│   ├── components/        # 组件目录
│   │   ├── BackToTop.vue  # 返回顶部组件
│   │   ├── WeiboCard.vue  # 微博卡片组件
│   │   └── WeiboDetail.vue # 微博详情组件
│   ├── router/            # 路由配置
│   ├── stores/            # 状态管理
│   ├── utils/             # 工具函数
│   ├── views/             # 页面组件
│   │   └── home/          # 首页
│   ├── App.vue            # 根组件
│   └── main.js            # 入口文件
├── .editorconfig          # 编辑器配置
├── .gitignore             # Git 忽略文件
├── .prettierrc.json       # Prettier 配置
├── eslint.config.js       # ESLint 配置
├── package.json           # 项目配置
├── vite.config.js         # Vite 配置
└── README.md              # 项目说明
```

## 🎨 设计特色

### 配色方案

- 主色调：柔和的紫粉色系
- 背景渐变：`#f8e8f8` → `#dab8da`
- 文字颜色：`#d8a8d8`、`#6b4c6b`
- 强调色：`#9370db`、`#8b5a8c`

### 交互体验

- 卡片悬停效果
- 图片懒加载
- 滚动动画
- 弹窗遮罩

## 🔧 核心功能实现

### 图片容错机制

- 原图加载失败 → 大图
- 大图加载失败 → 中图
- 中图加载失败 → 缩略图
- 缩略图加载失败 → 默认占位图

### 滚动优化

- 防抖处理滚动事件
- 距离底部 100px 时预加载
- 弹窗时锁定背景滚动

### 数据获取

- 优先从 API 获取数据
- API 失败时使用本地备份数据
- 支持分页加载

## 🌟 开发规范

- 使用 Composition API 编写组件
- 遵循 Vue 3 最佳实践
- 统一的代码风格 (ESLint + Prettier)
- 组件化开发思想
- 响应式设计原则

## 📄 许可证

MIT License

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

---

💖 用心打造的微博时光机，记录每一个美好瞬间
