# dsh-token-headroom

**Context compaction — keep the live prompt small, without losing the state that matters.** — 一个 DeepSeek Harness (dsh) skill,四层省 Token 家族的第 headroom 层。

上下文压缩——让在线 prompt 保持小,又不丢关键状态。交给 dsh-headroom 引擎(compaction backend + CCR retrieve);本 skill 是策略层,不是重造压缩。

> 家族:[dsh-token-skills](https://github.com/WODE25500/dsh-token-skills) 包含全部四层 — handoff、rtk、headroom、caveman。

## 安装

    dsh plugin --profile web add dsh-token-headroom

然后调用 skill: `dsh-token-headroom`.

## 上游

基于/引用 [https://github.com/WanYanTianDe/dsh-headroom](https://github.com/WanYanTianDe/dsh-headroom)。本仓库是 DSH 适配 — 一个薄 skill,不重造引擎。

## 许可

MIT

