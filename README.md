# siyuan patch [思源笔记](https://github.com/siyuan-note/siyuan)本地VIP

> 当前补丁基线：**v3.9.1**（2026-12-26 由 **WorkBuddy** 适配，详见 [补丁维护指南](./memory.md)）

## 修改了哪些内容

1. 本地VIP(即官方的 [`功能特性`](https://b3log.org/siyuan/pricing.html)), 可以使用
    - `第三方 S3 数据同步和备份`
    - `第三方 WebDAV 数据同步和备份（不支持坚果云）`

   （通过内存 mock 用户实现，不落盘、不请求云端账号）
2. **禁用** `自动下载更新安装包`，并注释掉 `CheckUpdate` 调用（不检查更新、不弹更新提示）
3. 默认关闭 `顶栏显示头衔` `顶栏显示 VIP`
4. 忽略云端鉴权失败：伪造 token 触发的 401 不再清除内存 mock 登录态（避免设置页/同步页退回「需要登录」，issue #36）
5. 默认*开启* `点击关闭按钮后缩小到托盘中`
6. 其他默认值：界面语言 `zh_CN`、同步默认 `S3`、默认生成冲突文档

> 以下旧描述已与当前版本不符，故移除（均为官方上游变更，非本补丁修改）：
> - `搜索资源文件内容`、`导出 PDF/图片 添加水印`：官方 v3.3.5 起由付费改为免费（[#16044](https://github.com/siyuan-note/siyuan/issues/16044)）
> - `默认关闭 Google Analytics`：官方 v3.2.0 起完全移除 Google Analytics（[#15096](https://github.com/siyuan-note/siyuan/issues/15096)）
> - `默认关闭 自动上传报错信息和诊断数据`：官方 v3.1.16 起移除 Sentry 诊断上报（[#13522](https://github.com/siyuan-note/siyuan/issues/13522)）

## 补丁如何工作

本仓库不 fork 思源源码，只保存两个 `git diff` 补丁，构建时（GitHub Actions）克隆官方对应 tag 后应用：

- `patches/siyuan.patch` → 应用到 [siyuan-note/siyuan](https://github.com/siyuan-note/siyuan)（Electron 桌面端 / Docker / iOS 共用）
- `patches/siyuan-android.patch` → 应用到 [siyuan-note/siyuan-android](https://github.com/siyuan-note/siyuan-android)（Android 壳工程）

补丁路径带有 `forkSrcPrefix/` / `forkDstPrefix/` 前缀（历史遗留格式），用 `git apply` 应用即可，前缀不影响匹配。

核心改动位置（升级时需重点核对）：

| 文件 | 改动 |
| --- | --- |
| `kernel/api/setting.go` | `getCloudUser` 返回内存 mock 的 VIP 用户（不落盘） |
| `kernel/model/cloud_service.go` | `refreshUser()` 直接 return，避免伪造 token 触发报错 |
| `kernel/model/cloud_account_auth.go` | `cloudAccountAuthFailureHandler()` 直接返回空函数，鉴权失败不再清除 mock 登录态 |
| `kernel/model/updater.go` | `skipNewVerInstallPkg()` 直接 return true，禁用自动下载安装包 |
| `kernel/api/system.go` / `kernel/model/mount.go` | 注释掉 `CheckUpdate` 调用 |
| `kernel/conf/appearance.go` | 默认 `zh_CN`、关闭按钮最小化到托盘 |
| `kernel/conf/sync.go` / `kernel/conf/system.go` | 同步默认 S3、`DownloadInstallPkg: false` |
| `app/src/config/entryVisibility/catalog.ts` | 顶栏 VIP / 头衔默认隐藏 |
| `app/build.gradle`(android) | 注释 `signings.gradle`，内置 debug 签名配置 |

## 本次 v3.9.1 适配说明（2026-12-26）

**问题**：官方发布 v3.9.1 后，旧 v3.8.12 补丁的 `kernel/conf/appearance.go` hunk 失效（`patch does not apply`）。

**原因**：`NewAppearanceForContainer` 在 `Lang` 与 `CloseButtonBehavior` 之间新增了 `LangOS: true`，旧补丁上下文不再连续。

**修复方法**（完整流程见 [memory.md](./memory.md)，详见 [v3.9.1 适配报告](./docs/fix-report-v3.9.1.md)）：克隆干净的 v3.9.1 源码 → `git apply --reject` 应用旧补丁（10 个 hunk 中 9 个自动成功）→ 手工修复 `appearance.go` 两行默认值 → 用 `git diff --src-prefix=forkSrcPrefix/ --dst-prefix=forkDstPrefix/` 重新生成补丁 → `git apply --check --3way` 与 `go build` 双重验证。

**验证结果**：新补丁对 v3.9.1 tag 与上游最新分支（siyuan `master` / siyuan-android `main`）均可干净应用；打补丁后 kernel `go build ./api/... ./model/... ./conf/...` 编译通过；6 项功能语义与新旧补丁新增行完全一致。

## 关于维护

本项目由 **WorkBuddy**（AI 助手）维护：每次思源发新版后，由 WorkBuddy 按 [memory.md](./memory.md) 中记录的流程重新适配补丁、检查并同步上游 CI 脚本，验证后提交。若你使用 AI 助手维护本仓库，请直接照做该指南即可。

## 如何下载 客户端(Windows / Mac / Linux / Android)

1. 进入 [Release页面 https://github.com/demoshang/siyuan-patch/releases](https://github.com/demoshang/siyuan-patch/releases)

2. 选择对应平台下载  

![image](https://github.com/demoshang/siyuan-patch/assets/26966709/d81f9e8f-027c-4ae6-ba67-51bca5b62bd5)

## Docker 镜像

<https://hub.docker.com/r/demoshang/siyuan/tags>

## 关于 ios 应用

- 如果手机支持 [巨魔TrollStore](https://github.com/opa334/TrollStore), 可以在 [Release](https://github.com/demoshang/siyuan-patch/releases) 下载 `ipa` 文件(未签名)安装

- 否则, 不支持IOS, 因为签名证书需要花钱, 不花钱的只能使用7天, 所以就不提供了

- **近期未产出新 IPA（等待上游恢复）**：上游 `siyuan-ios` 工程写死了 Swift 包依赖 `https://github.com/microsoft/onnxruntime-swift-package-manager`（`1.24.2`）。微软于 2026-11-17 因供应链安全排查将该仓库设为私有，截至 2026-12-26 仍为 404（`microsoft/onnxruntime` 等主仓库已于 12-10 恢复，但 Swift 包仓库未恢复）。`xcodebuild` 在 `Resolve Package Graph` 阶段即失败并退出（`exit code 74`），导致自 2026-11-27 起 iOS 构建均失败、无新 IPA；等官方仓库恢复后即可继续出包。

## 没有最新版吗?

追求最新请按照 `如何自己构建` 教程 自行构建  
  
默认每周二和每周五20点尝试获取最新版本构建

## 如何自己构建

1. fork 本项目到你自己项目
2. 如果需要构建 Electron 客户端(Windows/Mac/Linux), 无需配置环境变量
3. 如果需要构建 Android 客户端, 请执行以下步骤
    1. 按照文章[生成上传密钥和密钥库](https://developer.android.com/studio/publish/app-signing?hl=zh-cn#generate-key)
        > 注意秘钥(Key)的 `Alias` 设置成 `debug`  

        ![generate-key](https://user-images.githubusercontent.com/26966709/275674510-3fe33b8f-5aa0-4eb0-bbb6-bfdd22c1fab2.png)  

    2. 秘钥转成base64编码

        ```bash
        openssl base64 < your_signing_keystore.jks | tr -d '\n' | tee your_signing_keystore_base64_encoded.txt
        ```

    3. 进入该项目的 `settings`-`Secrets and variables`-`Actions`, 点击 `New repository secret` 添加环境变量
    4. `KEYSTORE` 上面`your_signing_keystore_base64_encoded.txt` 里面的内容
    5. `KEYSTORE_PASSWORD` 生成上传密钥时填写的密码

4. 如果需要构建 Docker 镜像
    1. 进入 `https://hub.docker.com/settings/security`, 点击 `New Access Token` 添加 token, 记住并保存该token
    2. 进入该项目的 `settings`-`Secrets and variables`-`Actions`, 点击 `New repository secret` 添加环境变量
    3. `DOCKER_HUB_USER` 你的Docker账户名
    4. `DOCKER_HUB_PWD` 刚才保存的token

5. 按如下操作点击, 等待10分钟左右进入 `Release` 页面查看  
*(如果已经存在最新版本了, 可以删除 `Release` 页面的版本后重新再点击)*  

    ![release-cron](https://github.com/demoshang/siyuan-patch/assets/26966709/d139ff11-b4a8-46ff-a532-394fddf27c54)

## Mac 出现 `“SiYuan.app”已损坏，无法打开。`  

![image](https://github.com/demoshang/siyuan-patch/assets/26966709/b876218f-8184-4b2b-877f-a7a3fa92f2d3)

下载[修复『已损坏，无法打开』.zip](https://github.com/demoshang/siyuan-patch/files/14783846/default.zip), 解压后双击运行, 然后重新打开 `SiYuan.app` 即可
