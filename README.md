# LLM Request Flow Lab

一个无需后端或外部 API 的交互式单页网站，用动画展示 LLM 请求经过 Tokenizer、Scheduler、Prefill、Decode、KV Cache 和 GPU Executor 的过程。

An interactive, backend-free single-page website that visualizes how an LLM request moves through tokenization, scheduling, prefill, decode, KV Cache, and GPU execution.

## Features

- 中文 / English 页面切换
- 自动播放、暂停、单步前进和进度拖动
- Prefill 与 Decode 阶段对齐的输出标记
- KV Cache 增长和 GPU 时间线
- 可编辑 Prompt 与 token 数估算
- 每一步的 Hint 说明
- 响应式布局，无第三方依赖

## Run locally

下载仓库后直接用浏览器打开 `index.html`，不需要安装依赖或启动服务器。

Open `index.html` directly in a browser. No installation or server is required.

## Privacy

所有交互都在浏览器本地完成，页面不会上传 Prompt 或其他数据。

All interactions run locally in the browser. The page does not upload prompts or other data.
