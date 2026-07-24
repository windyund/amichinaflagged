# Am I Flagged as a China User by Claude?

一键检测你的浏览器指纹，判断 Claude（Claude Code / Claude.ai）是否会把
你标记为"中国用户"。**100% 本地运行，不上传任何数据。**

👉 [amichinaflagged.com](https://amichinaflagged.com)

---

## 为什么需要这个工具

Claude Code 从 v2.1.196 开始引入了地域检测机制，通过浏览器可见信号
（时区、语言、系统字体、代理配置等）判断用户是否位于中国大陆。
被标记后可能导致功能限制或账号风险。

这个工具在浏览器本地复现了相同的检测逻辑——你不需要装任何东西，
打开网页就能看到每一项信号的状态和最终评分。

---

## 检测信号（9 项）

| # | 信号 | 权重 | 说明 |
|---|---|---|---|
| 1 | 时区 | 26% | `Intl.DateTimeFormat` 检测 |
| 2 | 浏览器语言 | 20% | `navigator.language` |
| 3 | 系统语言列表 | 12% | `navigator.languages` |
| 4 | 中文字体 | 16% | 检测 SimSun、SimHei 等 |
| 5 | 键盘布局 | 6% | 中文输入法痕迹 |
| 6 | 屏幕色深 | 4% | 国内设备特征匹配 |
| 7 | 硬件并发数 | 4% | `navigator.hardwareConcurrency` |
| 8 | 触摸支持 | 4% | 移动端/平板设备特征 |
| 9 | 代理/VPN 检测 | 8% | WebRTC 泄露等间接信号 |

最后加权算出 **China User Score（0-100）**，分数越高，
被 Claude 标记为"中国用户"的可能性越大。

---

## 使用方法

### 网页版

打开 [amichinaflagged.com](https://amichinaflagged.com)，页面自动检测并显示结果。

### curl 命令行
curl https://amichinaflagged.com/api/check （会检测IP所属国家）
返回 JSON，适合集成到脚本或 CI 流程。

---

## 技术栈

- [Next.js](https://nextjs.org) — SSR 直出，搜索引擎友好
- 纯前端检测 — 无需后端服务，隐私安全
- 部署在 Vercel

---

## 隐私

所有检测在你自己的浏览器内完成，**数据不会上传到任何服务器**。
没有埋点、没有日志、不记录 IP。你可以打开浏览器开发者工具
验证网络请求。

---

