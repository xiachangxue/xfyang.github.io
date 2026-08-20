# 杨小飞学术主页 · GitHub Pages 部署指南

## 1. 创建 GitHub 仓库

1. 登录 [GitHub](https://github.com)，点击右上角 **+ → New repository**
2. 仓库名填：`xfyang.github.io`
3. 选择 **Public**，点击 **Create repository**

## 2. 推送代码到仓库

打开终端（Git Bash / PowerShell / CMD），执行以下命令：

```bash
cd "C:\Users\yangf\WorkBuddy\2026-08-20-16-04-47\my-academic-site"

# 确认分支名
git branch -M main

# 添加远程仓库（会弹窗让你登录 GitHub 授权）
git remote add origin https://github.com/xiachangxue/xfyang.github.io.git

# 推送代码
git push -u origin main
```

> 第一次 push 时，Git 会弹出浏览器窗口让你登录 GitHub 授权，点击确认即可。

## 3. 启用 GitHub Pages

1. 打开你的仓库页面：`https://github.com/xiachangxue/xfyang.github.io`
2. 点击 **Settings → Pages**
3. 在 **Build and deployment** 区域：
   - **Source** 选择 **GitHub Actions**
4. 回到仓库主页，点击 **Actions** 标签页，确认 workflow 正在运行

## 4. 访问你的学术主页

等待 1–3 分钟后，访问：

```
https://xfyang.github.io
```

## 5. 后续更新

每次修改网站内容后，只需执行：

```bash
cd "C:\Users\yangf\WorkBuddy\2026-08-20-16-04-47\my-academic-site"
git add -A
git commit -m "更新内容"
git push
```

GitHub Actions 会自动重新构建并部署。

---

## 备用：使用 GitHub Desktop（图形界面）

如果你不习惯命令行，可以下载 [GitHub Desktop](https://desktop.github.com)：
1. 打开 GitHub Desktop → **File → Add local repository**
2. 选择 `my-academic-site` 文件夹
3. 点击 **Publish repository** → 确认仓库名 `xfyang.github.io` → **Publish**
4. 然后按上面第 3 步启用 GitHub Pages 即可。

## 备用：使用 SSH 推送（避免每次输入密码）

如果你已配置 GitHub SSH 密钥，可以把 remote 改为 SSH 地址：

```bash
git remote add origin git@github.com:xfygzhu/xfyang.github.io.git
git push -u origin main
```

---

**当前项目已准备就绪，等待推送到你的 GitHub 仓库。**
