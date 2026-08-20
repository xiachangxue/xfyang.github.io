# 杨小飞 · 个人学术网站

基于 [Hugo](https://gohugo.io/) 构建的个人学术主页，参考[知乎教程](https://zhuanlan.zhihu.com/p/417259374)的方法，部署于 [GitHub Pages](https://pages.github.com/)。

## 特性

- 单页长滚动设计，包含关于、研究方向、论文发表、科研项目、教学课程、联系等板块
- 中英双语切换（点击右上角 EN/中 按钮）
- 响应式布局，适配桌面与移动设备
- **数据真实同步自 Google Scholar**（user=zP4TaoYAAAAJ，2026-08 抓取）：被引 2732、H 指数 24、i10 指数 42，论文均标注真实被引数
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

> 本项目已在本地完成 git 初始化与首次提交，并已通过 CloudStudio 发布线上预览。
> 以下步骤只需在你自己的终端执行一次，即可切换到 GitHub Pages 长期托管。

### 第一步：创建 GitHub 仓库

1. 登录 GitHub，创建一个名为 `<你的用户名>.github.io` 的仓库（仓库名必须与用户名一致）
2. 推送本项目代码（注意把命令中的 `yourusername` 全部替换为你的真实 GitHub 用户名）：

```bash
cd my-academic-site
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

- `baseURL`：已配置为 `https://xfyang.github.io`（部署于 GitHub 账号 xiachangxue 下的 xfyang.github.io 仓库）
- `params.email`：你的邮箱
- `params.googleScholar`：已配置为真实地址 `https://scholar.google.com/citations?user=zP4TaoYAAAAJ&hl=zh-CN`
- `params.github`：你的 GitHub 主页
- 根据需要更新论文、项目、课程等数据

### 第四步：更新论文数据

论文数据以 Google Scholar 抓取结果为准，保存在 `config.yaml` 的 `params.journalPapers` 与 `params.conferencePapers`（含 `citations` 实时被引字段）。更新后提交并 push，GitHub Actions 会自动重新部署；页面上的「查看全部」按钮直接跳转你的 Scholar 主页。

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
