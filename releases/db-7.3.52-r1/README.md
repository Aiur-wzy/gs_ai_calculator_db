# db-7.3.52-r1

本版与[原神拉表 1.0.8](https://github.com/Aiur-wzy/gs_ai_calculator/releases/tag/app-1.0.8)配套。使用 1.0.7 的用户请在应用内检查更新，同时升级程序与数据库。首次安装或离线安装可从[主程序下载页](https://aiur-wzy.github.io/gs_ai_calculator/)获取安装包。

- 银昼和春潮由状态未知改为已上线，安娜丝塔夏和达妮卡保留已上线标注。全库 534 个角色、武器和圣遗物套装中，450 个已上线，84 个状态未知。
- 两把原名「武器-长柄」的武器更新为吹葭（13518）和金滕之镗（13519）。两把武器及萍末、青枰的上线状态仍待核实。
- 更新萍末、魈、钟离、甘雨、刻晴、胡桃和申鹤等角色的部分技能或命座资料。复算涉及这些角色的旧方案时，请对照原方案核查技能等级、命座与触发条件。

## 兼容与复算

独立 App 按签名配对 16 加载本版。新版读取器同步更新了角色、装备与反应的来源映射。请勿用本版 SQLite 手动覆盖 1.0.7 的旧库。DSH 用户请在插件的「组件更新」中获取匹配的计算引擎与数据库，具体版本以插件渠道的签名清单为准。

与 [7.3.50](../db-7.3.50-r1/README.md) 相比，九张角色、技能、装备及关联表的主键均未增删。排除来源字段变动后，41 行内容变化，包括 14 行技能参数、14 项命座、1 条技能说明、2 个武器名称和 10 行武器效果名称或说明。保留 73 条附录及已有机制说明。本版星月反应资格目录包含 20 项受支持记录。

## 下载与核对

| 发行附件 | 字节 | SHA-256 |
| --- | ---: | --- |
| [db-7.3.52-r1.sqlite.gz](https://github.com/Aiur-wzy/gs_ai_calculator_db/releases/download/db-7.3.52-r1/db-7.3.52-r1.sqlite.gz) | 167,484,369 | `53c8f28da30f67c2673334cb9d89804c7416174f8c865b5cee6feb326093c90a` |
| [database-release-manifest.json](https://github.com/Aiur-wzy/gs_ai_calculator_db/releases/download/db-7.3.52-r1/database-release-manifest.json) | 18,752 | `44016fe86d3d0c6ee02697cb2e4d6ec94d6e4ba293569d8de601c3974a159c36` |

下载后可对照 [SHA256SUMS.txt](https://github.com/Aiur-wzy/gs_ai_calculator_db/releases/download/db-7.3.52-r1/SHA256SUMS.txt) 核实两个文件。解压所得 SQLite 共 676,245,504 字节，SHA-256 为 `bbd08c0b15ad0d613b78b03996ef45fca26d8e9861efb0f177008394d18ffb9c`。数据库版本序号为 12，[发行清单](database-release-manifest.json)记录的生成时间为 `2026-12-28T17:58:07.049934+00:00`。

## 来源和适用范围

资料来自 [YuanShenResources 的 OSCBWin7.3.52 快照](https://gitlab.com/GuraFoundation/YuanShenResources/-/commit/c8358b0778556b0b2fa4797281b9f9142d673ea1)，含测试服内容，仅供学习、研究和参考。上游提交时间为北京时间 2026 年 12 月 28 日 20:37:48。上线标注仅针对角色、武器及套装，采用未上线或状态未知的实体前需确认。详见[资料声明](../../docs/data-status-and-disclaimer.md)。
