# bilibili增强

基于 [kokoryh/Sparkle](https://github.com/kokoryh/Sparkle) 的「哔哩哔哩增强」模块，适配哔哩哔哩国际版（iPhone）：

- 评论区/私信可使用已购买的表情包
- 首页右上角添加「消息」入口
- 「我的」页面默认保留创作中心版块
- 隐藏播放器的在线人数（全屏左下角和弹幕输入框里的「xx人正在看」）
- 屏蔽 App 自带的 HTTPDNS（包括 `dns.google`），避免部分连接绕过模块，让模块稳定生效
- **彻底解决大陆版的开屏广告** ：26/10/31 实测冷启动上百次，开屏广告出现次数为0

> 模块并不具备删除广告的能力，如果大陆版之前已经缓存了开屏广告（比如模块未启用时打开过它），则需要开着模块删除 App 后重装一次，或等待广告自然过期。

## 安装（Shadowrocket）

配置 → 模块 → 右上角 ＋，填入：

```
https://raw.githubusercontent.com/Komiyu313/bilibili-intl/main/bilibili-intl.sgmodule
```

安装前请关闭原作者的「哔哩哔哩增强」模块，避免重复处理。

## 参数

| 参数 | 取值与说明 |
| --- | --- |
| 开屏广告拦截 | 默认开启：解密B站图片服务器，拦截开屏广告<br>国际版可配置 `#` 为关闭以减少功耗 |
| 动态最常访问 | `auto`（默认）：仅当列表中存在直播状态时显示<br>`show`：始终显示<br>`hide`：始终隐藏 |
| 创作中心 | `0`：隐藏<br>`1`（默认）：显示，使用大陆版的宫格样式 |
| 消息入口 | `top`（默认）：首页右上角<br>`bottom`：底栏 |
| 过滤置顶评论广告 | `0`：关闭<br>`1`（默认）：开启 |
| 隐藏在线人数 | 默认开启，配置为 `#` 时关闭 |
| 空降助手 | 默认开启，配置为 `#` 时关闭<br>App 9.17 及以上版本改为在进度条上标出可跳过的片段，需手动点击章节跳转 |
| 空降助手域名 | 默认 `bsb.prts.cc`，获取空降数据的服务器<br>[服务器列表](https://github.com/BilibiliSponsorBlock/server_list/blob/main/data/servers.json) · [节点测速](https://nkbe.top/bilisponsorblock/speedtest.html) |
| 空降助手策略 | 默认直连（`DIRECT`），建议配置为代理策略 |
| 优化CDN | 默认开启，配置为 `#` 时关闭<br>开启后视频优先使用官方CDN，P2P节点替换为「自定义CDN」 |
| 自定义CDN | 默认腾讯云（`upos-sz-mirrorcos.bilivideo.com`），可选：<br>`upos-sz-mirrorali.bilivideo.com`（阿里云）<br>`upos-sz-mirrorhw.bilivideo.com`（华为云）<br>`upos-sz-mirrorcosov.bilivideo.com`（腾讯云海外）<br>`upos-sz-mirroraliov.bilivideo.com`（阿里云海外）<br>`upos-sz-mirrorhwov.bilivideo.com`（华为云海外） |
| 屏蔽P2P | 默认开启，配置为 `#` 时关闭 |
| 日志等级 | `1`：DEBUG<br>`2`：INFO<br>`3`：WARN<br>`4`（默认）：ERROR<br>`5`：OFF |

## 文件

- `bilibili-intl.sgmodule`：模块
- `bilibili.layout.js`：处理首页布局与「我的」页；其余接口仍使用原作者的脚本

## 许可

本项目派生自 kokoryh/Sparkle，以 GPL-3.0 发布，见 `LICENSE`。
