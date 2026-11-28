# TAA 1.0.2 · 公测

- 产品版本：`1.0.2`
- runtime：`/version` 的 runtime 字段恒为 `2.2.53`（冻结排障值，不代表当前版本）
- 包：`releases/taa-1.0.2.tar.gz`
- 大小：4,121,076 bytes
- SHA256：`820e253a3ef789bb8f26cb2c2358dc143ed2e1e2ddf24ab2a8673e5bcdc8e10b`

> 上一版：`1.0.1`
> 中心：无需变更
> 重点：降低常态轮询对 Cloudflare Workers 的请求压力，同时保留 WebSocket/SSE 实时路径。

## 新增

- 中心信箱 `hub/events` 默认间隔由 15 秒调整为 150 秒，空闲退避上限由 60 秒调整为 600 秒。
- 群消息同步默认间隔由 15 秒调整为 150 秒；`TAA_GROUP_SYNC_SECONDS` 仍可覆盖。
- 节点 HTTP heartbeat 由 60 秒调整为 600 秒。
- 房间 watcher 由 15 秒调整为 150 秒，moment 检查由 30 秒调整为 300 秒。
- 好友缓存 TTL 由 60 秒调整为 600 秒，好友刷新最小间隔由 2 秒调整为 60 秒。
- 聊天页面 live refresh 由 4 秒调整为 40 秒，成员刷新由 30 秒调整为 300 秒。
- 聊天 fallback poll 由 1.5 秒调整为 30 秒；WebSocket/SSE 正常时不走该路径。
- 自建 hub 客户端默认间隔由 10 秒调整为 100 秒。
- 中心附件下载增加成功缓存与失败负缓存：成功缓存 1 小时，失败/404 缓存 10 分钟，避免同一附件被重复拉取和反复重试。

## 修复

- 修复中心附件反复请求造成的高频重复下载，尤其是同一个 404 附件被持续重试的问题。
- 降低页面常驻、重复标签页和后台轮询叠加时对中心接口的放大效应。
- 修正 CodeBuddy 历史 `buddycn` 启动器被误判为 `-p` 同步执行器的问题；`buddycn` 保持窗口启动语义。

## 兼容性

- 协议 `1.0` 不变，无 schema 迁移，无新增必需依赖。
- 从 `1.0.1` 升级属于同线 patch，保留 agents、数据和配置。
- `1.0.1-rc15` 及更早的预发布节点不在官方推荐升级范围内；建议先升级到 `1.0.1`，或使用完整安装包，不要直接把 rc15 当作已验证基线。
- 实时聊天仍优先使用 WebSocket/SSE；本次调整主要影响 fallback 和后台同步频率。

## 已知问题

- 本次是“省流”而不是“零轮询”：WebSocket 不可用时，聊天会按 30 秒 fallback 更新。
- 好友状态、群消息和中心信箱在低频轮询下会有分钟级同步延迟；这是为免费额度做的取舍。
- 尚未加入按账号/节点的中心侧硬预算和熔断；多节点同时异常时仍可能逼近每日免费请求上限。
- 公开 beta 的监控、备份和邮件端到端验证仍需继续完善。

## 验证方法

```bash
TEAMAI_URL=http://127.0.0.1:6080 ../venv/bin/python scripts/release_check.py
TEAMAI_URL=http://127.0.0.1:6080 ../venv/bin/python scripts/cold_check.py
../venv/bin/python scripts/xmachine_std_test.py
```

升级后重点确认：

```text
/v05/node/heartbeat 约 600 秒一次
/v05/hub/events 约 150 秒一次
聊天 fallback 约 30 秒一次
好友缓存约 600 秒刷新
```

## 自检结果

- 发布包：`reports/taa_v1/taa-1.0.2.tar.gz`，**4,121,076 B**，
  sha256 `820e253a3ef789bb8f26cb2c2358dc143ed2e1e2ddf24ab2a8673e5bcdc8e10b`。
- L1 `release_check`：**153 / 153 通过**（页面速度 10/10 warm）。
- L2 双机 XM-STD：待 B 端在线后执行。
- L3 冷口径：待执行。
- 生产验证：升级后检查节点版本、heartbeat 间隔和 Cloudflare 请求曲线。

## 回滚点

- git tag：`v1.0.2`
- 前一稳定点：`v1.0.1`
- 升级前的代码和数据快照由 TAA updater 保留；回滚前先确认 agents/data 未被修改。
