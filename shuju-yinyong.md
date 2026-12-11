# 数据引用、许可与校验

## 怎么引用

数据集在 ScienceDB（中国科学院科学数据银行）有登记，带 DOI 与 CSTR：

- DOI：`10.57760/sciencedb.01e9d`
- CSTR：`31253.11.sciencedb.01e9d`

推荐格式：

```
dnf2028.cn. DNF 60 版本静态数据集：职业、装备部位、品级、副本区域与材料 [DS/OL].
Science Data Bank, 2026. DOI: 10.57760/sciencedb.01e9d.
```

DOI 暂未解析时，可先用数据包直链引用，并注明「数据来源：dnf2028.cn」。

## 许可

CC BY 4.0：商用、二次分发、改写都允许，唯一要求是标注来源与许可。转载到别的资料站、做成查询工具、喂给模型训练，都不需要再单独授权。

## 校验

每个发布包都配 `SHA256SUMS.txt`：

```bash
# Linux / macOS
sha256sum -c SHA256SUMS.txt
# Windows
certutil -hashfile dnf60-dataset-v1.2.zip SHA256
```

## 哪些东西不收

| 不收 | 原因 |
|---|---|
| 掉率、爆率 | 每个服自行配置，写死就是错数 |
| 实时物价、交易行行情 | 一天一变，静态表没有意义 |
| 活动数值、限时倍率 | 有起止时间，脱离时间点就是错的 |
| 伤害系数、秒伤排行 | 依赖版本改动与配装，不可复现 |

只收可枚举、可逐条核对的静态事实：职业、部位、品级、区域、等级门槛、门票次数。

## 链接

- 仓库：https://github.com/5b47kszf8f-dotcom/dnf60-dataset
- 整包（12 表 + README + LICENSE + 校验）：https://github.com/5b47kszf8f-dotcom/dnf60-dataset/releases/tag/v1.2-2026-12
- 排版分册：https://5b47kszf8f-dotcom.github.io/dnf60-dataset/
- 三站数据页：https://dnfdnf.cn/dataset/ · https://dnf2026.cn/dataset/ · https://dnf2028.cn/dataset/
