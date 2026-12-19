# WineRadar 更新状态

本文件与 [完整商品目录](https://ataraxiary.github.io/wineradar-catalog/catalog.md)、[权威 JSON](https://ataraxiary.github.io/wineradar-catalog/catalog.json)、[机器状态](https://ataraxiary.github.io/wineradar-catalog/status.json) 来自同一份已保存快照。

| 字段 | 值 |
| --- | --- |
| 采集状态 | failed |
| 目录商品数 | 365 |
| 持久队列累计候选 ID 数 | 985 |
| 本轮页面观察到的唯一候选 ID 数 | 147 |
| 尚未验证详情的候选 ID 数 | 617 |
| 历史已验证详情商品数 | 365 |
| 历史已验证库存 SKU 数 | 689 |
| 本轮成功更新 | 0 |
| 本轮公开接口恢复成功 | 0 |
| 本轮详情成功率 | 0.0% |
| 本轮运行耗时 | 423 秒 |
| 本轮已验证库存 SKU 数 | 0 |
| 本轮失败 | 2 |
| 本轮不适合公开目录的商品 | 13 |
| 价格保密待复查候选 ID 数 | 109 |
| 当前库存未知商品数 | 365 |
| 历史库存已失效的商品数 | 365 |
| 保留历史数据 | 是 |
| 商品目录快照时间（北京时间） | 2026/12/19 02:13:49 +08:00 |
| 最近成功采集时间（北京时间） | 2026/12/19 02:13:49 +08:00 |
| 最近采集结束时间（北京时间） | 2026/12/20 01:46:12 +08:00 |
| 数据新鲜度界限（北京时间） | 2026/12/19 20:13:49 +08:00 |
| 最近采集运行链接 | [GitHub Actions](https://github.com/Ataraxiary/wineradar-catalog/actions/runs/50518460625) |

## 本轮失败或未入库记录

| 商品 ID | 代码 | 原因 | 时间（北京时间） |
| --- | --- | --- | --- |
| 197787 | response_timeout | Timed out waiting for detail+inventory; no transport failure reported | 2026/12/20 01:41:38 +08:00 |
| 198063 | response_timeout | Timed out waiting for detail+inventory; no transport failure reported | 2026/12/20 01:43:01 +08:00 |
| 198067 | price_not_public | Public page does not display a product price | 2026/12/20 01:43:44 +08:00 |
| 198109 | price_not_public | Public page does not display a product price | 2026/12/20 01:43:56 +08:00 |
| 198133 | price_not_public | Public page does not display a product price | 2026/12/20 01:44:09 +08:00 |
| 189889 | price_not_public | Public page does not display a product price | 2026/12/20 01:44:20 +08:00 |
| 197639 | price_not_public | Public page does not display a product price | 2026/12/20 01:44:32 +08:00 |
| 198129 | price_not_public | Public page does not display a product price | 2026/12/20 01:44:43 +08:00 |
| 198166 | price_not_public | Public page does not display a product price | 2026/12/20 01:44:55 +08:00 |
| 198187 | price_not_public | Public page does not display a product price | 2026/12/20 01:45:07 +08:00 |
| 192743 | price_not_public | Public page does not display a product price | 2026/12/20 01:45:18 +08:00 |
| 198194 | price_not_public | Public page does not display a product price | 2026/12/20 01:45:30 +08:00 |
| 198202 | price_not_public | Public page does not display a product price | 2026/12/20 01:45:41 +08:00 |
| 195047 | price_not_public | Public page does not display a product price | 2026/12/20 01:45:53 +08:00 |
| 196297 | price_not_public | Public page does not display a product price | 2026/12/20 01:46:04 +08:00 |

## 本轮发现入口

| 入口 | 观察到的候选数 | 入口错误 |
| --- | --- | --- |
| 现货速发 | 16 | 无 |
| 普通商城 | 112 | 无 |
| 首页专题活动 | 3 | 无 |
| 分类·法国 | 10 | 无 |
| 分类·意大利 | 11 | 无 |

## 已验证详情商品的产国

| 产国 | 商品数 |
| --- | --- |
| 法国 | 130 |
| 意大利 | 104 |
| 澳大利亚 | 32 |
| 新西兰 | 26 |
| 西班牙 | 24 |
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
