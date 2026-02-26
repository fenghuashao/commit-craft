# CommitCraft

AI驱动的Git提交信息生成器 - 让每次提交都清晰、规范、有意义

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Vue](https://img.shields.io/badge/Vue-3.4-brightgreen)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue)

## ✨ 功能特性

- 🤖 **AI智能生成** - 使用OpenAI API生成规范的commit message
- 📝 **多种风格** - 支持Conventional Commits、Angular等规范
- 🎯 **自定义提示** - 可以添加上下文让AI更理解你的改动
- 📋 **历史记录** - 保存你生成的commit message
- 🔒 **隐私安全** - API Key存储在本地，不上传到服务器

## 🚀 快速开始

### 1. 获取OpenAI API Key

访问 [OpenAI API Keys](https://platform.openai.com/api-keys) 创建你的API密钥

### 2. 安装和运行

\`\`\`bash
# 克隆项目
git clone https://github.com/yourusername/commit-craft.git
cd commit-craft

# 安装依赖
npm install

# 运行开发服务器
npm run dev
\`\`\`

### 3. 使用

1. 打开 http://localhost:5173
2. 输入你的OpenAI API Key
3. 粘贴你的git diff或改动描述
4. 点击"生成Commit Message"
5. 复制生成的commit message

## 🎨 支持的提交风格

### Conventional Commits
\`\`\`
feat: 添加用户登录功能
fix: 修复登录页面样式问题
docs: 更新README文档
style: 格式化代码
refactor: 重构用户验证逻辑
test: 添加登录功能单元测试
chore: 更新依赖版本
\`\`\`

### Angular
\`\`\`
feat(auth): implement user login feature
fix(ui): resolve login page styling issue
docs(readme): update installation guide
\`\`\`

## 📦 一键部署

### Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/yourusername/commit-craft)

### Netlify

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/yourusername/commit-craft)

## 🛠️ 技术栈

- **框架**：Vue 3 (Composition API)
- **语言**：TypeScript
- **构建工具**：Vite
- **样式**：Tailwind CSS
- **AI**：OpenAI API

## 💡 使用技巧

1. **提供详细描述** - 越详细的改动描述，生成的commit message越准确
2. **使用git diff** - 直接粘贴git diff输出，AI能更好地理解改动
3. **选择合适风格** - 根据项目规范选择commit message风格
4. **保存常用API Key** - 本地存储让你无需每次输入

## 🔒 隐私和安全

- ✅ API Key存储在浏览器LocalStorage
- ✅ 所有对话都在你的浏览器和OpenAI之间进行
- ✅ 不会收集或上传任何用户数据
- ✅ 代码完全开源，可自行部署

## 🤝 贡献

欢迎提交Issue和Pull Request！

## 📄 License

MIT License - 详见 [LICENSE](LICENSE) 文件

## 🙏 致谢

- [OpenAI](https://openai.com/) - GPT API
- [Vue.js](https://vuejs.org/) - 渐进式JavaScript框架
- [Tailwind CSS](https://tailwindcss.com/) - 实用优先的CSS框架

---

**Made with ❤️ by 老蟹 🦞**
