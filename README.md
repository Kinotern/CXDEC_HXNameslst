# 说明

本仓库仅存储游戏文件名的哈希映射名／文件名映射信息。

部分游戏没有收录，是因为它们用的是老 krkrz 加密，不是 HXv4 与 CXDEC 加密。

## 进度总览

| 会社 | 作品 | steam | HF | 其他 |
| --- | --- | --- | --- | --- |
| Yuzusoft | 魔女的夜宴 (SanobaWitch) | ✅ 完成（99.965%，剩 17 条） | 无 | — |
| Yuzusoft | 星光咖啡馆与死神之蝶 (CafeStella) | 99.886%（剩 55 条） | 99.931%（剩 28 条） | — |
| Yuzusoft | 天使纷扰 (TenshiSouzou) | 无 | 处理中 | — |
| Yuzusoft | 吸血鬼爱搞事 (DRACU-RIOT!) | 处理中 | 处理中 | — |
| Yuzusoft | 蜜雪冰城 (LimeLight Lemonade Jam) | — | — | JP 处理中 |
| Sweet & Tea | 永不枯萎的世界与终结之花 (TheRainbowAppearsAfterFloweringRain) | 98.69%（剩 231 条） | — | JP 处理中 |

## Yuzusoft

### 魔女的夜宴 ✅ 完成

`SanobaWitch`

- **steam 版本**：恢复进度 **99.965%**，剩余 17 个条目
  - 16 个 157 B 警告占位
  - 1 个 768 B 的 R18 回想清单
- **HF 版本**：无

### 星光咖啡馆与死神之蝶

`CafeStella`

- **steam 版本**：恢复进度 **99.886%**，剩余 55 个条目
  - `adult` 29 个（28 张 280×157 缩略图 + 1 个 2.7 KB 文本）
  - `data` 15 个（`sound` 日文音效、`thum`、`image`）
  - `uipsd` 6 个（多为 5 字节空 ini/func）
  - `bgimage` 3 个、`evimage/sd` 2 个
- **HF 版本**：恢复进度 **99.931%**，剩余 28 个条目（含 1 个哨兵占位 `!warning.txt`）
  - `data` 18 个、`uipsd` 7 个、`bgimage` 4 个、`evimage` 3 个、其余各 1 个
  - HF 为全年龄发行，包内无 `adult`/`patch`/`patch_adult`；对应条目已并入 HF 版 lst

### 天使纷扰

`TenshiSouzou`

- **steam 版本**：无
- **HF 版本**：处理中

### 吸血鬼爱搞事

`DRACU-RIOT!`

- **steam 版本**：处理中
- **HF 版本**：处理中

### 蜜雪冰城

`LimeLight Lemonade Jam`

- **JP 版本**：处理中

## Sweet & Tea

### 永不枯萎的世界与终结之花

`TheRainbowAppearsAfterFloweringRain`

- **steam 版本**：恢复进度 **98.69%**，剩余 231 个条目
- **JP 版本**：处理中

## 问：lst 存储的是什么？

如下。

文件长哈希名示例：

```
C1F625E3A4BB508E082A52A8B032F4B3D2F34FF7FB3A30502574717DE6579126:!scnlist.txt
```

文件夹路径短哈希名示例：

```
6B00759063C1F50E:image/sys/
```

## 致谢

以下仓库提供了补充 lst，方便开展补充 lst 工作：

- <https://github.com/MLChinoo/ten_sz_hxnames>
- <https://github.com/MLChinoo/lllj_hxnames>
- <https://github.com/2778995958/gal_tachie_ai/blob/main/yuzu/HxNames-DR.lst>
- <https://github.com/2778995958/gal_tachie_ai/tree/main/krkr/HxNames-DTKD.lst>
- <https://github.com/MLChinoo/sanoba_hxnames>
