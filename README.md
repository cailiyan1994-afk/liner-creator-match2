# Liner 主播社交匹配原型

这是从 `prototype 2` 整理出的可部署 React/Vite 项目。仓库根目录直接包含 `package.json`，适合上传 GitHub 后部署到 Vercel。

## 本地运行

```bash
npm install
npm run dev
```

入口：

```text
http://localhost:5173/home
```

## Vercel 部署配置

- Framework Preset: `Vite`
- Install Command: `npm install`
- Build Command: `npm run build`
- Output Directory: `dist`
- Root Directory: `./`

项目已包含 `vercel.json`，线上刷新 `/home`、`/match`、`/matched`、`/chat` 不会 404。

## 主要流程

- `/home`：关播总结页，点击小火苗进入 Liner
- `/match`：主播推荐卡片，支持左右滑和 Super
- `/matched`：Match 后编辑打招呼文案，可勾选 LIVE Event 邀约
- `/chat`：私聊页，展示已发送文本和/或 LIVE Event 卡片

## 注意

当前 mock 图片仍使用 Inspire 导出包中的 CDN 地址。如果部署后图片无法显示，可以把图片下载到 `public/assets/` 并更新 `src/data/mock.ts`。
