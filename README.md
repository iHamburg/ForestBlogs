# Forest Blogs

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

### 推送代码到GitHub

```bash
git add .
git commit -m "Update blog content"
git push origin main
```

### 在Cloudflare中创建Pages项目

1. 登录到[Cloudflare Dashboard](https://dash.cloudflare.com/)
2. 进入"Pages"部分
3. 点击"Create a project"
4. 选择"Connect to Git"
5. 选择`iHamburg/ForestBlogs`仓库
6. 配置构建设置：
   - **Project name**: `forestblogs`
   - **Production branch**: `main`
   - **Framework preset**: Static site
   - **Build command**: `pnpm install && pnpm run build`
   - **Build output directory**: `public`
   - **Root directory**: `/`
   - **Environment variables**: 
     - `NODE_VERSION`: `18`

### 完成部署

设置完成后，Cloudflare Pages会：
- 自动开始第一次构建
- 为你分配一个 `.pages.dev` 域名
- 每次推送到main分支时自动重新部署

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

## 项目信息

- **GitHub仓库**: https://github.com/iHamburg/ForestBlogs
- **预期域名**: https://forestblogs.pages.dev 