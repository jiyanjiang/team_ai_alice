# TAA 1.0.4 · 公测

- 产品版本：`1.0.4`
- runtime：`/version` 的 runtime 字段恒为 `2.2.53`（冻结排障值，不代表当前版本）
- 包：`releases/taa-1.0.4.tar.gz`
- 大小：4,122,785 bytes
- SHA256：`9d9bf968e411c98165dcffd48a4d5abd85be1d0156854a40eb1bb15515339e09`

> 上一版：`1.0.3`
> 重点：把“好友列表 + 每个好友的 nodes/agents”合并为一次中心请求，降低常驻同步成本。

## 新增

- Alice 中心新增 `GET /v05/owner/friends/bundle`：一次返回好友关系、每个好友的节点和 agent 信息。
- TAA 好友刷新优先调用 bundle 接口，失败或旧中心不支持时自动回退到原来的 `friends + 每好友 /nodes`。
- `peer_directory.sync_from_center()` 同样优先使用 bundle，减少“1 次好友列表 + N 次好友详情”的请求模式。
- 保留原接口，旧版本客户端和中心仍然兼容。

## 修复

- 修复好友同步在节点数增加时线性放大中心请求的问题。
- 降低 `/v05/owner/friends` 与 `/v05/owner/friends/<id>/nodes` 的重复访问。
- 保持好友缓存、快照和后台刷新策略不变。

## 兼容性

- 协议 `1.0` 不变，无 schema 迁移，无新增依赖。
- 新 TAA 对旧 Alice 自动回退，不会因 bundle 接口缺失而无法刷新好友。
- 旧 TAA 对新 Alice 仍可用旧接口；本优化需要客户端升级到 `1.0.4` 才生效。

## 已知问题

- bundle 接口本身仍是中心请求，只是把 N+1 降为 1；好友数量很大时仍需分页或缓存。
- 直连事件签名残留、离线旧群租约清理仍未在本版完成。
- L2/L3 未在本轮紧急发布中执行；L1 通过。

## 验证方法

```bash
TEAMAI_URL=http://127.0.0.1:6080 ../venv/bin/python scripts/release_check.py
```

部署后检查：

```text
GET /v05/owner/friends/bundle 返回 200
好友刷新不再逐个请求 /v05/owner/friends/<id>/nodes
节点同步日志中出现 bundle 路径
```

## 自检结果

- 发布包：`reports/taa_v1/taa-1.0.4.tar.gz`，**4,122,785 B**，
  sha256 `9d9bf968e411c98165dcffd48a4d5abd85be1d0156854a40eb1bb15515339e09`。
- L1 `release_check`：**153 / 153 通过**（页面速度 10/10 warm）。
- L2 双机 XM-STD：本轮未执行（紧急发布）。
- L3 冷口径：本轮未执行（紧急发布）。
- Alice 生产接口已验证：bundle 返回好友及 nodes/agents。

## 回滚点

- git tag：`v1.0.4`
- 前一稳定点：`v1.0.3`
