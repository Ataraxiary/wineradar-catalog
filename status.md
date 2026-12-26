# WineRadar 更新状态

本文件与 [完整商品目录](https://ataraxiary.github.io/wineradar-catalog/catalog.md)、[权威 JSON](https://ataraxiary.github.io/wineradar-catalog/catalog.json)、[机器状态](https://ataraxiary.github.io/wineradar-catalog/status.json) 来自同一份已保存快照。

| 字段 | 值 |
| --- | --- |
| 采集状态 | failed |
| 目录商品数 | 369 |
| 持久队列累计候选 ID 数 | 1062 |
| 本轮页面观察到的唯一候选 ID 数 | 0 |
| 尚未验证详情的候选 ID 数 | 690 |
| 历史已验证详情商品数 | 369 |
| 历史已验证库存 SKU 数 | 695 |
| 本轮成功更新 | 0 |
| 本轮公开接口恢复成功 | 0 |
| 本轮详情成功率 | 0.0% |
| 本轮运行耗时 | 301 秒 |
| 本轮已验证库存 SKU 数 | 0 |
| 本轮失败 | 1 |
| 本轮不适合公开目录的商品 | 14 |
| 价格保密待复查候选 ID 数 | 128 |
| 当前库存未知商品数 | 369 |
| 历史库存已失效的商品数 | 369 |
| 保留历史数据 | 是 |
| 商品目录快照时间（北京时间） | 2026/12/22 15:41:02 +08:00 |
| 最近成功采集时间（北京时间） | 2026/12/22 15:41:02 +08:00 |
| 最近采集结束时间（北京时间） | 2026/12/26 15:23:18 +08:00 |
| 数据新鲜度界限（北京时间） | 2026/12/23 09:41:02 +08:00 |
| 最近采集运行链接 | [GitHub Actions](https://github.com/Ataraxiary/wineradar-catalog/actions/runs/51914444183) |

## 本轮失败或未入库记录

| 商品 ID | 代码 | 原因 | 时间（北京时间） |
| --- | --- | --- | --- |
| 196540 | response_timeout | Timed out waiting for detail+inventory; no transport failure reported | 2026/12/26 15:19:35 +08:00 |
| 196546 | price_not_public | Public page does not display a product price | 2026/12/26 15:20:21 +08:00 |
| 197985 | price_not_public | Public page does not display a product price | 2026/12/26 15:20:35 +08:00 |
| 197398 | price_not_public | Public page does not display a product price | 2026/12/26 15:20:47 +08:00 |
| 198036 | price_not_public | Public page does not display a product price | 2026/12/26 15:21:01 +08:00 |
| 196657 | price_not_public | Public page does not display a product price | 2026/12/26 15:21:13 +08:00 |
| 198028 | price_not_public | Public page does not display a product price | 2026/12/26 15:21:28 +08:00 |
| 198142 | price_not_public | Public page does not display a product price | 2026/12/26 15:21:41 +08:00 |
| 198148 | price_not_public | Public page does not display a product price | 2026/12/26 15:21:54 +08:00 |
| 198153 | price_not_public | Public page does not display a product price | 2026/12/26 15:22:07 +08:00 |
| 196706 | price_not_public | Public page does not display a product price | 2026/12/26 15:22:21 +08:00 |
| 198155 | price_not_public | Public page does not display a product price | 2026/12/26 15:22:34 +08:00 |
| 198073 | price_not_public | Public page does not display a product price | 2026/12/26 15:22:47 +08:00 |
| 198204 | price_not_public | Public page does not display a product price | 2026/12/26 15:23:00 +08:00 |
| 198209 | price_not_public | Public page does not display a product price | 2026/12/26 15:23:10 +08:00 |

## 本轮发现入口

| 入口 | 观察到的候选数 | 入口错误 |
| --- | --- | --- |
| 现货速发 | 0 | 无 |
| 普通商城 | 0 | discovery_navigation_failed |

## 已验证详情商品的产国

| 产国 | 商品数 |
| --- | --- |
| 法国 | 131 |
| 意大利 | 105 |
| 澳大利亚 | 32 |
| 新西兰 | 26 |
| 西班牙 | 26 |
| 智利 | 19 |
| 德国 | 17 |
| 美国 | 9 |
| 中国 | 5 |
| 匈牙利 | 4 |
| 南非 | 4 |
| 奥地利 | 2 |
| 斯洛伐克共和国 | 2 |
| 阿根廷 | 2 |
| 日本 | 1 |
| 葡萄牙 | 1 |

候选商品数不等于成功采集数。历史价格和最后验证时间可以用于筛选，库存“未知”不能当作实时在售。
