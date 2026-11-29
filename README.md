# auto_feed by YzYY 专属优化版

> PT 一键转种（重发布）油猴脚本 —— YzYY 定制分发版
> **原版作者：[tomorrow505](https://github.com/tomorrow505/auto_feed_js)｜许可：GPL-3.0**

---

## 为什么搬到这里

原来脚本托管在 Greasyfork（油叉）。**Greasyfork 已屏蔽中国大陆访问**，会员打不开安装页、也收不到更新。
所以本仓库接手分发：源码仍在 GitHub，安装与更新走 **jsDelivr 国内 CDN**（能直连，不用翻墙）。

---

## 一、安装（新用户）

**第 1 步：装油猴（Tampermonkey）**

- Chrome / Edge：应用商店搜索 `Tampermonkey` → 安装
- 打不开扩展商店，就装 Tampermonkey 官方离线包（.crx / .zip），或换用带扩展商店的浏览器

**第 2 步：点下面这个链接装脚本**

👉 **https://cdn.jsdelivr.net/gh/mxl1983413/auto-feed-yzyy@main/auto_feed.user.js**

会跳到 Tampermonkey 的安装页 → 点「安装」。

**装不上时的备用链接**（按顺序试，哪个通用哪个）：

1. `https://cdn.jsdelivr.net/gh/mxl1983413/auto-feed-yzyy@main/auto_feed.user.js` ← 首选
2. `https://raw.githubusercontent.com/mxl1983413/auto-feed-yzyy/main/auto_feed.user.js`
3. `https://github.com/mxl1983413/auto-feed-yzyy/raw/main/auto_feed.user.js`

**实在都打不开**：在本页右上角点绿色 `Code` → `Download ZIP`，解压出 `auto_feed.user.js`，
拖进浏览器窗口 → Tampermonkey 会弹安装页 → 点「安装」。

---

## 二、从油叉旧版迁移过来（老用户必看）

**装了旧版的人不会自动收到这次迁移**——油猴的更新地址是安装那一刻就写死在库里的，指向的还是油叉。
所以必须**手动装一次**上面第 2 步那个链接：

- Tampermonkey 会提示「已存在同名脚本，是否替换」→ 选**替换/更新**
- 你的设置（站点启用状态、排序、图床配置）都存在油猴本地，替换脚本不会丢
- 换完之后，以后有新版本会自动从 GitHub 更新，不再依赖油叉

---

## 三、更新

**自动**：脚本头部已写死 `@updateURL`，油猴会定期检查 GitHub（经 jsDelivr），有新版本会提示更新。

**手动**：

- 点油猴图标 → 本脚本 → 「检查更新」
- 或直接重新点一次安装链接（同版本会提示无需更新）

> ⚠️ jsDelivr 有缓存，新版本推送后最多 12 分钟~12 小时内生效。着急就点安装链接强制拉取。

---

## 四、版本

| 版本 | 日期 | 主要变化 |
|---|---|---|
| **2.1.4.9** | 2026-11-29 | 修复转种后正文末尾「MediaInfo 参数」重复出现两个（同一段 MediaInfo 各保留一份，不同内容不合并） |
| 2.1.4.8 | 2026-11-07 | 新增 HDW（HDWinG）站点：导入分类映射 + 详情页解析（标题/副标题/基本信息/海报/种子链接）；分发渠道迁移到 GitHub |
| 2.1.4.6 | 2026-10-18 | 转种去界面杂项（副标题剥离）、分享说明/字幕说明顺序 |
| 2.1.4.3 | 2026-09-24 | YzYY 转种 7 项修复 |
| 2.1.4.2 | 2026-08-26 | HHClub 转种 4 项适配 |

完整更新日志见脚本头部注释块（`// ==UserScript==` 下方「日志：」段落）。

---

## 五、常见问题

**装了没反应？**
脚本在 PT 详情页 / 发种页才生效。打开某站点的种子详情页，右上或标题下方会出现「转发种子」面板；
没有就按 F12 看 Console 有没有红字，把报错发到论坛。

**分类全空 / 转种后板块不对？**
YzYY 转种按钮会弹「选择目标板块」下拉框，手动选一下即可（自动判断偶有误判）。

**会不会把我的 passkey 传出去？**
不会。脚本只在你浏览器里读写页面，种子文件通过你自己的登录态下载 → 上传到目标站，不经过任何第三方服务器。

---

## 六、许可

本脚本是 [tomorrow505/auto_feed_js](https://github.com/tomorrow505/auto_feed_js) 的修改版，遵循 **GPL-3.0**。
再分发/修改请保留原作者署名与相同许可。
