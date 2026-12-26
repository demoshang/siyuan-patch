# 补丁适配报告：v3.8.12 → v3.9.1

- **日期**：2026-12-26
- **执行人**：**WorkBuddy**（AI 助手）
- **对应提交**：`fix: v3.9.1`
- **影响文件**：`patches/siyuan.patch`、`patches/siyuan-android.patch`、`README.md`、`memory.md`

## 1. 背景

思源官方发布 v3.9.1（master `app/package.json` 版本亦为 3.9.1），按 [memory.md](../memory.md) 的标准流程对旧补丁（v3.8.12 基线）做重新适配与验证。

## 2. 失效原因分析

### 2.1 `patches/siyuan.patch`（9 个文件，1 个 hunk 失效）

| 文件 | 状态 | 原因 |
| --- | --- | --- |
| `kernel/conf/appearance.go` | ❌ 失效 | `NewAppearanceForContainer` 在 `Lang` 与 `CloseButtonBehavior` 之间新增 `LangOS: true`，旧补丁要求两行相邻，上下文不再匹配 |
| 其余 8 个文件 | ✅ 仅行号/上下文漂移 | `git apply --reject` 自动应用成功（`catalog.ts` +18、`setting.go` +6、`updater.go` -33、`mount.go` +5，其中官方将 `mountBox` 重命名为 `mountBoxWithIndex`，仅 hunk 头函数名变化） |

### 2.2 `patches/siyuan-android.patch`

v3.9.1 的 `app/build.gradle` 与 v3.8.12 相比，补丁上下文未变，仅 blob 哈希变化，自动应用成功。

## 3. 修复方法

1. 全新浅克隆 `siyuan@v3.9.1`、`siyuan-android@v3.9.1`（干净工作树，避免索引残留）；
2. 对干净树执行 `git apply --reject` 应用旧补丁：10 个 hunk 中 9 个自动成功，`kernel/conf/appearance.go` 生成 `.rej`；
3. 手工修复 `appearance.go`：按当前缩进将 `Lang` 改为 `"zh_CN"`、`CloseButtonBehavior` 改为 `1`（保留 `LangOS: true`）；
4. 用 `git diff --src-prefix=forkSrcPrefix/ --dst-prefix=forkDstPrefix/` 从工作树重新生成两个补丁文件，保持既有前缀格式；
5. 还原工作树后对生成的新补丁做 `git apply --check --3way` 干跑验证，并额外验证上游默认分支。

## 4. 验证结果

| 验证项 | 结果 |
| --- | --- |
| 新 `siyuan.patch` 应用于 v3.9.1 tag | ✅ 9 个文件全部干净应用 |
| 新 `siyuan.patch` 应用于 siyuan `master` | ✅ `git apply --check --3way` 通过 |
| 新 `siyuan-android.patch` 应用于 v3.9.1 tag | ✅ 干净应用 |
| 新 `siyuan-android.patch` 应用于 siyuan-android `main` | ✅ `git apply --check --3way` 通过 |
| 打补丁后 kernel 编译（`go build ./api/... ./model/... ./conf/...`） | ✅ 通过 |
| 语义依赖核对 | ✅ `conf.User` 24 个字段与 mock 一一对应；`settingUserPayload`、`CheckUpdate`、`skipNewVerInstallPkg`、`refreshUser`、`catalog.ts` 的 `node()` 6 参数签名均未变 |
| 新旧补丁「新增行」语义对比 | ✅ 完全一致（仅行号、blob 哈希与上下文变化） |
| 6 项功能语义 | ✅ 全部保留 |

## 5. 备注

- 上游 `siyuan-android` 的默认分支是 `main`（不存在 `master`），验证默认分支时不要照搬 `siyuan` 的 `master`；
- 推送到 `origin/main` 后，cron 工作流（每周二/周五 20 点）即可获取最新补丁。
