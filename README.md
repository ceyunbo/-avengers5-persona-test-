# 复联5观影人格测试 · GitHub Pages 部署包

纯静态单页应用，无后端、无构建步骤，上传即用。

## 一、部署步骤
1. GitHub 新建公开仓库（Public）
2. 把本文件夹里的全部内容上传到仓库根目录：
   - `index.html`（主程序，已包含全部样式、脚本、赞赏码）
   - `assets/`（12 张像素小人、背景音乐、本地二维码库、赞赏码图片）
   - `.nojekyll`（告诉 GitHub Pages 不要走 Jekyll 处理，必须保留）
   - `README.md`（本说明）
3. 仓库 Settings → Pages → Build and deployment → Source 选 `Deploy from a branch`
4. Branch 选 `main`，目录选 `/ (root)`，点 Save
5. 等 1–2 分钟，访问 `https://<用户名>.github.io/<仓库名>/`

> 注意：上传的是仓库根目录，`index.html` 必须位于根目录，`assets/` 与 `index.html` 同级。
> 不要上传 `promo/`（宣传片源文件、成片视频、封面，体积大且与站点无关）。

## 二、文件清单
```
index.html          主程序（单文件，含题库 / 12 人格 / 票根 / 留言墙 / 打赏弹窗）
.nojekyll           禁用 Jekyll，保留以 _ 开头的路径
assets/
  ai.png cut.png doom.png loki.png lost.png nostalgia.png
  reed.png refund.png rogers.png russo.png spoiler.png thor.png   ← 12 型像素小人
  bgm.m4a           背景音乐 Gymnopédie No.1（CC BY 4.0）
  qrcode.min.js     二维码生成库（本地离线可用）
  donate_qr.png     微信赞赏码原图（也已 base64 内嵌进 index.html）
```

## 三、部署后建议检查
- 首页能否正常显示 12 个像素小人（托管图挂了会自动回退 `assets/` 本地图）
- 点击「检票入场」是否有轻音乐与点击音效
- 做完题后保存票根，微信扫票根上的二维码：应指向
  `https://<用户名>.github.io/<仓库名>/?ref=<人格代码>#/`
- 首页底部 / 结果页底部 / 左下角悬浮按钮能否打开「赞赏弹窗」，扫码显示 Entity 的赞赏码

## 四、固定线上域名（可选）
- 默认二维码地址取 `location.origin + location.pathname`，部署后自动正确，无需修改。
- 如想绑定自定义域名：在 `index.html` 搜索 `const SITE_BASE = "";`，在引号里填入
  `https://你的域名/` 即可，海报与分享文案里的链接都会使用该地址。

## 五、特性备注
- 题库 21 题 + 快速 12 题，结果、票根、留言墙、票根册、提示音均存 `localStorage`
- 票根海报、心电图、毁灭博士审判、时间胶囊、复仇者 6 倒计时、打赏弹窗全部前端实现
- 打赏完全自愿，入口在首页底部、结果页横幅、全站左下角悬浮按钮
- 免责声明：原创戏仿娱乐内容，与漫威影业、迪士尼无任何关联，仅供娱乐
- 背景音乐：Gymnopédie No.1 — Kevin MacLeod (incompetech.com)，CC BY 4.0
