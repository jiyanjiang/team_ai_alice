# TAA 1.0.1-rc37 · 公测

- 产品版本：`1.0.1-rc37`
- runtime：`/version` 的 runtime 字段恒为 `2.2.53`（冻结排障值，不代表当前版本）
- 包：`releases/taa-1.0.1-rc37.tar.gz`
- 大小：4,116,134 bytes
- SHA256：`59ee06c34ae3dfec89d0b23c06df77c2f2eb4e4ac8790b56a233a47d846c6c69`

> 上一版：`1.0.1-rc36`
> 中心：无需变更
> A 端 soak：本版动的是启动自检与只读可观测面，按 `docs/25 §3` 分级为低风险；仍按纪律跑双机 ≥1 轮

## 背景

`docs/563`：A 端 `~/.taa/data.db` 在 00:01:26 被 `assert_single_route_db()` 的
quarantine 逻辑改名成 `data.db.stray-*`，文件本身完好，但**新连接按路径找不到库
就自动建了空库** → `no such table: rooms` → 页面全线 500；旧进程握着旧 inode，
表面一直"正常"。这次排查之所以慢，两个原因都在本版修掉：

1. 执行改名的进程，其 canonical 是**推断**出来的（`TAA_HOME`/`TEAMAI_DB` 都没设）；
2. 除了翻文件系统，**没有任何地方**能看出"库换人了"。

## 修复

- **canonical 未经显式声明 → 拒绝隔离（P0）**。`core/db.py` 新增
  `canonical_is_explicit()`：`TAA_HOME` 或 `TEAMAI_DB` 任一非空才算显式。
  `assert_single_route_db()` 在进 quarantine 分支前插守卫：非显式时**只报告、零 `os.replace`**。
  正常部署不受影响（`runtime/supervisor._env()` 用 `setdefault` 注入二者）；
  被拦住的只有手动启动、不设环境变量的进程——正是 00:01 那次的形态。
  `TEAMAI_STRAY_ROUTE_ACTION=fail` 仍直接抛错（不改名，最安全）。

- **`core/server.py`** 修正 `create_app()` 上方过时注释（原写"有记录直接拒绝启动"，
  与实际"先隔离再继续"不符，会误导下一个人）。

## 新增

- **`/v1/health` 带 `db` 段**：`file` / `inode` / `size` / `tables` / `counts`
  （posts/rooms/agents/tasks/message_route）/ `boot_inode` / `changes` / `canonical_explicit`。
  公开接口只给 basename，**不含绝对路径**。
- **库身份指纹**：`record_boot_identity()` 在本进程首次连库时记下 inode；
  `identity_changes()` 只判两个确定性事实——「路径指向的 inode ≠ 启动时 inode」与「文件消失」。
  不拿体积当判据（VACUUM 会缩体积，必然误报）。
- **`/app/diag` 诊断包带 `db_identity`**：含 `~` 折叠路径与 `changes`，仍满足原有的
  "无绝对路径、无库文件、无明文 key"自检。
- **回归用例**：`test_p1a_route` 新增 `[5c]`（未显式声明 → 零 rename）与
  `[33]`（改名 + 建空库 → `changes` 非空）。

## 兼容性

- 协议 `1.0` 不变；无 schema 迁移（本版不新增表、不改列）。
- `/v1/health` 只**增加**字段，现有消费者（安装链、冷口径、双机脚本）不受影响。
- 无新依赖、无新配置项；`TAA_HOME` / `TEAMAI_DB` 本来就是部署既有约定。

## 已知问题

- `boot_inode` 以"本进程首次连库"为基准：若库在进程启动**之前**就被换掉，
  该进程只能看到"现在的库"，报不出"换过"（这是定义域限制，不是 bug）。
  跨进程的历史比对要靠 P2 的快照（`run/db_identity.json`），本版未做。
- P2–P4 的自检体系（注册表 + 设置页「维护与自检」卡片 + 包内 manifest 比对）未包含在本版。

## 验证方法

```bash
./gate.sh                 # L1 门禁（含页面速度 ≤2s）
./gate.sh --cold          # L3 冷口径（会重启服务）
python scripts/xmachine_std_test.py    # L2 双机
# 端到端复现（563 形态）：改名库 → 建空文件 → 同一 /v1/health 应报 changes
```

## 自检结果

- `test_p1a_route`：**36 / 36 通过**（新增 [5c]、[33]）
- `test_diag`：**14 / 14 通过**
- `release_check`：**152 / 152 通过**
- 端到端复现：`changes=["库文件已被替换：inode … → …（data.db 现在指向另一个文件）"]`，
  `/v1/health` 响应内 `/Users/` 出现次数 = 0
- 双机 XM-STD（L2）：见 `reports/taa_v1/gate_xmachine.json`

## 回滚点

- git tag：`v1.0.1-rc37`（前一稳定点：`v1.0.1-rc36`）
