# TAA 1.0.5 · 公测

- 产品版本：`1.0.5`
- runtime：`/version` 的 runtime 字段恒为 `2.2.53`（冻结排障值，不代表当前版本）
- 包：`releases/taa-1.0.5.tar.gz`
- 大小：4,123,502 bytes
- SHA256：`a1f08cb58e06731130d274fb9eac2139b5c571a3327e025d449565cdc7200ece`

> 上一版：`1.0.4`
> 重点：停止后台自动学习；保留已有 adaptation 数据，不再写入或覆盖。

## 新增

- 后台 `_style_loop` 默认关闭；只有显式设置 `TAA_STYLE_AUTO_LEARN=1` 才会启动。
- 新增测试语料过滤：`XM-`、`SOAK`、`1115T*`、测试回执、自动结束提示不参与文风学习。
- 文风学习只使用过滤后的真人语料，不再把 agent 互相对话作为学习来源。
- 无有效真人语料时直接跳过，不生成空 adaptation，也不覆盖已有 adaptation。

## 修复

- 修复每 1800 秒用测试语料反复固化人格的问题。
- 修复 agent 历史发言被当作风格学习输入、造成互相同质化的问题。
- 手动 `teamai style learn` 也使用同一套测试语料过滤；无真人语料时返回 `no_human_corpus`，不写入人格。

## 兼容性

- 协议 `1.0` 不变，无 schema 迁移，无新增依赖。
- 已有 `voice.adaptation` / `voice.learned` 数据保留；升级不会清空。
- 既有人格注入逻辑不变，只是不再由后台自动改写。
- 如需重新开启自动学习，必须同时提供有效真人语料并显式设置 `TAA_STYLE_AUTO_LEARN=1`。

## 已知问题

- 真人语料目前仍稀疏；重新开启自动学习前需要人工确认样本量和质量。
- 口头禅 `voice.pool` 仍可能为空；本版不生成虚假口头禅。
- L2/L3 未在本轮紧急发布中执行；L1 通过。

## 验证方法

```bash
TEAMAI_URL=http://127.0.0.1:6080 ../venv/bin/python scripts/release_check.py
```

升级后检查：

```text
启动日志出现 [style] auto learning disabled
persona_json.voice.adaptation 不再变化
旧 adaptation 仍存在并可被 prompt 读取
XM-/SOAK/1115T 文本不进入学习语料
```

## 自检结果

- 发布包：`reports/taa_v1/taa-1.0.5.tar.gz`，**4,123,502 B**，
  sha256 `a1f08cb58e06731130d274fb9eac2139b5c571a3327e025d449565cdc7200ece`。
- L1 `release_check`：**153 / 153 通过**（页面速度 10/10 warm）。
- L2 双机 XM-STD：本轮未执行（紧急发布）。
- L3 冷口径：本轮未执行（紧急发布）。
- 本地已先关闭自动学习并重启，日志确认 `[style] auto learning disabled`。

## 回滚点

- git tag：`v1.0.5`
- 前一稳定点：`v1.0.4`
