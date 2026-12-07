# WineRadar 更新状态

本文件与 [完整商品目录](https://ataraxiary.github.io/wineradar-catalog/catalog.md)、[权威 JSON](https://ataraxiary.github.io/wineradar-catalog/catalog.json)、[机器状态](https://ataraxiary.github.io/wineradar-catalog/status.json) 来自同一份已保存快照。

| 字段 | 值 |
| --- | --- |
| 采集状态 | partial |
| 目录商品数 | 355 |
| 持久队列累计候选 ID 数 | 797 |
| 本轮页面观察到的唯一候选 ID 数 | 0 |
| 尚未验证详情的候选 ID 数 | 439 |
| 历史已验证详情商品数 | 355 |
| 历史已验证库存 SKU 数 | 673 |
| 本轮成功更新 | 5 |
| 本轮公开接口恢复成功 | 0 |
| 本轮详情成功率 | 71.4% |
| 本轮运行耗时 | 376 秒 |
| 本轮已验证库存 SKU 数 | 7 |
| 本轮失败 | 2 |
| 本轮不适合公开目录的商品 | 8 |
| 价格保密待复查候选 ID 数 | 89 |
| 当前库存未知商品数 | 350 |
| 历史库存已失效的商品数 | 350 |
| 保留历史数据 | 是 |
| 商品目录快照时间（北京时间） | 2026/12/7 17:58:42 +08:00 |
| 最近成功采集时间（北京时间） | 2026/12/7 17:58:42 +08:00 |
| 最近采集结束时间（北京时间） | 2026/12/7 17:58:42 +08:00 |
| 数据新鲜度界限（北京时间） | 2026/12/8 11:58:42 +08:00 |
| 最近采集运行链接 | [GitHub Actions](https://github.com/Ataraxiary/wineradar-catalog/actions/runs/47794211751) |

## 本轮失败或未入库记录

| 商品 ID | 代码 | 原因 | 时间（北京时间） |
| --- | --- | --- | --- |
| 191645 | response_timeout | Timed out waiting for detail+inventory; no transport failure reported | 2026/12/7 17:53:45 +08:00 |
| 197775 | price_not_public | Public page does not display a product price | 2026/12/7 17:54:28 +08:00 |
| 197549 | price_not_public | Public page does not display a product price | 2026/12/7 17:54:41 +08:00 |
| 197612 | request_failed | page.goto: Timeout 45000ms exceeded. | 2026/12/7 17:55:44 +08:00 |
| 197756 | price_not_public | Public page does not display a product price | 2026/12/7 17:56:12 +08:00 |
| 197987 | not_wine | Non-wine product omitted | 2026/12/7 17:56:24 +08:00 |
| 198045 | price_not_public | Public page does not display a product price | 2026/12/7 17:56:49 +08:00 |
| 198143 | price_not_public | Public page does not display a product price | 2026/12/7 17:57:22 +08:00 |
| 198145 | price_not_public | Public page does not display a product price | 2026/12/7 17:57:50 +08:00 |
| 198146 | price_not_public | Public page does not display a product price | 2026/12/7 17:58:21 +08:00 |

## 本轮发现入口

| 入口 | 观察到的候选数 | 入口错误 |
| --- | --- | --- |
| 现货速发 | 0 | 无 |
| 普通商城 | 0 | discovery_navigation_failed |

## 已验证详情商品的产国

| 产国 | 商品数 |
| --- | --- |
| 法国 | 125 |
| 意大利 | 101 |
| 澳大利亚 | 31 |
| 新西兰 | 26 |
| 西班牙 | 24 |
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
