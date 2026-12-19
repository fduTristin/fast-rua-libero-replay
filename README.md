# Fast-RUA × LIBERO

[打开双视角回放](https://fdutristin.github.io/fast-rua-libero-replay/) · [成功轨迹](success.csv) · [逐轮数据](turns.csv) · [汇总](stats.json)

[Fast-RUA-27B-RL](https://huggingface.co/Haodong082399/Fast-RUA-27B-RL/tree/5b1079a212feeb20c649c516d46acc64227d5a44) 在 [标准 LIBERO 四套验证任务](https://github.com/roboterax/Fast-RUA/blob/bba5aa2b754c86c197594027b56680a32a670ad8/src/fast_rua/envs/rua_harness/configs/libero_all_val.json) 上的独立采集。每个任务获得一次成功后即停止尝试，覆盖 **36 / 40** 个任务。覆盖数不能用于估计官方成功率。

| 套件 | 覆盖任务 | 动作轮数 | tokens / 动作轮 | tokens / 回复 | 单独运行 #00 耗时（秒） |
|---|---:|---:|---:|---:|---:|
| [Spatial](https://fdutristin.github.io/fast-rua-libero-replay/#libero_spatial_t0-i40) | 9/10 | 37 | 168.78 | 102.38 | 31.31 |
| [Object](https://fdutristin.github.io/fast-rua-libero-replay/#libero_object_t0-i40) | 10/10 | 40 | 172.30 | 99.88 | 27.53 |
| [Goal](https://fdutristin.github.io/fast-rua-libero-replay/#libero_goal_t0-i40) | 9/10 | 37 | 161.92 | 98.21 | 33.19 |
| [Long](https://fdutristin.github.io/fast-rua-libero-replay/#libero_10_t0-i40) | 8/10 | 72 | 170.15 | 113.44 | 51.98 |
| 全部 | 36/40 | 186 | 168.70 | 104.95 | 36.00 |

验证集共运行 78 次，按任务保留首次成功。验证统计只使用入选的验证轨迹。以下任务在官方验证初态 40–49 上未取得成功，未计入均值。

Long #03、Long #09、Goal #03、Spatial #04


## 每轮动作前生成了多少 token

299 次模型回复共生成 **31,379 tokens**，包括 Python 代码、参数、工具格式和结束符。按 vLLM 返回的 token ID 逐轮核对用量，排除 prompt。整体均值按实际轮数加权。

- 在 `turns.csv` 中，`move=1` 表示回复让仿真推进了至少一个控制步。一轮动作可以包含多个机器人指令。把前面连续的观测、定位和计算回复一并计入，得到 `through_move_tokens`，每轮平均 **168.70 tokens**。
- 前面未推进仿真的回复合计（`pre_move_tokens`）每轮平均 **60.37 tokens**，包含感知、计算等工具调用。推进仿真的那条回复平均为 **108.33 tokens**。所有模型回复的 `completion_tokens` 均值为 **104.95 tokens**。
- 独立思考模式关闭，服务报告的 `reported_reasoning_tokens` 合计为 **0**。每条回复在首次工具调用前生成的可见文字与分隔符记为 `prefix_tokens`。按动作轮累加后平均 **0.16 tokens**。去掉首尾独立空白符后，`visible_text_tokens` 合计 **28**，分布在 1 次回复中，平均每轮动作 **0.15 tokens**。`tool_format_tokens` 包含工具调用和格式分隔符。这些字段仅衡量生成的输出。

## 单条耗时

四套各取 #00、初态 40，逐条运行，均无其他 rollout 同时进行。服务已预热。以单条评测进程启动到退出的墙钟时间计，包含仿真初始化、生成、感知、执行和记录，排除模型及感知服务启动和离线视频编码。**均值 36.00 秒，中位数 32.25 秒**，其中模型请求累计平均 22.66 秒。这 4 条样本只代表表中所列任务。

在 `success.csv` 中筛选 `mode=solo` 并读取 `duration` 可复算单条耗时。`mode=pool` 为并发采集，单独列出。`model_s` 含请求往返时间，`cell_errors` 记录执行中可恢复的工具报错，排除环境成功终止信号。所有入选轨迹的评测结果和环境裁决均为成功，且评测错误列表为空。共有 2 条入选轨迹在过程中出现过工具报错，模型随后完成了任务，回放保留完整反馈。


## 验证集外的补跑记录


仅对验证集未成功的任务尝试初态 0–39，补跑共 160 次，得到 0 条成功记录。补跑结果独立记录，均未计入验证统计。以下任务的 50 个标准初态均已尝试，仍未得到成功记录。

`libero_10_t3`、`libero_10_t9`、`libero_goal_t3`、`libero_spatial_t4`

## 配置与回放

使用原生 Panda 控制器和相机，按验证初态 40–49 顺序尝试。8 张 A800 80 GB PCIe 分为 4 个 TP 2 实例，每实例至多同时运行 5 条，共享 SAM3 感知服务。vLLM 0.28.0，BF16，温度 1.0，top_p 0.95，关闭推测解码。此机关闭 NCCL P2P 和 vLLM 自定义 all-reduce。

页面参考 [PEAR 回放](https://fdutristin.github.io/pear-libero-replay/)。快速回放按 20 Hz 播放实际控制状态的离线渲染。采集时间模式按实测回复和控制时间戳播放，模型按整轮返回。模型输出页展示可见文字、Python 调用及反馈。仓库只包含展示素材和统计数据。
