# 说明

本仓库仅存储游戏文件名的哈希映射名／文件名映射信息。

部分游戏没有收录，是因为它们用的是老 krkrz 加密，不是 HXv4 与 CXDEC 加密。

## 进度总览

| 会社 | 作品 | steam | HF | 其他 |
| --- | --- | --- | --- | --- |
| Yuzusoft | 魔女的夜宴 (SanobaWitch) | ✅ 完成（99.965%，剩 17 条） | 无 | — |
| Yuzusoft | 星光咖啡馆与死神之蝶 (CafeStella) | 99.886%（剩 55 条） | 99.931%（剩 28 条） | — |
| Yuzusoft | 天使纷扰 (TenshiSouzou) | 无 | ✅ 完成（99.959%，剩 24 条） | — |
| Yuzusoft | 吸血鬼爱搞事 (DRACU-RIOT!) | 99.731%（剩 131 条，含 adult 补丁） | 99.731%（剩 131 条） | — |
| Yuzusoft | 蜜雪冰城 (LimeLight Lemonade Jam) | — | — | ✅ 完成（99.973%，剩 16 条） |
| Sister Position | ド田舎兄妹 (SisterPosition / sickly_days) | 72.70%（剩 1 884 条） | 72.69%（剩 1 885 条） | JP 73.65%（剩 4 024 条） |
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
- **HF 版本**：恢复进度 **99.931%**，剩余 28 个条目（28 处出现 / 27 个唯一哈希，含 1 个哨兵占位 `!warning.txt`）
  - `data` 17 处、`uipsd` 6 处、`bgimage` 3 处、`evimage` 2 处
  - HF 为全年龄发行，包内无 `adult`/`patch`/`patch_adult`；对应条目已并入 HF 版 lst

### 天使纷扰 ✅ 完成

`TenshiSouzou`

- **steam 版本**：无
- **HF 版本**：恢复进度 **99.959%**，剩余 24 个条目
  - `adult` 11 个（10 张 1920×1080 的 R18 CG PNG + 1 个 157 B 占位）
  - `upgrade` 2 个（1 张 1 MB PNG + 1 个占位）、`data` 3 个（`sound` 2 个 ogg + 1 个占位）
  - 其余为各包 157 B 警告占位（`adult2`/`adult3`/`evimage`/`fgimage`/`image` 各 1）
- 说明：该作 HF 版为全年龄发行 + 独立 R18 补丁包（`adult`/`adult2`/`adult3`/`upgrade*`），
  `data.xp3` 内含 `bgimage`/`sdmotion`/`scenario/transitions` 等目录；
  剩余的 10 张 CG 与 2 个音效即使 KrkrDump 全程 dump 也未抓到，索引中亦无名，属包内残留条目。

### 吸血鬼爱搞事

`DRACU-RIOT!`

- **steam 版本**：恢复进度 **99.731%**，剩余 131 个条目（含 adult 补丁）—— 与 HF 版**内容完全一致**（同为 40 957 条，仅密钥与部分包字节不同），共用同一份 lst
- **HF 版本**：恢复进度 **99.731%**，剩余 131 个条目
  - 基础包：40 850 / 40 955（99.744%），剩 105
    - `upgrade3` 10 个（6 个 wmv 715 MiB + 4 个 mkv 516 MiB）
    - `video` 5 个（3 个 wmv 311 MiB + 2 个 mkv 92 MiB）
    - `upgrade2` 35 个 ogg、`data/sound` 18 个 ogg
    - `data/font` 8 个、`data/uipsd` 7 个 tjs + 4 个 func + 7 个 tlg
    - 其余零散（含各包 157 B 警告占位）
  - **adult 补丁**（HF/Steam 通用，`adult.xp3` + `adult2.xp3`）：7 722 / 7 748（99.664%），剩 26
    - 均为 `adult.xp3` 内的 `@initscene` 翻译片段与 2 个章节表，共 0.6 MiB
- 说明：HF 版视频为多语言（`cn_/en_/tw_` + `_FIX` 命名），EP 视频命名与 Steam 版不同；剩余 13 个视频在任何脚本与 dump 中都无引用

### 蜜雪冰城 ✅ 完成

`LimeLight Lemonade Jam`（`limelight_lj.exe` / `LLLJ`）

- **JP 版本**（`LLLJ_jp.lst`）：恢复进度 **99.973%**（60 118 / 60 134 条），**体积 100.00%**（7.28 / 7.28 GiB）
  - 13 个包全解：`voice.xp3` 48 323、`voice2.xp3` 7 096、`data.xp3` 1 921、`fgimage.xp3` 1 256、`evimage2.xp3` 580、`evimage.xp3` 108、`uipsd.xp3` 174、`scn.xp3` 138、`bgimage` 229、`bgm` 198、`image` 102、`video` 9（`yuzu_0012t_ai.xp3` 为 AI 翻译补丁，非 MadoCrypt，跳过）
  - 主要名字来源：**dump 树 57 938 个真名**（`【KRKR】青柠星光·柠檬果酱 (2)\dump`，58 083 个文件）+ 仓库原有 lst 61 311 条
  - 命名规律：语音 `<前缀>_<3位场景>_<4位行>.ogg`（`anj_000_0001.ogg`）、`bgm<NN>.opus`、`bgm<NN>.mchx`、`ev<NN><a|b>.pimg`、`thum_ev<NN>.psb/png`
- 剩余 16 条（清单见 `LLLJ_jp.leftover.txt`）：8 个 `voice` ogg、4 个 `voice2` ogg、4 个 `uipsd` 配置
  - 已证实为**孤儿文件**：327 个剧本 PSB 共引用 31 546 个语音 id，其中找不到文件的仅 38 个，而这 38 个与这 16 条 0 命中 → 这 16 条在全部剧本中无任何引用，运行时也不会加载
  - 索引规律：`voice` 的 44664→44839、`voice2` 的 6972→7077 均按 **+35** 递增（每场景块 35 项，缺每块中同一行的那条）
  - 已试尽：全场景 × 全行号 14 411 000 个候选、块内行号断档反推、剧本 id 差集，全部 0 命中
- lst 规模：**61 312 文件 + 24 目录**（61 336 行，5 205 110 字节，反算 0 错）

## Sister Position

### ド田舎兄妹

`sickly_days`（Steam 名：痴情哥哥与病弱妹妹的乡间生活）

- **steam 版本**（`sickly_days_steam.lst`）：恢复进度 **72.70%**（5 016 / 6 900 条），体积 **79.00%**
  - 覆盖来源：解包自带真名 986 → provider 链 1 042 → PBD `layer_id` 483 → PSB 语音 id 1 427 → PSB 全字符串穷举 2 479 → dpak 清单 36 → 字体 1 → **剧本名网格 35**
- **HF 版本**（`sickly_days_HF.lst`）：恢复进度 **72.69%**（5 016 / 6 901 条），体积 **79.00%**
  - 与 Steam 版条目几乎同构（`data.xp3` 1 409 vs 1 408、`voice.xp3` 同为 1 457），Steam lst 直接覆盖
- **JP 版本**（`sickly_days_jp.lst`）：恢复进度 **73.65%**（11 250 / 15 274 条），体积 **75.46%**
  - 13 个包全解：`voice.xp3` 6 540、`evimage.xp3` 1 995、`data.xp3` 1 834、`patch@r785~r1071` 5 个、`patch_append1~5`
  - 语音爆破 `v_<前缀>_<5位>.ogg`（20 前缀 × 0–99999 步长 10）命中 **5 024** 条 → 语音覆盖率 99%
  - provider 链 +208、PSB 字符串 +189、**剧本名 `unencrypted` 树 +144**、**dpak 基名+数字后缀 +55**（后者把体积覆盖率从 59% 拉到 75%，因为 dpak 都是几十 MB 的大件）
- **剧本命名规律（本轮新破解）**：`<前缀>_<类型>_<NNN>.txt.scn`
  - JP：`bsis_ev_001.txt.scn`、`bsis_end_001.txt.scn`、`bsis_badend.txt.scn`；Steam/HF：`steam_ev_001.txt.scn`
  - 来源：三份 `unencrypted/` 明文树（HF 43 个、JP 153 个、Steam 43 个文件），再用 `bsis/steam × ev/sx/rf/end/badend × 001–999` 网格补全（125 万组）
- **R18 补丁**（`patch_append1~5`，**三版通用**）：已并入三份 lst 的统计
- lst 规模：steam/HF **15 684 行**，JP **21 194 行**；反算全部 0 错，前人原 11 115 条全部保留
- 挖到的命名规律：
  - 语音 = `v_<4字母角色>_<5位数字>.ogg`（`v_asmi_56820.ogg`，数字按 10 步进），出自 PSB 的 `"voice"` 字段
  - 环境音 = `<数字>_<日文名>_loop.ogg`（`2005_空調01_loop.ogg`）
  - 立绘切片 = `_clip<字母><数字>...png`、dpak = `<场景>__<6位随机>.dpak`
- 工具要点：`hxv4_unhash_tools` 自带的 FreeMote 4.x **解不开本作 PSB**，必须用 `Ulysses-FreeMoteToolkit-v4.9.0`（162/162 成功）
- 剩余 1 919：其中 1 259 个是 `psb://…dpak/…` 资源清单（只涉及 36 个 dpak 基名，命名规则未明）、249 个 `/` 开头 UTF-16 文本、74 个 psb、72 张 png、33 个 TJS2 等

## Sweet & Tea

### 永不枯萎的世界与终结之花

`TheRainbowAppearsAfterFloweringRain`

- **steam 版本**：恢复进度 **98.69%**，剩余 231 个条目
- **HF 版本**：处理中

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
