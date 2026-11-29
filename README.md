# 宿舍整活基地

一个纯静态单页网站（`index.html` + 两个音频文件），没有任何构建步骤、不需要后端，直接把文件托管出去就能访问。

## 项目结构

```
.
├── index.html      # 全部页面内容：样式、交互脚本都内联在这一个文件里
├── bgm.mp3         # 背景音乐（循环播放，左下角有播放按钮和音量滑块）
├── secret.mp3      # 彩蛋录音（连点标题 5 下弹出）
├── .gitignore
└── README.md
```

## 本地预览

### 方式 A：直接双击（最简单）

双击 `index.html`，用浏览器打开即可。

页面没有使用 `fetch`、ES Module 等受 `file://` 协议限制的特性，所以直接用 `file://` 打开和部署到网上表现一致。

> 注意：浏览器默认禁止自动播放音频。打开后点左下角「🎵 播放音乐」才会出声；彩蛋录音也要先点按钮。

### 方式 B：起一个本地静态服务器（可选）

如果电脑上有 Python 或 Node.js，可以在项目目录里执行其中一条，然后访问 <http://localhost:8000> ：

```bash
# Python 3
python -m http.server 8000

# Node.js
npx serve .
```

两种方式效果一样，只是方式 B 的地址更接近线上环境（能正确模拟目录索引和相对路径）。

## 推送到 GitHub

### 0. 安装 Git（如果还没装）

本机当前未检测到 Git。到 <https://git-scm.com/download/win> 下载「64-bit Git for Windows Setup」安装，安装时一路默认即可。

装完**新开一个**终端窗口（旧窗口的 PATH 不会更新），执行：

```bash
git --version
```

能打印版本号就说明装好了。首次使用还要配置提交身份（只需一次）：

```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱@example.com"
```

### 1. 初始化仓库并提交

在项目目录（`E:\第五集团军`）里执行：

```bash
git init
git add .
git commit -m "初始提交：宿舍整活基地静态页面"
git branch -M main
```

### 2. 关联远程仓库并推送

先在 GitHub 上新建一个空仓库（**不要**勾选「Add a README file」，避免首次 push 冲突），假设仓库地址是 `https://github.com/你的用户名/仓库名.git`：

```bash
git remote add origin https://github.com/你的用户名/仓库名.git
git push -u origin main
```

> 提示：GitHub 已停用账号密码认证。`git push` 弹出登录窗口时，密码处要填 **Personal Access Token**（GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)，勾选 `repo` 权限），或者改用 SSH 方式（`git remote add origin git@github.com:用户名/仓库名.git`）并事先配置 SSH key。

### 备用方案：完全不装 Git，直接网页上传

如果暂时不想装 Git，也可以在 GitHub 新建仓库后点 **Add file → Upload files**，把 `index.html`、`bgm.mp3`、`secret.mp3`、`.gitignore`、`README.md` 一起拖进去，填一句提交说明后点 **Commit changes**。效果和 `git push` 一样，Pages 照样能发布（缺点是没有历史记录管理的便利）。

之后每次改完页面，只需要三步：

```bash
git add .
git commit -m "更新页面"
git push
```

## 开启 GitHub Pages

1. 打开仓库页面，点顶部的 **Settings**。
2. 左侧栏点 **Pages**。
3. 在 **Build and deployment** 下：
   - **Source** 选 **Deploy from a branch**（不要选 GitHub Actions）。
   - **Branch** 选 **main**，目录保持 **/ (root)**，然后点 **Save**。
4. 等 1～2 分钟，回到 Pages 页面顶部会显示站点地址，形如：

   ```
   https://你的用户名.github.io/仓库名/
   ```

5. 打开该地址即可看到页面。以后每次 `git push`，Pages 会自动重新发布，无需再操作。

## 说明

- **不使用 GitHub Actions**：纯静态站点用「Deploy from a branch」即可，无需任何 workflow 文件。
- **不需要 `.nojekyll`**：项目里没有以下划线开头的文件/目录，Jekyll 不会吞掉任何资源。
- **音频文件**：`bgm.mp3`（约 4.5 MB）和 `secret.mp3`（约 2.4 MB）远低于 GitHub 单文件 100 MB 上限，可以直接入库。
- **仓库名建议用英文**（如 `dorm-base`），中文仓库名在 URL 里会被转义成一长串百分号编码，不好看也不好分享。
- **自定义域名**：如需绑定域名，在 Settings → Pages → Custom domain 里填写，并在域名服务商处配置 CNAME 记录。

## 常见问题

| 现象 | 排查方向 |
| --- | --- |
| 站点 404 | Settings → Pages 里分支是否选了 `main`、目录是否为 `/ (root)`；推送后是否等够了 1～2 分钟 |
| 页面能开但没声音 | 先点左下角「🎵 播放音乐」；确认 `bgm.mp3` 与 `index.html` 在同一目录，文件名大小写一致 |
| 样式/脚本全丢 | `index.html` 是否在仓库根目录（不要放进子文件夹，否则 Pages 根路径找不到） |
| push 被拒（rejected） | 远程仓库已用 README 初始化过，先 `git pull --rebase origin main` 再 push |
