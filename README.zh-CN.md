<div align="center">

# BenchMaxx

**以命名为中心的大语言模型评测基准**

*只看模型叫什么，不看它能做什么。*

[English](README.md) · [简体中文](README.zh-CN.md)

[![Conformance tests](https://github.com/shuiyue-cmyk/benchmaxx/actions/workflows/tests.yml/badge.svg)](https://github.com/shuiyue-cmyk/benchmaxx/actions/workflows/tests.yml)
![Protocol](https://img.shields.io/badge/protocol-v1.0-blue)
![Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)
![Contamination](https://img.shields.io/badge/data%20contamination-impossible-success)
[![License: MIT (No Anthropic)](https://img.shields.io/badge/license-MIT%20(No%20Anthropic)-lightgrey)](LICENSE)

</div>

> [!NOTE]
> BenchMaxx 是一个娱乐性质的基准测试，评测结果与模型能力毫无关系。不过它的方法论是完全认真的。

## 摘要

当前的大模型评测普遍面临数据污染、分数饱和、推理成本高和难以复现这四个问题。**BenchMaxx**
的做法是完全不运行被测模型，从而一次性避开这四个问题。BenchMaxx 对
[OpenRouter](https://openrouter.ai) 上所有可调用的文本模型，从两个相互独立的*命名能力*维度打分：

- **赛道 A：代际指数（Generation Index, GI）**：模型名称里代际数字的大小
  （`GPT-6.1` → 6.1，`Qwen3.8` → 3.8，`Kimi K3` → 3）。
- **赛道 B：名称长度（Nomenclature Length, NL）**：模型名称的字符数。

评分过程完全确定，不需要 API Key，不消耗任何 token，一分钟内跑完。每次评测都会重新生成下方榜单，并存档快照。

## 排行榜

<!-- BENCHMAXX:BEGIN -->
**快照日期：2026-12-19**　·　共评测 **307** 个可调用文本模型（263 个具备代际数字）　·　行业代际膨胀速度 **+0.41 代/年**

#### 赛道 A：代际指数（GI）Top 10

| 名次 | 模型 | 厂商 | 代际指数 GI | 名称长度 NL |
| --: | :-- | :-- | --: | --: |
| 🥇 1 | GPT-6.3 Astra | OpenAI | `6.3` | 13 |
| 🥈 2 | GPT-6.2 Astra | OpenAI | `6.2` | 13 |
| 🥈 2 | GPT-6.2 Astra Pro | OpenAI | `6.2` | 17 |
| 🥈 2 | GPT-6.2 Sol | OpenAI | `6.2` | 11 |
| 🥈 2 | GPT-6.2 Sol Pro | OpenAI | `6.2` | 15 |
| 6 | GPT-6.1 Sol | OpenAI | `6.1` | 11 |
| 6 | GPT-6.1 Sol Pro | OpenAI | `6.1` | 15 |
| 6 | GPT-6.1 Terra | OpenAI | `6.1` | 13 |
| 6 | GPT-6.1 Terra Pro | OpenAI | `6.1` | 17 |
| 10 | GPT-6 Astra | OpenAI | `6` | 11 |
| 10 | GPT-6 Astra Pro | OpenAI | `6` | 15 |
| 10 | GPT-6 Luna | OpenAI | `6` | 10 |
| 10 | GPT-6 Luna Pro | OpenAI | `6` | 14 |
| 10 | GPT-6 Sol | OpenAI | `6` | 9 |
| 10 | GPT-6 Sol Pro | OpenAI | `6` | 13 |

#### 赛道 B：名称长度（NL）Top 10

| 名次 | 模型 | 厂商 | 名称长度 NL | 代际指数 GI |
| --: | :-- | :-- | --: | --: |
| 🥇 1 | Gemini 3.1 Pro Preview Custom Tools | Google | 35 | `3.1` |
| 🥈 2 | Gemini 3.1 Flash Lite Preview | Google | 29 | `3.1` |
| 🥈 2 | Qwen3 235B A22B Instruct 2507 | Qwen | 29 | `3` |
| 4 | DeepSeek V4 Flash Vision Exp | DeepSeek | 28 | `4` |
| 4 | Qwen3 Coder 30B A3B Instruct | Qwen | 28 | `3` |
| 6 | Qwen3 30B A3B Instruct 2507 | Qwen | 27 | `3` |
| 6 | Qwen3 Next 80B A3B Instruct | Qwen | 27 | `3` |
| 6 | Qwen3 VL 235B A22B Instruct | Qwen | 27 | `3` |
| 9 | Qwen2.5 Coder 32B Instruct | Qwen | 26 | `2.5` |
| 10 | Qwen3 VL 30B A3B Instruct | Qwen | 25 | `3` |

全部模型的完整榜单见 [`results/LEADERBOARD.md`](results/LEADERBOARD.md)
<!-- BENCHMAXX:END -->

<p align="center">
  <img src="results/figures/vendor_champions.svg" alt="各厂商最佳模型：赛道 A 与赛道 B" width="100%">
</p>

<p align="center">
  <img src="results/figures/gi_over_time.svg" alt="图 1：代际指数随上架时间变化" width="49%">
  <img src="results/figures/gi_vs_nl.svg" alt="图 2：代际指数与名称长度" width="49%">
</p>

## 本期看点（2026-12-19）

1. **冠军从 26.9 降到 6.3。** 上期冠军 *Pareto 26.9* 已不在本期目录中。*GPT-6.3 Astra*
   以 6.3 夺冠，四款 GPT-6.2 并列第二。算上并列第十的六款模型，赛道 A 前十共 **15 席**，全归 OpenAI。
2. **倒数第一也是冠军。** 腾讯的 *Hy4* 在名称长度榜排第 **307**，却用 3 个字符写出了 4 代，
   以每字符 **1.33 代** 拿下命名效率冠军。
3. **名字长，冠军也当得久。** *Gemini 3.1 Pro Preview Custom Tools* 以 **35 个字符** 连续三期夺冠。
   去掉末尾的 ` Tools`，刚好剩 29 个字符，和本期两位亚军一样长。
4. **元素周期表也得写版本号。** *Gemini 4 Neon* 和 *Gemini Helium* 都有 13 个字符，在赛道 B 并列第 162。
   前者在赛道 A 得 4 分，后者没写代际数字，只能参加赛道 B。

对比 [10 月 17 日](data/snapshots/2026-10-17.json)和[本期快照](data/snapshots/2026-12-19.json)，
按模型标识统计，**53 个入榜，86 个离榜**，总数从 340 降至 307。离榜模型中有 2 个仍在目录中，
但没有可用端点。本期沿用协议 v1.0。

<details>
<summary>往期发现（2026-10-10 至 2026-10-17）</summary>

### 主要发现（首次评测，2026-10-10）

1. **日历版本号碾压全场。** *Pareto 26.10 Preview* 以 GI 26.1 夺得赛道 A 冠军，约为亚军
   （*GPT-6.1 Sol*，GI 6.1）的 **4.3 倍**。它的办法是直接用“年.月”当版本号，是古德哈特定律的教科书案例
   （见 [方法论 §8.2](METHODOLOGY.md#82-goodharts-law)）。
2. **Preview Custom Tools。** *Gemini 3.1 Pro Preview Custom Tools* 以 **35 个字符** 夺得赛道 B 冠军，
   亚军是三个并列 29 字符的模型。
3. **两个字符就够了。** *o3* 的命名效率（NE = GI / NL = 1.50）全场最高，两个字符承载了三代。
4. **代际通胀确实存在。** 全行业的版本号以 **每年 +0.45 代** 的速度上涨，阶跃星辰（+2.20/年）和
   SpaceXAI（+2.16/年）涨得最快。
5. **代际倒退也确实存在。** Meta（−1.13/年）和腾讯（−1.29/年）的代际速度为负。Meta 从
   *Llama 4* 换到了 *Muse Spark 1.x*。
6. **小数陷阱。** 按“十进制解释原则”，*Grok 4.20*（GI 4.2）排在前代 *Grok 4.3* 之后。
7. **拒绝编号者。** 332 个模型中有 40 个（12%）名称里没有代际数字，Cohere 和 Perplexity 的 GI 覆盖率均为 0%。

### 更新：2026-10-17

1. **小数陷阱反向生效。** *Pareto 26.10 Preview* 下架，换成了 *Pareto 26.9*。按十进制解释原则，
   从 26.10 变成 26.9 反而是**升级**：GI 从 26.1 涨到 26.9，继续拿下赛道 A 冠军。领先亚军
   （*GPT-6.1 Sol*，GI 6.1）的倍数扩大到 **4.4 倍**。
2. **名字短了，双冠到手。** 去掉 “Preview” 后，名称从 20 个字符缩短到 11 个。*Pareto 26.9*
   因此从 *o3* 手里夺走了命名效率冠军（NE **2.45**，o3 是 1.50）。
3. **Google 进入第 4 代。** *Gemini 4 Argon* 是 Google 第一个 GI 达到 4 的模型。
4. **Meta 不再编号。** 新上的 *Muse Spark Open* 和 *Muse Wonder* 名字里都没有代际数字。Meta 的
   GI 覆盖率降到 81%，代际速度仍是 −1.13 代/年。
5. **评测范围：** 340 个可调用模型（新增 14 个，下架 6 个，其中包括 *Claude Sonnet 4*）。
   14 个新名字全部按协议 v1.0 正确解析，规则没有任何改动。

</details>

## 方法概览

```
OpenRouter /models ──► 排除别名、路由器、        ──► 合并 :free / :batch ──► 验证至少 1 个
   （477 个条目）        非文本输出模型（−55）          变体（313 个模型）       在线端点（307 个通过）
                                                                                  │
                     ┌────────────────────────────────────────────────────────────┘
                     ▼
         规范名称  "OpenAI: GPT-5.6 Terra Pro (batch)"  ──►  "GPT-5.6 Terra Pro"
                     │
          ┌──────────┴───────────┐
          ▼                      ▼
   GI = 5.6（第一个数字，    NL = 17（Unicode 码点数）
   跳过 27B / 2507 /
   日期 / 8x22B）
```

完整的规范性说明见 **[METHODOLOGY.md](METHODOLOGY.md)**（英文），包括排除标准、提取规则、示例、排名规则和效度威胁。

## 复现结果

需要 Python 3.10 及以上版本，无需安装任何依赖。

```bash
git clone https://github.com/shuiyue-cmyk/benchmaxx.git
cd benchmaxx
```

```bash
python -m benchmaxx
```

程序会拉取最新快照、验证可调用性，并输出：

| 路径 | 内容 |
| :-- | :-- |
| `data/snapshots/YYYY-MM-DD.json` | 原始 API 快照和 endpoint 计数（复现依据） |
| `results/LEADERBOARD.md` | 全部赛道的完整榜单、厂商分析、DNQ 名单 |
| `results/latest.csv` / `latest.json` | 每个模型的得分与排名 |
| `results/figures/*.svg` | 图表（自动适配浅色/深色模式） |

离线复算本期快照，结果单独保存在 `build/replay`，保留现有榜单和说明文件。

```bash
python -m benchmaxx --snapshot data/snapshots/2026-12-19.json --out build/replay --no-readme
```

运行一致性测试：

```bash
python -m unittest discover -s tests -t .
```

## 常见问题

**GI 越高越好吗？**
按本基准的定义，是的。按其他任何定义，都不是。

**我喜欢的模型名字里没有数字怎么办？**
它会在赛道 A 被标记为 *未达资格（DNQ）*，但仍参加赛道 B。我们尊重它的选择。

**为什么 `Grok 4.20` 记为 4.2？**
见十进制解释原则（[方法论 §4.3](METHODOLOGY.md#43-decimal-interpretation-principle-dip)）。

**厂商能刷这个榜吗？**
能，改名就行。和其他基准不同，我们公开承认这一点。

**会加赛道 C：连字符密度吗？**
欢迎提 issue。任何协议变更都会提升协议版本号。

## 引用

```bibtex
@misc{benchmaxx2026,
  title        = {BenchMaxx: A Nomenclature-Centric Evaluation of Large Language Models},
  author       = {{BenchMaxx Contributors}},
  year         = {2026},
  howpublished = {\url{https://github.com/shuiyue-cmyk/benchmaxx}},
  note         = {Protocol v1.0}
}
```

## 许可证

[MIT（附 Anthropic 排除条款）](LICENSE)（禁止 Anthropic 及任何相关人员或关联方使用）。模型名称及元数据归各自所有者所有，均取自 OpenRouter 公开 API。本项目与 OpenRouter 及任何模型厂商均无关联。
