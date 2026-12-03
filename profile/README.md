<div align="center">

<img src="https://raw.githubusercontent.com/Van-Zone/.github/main/profile/logo.png" width="140" alt="Van Zone">

</div>

# Van Zone

自己用的项目，能开源的部分都开源在这里。三摊东西：机器人、API、游戏。

## VanBot

多平台机器人方案，Node.js 实现。业务代码只面对统一的事件、消息段和会话能力，各平台的协议差异由适配器承担。

| 仓库 | 内容 |
| --- | --- |
| [VanBot](https://github.com/Van-Zone/VanBot) | 生态总览、市场清单、问题分流，从这里进 |
| [VanBot.Core](https://github.com/Van-Zone/VanBot.Core) | 框架内核：事件流水线、能力体系、插件与适配器管理、网页控制台、Windows 桌面端 |
| [VanBot.Adapter](https://github.com/Van-Zone/VanBot.Adapter) | 公开协议适配器，迁移中，当前随 Core 分发 |
| [VanBot.Plugin](https://github.com/Van-Zone/VanBot.Plugin) | 官方插件，迁移中，当前只有示例 |

## 词库

| 仓库 | 内容 |
| --- | --- |
| [txt-lexicon](https://github.com/Van-Zone/txt-lexicon) | 手机 txt 词库引擎：解析、执行、持久化，可脱离框架单独用 |
| [keyword](https://github.com/Van-Zone/keyword) | 基于 VanBot 的自定义词库插件 |
| [Van-Keyword-For-Web-API](https://github.com/Van-Zone/Van-Keyword-For-Web-API) | 词库 API 服务，带 WebUI |
| [Van-in-Go](https://github.com/Van-Zone/Van-in-Go) | Go 版幻鸢词库，兼容 OneBot v11 |

## 宿主工具

把别家的 DLL 插件跑在框架之外。只提供适配层，插件与运行库自备，各自的授权条件自行确认。

| 仓库 | 内容 |
| --- | --- |
| [mc-host](https://github.com/Van-Zone/mc-host) | 萌尘（mc）DLL 插件宿主 |
| [xlz-host](https://github.com/Van-Zone/xlz-host) | 小栗子（xlz）C# 插件宿主 |

## VanAPI

二次元图片相关的接口服务，[api.ziyi.site](http://api.ziyi.site)。仓库见 [VanAPI](https://github.com/Van-Zone/VanAPI)。

## VanGame

筹备中，还没有公开仓库。

## 文档

- 文档站：https://van-zone.github.io/Docs/
- QQ 群：1019070322

代码默认 AGPL-3.0，以各仓库的 LICENSE 为准。
