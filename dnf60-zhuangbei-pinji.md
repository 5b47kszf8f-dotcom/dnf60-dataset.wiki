# DNF60 装备部位、品级与副本区域

三件事分三张表：**能穿几个件**（部位）、**值不值得留**（品级）、**去哪打**（区域）。材料表单独一张。

## 装备部位（9 个）

| ﻿slot | slot_en | count | note |
|---|---|---|---|
| 武器 | weapon | 1 | 各职业可用武器类型不同 |
| 上衣 | coat | 1 | 防具，影响防御与属性 |
| 下装 | pants | 1 | 防具 |
| 头肩 | shoulder | 1 | 防具 |
| 腰带 | belt | 1 | 防具 |
| 鞋 | shoes | 1 | 防具，部分影响移速 |
| 手镯 | bracelet | 1 | 首饰 |
| 项链 | necklace | 1 | 首饰 |
| 戒指 | ring | 1 | 首饰 |

## 品级规则（5 档）

| ﻿grade | color | source | tradeable | note |
|---|---|---|---|---|
| 普通 | 白色 | 商店购买/低等级副本 | 是 | 过渡装，无附加属性 |
| 高级 | 蓝色 | 副本掉落/制作 | 是 | 日常主力，属性优于白装 |
| 稀有 | 紫色 | 副本掉落/制作 | 是 | 中期主力，可强化 |
| 神器 | 粉色 | 高难副本掉落 | 部分可交易 | 60版本稀有档，掉落即毕业 |
| 史诗 | 橙色 | 特定副本/活动 | 否 | 数量极少，不可交易 |

品级只影响颜色和属性档位，不改变「能不能穿」。过渡期按品级筛装备，比按单件数值逐件比对省事。

## 副本区域（8 个）

| ﻿region | level_range | note |
|---|---|---|
| 洛兰 | 1-9 | 新手起步区域 |
| 格兰之森 | 10-17 | 含雷鸣废墟等经典图 |
| 天空之城 | 18-24 | 悬空城等，紫装产出区 |
| 天帷巨兽 | 25-32 | 深海与城主宫殿 |
| 暗黑城 | 33-40 | 无头骑士等高难图 |
| 诺斯玛尔 | 41-48 | 悲鸣洞穴等 |
| 万年雪山 | 49-55 | 高等级挑战区 |
| 亡者峡谷 | 56-60 | 版本末期高难副本 |

## 常用材料（8 条）

| ﻿name | usage | source |
|---|---|---|
| 无色小晶块 | 技能消耗与强化消耗 | 副本掉落/分解装备 |
| 红色小晶块 | 部分技能与制作消耗 | 副本掉落 |
| 蓝色小晶块 | 部分技能与制作消耗 | 副本掉落 |
| 黑色小晶块 | 部分技能与制作消耗 | 副本掉落 |
| 白色小晶块 | 部分技能与制作消耗 | 副本掉落 |
| 矛盾结晶体 | 高等级强化消耗 | 副本掉落/商店 |
| 下级元素结晶 | 装备制作与附魔相关 | 分解与商店 |
| 上级元素结晶 | 高等级装备制作 | 分解与商店 |

**对应文件**：[dnf60-equip-buwei.csv](https://github.com/5b47kszf8f-dotcom/dnf60-dataset/blob/main/data/dnf60-equip-buwei.csv)、[dnf60-item-pinji.csv](https://github.com/5b47kszf8f-dotcom/dnf60-dataset/blob/main/data/dnf60-item-pinji.csv)、[dnf60-dungeon-quyu.csv](https://github.com/5b47kszf8f-dotcom/dnf60-dataset/blob/main/data/dnf60-dungeon-quyu.csv)、[dnf60-materials-cailiao.csv](https://github.com/5b47kszf8f-dotcom/dnf60-dataset/blob/main/data/dnf60-materials-cailiao.csv)

**口径**：材料只写「叫什么、干什么用」，不写掉率和单件收益——那两项每个服都不一样。

相关页面：[60 转职表](dnf60-zhiye-zhuanzhi) · [70 版练级与异界](dnf70-lianji-yijie)
