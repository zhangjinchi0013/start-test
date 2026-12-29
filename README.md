# start-test

用于 AISBench 定长推理压测的 Codex 技能。支持纯 P 调频、纯 D 稳态吞吐摸高、PD 配比计算和端到端验收。

## 安装

在终端运行以下命令，PowerShell 和 Bash 均可使用。

```sh
git clone https://github.com/zhangjinchi0013/start-test.git "$HOME/.codex/skills/start-test"
```

重新启动 Codex 后，在对话中输入以下示例。

> 使用 $start-test 计算 64K/1K、90% 前缀缓存场景的 PD 配比。单 P 全程 1.3 QPS，单 D 稳态 4.2 QPS，每个 P 占 1 个 Die，每个 D 占 2 个 Die。每张卡有 2 个 Die，最多用 8 张卡。只计算，不启动压测。

若此前已克隆本仓库，可运行 `git -C "$HOME/.codex/skills/start-test" pull --ff-only` 更新。若同名目录来自其他安装方式，请先核对本地改动，避免覆盖。

## 测试流程

新实验开始前，技能会主动询问尚未明确的配置。请分别说明每个 P 实例和每个 D 实例的并行策略，可自由描述。纯测也需说明辅助端。启用投机推理时，请提供方法和步数（如 DSpark-7），关闭时只需说明“关闭投机”。已指定或明确沿用的配置无需重复填写。

时延方面，纯 P 只确认 TTFT，纯 D 只确认 TPOT，端到端确认两项。回复“按默认”或 60 秒内未回复时，未指定的时延上限采用下表默认值。并行策略和投机配置不会因超时自动选定。也可以直接说“本次 TTFT < 8 s，TPOT 保持默认”。同一实验后续调档和复测沿用已确认的值。

| 流程 | 默认正式请求数 | 验收与选点 |
| :---: | :---: | :---: |
| [纯 P](references/pure-prefill.md) | 4 × 并发 | RR=0 时全程 TTFT avg < 上限的 80%（默认 8 s）则并发加 16，首次达到或超过该目标后固定并发。正 RR 均匀到达，根据实测情况选择倒数插值或二分法，最小粒度为 0.001 req/s。找到全程 TTFT avg 严格小于上限 80% 的最大 RR 时停止，使用同轮实测全程 QPS 计算配比。确认 P 饱和仍无法达到目标时停止并报告未达标。保留实际前缀命中率，默认省略 KV 均值和峰值 |
| [纯 D](references/pure-decode.md) | 10 × 并发 | 稳态 TPOT < 20 ms，比较稳态输出吞吐，正式结果表列出 D 端 KV Cache 均值和峰值 |
| [PD 配比](references/pd-ratio.md) | 无需发压 | 按物理卡数计算理论单卡吞吐 |
| [端到端](references/end-to-end.md) | 10 × 并发 | 同一稳态窗口同时满足两项时延要求，比较稳态单卡输出吞吐 |

纯 D 和端到端摸高时，以当前最高达标并发点为中心，左右各验证至少两档。例如峰值在 C88，需检查 C86、C87、C89、C90，再结合 Running、Waiting、KV 和时延余量决定是否继续。峰值变化后重新补齐邻点。

完整规则见 [SKILL.md](SKILL.md)。实际发压需要自行准备兼容的 AISBench、`aisbench_test.py`、数据生成脚本、模型和可访问的推理服务。启动及排查服务时另需 `start-server` 技能。本仓库只提供压测技能和参考文档。
