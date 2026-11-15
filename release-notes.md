# TAA 1.0.1 · 公测

- 产品版本：`1.0.1`
- runtime：`/version` 的 runtime 字段恒为 `2.2.53`（冻结排障值，不代表当前版本）
- 包：`releases/taa-1.0.1.tar.gz`
- 大小：4,116,216 bytes
- SHA256：`4c62bca0404f7bce462a87647849e894651cbc2a5c25d262035e78ede5902ec0`

> 上一版：`1.0.1-rc37`（**代码与本版完全一致，仅版本号转正**）
> 中心：无需变更
> A 端 soak：按 `docs/25 §3` 高风险档执行并通过（详见「自检结果」）

## 说明：本版没有新代码

`1.0.1` 就是 `1.0.1-rc37` 的同一个构建源（`core/`、`runtime/`、`cli/` 一行未改），
只是把预发布号转成正式号。理由：rc37 已通过 L1/L2/L3 三凭证、A 端 soak 与干净机器安装，
继续挂着 `rc` 只会让外部用户把它当成不确定版本。

下面按「相对上一个稳定基线」列出这一轮（rc33 → rc37）累计的实质改动。

## 修复

- **页面卡顿的根因：请求线程同步出网（P0）**。`/app/chats` 首访曾 15–25s、
  `/app/settings/profile` 0.85–1.47s，慢在请求线程里直接打中心拉好友/资料。
  改为 **内存缓存（60s）→ SQLite 快照（冷启动首屏）→ 后台线程刷新**，请求线程零出网。

- **派生好友同步节流（P1）**。`friend_ids()` 在 DM 列表、朋友圈可见性等读路径被高频调用，
  原实现每次跑全量 UPSERT 并 commit，读请求持有写锁 → 与后台写相撞即排队。
  改为 60s 内不重算（`TAA_FRIEND_SYNC_TTL` 可调）。

- **SQLite 锁等待 30s → 5s（P1）**。30s 会把"锁冲突"变成"页面假死 30 秒"；
  改为 5s 快速暴露（`TAA_DB_BUSY_MS` 可临时调大）。

- **跨机唤醒 503 后静默退化（P1）**。补齐两端：好友即授权（启动补批 + 请求兜底）
  + 失败可见（界面标出"对方需要批准你的节点"）。

- **朋友圈纯图帖发不出去（P0）**。去重 key 只有（标题,正文），纯图帖正文为空 →
  key 恒为 `"\n"` → 命中历史空正文帖 → 302 回旧帖、新帖不落库。
  key 并入**附件指纹**：同文同图仍判重、同文不同图各成一条。

- **`data.db` 被隔离改名导致整站 500（P0，`docs/563`）**。canonical 库路径一旦是
  「推断」出来的（`TAA_HOME`/`TEAMAI_DB` 都没设），`assert_single_route_db()` 却仍会对
  它认定的 stray 库执行 `os.replace` 改名——旧进程握旧 inode 看似正常，新连接按路径
  建空库 → `no such table: rooms` → 满屏 500。
  本版新增守卫：**canonical 未经显式声明时只报告、零 rename**。正常部署不受影响
  （`runtime/supervisor._env()` 本就注入二者），被拦住的只有手动启动、不设环境变量的进程。

## 新增

- **库身份指纹**（`core/db.py`）：`record_boot_identity()` 在进程首次连库时记下 inode；
  `identity_changes()` 只判两个确定性事实——「路径指向的 inode ≠ 启动时 inode」与「文件消失」。
  不拿体积当判据（VACUUM 会缩体积，必然误报）。
- **`/v1/health` 增加 `db` 段**：`file`/`inode`/`size`/`tables`/`counts`/`boot_inode`/
  `changes`/`canonical_explicit`。公开接口只给 basename，**不含绝对路径**。
- **`/app/diag` 诊断包增加 `db_identity`**，仍满足"无绝对路径、无库文件、无明文 key"。
- **`docs/25 §2.1`「升级必须后台跑」**：升级是长事务，前台管道会在 BACKUP 阶段被中断
  （退出码 0、输出为空、服务已停、app 未换）。固化正确姿势与三条完成判据。

## 兼容性

- 协议 `1.0` 不变；**无 schema 迁移**（本版不新增表、不改列）。
- `/v1/health` 只**增加**字段，现有消费者（安装链、冷口径、双机脚本）不受影响。
- 无新依赖、无新配置项。`1.0.1-rc*` 及更早版本可直接升到本版
  （`1.0.1 > 1.0.1-rc37`，semver 预发布号小于正式版）。

## 已知问题

- 库身份指纹以「本进程首次连库」为基准：若库在进程启动**之前**就被换掉，该进程只看得到
  「现在的库」，报不出「换过」。这是定义域限制，不是缺陷；跨进程的历史比对需要 P2 的落盘快照。
- 自检体系 P2–P4（`core/health_checks.py` 注册表、设置页「维护与自检」卡片、
  包内 manifest 比对）尚未实现。
- G0 干净机器安装的 **docker 腿**本轮未跑（本机无容器引擎），host 与 posix 两腿已过。
- `docs/556 §6` 的两项遗留（`center_sync` 真源、B 端 `BUILD_INFO.json` 自洽）未在本版处理。

## 验证方法

```bash
./gate.sh                                  # L1（含页面速度 ≤2s 硬判据）
./gate.sh --cold                           # L3 冷口径（会重启服务）
python scripts/xmachine_std_test.py        # L2 双机
python scripts/soak_status.py --hours 1    # A 端 soak 四项
python scripts/g0_protocol_gate.py --host-only --skip-build   # 干净机器安装
```

## 自检结果

- L1 `release_check`：**153 / 153**（页面速度 10/10 warm）
- L2 双机 XM-STD：**39 项，38 PASS / 0 FAIL / 1 INFO**（A=macOS / B=Win10）
- L3 冷口径：**10 / 10**（最慢 `/app/settings` 457ms，重启后 0.0s 恢复）
- A 端 soak：**四项全 PASS**（时长 2.24h、跨机工作群 10 轮、日志无报错、test_harvest 12/12）
- 干净机器安装：**host PASS**（4s 装完，health=1.0.1，bridge 302）、**posix/dash PASS**、docker SKIP
- A 端数据零差异：`inode` 不变，agents/tasks/rooms/posts/room_messages/message_route 逐项一致
- 包指纹见下方「发布契约」段（出包后回填）

## 回滚点

- git tag：`v1.0.1`（前一稳定点：`v1.0.1-rc37`）
