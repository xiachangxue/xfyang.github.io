# 杨小飞 · 个人学术网站

基于 [Hugo](https://gohugo.io/) 构建的个人学术主页，参考[知乎教程](https://zhuanlan.zhihu.com/p/417259374)的方法，部署于 [GitHub Pages](https://pages.github.com/)。

## 特性

- 单页长滚动设计，包含关于、研究方向、论文发表、科研项目、教学课程、联系等板块
- 中英双语切换（点击右上角 EN/中 按钮）
- 响应式布局，适配桌面与移动设备
- 论文数据自动同步自 Google Scholar（需配置）
- 使用真实学术肖像照片

## 技术栈

- [Hugo](https://gohugo.io/) — 静态网站生成器（v0.140.0+）
- GitHub Actions — 自动构建与部署
- GitHub Pages — 免费托管

## 本地预览

```bash
# 安装 Hugo（参考官网 https://gohugo.io/getting-started/installing/）
# 进入项目目录
cd my-academic-site

# 启动开发服务器
hugo server -D

# 打开 http://localhost:1313 预览
```

## 部署到 GitHub Pages

### 第一步：创建 GitHub 仓库

1. 登录 GitHub，创建一个名为 `yourusername.github.io` 的仓库（`yourusername` 替换为你的 GitHub 用户名）
2. 将本项目代码推送到该仓库：

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/yourusername/yourusername.github.io.git
git push -u origin main
```

### 第二步：启用 GitHub Pages

1. 进入仓库的 **Settings → Pages**
2. Source 选择 **GitHub Actions**
3. `.github/workflows/deploy.yml` 已配置好，push 到 main 分支后会自动构建并部署

### 第三步：自定义配置

编辑 `config.yaml`：

- `baseURL`：改为你的 GitHub Pages 地址（如 `https://yourusername.github.io`）
- `params.email`：你的邮箱
- `params.googleScholar`：你的 Google Scholar 链接
- `params.github`：你的 GitHub 链接
- 根据需要更新论文、项目、课程等数据

### 第四步：更新论文数据

1. 打开 `config.yaml`
2. 在 `params.journalPapers` 和 `params.conferencePapers` 中添加/修改论文条目
3. 提交并 push，GitHub Actions 会自动重新部署

## 文件结构

```
my-academic-site/
├── .github/workflows/deploy.yml   # GitHub Actions 自动部署
├── archetypes/default.md          # 文章模板
├── layouts/
│   └── index.html                 # 单页主页模板
├── static/
│   ├── css/style.css              # 样式表
│   └── images/
│       └── avatar.png             # 个人照片
├── config.yaml                    # 站点配置（个人信息、论文、项目等）
└── README.md                      # 本文件
```

## 自定义主题颜色

如需修改配色，编辑 `static/css/style.css`：

- 主色（深青）：`#2A4858`
- 强调色（暖金）：`#E8C97A`
- 背景色（米白）：`#F8F7F4`
- 文字色（墨黑）：`#1E2A30`

## 许可证

仅供个人学术展示使用。
