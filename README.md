# 云梦传说官方网站

轻量静态官网，使用 HTML、CSS 与原生 JavaScript，无构建步骤。包含首页、故事、角色、联系页面，适合部署到任意静态网站托管服务。

## 本地预览

安装 Node.js 后，在项目目录运行：

```bash
npx serve .
```

或使用 Python：

```bash
python -m http.server 8000
```

打开终端显示的本地地址即可。直接双击 HTML 也能浏览，但建议使用本地服务器查看完整效果。

## 部署

将整个目录（包括 `public/`、`styles/`、`scripts/`）发布到任意静态托管平台，例如 Cloudflare Pages、GitHub Pages、Netlify 或自有 Web 服务器。无需数据库或服务器端运行环境。绑定正式域名后，请更新各页面的 canonical、`sitemap.xml` 和 `robots.txt` 中的示例域名，并在搜索引擎站长工具提交站点地图。

## 上线前配置

- 将 `contact@yunmenglegend.com` 替换为已启用的官方邮箱。联系表单使用 `mailto:` 在访客本地创建邮件草稿，不会上传或保存数据。如需在线收件与持久化，需接入团队实际运营的表单服务或后端 API，并同步更新隐私说明。
- 检查素材授权、正式游戏信息、隐私政策与备案要求，再正式对外发布。
- 页面中保留了游戏定位及故事未定事项；发布新设定时同步更新首页、角色档案和故事页。

## 文件结构

```text
index.html             首页
story.html             故事与世界
characters.html        角色档案与交互人物卡
contact.html           联系方式与邮件草稿表单
styles/site.css        全站响应式视觉样式
scripts/site.js        移动导航、人物介绍弹窗、表单行为
public/images/         本项目插画素材
robots.txt             搜索引擎爬虫提示
sitemap.xml            网站地图（替换示例域名）
```
