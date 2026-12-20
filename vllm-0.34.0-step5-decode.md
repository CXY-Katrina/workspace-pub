# vLLM 0.34.0 · Step-5-Preview D 节点解码异常排查与加速复现

**当前结论**　D 节点只观察到一次异常，发生在运行约 3.5 小时后。这个时间是单次观测值，不能当作平均复现周期。官方 0.34.0 已包含 #50053 的首帧跟踪修复。缓冲区被提前改写仍是可检验的假设，现场尚无证据证明发生了内存踩踏。

**建议先做**　在原始负载下保留异常现场，统计首帧大小及发送状态。随后在隔离环境依次测试零拷贝、接收延迟和两者组合。若原始首帧几乎都走复制路径，优先检查原始消息结构和发送对象，避免把人工制造的零拷贝异常误判为线上根因。

## 1. 现场记录

| 项目 | 已知情况 |
|---|---|
| 模型与版本 | Step-5-Preview，官方 vLLM 0.34.0 |
| 部署 | 多机、PD 分离、DP + EP、多 API Server，报错位于 Decode 节点 |
| 功能 | 已反馈启用 MTP、logprobs / prompt_logprobs。故障请求实际参数待核实 |
| 发生次数 | 1 次，运行约 3.5 小时后出现 |
| 尚缺证据 | 完整堆栈、出错进程及 rank、当时首帧长度、整数具体值、收发两端的同一条消息记录 |

原始报错如下。

```text
Expected `array | null`, got `int` - at `$[4]`
```

若堆栈落在 [core_client.py 的 EngineCoreOutputs 解码入口](https://github.com/vllm-project/vllm/blob/v0.34.0/vllm/v1/engine/core_client.py#L1245-L1253)，这里的解码指 API Server 解析 EngineCore 发来的 MessagePack 消息。要和模型生成 token 的 Decode 阶段区分开。先用完整堆栈确认解码目标，其他结构的 `$[4]` 可能指不同字段。

## 2. 第五个字段会被踩踏吗

[EngineCoreOutputs 和 UtilityOutput](https://github.com/vllm-project/vllm/blob/v0.34.0/vllm/v1/engine/__init__.py#L319-L365) 使用 `array_like=True`，按位置编码。下表索引从 0 开始。

| 索引 | 字段 | 判读要点 |
|---|---|---|
| 0、1、2、3 | engine_index、outputs、scheduler_stats、timestamp | outputs 和统计信息长度可变 |
| **4** | **utility_output** | 通常为 null，有值时为数组 `[call_id, failure_message, result]` |
| 5、6、7、8 | finished_requests、wave_complete、start_wave、weight_version | 对照后续字段的类型可帮助发现错位 |

**固定的是逻辑索引。** 第五个字段的字节偏移会随前面字段的长度变化。发送线程会复用承载首帧的 `bytearray`，扩容时底层地址也可能改变。不同进程里的相同虚拟地址不能证明共享内存。常规进程隔离下，另一 API Server 无法直接改写 EngineCore 私有的 Python 堆。

普通推理输出也会经过这个字段。即使没有 utility 调用，解码器仍可能在这里报错。正常的 null 编码是 `0xc0`，三元素数组通常以 `0x93` 开头。看到 int 只说明解析到该位置时读到了整数标记。可能是发送值异常、局部字节改变，或前面变长字段损坏导致解码错位。**不能把首帧第 5 个字节当成字段 4，也不能直接把整数解释为 call_id。**

## 3. 社区历史和版本核实

| 记录 | 与本次故障的关系 |
|---|---|
| [PR #50053](https://github.com/vllm-project/vllm/pull/50053) | 旧逻辑用多帧发送返回的最后一帧 tracker 判断首帧能否回收。末帧已复制、首帧仍在传输时，下一次编码可能覆盖首帧。PR 记录了偶发 logprobs 解码和张量形状异常，报错路径与本例不同。 |
| [Issue #24655](https://github.com/vllm-project/vllm/issues/24655) 和 [PR #44414](https://github.com/vllm-project/vllm/pull/44414) | 曾报告高负载下 MessagePack 损坏，提出每条消息使用新缓冲区。适合作为对照实验依据。 |
| [Issue #44486](https://github.com/vllm-project/vllm/issues/44486) | 报告外部扫描干扰内部 TCP 端口，表现为根级类型错误。只有现场出现异常连接、同时间扫描告警等证据时再优先查此项。 |
| [Issue #70417](https://github.com/vllm-project/vllm/issues/70417) | Step5 相关的 MTP GPU kernel 竞争，尚无证据表明它会改写本例 CPU 首帧。 |

目前检索到的公开记录中，未找到同时匹配 Step-5-Preview、官方 0.34.0 和 `$[4]` 的已确认同因案例。

### #50053 确实进入了 0.34.0

- [合并提交 6453fc0b](https://github.com/vllm-project/vllm/commit/6453fc0b8cb50668dceaf5839033b0a2a8fa7f7f) 于 2026-07-28 合入 main。[GitHub 提交比较](https://api.github.com/repos/vllm-project/vllm/compare/6453fc0b8cb50668dceaf5839033b0a2a8fa7f7f...v0.34.0?per_page=1) 显示该提交是 v0.34.0 标签 `62d4bc3c` 的祖先，behind_by 为 0。
- 已核对 [PyPI 官方源码包](https://pypi.org/project/vllm/0.34.0/#files) 的 SHA256。包内 `vllm/v1/engine/core.py` 与标签源码哈希相同，均为 `246bfaa944c6229aa5c75a66a0cfa94152014cfc1cb696a61e4bdbb1f5ac5bae`。
- 该版[单独跟踪首帧](https://github.com/vllm-project/vllm/blob/v0.34.0/vllm/v1/engine/core.py#L2372-L2387)，并在 [tracker 完成后回收 buffer](https://github.com/vllm-project/vllm/blob/v0.34.0/vllm/v1/engine/core.py#L2315-L2336)。发给 coordinator 的路径单独处理。无需重复打 #50053 补丁。

## 4. 复现前先保留证据

以下是测试建议，尚未在故障集群运行。优先使用隔离副本，保持原始路由、模型参数、并行拓扑、请求样本和随机种子一致。每轮保存配置差异，记录 pyzmq、libzmq、msgspec 版本和每个输出 socket 实际的 `copy_threshold`。

### 4.1 发送端

在 `vllm/v1/engine/core.py` 的 `process_output_sockets()` 中，对普通 API Server 输出路径做以下记录。

1. 在 `encoder.encode_into` 前检查 `outputs.utility_output` 是否为 None 或 UtilityOutput。若异常，记录类型、engine_index、client_index、timestamp 和进程号，追查入队前的构造逻辑。
2. 每 30 秒汇总消息数、消息数/秒、首帧长度 P50/P99/最大值、多帧比例、达到实际复制阈值的比例、发送返回时 `not tracker.done` 的比例、pending 峰值、复用次数。按 rank 和 client_index 分组。立即完成的 tracker 本身不能证明一定发生了复制。
3. 诊断轮可在发送前计算 `zlib.crc32(buffers[0])`，把时间、engine_index、client_index、帧数、长度和 CRC 放入有界环形日志。用引擎、路由、时间戳和消息顺序联合匹配，跨进程不要只凭地址或本地时钟匹配。若无法唯一对应，只标为待查。
4. 对进入 pending 的首帧，可在回收前再次计算 CRC。变化说明等待期间内容变了。两次相同仍无法排除 tracker 过早完成后发生覆盖。逐条 CRC 会影响时序，基线和对照组保持相同采集策略。

### 4.2 接收端

在 `vllm/v1/engine/core_client.py` 实际使用的同步或异步接收循环中，替换 `outputs = decoder.decode(frames)` 这一行。以下片段只在失败时复制首帧，保留原异常，不吞掉消息。

```python
import msgspec
import zlib

try:
    outputs = decoder.decode(frames)
except msgspec.DecodeError:
    raw = bytes(frames[0])
    logger.exception(
        "decode failed size=%d frames=%d crc32=%08x",
        len(raw), len(frames), zlib.crc32(raw),
    )
    try:
        obj = msgspec.msgpack.decode(raw)
        if isinstance(obj, list):
            def scalar(i):
                if i < len(obj) and type(obj[i]) in (int, float):
                    return obj[i]
                return None

            logger.error(
                "fields=%d types=%s engine=%r timestamp=%r utility_int=%r",
                len(obj), [type(v).__name__ for v in obj[:12]],
                scalar(0), scalar(3),
                obj[4] if len(obj) > 4 and type(obj[4]) is int else None,
            )
        else:
            logger.error("root_type=%s", type(obj).__name__)
    except msgspec.DecodeError:
        logger.exception("untyped MessagePack decode failed")
    raise
```

若需离线复盘，可在隔离环境将首次出错的 `raw` 写到受限目录，限制数量和留存时间。首帧可能包含请求标识、token 或其他业务数据，避免直接打印整帧。无类型解码仅用于看结构，无法重建附加帧中的张量。

## 5. 推荐的加速测试顺序

**先用 A 组建立基线，再按测量结果选路线。** 下表是首轮筛查预算。各组都从同一基线启动，只有明确标出的变量发生变化。短时间没复现不足以排除任何假设。

| 组别 | 唯一变化或组合 | 首轮时间 | 观察目标 |
|---|---|---:|---|
| A | 原配置、原流量，仅加观测 | 5～10 分钟 | 首帧分布、pending 比例、吞吐和各 rank 差异 |
| B | A + 输出 socket 的 copy_threshold 设为 0 | 20～30 分钟 | 增加首帧走零拷贝路径的机会 |
| C | A + 接收端每 100 条暂停 20 ms | 20～30 分钟 | 单独测试接收积压和背压 |
| D | B + C | 20～30 分钟 | 检查零拷贝与背压的交互 |
| E | 在最可疑组上交替改变并发或输出长度，每次只改一项 | 约 30 分钟 | 增加批次变化、完成事件和缓冲区长度变化 |
| F | 从能复现的组出发，仅禁止复用首帧 | 按消息数对齐 | 隔离复用因素 |
| G | 从能复现的组出发，保留复用，仅强制复制首帧 | 按消息数对齐 | 隔离首帧零拷贝因素 |

若 A 组几乎没有首帧达到默认阈值，先做 C 和原配置下的 E，B、D 作为人工压力实验。若现场多帧且大首帧比例高，优先做 B、C、D。资源允许时可在互相隔离的同配置实例上并行跑，避免共享瓶颈干扰结果。

### B 组 · 增加零拷贝机会

在 `core.py` 创建 `sockets` 之后、发送循环之前加入以下代码。只改发往 API Server 的 socket，保留 `copy=False, track=True`。

```python
for sock in sockets:
    logger.warning("original copy_threshold=%d", sock.copy_threshold)
    sock.copy_threshold = 0
```

[PyZMQ 的 copy_threshold](https://pyzmq.readthedocs.io/en/stable/api/zmq.html#zmq.Socket.copy_threshold) 默认通常为 64 KiB。设为 0 可取消小帧自动复制阈值，也会影响同一 socket 的附加帧。用 pending 比例和吞吐确认实际效果。该组独有的故障需要回到原阈值重新验证。

### C 组 · 增加接收积压

在异步 `process_outputs_socket()` 的循环外初始化 `count = 0`，在原有 `recv_multipart` 前插入以下代码。同步接收线程才使用 `time.sleep`。

```python
count += 1
if count % 100 == 0:
    await asyncio.sleep(0.020)
```

先看 pending 峰值和消息吞吐。没有明显变化时可试每 50 条暂停 50 ms。ZMQ 后台线程可能已完成传输，应用层暂停不保证延长首帧生命周期。若队列持续增长、超时或内存异常，停止该轮并恢复原配置。

### E 组 · 让 D 节点持续产生输出

- 保持原 PD 路由，先确认 P 节点和压测客户端没有限流。以 D 节点每秒输出消息数为优化目标，增加并发直到吞吐平台期。只增加请求排队时间没有帮助。
- 持续 Decode 组可试输入 128～512 tokens、输出 2048～4096 tokens，保持流式返回。测试请求可设 `ignore_eos=true`，确保总长度和 KV 占用在集群限制内。
- 并发变化组可用饱和并发的 100% 持续 10 秒、10% 持续 3 秒，循环执行。另开一轮按 30%、30%、30%、10% 混合输出长度 32、256、2048、4096。检查实际活跃请求数是否随之变化。
- 单独测试 logprobs。Chat Completions 可在服务端允许范围内试 `logprobs=true`、`top_logprobs=20`。测量首帧和附加帧各自大小。总数据量变大未必会让首帧跨过阈值。

### F / G 组 · 因果对照

F 组只把获取缓冲区的语句替换为 `buffer = bytearray()`，其余跟踪逻辑保留。G 组从能复现的配置重新开始，在 `_send_msg_tracking_payload` 内用以下代码替换原发送逻辑，保留附加帧发送方式和外层回收逻辑。

```python
more_flag = zmq.SNDMORE if len(buffers) > 1 else 0
socket.send(buffers[0], more_flag, copy=True)
if more_flag:
    socket.send_multipart(buffers[1:], copy=False)
return zmq.MessageTracker()  # 首帧已复制，返回已完成的空 tracker
```

先在测试镜像确认 `zmq.MessageTracker().done` 为真。不要直接把 `copy=True` 的发送返回值交给外层读取 `.done`。所有实验完成后撤销注入、恢复原始阈值与发送代码。

## 6. 如何判定下一步

| 观测结果 | 下一步 |
|---|---|
| 编码前已出现整数 | 查 UtilityOutput 构造、赋值和队列入队前后变化，优先追踪具体发送分支 |
| 发送前序列化快照已解析出错误字段 | 对比收发进程的 `EngineCoreOutputs.__struct_fields__` 和实际加载路径，检查编码及对象并发修改 |
| 唯一匹配的首帧收发 CRC 不同 | 优先检查发送后改写、消息配对和缓冲区生命周期，必要时逐字节比较两端快照 |
| 无类型解码成功且只有第五项是整数 | 记录整数、后续字段和消息类型，判断是否特定分支或结构错位 |
| 无类型解码也失败 | 留存受限样本，检查帧边界、长度和异常来源。仅 TCP 暴露时再结合连接日志排查外部干扰 |
| 仅 B/D 复现 | 说明人工零拷贝压力下存在异常。还要确认原负载也走该路径，并比对异常指纹 |
| 同等消息量下 F/G 多轮显著少报错 | 支持首帧复用或生命周期假设。恢复原配置再做一轮回切验证，控制吞吐变化 |
| 各通信组都无结果 | 保留原配置长跑，按 rank、API Server、请求完成和 MTP 状态分组。再单独关闭 MTP 对照 |

若 GPU 压测成本高，可另建 CPU 双进程回放，复用同版本编码器、首帧跟踪函数和解码器，按现场大小分布生成合成数据，保留多帧结构与 IPC/TCP 类型。用每路序号、校验值和字段类型验证消息。该实验能隔离通信问题，无法覆盖模型执行和 PD 调度。

**每轮至少记录**　实验组、配置差异、持续时间、rank、client_index、首帧总数、大首帧数、多帧数、发送后未完成数、pending 峰值、异常次数、异常路径及整数值。比较每百万条输出消息的异常数，同时报告总样本量。首次再现时先保存证据，再改参数。一次短跑无异常不能作为修复结论。
