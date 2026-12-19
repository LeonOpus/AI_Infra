# AI Infra 学习仓库

这里集中记录 AI Infra 学习笔记、实验脚本和复现结果。三个开源项目以 Git 子模块引用上游仓库，主仓库只记录各项目当前使用的 commit。

## 项目

- [Nano-vLLM](nano-vllm)：从小型实现理解推理请求调度、KV Cache 和执行链路。
- [Mini-SGLang](mini-sglang)：对照学习 serving 架构、调度和分布式请求处理。
- [FlashInfer](flashinfer)：学习面向 LLM 推理的 GPU 算子与内核。

## 初始化

```bash
git clone --recurse-submodules https://github.com/LeonOpus/AI_Infra.git
```

## 按需更新某个上游项目

```bash
git submodule update --remote -- nano-vllm
git add nano-vllm
git commit -m "Update nano-vllm"
```

学习笔记和基准实验放在主仓库；在子模块里的代码改动由子模块自己的 Git 分支和提交管理。
