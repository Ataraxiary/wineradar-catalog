# WineRadar 更新状态

本文件与 [完整商品目录](https://ataraxiary.github.io/wineradar-catalog/catalog.md)、[权威 JSON](https://ataraxiary.github.io/wineradar-catalog/catalog.json)、[机器状态](https://ataraxiary.github.io/wineradar-catalog/status.json) 来自同一份已保存快照。

| 字段 | 值 |
| --- | --- |
| 采集状态 | failed |
| 目录商品数 | 369 |
| 持久队列累计候选 ID 数 | 1109 |
| 本轮页面观察到的唯一候选 ID 数 | 142 |
| 尚未验证详情的候选 ID 数 | 737 |
| 历史已验证详情商品数 | 369 |
| 历史已验证库存 SKU 数 | 695 |
| 本轮成功更新 | 0 |
| 本轮公开接口恢复成功 | 0 |
| 本轮详情成功率 | 0.0% |
| 本轮运行耗时 | 354 秒 |
| 本轮已验证库存 SKU 数 | 0 |
| 本轮失败 | 1 |
| 本轮不适合公开目录的商品 | 14 |
| 价格保密待复查候选 ID 数 | 130 |
| 当前库存未知商品数 | 369 |
| 历史库存已失效的商品数 | 369 |
| 保留历史数据 | 是 |
| 商品目录快照时间（北京时间） | 2026/12/22 15:41:02 +08:00 |
| 最近成功采集时间（北京时间） | 2026/12/22 15:41:02 +08:00 |
| 最近采集结束时间（北京时间） | 2026/12/31 07:38:01 +08:00 |
| 数据新鲜度界限（北京时间） | 2026/12/23 09:41:02 +08:00 |
| 最近采集运行链接 | [GitHub Actions](https://github.com/Ataraxiary/wineradar-catalog/actions/runs/52831539200) |

## 本轮失败或未入库记录

| 商品 ID | 代码 | 原因 | 时间（北京时间） |
| --- | --- | --- | --- |
| 191694 | response_timeout | Timed out waiting for detail+inventory; no transport failure reported | 2026/12/31 07:34:37 +08:00 |
| 197821 | price_not_public | Public page does not display a product price | 2026/12/31 07:35:18 +08:00 |
| 197888 | price_not_public | Public page does not display a product price | 2026/12/31 07:35:30 +08:00 |
| 197889 | price_not_public | Public page does not display a product price | 2026/12/31 07:35:42 +08:00 |
| 196529 | price_not_public | Public page does not display a product price | 2026/12/31 07:35:54 +08:00 |
| 192162 | price_not_public | Public page does not display a product price | 2026/12/31 07:36:05 +08:00 |
| 197942 | price_not_public | Public page does not display a product price | 2026/12/31 07:36:17 +08:00 |
| 197948 | price_not_public | Public page does not display a product price | 2026/12/31 07:36:29 +08:00 |
| 197959 | price_not_public | Public page does not display a product price | 2026/12/31 07:36:41 +08:00 |
| 197970 | price_not_public | Public page does not display a product price | 2026/12/31 07:36:54 +08:00 |
| 195311 | price_not_public | Public page does not display a product price | 2026/12/31 07:37:05 +08:00 |
| 197896 | price_not_public | Public page does not display a product price | 2026/12/31 07:37:19 +08:00 |
| 198008 | price_not_public | Public page does not display a product price | 2026/12/31 07:37:30 +08:00 |
| 198017 | price_not_public | Public page does not display a product price | 2026/12/31 07:37:42 +08:00 |
| 198027 | price_not_public | Public page does not display a product price | 2026/12/31 07:37:53 +08:00 |

## 本轮发现入口

| 入口 | 观察到的候选数 | 入口错误 |
| --- | --- | --- |
| 现货速发 | 15 | 无 |
| 普通商城 | 110 | 无 |
| 首页专题活动 | 4 | 无 |
| 分类·法国 | 11 | 无 |
| 分类·意大利 | 12 | 无 |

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
