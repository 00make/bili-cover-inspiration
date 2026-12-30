# 选题与封面灵感海选库

基于 **B 站头部 UP 主爆款视频** 人工审核通过的精选集合（共 **1412 条**：`★ 8` 标星 + `✓ 1404` 通过，覆盖 **468 位头部 UP 主**），整合了：

- **封面视觉与排版四维标签**（景别、角度、道具、光影、穿搭、骨架、字号、配色、动线、T1–T4 复刻难度）
- **标题起名结构拆解**（标题原型、句式、开篇钩子、信息缺口、语气腔调、封标分工、填空公式与示范改写）
- **动态赛道海选仪表盘**（点击任意赛道或标签即可实时下钻，支持原图/替换图对比、随机抽 6 条灵感、本地备选单与一键复制 Markdown 选题卡）

纯静态零依赖（无外部 CDN），可直接部署到 **GitHub Pages**。

## 部署到 GitHub Pages（3 步）

```powershell
# 1. 在 GitHub 新建一个仓库（例如 bili-cover-inspiration）
# 2. 在本目录初始化并推送
cd "C:\GitHub\bili-cover-inspiration"
git init
git add .
git commit -m "feat: initial bili cover inspiration library (1412 items)"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<你的仓库名>.git
git push -u origin main
```

3. 打开 GitHub 仓库 → **Settings → Pages → Build and deployment** → Source 选择 `Deploy from a branch`，Branch 选择 `main` / `/ (root)` → Save。约 1 分钟后即可访问 `https://<你的用户名>.github.io/<你的仓库名>/`。

> 提示：本目录已包含 `.nojekyll`，GitHub Pages 会直接托管全部静态资源；全部路径均为相对路径，子路径部署无任何 404 问题。
