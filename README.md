# 招聘分析与面试工具包 · 官网

线上地址：<https://qscf6-live.github.io/hire-insight-site/>

> 先把岗位想清楚，再开始招人。

这是「招聘分析与面试工具包」的静态官网。产品本身是一个本地运行的桌面工具：把需求端的模糊条件澄清成岗位画像，再由同一份画像生成JD、BEI题库、五维锚点、评分校准与背调清单。

## 页面结构

- **首屏**：两行主张「把岗位想清楚 / 把标准定下来」，右侧用三幕动效演示「粘贴需求 → 逐条追问 → 生成整套材料」，下方列出岗位画像、JD、面试题、评分表、背调清单五类交付物。
- **亮点**：三张卡片解释「把话问清楚 / 大家评的是同一套 / 手机打开就能评」，卡片内用小动效展示打分、分差与手机面试间。
- **界面**：岗位工作台、评分校准、材料导出三个页签，直接展示应用真实截图。
- **真实案例**：2个海外运营岗、9位候选人、3位面试官、3轮面试；末尾引导到 BOSS智能筛选。
- **数据边界**：暗色区块强调数据默认只存本机、局域网面试间24小时过期、无需云端账号；API Key只存本机。
- **下载**：三步安装说明、macOS arm64/Intel与Windows x64安装包、SHA-256和授权码申请入口。
- **FAQ / 页脚**：适用边界与联系入口。

## 技术说明

- 单页 `index.html`，CSS与交互脚本全部内联，零第三方字体、脚本和统计代码；支持 `prefers-reduced-motion` 静态展示。
- 界面截图在 `assets/shot-jobs.jpg`、`assets/shot-scoring.jpg`、`assets/shot-export.jpg`、`assets/shot-lan.jpg`，均来自应用真实界面。
- 下载按钮指向GitHub Release `v0.2.0` 的安装包；发布新版本时需同步更新链接、大小、哈希和JSON-LD的 `softwareVersion`。
- `404.html`、`robots.txt`、`sitemap.xml`、`assets/social-card.png` 为站点配套文件；`diagnose.json` 是应用「问题自检」读取的在线清单，不要随意改动或删除。
- 站点由GitHub Pages从 `main` 分支根目录直接发布，无构建步骤。发布时把 `website/` 目录内容同步到 `QSCF6-live/hire-insight-site` 仓库的 `main` 分支。

## 本地预览

```bash
python3 -m http.server 8080
# 打开 http://localhost:8080
```

## 说明

本站只介绍产品与申请试用；安装包与授权码按Issue中的平台信息单独发送。
