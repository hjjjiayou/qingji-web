# 青记网页版（GitHub Pages）

## 发布步骤

1. 打开 https://github.com/new 新建仓库，名称随意，例如 `qingji-web`（建议 Public）
2. 不要勾选「Add a README」（空仓库即可）
3. 在本目录打开终端，执行（把 YOUR_USER 和 YOUR_REPO 换成你的）：

```bash
git init -b main
git add .
git commit --trailer "Co-authored-by: Grok Build <cursoragent@cursor.com>" -m "Publish QingJi web PWA"
git remote add origin https://github.com/YOUR_USER/YOUR_REPO.git
git push -u origin main
```

4. 打开仓库 Settings → Pages
5. Source 选 Deploy from a branch
6. Branch 选 `main` / `/ (root)` → Save
7. 一两分钟后打开：`https://YOUR_USER.github.io/YOUR_REPO/`
8. iPhone Safari 打开该地址 → 分享 → 添加到主屏幕

## 说明

- 这是免费长期 https
- 数据存在手机浏览器本地