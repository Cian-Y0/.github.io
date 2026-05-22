# 个人主页项目

这是一个基于 GitHub Pages 的免费个人主页模板。

## 文件结构

```
├── index.html          # 主页面
├── README.md           # 说明文档
└── style.css           # 样式文件（可选）
```

## 如何部署到 GitHub Pages

1. **注册 GitHub 账号**（如果还没有）
   - 访问 https://github.com
   - 点击 "Sign up" 注册

2. **创建仓库**
   - 登录后点击右上角 "+" → "New repository"
   - 仓库名填：`你的用户名.github.io`（必须完全匹配）
   - 选择 "Public"（公开）
   - 勾选 "Add a README file"
   - 点击 "Create repository"

3. **上传文件**
   - 进入刚创建的仓库
   - 点击 "Add file" → "Upload files"
   - 将本地的 `index.html` 拖拽到上传区域
   - 点击 "Commit changes"

4. **等待部署**
   - 访问 `https://你的用户名.github.io`
   - 1-2 分钟后即可看到你的网站

## 自定义内容

编辑 `index.html`，修改以下部分：

1. **头像**：替换 `<div class="avatar">?</div>` 中的 "?" 为你的名字首字母
2. **名字和简介**：修改 `<h1>你的名字</h1>` 和 `<p>一句话介绍自己...</p>`
3. **关于我**：修改 `<p>在这里写一段自我介绍...</p>`
4. **技能**：调整 `<span class="tag">HTML / CSS</span>` 等标签
5. **项目**：修改 `<li><a href="#">项目一名称...</a></li>`
6. **联系方式**：更新 GitHub 用户名和邮箱

## 进阶操作

### 添加样式文件
1. 创建 `style.css` 文件
2. 在 `index.html` 的 `<head>` 中添加：
   ```html
   <link rel="stylesheet" href="style.css">
   ```

### 添加图片
1. 将图片文件上传到仓库
2. 在 HTML 中使用：
   ```html
   <img src="your-image.jpg" alt="描述">
   ```

### 绑定自定义域名
1. 购买一个域名（如 namecheap.com）
2. 在域名 DNS 设置中添加 CNAME 记录指向 `你的用户名.github.io`
3. 在仓库根目录创建 `CNAME` 文件，内容为你的域名

## 常见问题

**Q: 网站没显示？**
A: 检查仓库名是否正确，必须是 `用户名.github.io` 格式。

**Q: 如何更新网站？**
A: 直接修改 `index.html` 后重新上传即可，GitHub Pages 会自动更新。

**Q: 可以添加更多页面吗？**
A: 可以，创建 `about.html`、`projects.html` 等文件，然后在首页添加链接。

## 资源推荐

- [GitHub Pages 官方文档](https://docs.github.com/zh/pages)
- [W3Schools HTML 教程](https://www.w3schools.com/html/)
- [MDN Web Docs](https://developer.mozilla.org/zh-CN/)

## 许可证

本项目采用 MIT 许可证，可自由使用和修改。