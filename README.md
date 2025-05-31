# My Hexo Blog

这是一个使用Hexo构建的博客，通过GitHub自动部署到Cloudflare Pages。

## 本地开发

```bash
# 安装依赖
pnpm install

# 启动本地服务器
pnpm run server

# 清理缓存
pnpm run clean

# 生成静态文件
pnpm run build
```

## 部署到Cloudflare Pages

### 方法一：直接连接GitHub（推荐）

1. **推送代码到GitHub**
   ```bash
   git add .
   git commit -m "Initial commit"
   git push origin main
   ```

2. **在Cloudflare中创建Pages项目**
   - 登录到[Cloudflare Dashboard](https://dash.cloudflare.com/)
   - 进入"Pages"部分
   - 点击"Create a project"
   - 选择"Connect to Git"
   - 选择你的GitHub仓库
   - 配置构建设置：
     - **Framework preset**: Static site
     - **Build command**: `pnpm install && pnpm run build`
     - **Build output directory**: `public`
     - **Root directory**: `/`
     - **Node.js version**: `18`

3. **完成！** Cloudflare Pages会自动检测到推送并开始构建部署

### 方法二：使用GitHub Actions + API

如果你需要更多控制，可以使用GitHub Actions：

1. 在GitHub仓库的Settings > Secrets and variables > Actions中添加：
   - `CLOUDFLARE_API_TOKEN`: Cloudflare API Token
   - `CLOUDFLARE_ACCOUNT_ID`: Cloudflare Account ID  
   - `CLOUDFLARE_PROJECT_NAME`: Pages项目名称

2. 推送代码，GitHub Actions会自动构建和部署

## 自定义域名

在Cloudflare Pages项目设置中可以添加自定义域名，支持：
- 免费的`.pages.dev`子域名
- 自定义域名（需要域名在Cloudflare管理）

## 文章管理

```bash
# 新建文章
hexo new "文章标题"

# 新建页面
hexo new page "页面名称"

# 启动本地预览
hexo server
```

文章位置：`source/_posts/`，支持Markdown格式。

## 配置文件

- 全局配置：`_config.yml`
- 主题配置：`_config.landscape.yml`

## 常见问题

1. **构建失败**：检查Node.js版本是否为18
2. **样式丢失**：确保`_config.yml`中的`url`配置正确
3. **图片不显示**：将图片放在`source/images/`目录下 