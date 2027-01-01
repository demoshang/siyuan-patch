# Issue #36 排查与修复：VIP 显示需要登录

- **日期**：2027-01-01
- **问题**：https://github.com/demoshang/siyuan-patch/issues/36
  「3.9.0 win 版本之前是有 VIP 的，现在 VIP 显示需要登录」
- **结论**：v3.9.0/v3.9.1 的 mock 用户本身正常（账号页启动即可见 `_ / 相伴一生 / 功能特性`），
  但 **任何携带伪造 token 的云端请求返回 401 时，`cloudAccountAuthFailureHandler` 会调用
  `logoutUserLocked()` 清空内存 mock 用户，并通过 WS `setCloudUser` 广播 `user: null`**，
  前端 `applyCloudUserState(null)` 后：
  - 设置 → 账号与同步 → 账号 变为登录表单；
  - 同步区显示「该功能需要登录账号并购买 [功能特性] 或者 [年付订阅] 后才能使用」；
  - 此后 `window.siyuan.user` 为空，`isPaidUser()` / `needSubscribe()` 全部按未付费/未登录处理。
  3.9.0 新增内置 AI、云端校验等更多带 token 的云端调用，升级后更容易触发该路径。

## 复现（已验证）

用 v3.9.0/v3.9.1 内核 + `sync.provider=0`（思源官方同步）工作空间启动，界面先显示 mock VIP；
调用一次 `/api/sync/performSync`（云端返回 401 `cloud account auth failed`）后，
浏览器内 `window.siyuan.user` 从 `{userId:"0",...}` 变为 `null`，界面即为登录态。
修复后同样操作，`window.siyuan.user` 保持 mock VIP 不变。

## 修复

在 `patches/siyuan.patch` 新增 `kernel/model/cloud_account_auth.go`：
`cloudAccountAuthFailureHandler()` 开头直接 `return func() {}`，
使云端鉴权失败不再清除内存 mock 用户、不再广播 `setCloudUser null`。

验证：
- 新补丁对 v3.9.1 tag / 上游 master `git apply --check --3way` 通过
- 打补丁后 `go build ./model/` 与完整内核编译通过
- 修复后内核实测：触发云端 401 后 `window.siyuan.user` 仍为 mock VIP

## 用户侧临时绕过（新版本发布前）

在 设置 → 账号与同步 → 账号 点击「刷新」，或重启应用，即可重新写入 mock VIP。
新版本发布后安装即可根除。
