# 学习顺序（Learning Path）

目标：帮助你循序渐进地理解并掌握此仓库（`nanovllm`）的实现、运行与扩展点。

前置条件
- 安装 Python（建议 3.10+），并在虚拟环境中安装 `pyproject.toml` 中列出的依赖（如有）。

快速运行（用来验证环境）
```bash
python example.py
python bench.py
```

推荐学习顺序（逐步深入）

1. 入门与高阶概览（30–60 分钟）
   - 阅读 `README.md` 与 `pyproject.toml`，理解项目目标与依赖。
   - 查看并运行 `example.py`：观察如何初始化并调用库。
   - 任务：修改 example 的输入 prompt 并重跑，观察输出差异。

2. 项目结构与配置（20–40 分钟）
   - 阅读 `REPO_ANALYSIS.md`（已生成）以记住模块分布。
   - 打开并阅读 `nanovllm/config.py`，了解配置选项与默认值。
   - 任务：调整一个配置项（如解码参数或路径），并用 `example.py` 验证生效。

3. 工具与加载（30–60 分钟）
   - 阅读 `nanovllm/utils/loader.py`：理解权重/检查点如何加载到内存。
   - 阅读 `nanovllm/utils/context.py`：掌握推理上下文管理（缓存、会话）。
   - 任务：尝试用 loader 加载一个小模型片段（如果有示例权重），或增加打印以跟踪加载步骤。

4. 高层 API 与推理入口（45–90 分钟）
   - 深入 `nanovllm/llm.py`：这是对外使用的高层封装，查看模型加载、推理接口和上下文交互。
   - 阅读 `nanovllm/sampling_params.py`：理解可配置的采样参数如何影响输出。
   - 任务：调用不同的 `sampling_params` 配置，比较生成文本差异。

5. 引擎与执行流程（1–2 小时）
   - 阅读 `nanovllm/engine/llm_engine.py` 与 `model_runner.py`：理解请求如何被调度并在设备上执行。
   - 阅读 `scheduler.py` 与 `block_manager.py`：掌握并发推理与缓冲区管理策略。
   - 任务：在小样本上跟踪一次推理的调用路径（从 API 到层实现）。

6. 模型层实现（2–4 小时，分多次）
   - 按模块阅读 `nanovllm/layers/` 中的文件：`linear.py`、`attention.py`、`rotary_embedding.py`、`layernorm.py`、`activation.py`、`embed_head.py`。
   - 每读完一个文件，写小笔记：函数/类职责、关键算法、可能的性能瓶颈。
   - 任务：在 `activation.py` 中添加单元测试，验证激活函数与 numpy/pytorch 的输出一致（数值上允许小误差）。

7. 解码与采样（1 小时）
   - 阅读 `nanovllm/layers/sampler.py`，理解 top-k/top-p/温度等策略的实现细节。
   - 任务：实现或调整一个新的采样策略（例如 nucleus + 温度退火），并对比生成质量。

8. 特定模型实现（可选，1–3 小时）
   - 打开 `nanovllm/models/qwen3.py`：了解模型如何被组装（layer 堆叠、权重映射）。
   - 任务：尝试在 CPU 上加载最小配置并做一次前向推理（如果权重足够小或可用）。

9. 基准与性能调优（1–3 小时）
   - 阅读并运行 `bench.py`：记录性能数据，理解瓶颈在哪里（CPU/GIL、内存拷贝、非向量化代码等）。
   - 任务：针对一个瓶颈点提出并实现一个小优化（例如减少拷贝），重新运行基准并比较。

后续进阶
- 如果需要源码级索引，我可以自动提取每个模块的类与函数签名（按模块生成 API 索引文件）。
- 如需贡献指南，可生成 `CONTRIBUTING.md`，包含本地运行、格式化、单元测试与 PR 流程。

时间估计（粗略）
- 初学者全面掌握：12–20 小时（分散在几天内）。
- 只做快速熟悉与跑通示例：1–2 小时。

如果你愿意，我可以：
- 将上述每一步拆成更细的子任务并加入 TODO 列表；或
- 自动提取每个文件的 docstring，生成详细的 API 索引。
