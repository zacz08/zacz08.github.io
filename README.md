# 个人主页

这是我的个人主页项目。项目是一个纯静态网站，页面内容和样式都写在 `index.html` 中，不需要安装依赖或执行构建。

## 在线访问

浏览器打开：

**https://zacz08.github.io/**

仓库名是 `zacz08.github.io`，因此 GitHub Pages 会使用上面的地址发布主页。提交并推送到 GitHub 后，通常需要等待一小会儿，线上页面才会更新。

## 在本地访问

先进入项目目录：

```bash
cd /Users/zc/Projects/zacz08.github.io
```

然后启动一个本地静态文件服务器：

```bash
python3 -m http.server 8000
```

浏览器打开：

**http://localhost:8000/**

预览结束后，在终端按 `Ctrl + C` 停止服务器。

也可以直接双击 `index.html` 查看，但使用本地服务器更接近网站实际发布后的访问方式。

## 替换页面内容

页面结构、样式和交互都在 `index.html` 中。

- 个人介绍、经历、项目和页脚文字：修改 HTML 中对应的默认内容。
- 中英文内容：同步修改文件底部 `translations` 对象中的 `zh` 和 `en` 字段。带有 `data-i18n` 的文字会在页面载入时由这里的内容覆盖。
- 项目封面：替换 `assets/project-placeholder-1.svg` 等图片，或者修改项目卡片中 `<img>` 的 `src`。
- 项目技术栈：修改项目卡片里的 `.project-tags`。
- 论文与项目链接：将示例中的 `href="#"` 或“详情待添加”替换为真实链接。
- 网站图标：替换根目录下的 `favicon.svg`。

修改后建议分别切换中文、英文，并缩小浏览器宽度检查手机端菜单和排版。

## 修改和发布

编辑完成后提交并推送到 GitHub：

```bash
git add index.html README.md favicon.svg assets/
git commit -m "Update personal homepage"
git push origin main
```

等待 GitHub Pages 完成部署后，刷新 **https://zacz08.github.io/**。如果线上地址无法访问，可到仓库的 **Settings → Pages** 检查发布来源；本项目应从 `main` 分支的仓库根目录（`/ (root)`）发布。
