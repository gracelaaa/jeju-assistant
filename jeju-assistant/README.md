# 🇰🇷 济州旅行助手

拍照翻译 · 菜单点餐 · 韩语朗读

## 功能
- 📷 **拍照翻译**：拍菜单、包装、路牌，自动识别 + 中文翻译 + 韩语点单句
- 🍽️ **菜单点餐**：识别菜单所有菜品，加减选菜后自动生成点餐韩语
- 🔊 **韩语朗读**：输入中文 → 翻译韩语 → 点按钮朗读给店员听

## 部署到 Vercel（5分钟）

### 1. 上传代码到 GitHub
1. 在 [github.com](https://github.com) 新建仓库（如 `jeju-assistant`）
2. 把这个文件夹里的所有文件上传

### 2. 部署到 Vercel
1. 打开 [vercel.com](https://vercel.com)，用 GitHub 登录
2. 点 **Add New Project** → 选择你的仓库 → 点 **Deploy**

### 3. 配置 API Key（关键步骤）
1. 部署完成后进入项目 → **Settings** → **Environment Variables**
2. 添加：
   - Name: `ANTHROPIC_API_KEY`
   - Value: 你的 Anthropic API Key（`sk-ant-...`）
3. 点 **Save** → 然后回到 **Deployments** → **Redeploy**

完成！访问 Vercel 给你的网址就可以用了。

## 项目结构
```
jeju-assistant/
├── api/
│   └── chat.js        # Vercel Serverless 函数（代理 Anthropic API）
├── public/
│   └── index.html     # 前端页面
├── vercel.json        # Vercel 路由配置
└── package.json
```

## 本地测试
```bash
npm i -g vercel
ANTHROPIC_API_KEY=sk-ant-xxx vercel dev
```
