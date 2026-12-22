# WineRadar 更新状态

本文件与 [完整商品目录](https://ataraxiary.github.io/wineradar-catalog/catalog.md)、[权威 JSON](https://ataraxiary.github.io/wineradar-catalog/catalog.json)、[机器状态](https://ataraxiary.github.io/wineradar-catalog/status.json) 来自同一份已保存快照。

| 字段 | 值 |
| --- | --- |
| 采集状态 | partial |
| 目录商品数 | 369 |
| 持久队列累计候选 ID 数 | 1027 |
| 本轮页面观察到的唯一候选 ID 数 | 141 |
| 尚未验证详情的候选 ID 数 | 655 |
| 历史已验证详情商品数 | 369 |
| 历史已验证库存 SKU 数 | 695 |
| 本轮成功更新 | 3 |
| 本轮公开接口恢复成功 | 0 |
| 本轮详情成功率 | 75.0% |
| 本轮运行耗时 | 355 秒 |
| 本轮已验证库存 SKU 数 | 5 |
| 本轮失败 | 1 |
| 本轮不适合公开目录的商品 | 11 |
| 价格保密待复查候选 ID 数 | 132 |
| 当前库存未知商品数 | 366 |
| 历史库存已失效的商品数 | 366 |
| 保留历史数据 | 是 |
| 商品目录快照时间（北京时间） | 2026/12/22 15:41:02 +08:00 |
| 最近成功采集时间（北京时间） | 2026/12/22 15:41:02 +08:00 |
| 最近采集结束时间（北京时间） | 2026/12/22 15:41:02 +08:00 |
| 数据新鲜度界限（北京时间） | 2026/12/23 09:41:02 +08:00 |
| 最近采集运行链接 | [GitHub Actions](https://github.com/Ataraxiary/wineradar-catalog/actions/runs/51001436047) |

## 本轮失败或未入库记录

| 商品 ID | 代码 | 原因 | 时间（北京时间） |
| --- | --- | --- | --- |
| 196706 | response_timeout | Timed out waiting for detail+inventory; no transport failure reported | 2026/12/22 15:37:40 +08:00 |
| 198315 | price_not_public | Public page does not display a product price | 2026/12/22 15:38:21 +08:00 |
| 198330 | price_not_public | Public page does not display a product price | 2026/12/22 15:38:34 +08:00 |
| 198338 | price_not_public | Public page does not display a product price | 2026/12/22 15:38:44 +08:00 |
| 198360 | price_not_public | Public page does not display a product price | 2026/12/22 15:38:56 +08:00 |
| 198402 | price_not_public | Public page does not display a product price | 2026/12/22 15:39:19 +08:00 |
| 198431 | price_not_public | Public page does not display a product price | 2026/12/22 15:39:31 +08:00 |
| 198432 | price_not_public | Public page does not display a product price | 2026/12/22 15:39:44 +08:00 |
| 198433 | price_not_public | Public page does not display a product price | 2026/12/22 15:39:55 +08:00 |
| 194639 | price_not_public | Public page does not display a product price | 2026/12/22 15:40:19 +08:00 |
| 195002 | price_not_public | Public page does not display a product price | 2026/12/22 15:40:31 +08:00 |
| 198344 | price_not_public | Public page does not display a product price | 2026/12/22 15:40:43 +08:00 |

## 本轮发现入口

| 入口 | 观察到的候选数 | 入口错误 |
| --- | --- | --- |
| 现货速发 | 7 | 无 |
| 普通商城 | 115 | 无 |
| 首页专题活动 | 4 | 无 |
| 分类·法国 | 10 | 无 |
| 分类·意大利 | 11 | 无 |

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
