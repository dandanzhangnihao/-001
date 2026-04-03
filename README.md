# 翻译网站

这是一个使用 Next.js 构建的翻译网站，支持英文文本翻译和文档翻译（PDF/Word），翻译成中文，部署到 Vercel，使用百度翻译服务。

## 功能

- **文本翻译**：输入英文文本，实时翻译成中文。
- **文档翻译**：上传 PDF 或 Word 文档，翻译后下载翻译文档。

## 技术栈

- Next.js 16
- TypeScript
- Tailwind CSS
- 百度翻译 API

## 开始使用

1. 克隆项目：
   ```bash
   git clone <repository-url>
   cd dj-translation
   ```

2. 安装依赖：
   ```bash
   npm install
   ```

3. 获取百度翻译 API 密钥：
   - 访问 [百度翻译开放平台](https://fanyi-api.baidu.com/)
   - 注册并创建应用，获取 APP_ID 和 SECRET_KEY

4. 配置环境变量：
   创建 `.env.local` 文件：
   ```
   BAIDU_APP_ID=your_app_id
   BAIDU_SECRET=your_secret_key
   ```

5. 运行开发服务器：
   ```bash
   npm run dev
   ```

   打开 [http://localhost:3000](http://localhost:3000) 查看结果。

## 部署到 Vercel

1. 推送代码到 GitHub。

2. 在 Vercel 中导入项目。

3. 在 Vercel 项目设置中添加环境变量：
   - `BAIDU_APP_ID`
   - `BAIDU_SECRET`

4. 部署。

## API 说明

- `/api/translate`：文本翻译
- `/api/translate-doc`：文档翻译上传
- `/api/query`：查询翻译状态

## 许可证

MIT
