# 威软去广告（weiruan-ads）

[![GitHub stars](https://img.shields.io/github/stars/weiruankeji2025/weiruan-ads)](https://github.com/weiruankeji2025/weiruan-ads/stargazers) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE) [![官网](https://img.shields.io/badge/%E5%AE%98%E7%BD%91-weiruan.org-blue.svg)](https://weiruan.org)

智能视频广告拦截工具：油猴脚本 + Chrome 插件双版本，自动跳过/拦截主流视频站广告，去除广告后视频界面保持原样。

## 功能亮点

- 去除各大视频网站广告：优酷、爱奇艺、腾讯视频、哔哩哔哩、芒果TV、YouTube 等
- YouTube 广告智能跳过：自动点击跳过按钮 / 快进到广告结尾（检测 → 静音 → 跳转/16 倍速 → 点击跳过 → 恢复正常播放）
- 精准 CSS 隐藏只藏广告覆盖层，不误伤播放器；MutationObserver 实时检测新广告元素
- 网络请求拦截：拦截 doubleclick、googlesyndication 等广告服务器请求
- Chrome 插件带控制面板，可随时开关拦截、查看已拦截数量、重置统计
- 油猴版默认开启调试模式，控制台可看 `[威软去广告]` 日志（脚本中 `debug: true` 改 `false` 关闭）

### 支持的视频网站

| 网站 | 域名 | 支持程度 |
|------|------|----------|
| YouTube | youtube.com | 完整支持 |
| 哔哩哔哩 | bilibili.com | 完整支持 |
| 优酷 | youku.com | 完整支持 |
| 爱奇艺 | iqiyi.com | 完整支持 |
| 腾讯视频 | v.qq.com | 完整支持 |
| 芒果TV | mgtv.com | 基础支持 |
| 西瓜视频 | ixigua.com | 基础支持 |
| 搜狐视频 | sohu.com | 基础支持 |
| AcFun | acfun.cn | 基础支持 |
| 乐视 | le.com | 基础支持 |
| PPTV | pptv.com | 基础支持 |

## 安装 / 使用

### 方式一：油猴脚本（推荐）

1. 安装油猴扩展：Chrome/Edge 用 [Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)，Firefox 用 [Greasemonkey](https://addons.mozilla.org/firefox/addon/greasemonkey/)
2. 点击油猴扩展图标 → 添加新脚本
3. 复制 `userscript/weiruan-adblocker.user.js` 的内容并保存，访问支持的视频站即自动生效

### 方式二：Chrome 浏览器插件

1. 打开 `chrome://extensions/`，开启右上角「开发者模式」
2. 点击「加载已解压的扩展程序」，选择 `chrome-extension` 文件夹
3. 点击工具栏插件图标打开控制面板，可开关拦截、查看统计

### 注意事项

- 本工具仅用于学习和研究目的；部分视频网站可能需要 VIP 才能观看完整内容
- 广告拦截可能影响网站正常运营，请酌情使用；如遇问题可刷新页面或暂时禁用
- 视频网站更新广告机制后可能失效，请等待更新或在 Issues 反馈具体网站
- 当前版本 v1.1.0：修复 YouTube 广告处理导致画面空白、重写跳过逻辑、各站点独立处理模块

## 相关项目

- [威软科技工具集](https://weiruan.org/index.php/tools/) — 更多威软开源工具
- [全能下载工具](https://github.com/weiruankeji2025/weiruan-All-in-one-download) — 一键检测下载网页视频/音频/图片
- [网盘直链下载增强](https://github.com/weiruankeji2025/weiruan-Netdisk) — 百度/天翼/蓝奏/阿里/夸克等网盘直链

## License

[MIT](LICENSE) © 2026 weiruankeji2025
