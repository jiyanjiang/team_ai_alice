# TAA 1.0.6 · 公测

- 产品版本：`1.0.6`
- runtime：`/version` 的 runtime 字段恒为 `2.2.53`（冻结排障值，不代表当前版本）
- 包：`releases/taa-1.0.6.tar.gz`
- 大小：4,125,456 bytes
- SHA256：`5998ab7c7a0590e909c0994fdcbeac0b430ccd4e740310322b6a954bbf5d08ce`

> 上一版：`1.0.5`
> 重点：无真实本地活动时暂停中心兜底同步，空闲心跳改为 60 分钟；本地、P2P、WS 不受影响。

## 新增

- 新增本地 activity lease（`core/idle.py`）：默认 10 分钟无真实活动进入 idle。
- 真实本地活动才刷新 lease：页面导航、发送消息、任务操作、本地 WS 发消息。
- 内部轮询不刷新 lease：`/v1/health`、`/app/api/room/...` GET、agent/dispatcher 内部轮询、中心同步自身 timer。
- idle 时暂停中心好友、群目录、群消息、hub 拉取和附件中心回源。
- idle 时 heartbeat 从 10 分钟改为 60 分钟一次；active 时保持 10 分钟。
- idle 时仍保留本地服务、P2P 直连、本地 WS、本地任务执行。
- 群消息直连推送仍然先执行；idle 时不再追加中心拉取。
- 本地重新产生活动时立即唤醒并恢复同步；下一次心跳/同步最多等当前等待窗口。

## 修复

- 修复“浏览器关闭但后台中心轮询仍持续”的空转成本。
- 修复 agent 内部轮询可能让节点永远不休眠的问题。
- 避免 idle 状态继续产生中心群兜底和附件回源请求。

## 兼容性

- 协议 `1.0` 不变，无 schema 迁移，无新增依赖。
- 默认 idle 阈值可由 `TAA_IDLE_SECONDS` 调整，默认 `600` 秒。
- 空闲心跳可由 `TAA_IDLE_HEARTBEAT_SECONDS` 调整，默认 `3600` 秒。
- 服务端、P2P、本地 WS 路径保持原行为；只改变中心兜底路径。
- 需要所有节点升级到 `1.0.6` 才能获得同样的空闲策略。

## 已知问题

- 空闲期间中心兜底消息不会实时到达；重新活动后才补拉。这是明确的可用性取舍。
- 中心在线 TTL 需要与 60 分钟心跳配合；否则节点可能显示离线，但 P2P 仍可工作。
- 本地长任务如果超过 idle 阈值且没有刷新 activity，中心兜底会暂停；本地执行不受影响。
- L2/L3 本次未执行；L1 通过。

## 验证方法

```bash
TEAMAI_URL=http://127.0.0.1:6080 ../venv/bin/python scripts/release_check.py
```

手工验证：

```text
GET /v1/health 不刷新 activity
GET /app/api/room/... 不刷新 activity
GET /app 刷新 activity
POST /v1/tasks/... 刷新 activity
10 分钟无活动后中心群/好友请求停止
本地 P2P 和 WS 仍工作
恢复页面/发送后中心同步恢复
```

## 自检结果

- 发布包：`reports/taa_v1/taa-1.0.6.tar.gz`，**4,125,456 B**，
  sha256 `5998ab7c7a0590e909c0994fdcbeac0b430ccd4e740310322b6a954bbf5d08ce`。
- L1 `release_check`：**153 / 153 通过**（页面速度 10/10 warm）。
- L2 双机 XM-STD：本轮未执行。
- L3 冷口径：本轮未执行。
- 本地 activity lease 单元验证：通过。
- 包内已确认包含 `core/idle.py`、`core/app_ui.py`、`core/server.py`、`core/center_hub.py`。
- 本地运行服务已加载 idle 代码，基础路径测试通过。

## 回滚点

- git tag：`v1.0.6`
- 前一稳定点：`v1.0.5`
