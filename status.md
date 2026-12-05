# WineRadar 更新状态

本文件与 [完整商品目录](https://ataraxiary.github.io/wineradar-catalog/catalog.md)、[权威 JSON](https://ataraxiary.github.io/wineradar-catalog/catalog.json)、[机器状态](https://ataraxiary.github.io/wineradar-catalog/status.json) 来自同一份已保存快照。

| 字段 | 值 |
| --- | --- |
| 采集状态 | partial |
| 目录商品数 | 352 |
| 持久队列累计候选 ID 数 | 785 |
| 本轮页面观察到的唯一候选 ID 数 | 0 |
| 尚未验证详情的候选 ID 数 | 431 |
| 历史已验证详情商品数 | 352 |
| 历史已验证库存 SKU 数 | 670 |
| 本轮成功更新 | 4 |
| 本轮公开接口恢复成功 | 0 |
| 本轮详情成功率 | 66.7% |
| 本轮运行耗时 | 358 秒 |
| 本轮已验证库存 SKU 数 | 6 |
| 本轮失败 | 2 |
| 本轮不适合公开目录的商品 | 9 |
| 价格保密待复查候选 ID 数 | 80 |
| 当前库存未知商品数 | 348 |
| 历史库存已失效的商品数 | 348 |
| 保留历史数据 | 是 |
| 商品目录快照时间（北京时间） | 2026/12/5 17:14:10 +08:00 |
| 最近成功采集时间（北京时间） | 2026/12/5 17:14:10 +08:00 |
| 最近采集结束时间（北京时间） | 2026/12/5 17:14:10 +08:00 |
| 数据新鲜度界限（北京时间） | 2026/12/6 11:14:10 +08:00 |
| 最近采集运行链接 | [GitHub Actions](https://github.com/Ataraxiary/wineradar-catalog/actions/runs/47502560924) |

## 本轮失败或未入库记录

| 商品 ID | 代码 | 原因 | 时间（北京时间） |
| --- | --- | --- | --- |
| 190491 | response_timeout | Timed out waiting for detail+inventory; no transport failure reported | 2026/12/5 17:09:32 +08:00 |
| 197948 | response_timeout | Timed out waiting for detail+inventory; no transport failure reported | 2026/12/5 17:10:56 +08:00 |
| 197959 | price_not_public | Public page does not display a product price | 2026/12/5 17:11:40 +08:00 |
| 197970 | price_not_public | Public page does not display a product price | 2026/12/5 17:11:52 +08:00 |
| 197982 | price_not_public | Public page does not display a product price | 2026/12/5 17:12:05 +08:00 |
| 197998 | price_not_public | Public page does not display a product price | 2026/12/5 17:12:28 +08:00 |
| 198002 | price_not_public | Public page does not display a product price | 2026/12/5 17:12:40 +08:00 |
| 197755 | price_not_public | Public page does not display a product price | 2026/12/5 17:12:52 +08:00 |
| 198028 | price_not_public | Public page does not display a product price | 2026/12/5 17:13:04 +08:00 |
| 195232 | price_not_public | Public page does not display a product price | 2026/12/5 17:13:16 +08:00 |
| 198279 | price_not_public | Public page does not display a product price | 2026/12/5 17:13:51 +08:00 |

## 本轮发现入口

| 入口 | 观察到的候选数 | 入口错误 |
| --- | --- | --- |
| 现货速发 | 0 | 无 |
| 普通商城 | 0 | discovery_navigation_failed |

## 已验证详情商品的产国

| 产国 | 商品数 |
| --- | --- |
| 法国 | 124 |
| 意大利 | 100 |
| 澳大利亚 | 31 |
| 新西兰 | 26 |
| 西班牙 | 23 |
| 智利 | 19 |
| 德国 | 16 |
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
