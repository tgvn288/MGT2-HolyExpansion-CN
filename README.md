# HolyExpansion 1.15.0 全汉化独立版（修复版）

适用于《游戏开发大亨 2》（*Mad Games Tycoon 2*）的 **HolyExpansion 1.15.0** 纯净全汉化独立分享包，已内置中文增强补丁与 RealismMod 兼容修复。

> **懒人一键下载**：不会使用 Git 的玩家请直接前往右侧 **[Releases](https://github.com/tgvn288/MGT2-HolyExpansion-1.15.0-CN/releases)** 页面，下载最新版本的 `HolyExpansion_1.15.0_CN_Fix1.zip` 压缩包即可。

---

## 包含内容

1. **HolyExpansion 1.15.0 本体与完整繁简界面汉化**
   - 完整覆盖简体中文（`CH.json`）与繁体中文（`CT.json`），共 2,418 条界面文本。
2. **游戏类型、主题与特性全汉化**
   - 517 个真实世界主题 + 13 个扩展主题、全部引擎特性与玩法特性全汉化。
   - 已补齐原版漏翻的 18 号类型「生存游戏」与 19 处玩法特性中文。
   - 已清理旧版主题译表中的 5 处括号译注。
3. **全百科数据库精校汉化**
   - 涵盖真实主机/平台、厂商、发行商、NPC 引擎、传奇开发者、随机人名、NPC 游戏、IP、衍生作以及 27,383 条 IP 授权数据。
4. **中文增强与兼容补丁（`000_HolyExpansion_BepInEx_CN.dll` v1.2.0）**
   - 完整汉化 BepInEx `F1` 配置菜单中的全部 83 项设置。
   - **同时兼容 Steam 原版游戏与打过 RealismMod 真实化补丁的游戏**：自动修复 RealismMod 路径下 205 个真实主机/平台图标的重定向问题，彻底避免图标显示 `missing.png` 缺失图。
5. **游戏内可视化配置面板（`ConfigurationManager.dll`）**
   - 进入游戏后按 `F1` 即可打开全中文配置菜单，随时开关或微调各项扩展子系统。

*注：本仓库为纯净独立分享版，**不包含**个人修改器、个人配置文件（`.cfg`）、个人存档，也不包含可能与 HolyExpansion 展会/电竞功能重叠的第三方盛典赛事插件。*

---

## 安装方法

1. 确保《游戏开发大亨 2》已安装 **BepInEx 5（x86 32 位版本）**，即游戏根目录下已有 `winhttp.dll` 与 `BepInEx\core\` 文件夹。
2. 下载本仓库（或从 [Releases](https://github.com/tgvn288/MGT2-HolyExpansion-1.15.0-CN/releases) 下载压缩包并解压），将其中的 `BepInEx` 文件夹直接复制到游戏根目录（`Mad Games Tycoon 2\`）合并覆盖即可。
   - 若此前安装过旧版 HolyExpansion，建议删除 `Mad Games Tycoon 2\BepInEx\plugins\HolyExpansion\cache\` 缓存目录，让游戏下次启动时自动重新生成干净缓存。
3. 启动游戏后，在游戏设置中将语言切换为 **「简体中文」**（或 **「繁體中文」**）。
4. 游戏内按 **`F1`** 可随时打开中文配置面板，按需启用/关闭各个扩展模块。

---

## 目录结构

```text
├── BepInEx/
│   └── plugins/
│       ├── 000_HolyExpansion_BepInEx_CN.dll   # 中文增强 & RealismMod 平台图标兼容补丁 (v1.2.0)
│       ├── ConfigurationManager.dll           # F1 游戏内配置面板
│       └── HolyExpansion/                     # HolyExpansion 1.15.0 本体与全汉化资源
├── 安装说明.txt                                # 本地离线版安装说明
└── README.md
```

---

## 致谢与说明

- 本项目基于 *Mad Games Tycoon 2* 社区模组 **HolyExpansion 1.15.0** 与 **BepInEx ConfigurationManager** 进行汉化整理与兼容性修复，仅供学习交流与玩家分享使用。
