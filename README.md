# Profile-LLY 静态站（GitHub Pages 上传包）

## 目录说明

- `index.html`：GitHub Pages 默认入口，内容与 `Profile-LLY.html` 完全一致。
- `Profile-LLY.html`：主页面原名副本，便于后续继续迭代。
- `assets/`：主页面直接引用的 27 个图片/图标资源，路径保持不变。
- `刘洋简历 · 资深体验设计师.pdf`：页面内“简历下载”链接指向的 PDF，文件名与空格请勿改动。
- `.gitignore`：忽略 macOS 系统文件与本地备份/过程文件。

本包已排除：历史版本 HTML、`.bak` 备份、检查报告、移动端截图、草稿文档、过程素材。

## 发布到 GitHub Pages

1. 在 GitHub 新建一个仓库（建议公开仓库，例如 `profile-lly`）。
2. 解压本 zip，进入解压后的目录。
3. 执行：

```bash
git init
git add .
git commit -m "Add Profile-LLY static site"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

4. 进入仓库 **Settings → Pages**。
5. Source 选择 **Deploy from a branch**，Branch 选 `main`，目录选 `/ (root)`，保存。
6. 等待部署完成后，访问 `https://<你的用户名>.github.io/<仓库名>/`。

## 本地预览

```bash
python3 -m http.server 8000
```

浏览器打开 `http://localhost:8000/`。

## 发布前请确认

- 页面中的电话、微信、邮箱、简历 PDF 均为真实信息，请确认可公开。
- 头像目前使用的是 `assets/avatar-transparent-v2.png` 占位图；如需替换，保持同名覆盖即可。
- `index.html` 与 `Profile-LLY.html` 是两份相同内容；日常修改建议先改 `Profile-LLY.html`，再同步覆盖 `index.html`。
