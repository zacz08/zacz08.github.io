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
