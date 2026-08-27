# DM v8.5.7 — schema-tracker 补丁 + dm-worker 构建包（修正版）

> 本包用于修复 DM 增量同步到 **MySQL 8.0 下游** 时，schema-tracker 初始化报错：
>
> ```
> Error 1231 (42000): Variable 'sql_mode' can't be set to 'NO_AUTO_CREATE_USER'
> code=44016 class=schema-tracker / code=38032
> ```

## 根因

`dm/pkg/schema/tracker.go` 中 `downstreamTracker.initDownStreamSQLModeAndParser()`
（v8.5.7 约 1048 行）用 `mysql.DefaultSQLMode` 拼接
`SET SESSION SQL_MODE = '...'` 发给下游。该常量（来自
`github.com/pingcap/tidb/pkg/parser/mysql`，v8.5.7 锁定 commit
`9a2b003a90fd`）值为：

```
ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION
```

其中 `NO_AUTO_CREATE_USER` 已被 MySQL 8.0 移除，下游 8.0 直接拒绝（Error 1231）。

## 补丁内容

- 仅在 `dm/pkg/schema/tracker.go` 新增 `fixedSQLMode` 常量：
  `mysql.DefaultSQLMode` 去掉 `NO_AUTO_CREATE_USER`（其余项完全一致）。
- `initDownStreamSQLModeAndParser` 内对 `mysql.DefaultSQLMode` 的 4 处引用
  （SET SESSION 发送、两处错误信息、解析器初始化）全部替换为 `fixedSQLMode`，
  保持函数内部一致。
- **不改** tidb 主仓 `pkg/parser/mysql/const.go` 的 `DefaultSQLMode` 常量。

## 仓库结构

```
tracker.go.patch                    # unified diff，可在官方 tiflow v8.5.7 上干净应用（已验证）
source/dm/pkg/schema/tracker.go     # 官方原文件 + 补丁的完整文件（可离线直接替换）
.github/workflows/build-dm-worker.yml  # GitHub Actions：应用补丁并交叉编译 linux/arm64 dm-worker
```

## 使用方式

### 方式一：GitHub Actions 构建（推荐）

1. 推送本仓库后，Actions 自动运行 `build-dm-worker` 工作流（也可在 Actions 页手动触发）。
2. 工作流执行：检出 `pingcap/tiflow` 的 `v8.5.7` → `git apply tracker.go.patch`
   （含 `--check` 验证干净应用）→ 与仓库内提交的修复文件逐字节比对 →
   官方 Makefile `make dm-worker`（CGO_ENABLED=0，GOOS=linux GOARCH=arm64）
   → 校验产物为 ARM aarch64 → 上传 artifact。
3. 在 Actions 运行记录的 **Artifacts** 处下载
   `dm-worker-v8.5.7-linux-arm64`。

### 方式二：离线替换文件

将 `source/dm/pkg/schema/tracker.go` 直接覆盖 tiflow v8.5.7 源码树中的
`dm/pkg/schema/tracker.go`，然后在仓库根目录执行：

```bash
GOOS=linux GOARCH=arm64 CGO_ENABLED=0 make dm-worker
```

### 方式三：自行应用补丁

```bash
cd tiflow   # 官方 v8.5.7 源码树
git apply --check tracker.go.patch && git apply tracker.go.patch
GOOS=linux GOARCH=arm64 CGO_ENABLED=0 make dm-worker
```

## 验证记录

- 补丁已在官方 `tiflow v8.5.7` 的 `tracker.go` 上通过 `git apply --check`
  与 `git apply`，应用结果与 `source/dm/pkg/schema/tracker.go` 逐字节一致（SHA256 相同）。
- `DefaultSQLMode` 原值取自 v8.5.7 go.mod 锁定的
  `github.com/pingcap/tidb/pkg/parser v0.0.0-20260630134030-9a2b003a90fd` 的
  `pkg/parser/mysql/const.go`。
- 替换后 `mysql` 包导入仍被 `mysql.DefaultCharset` 使用，无编译风险。
