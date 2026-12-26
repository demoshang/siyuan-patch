# 项目长期笔记

## 待办：对齐上游 workflows（2026-12-26 记录，用户要求「先记住，等会儿一起改」）

上游 `siyuan-note/siyuan` master 与 v3.9.1 tag 的 `.github/workflows` 完全一致；本仓库 5 个 `release-*.yml` 为自建脚本，对比结论如下（确认前不动代码）：

1. **必改 `release-docker.yml`**：v3.9.1 Dockerfile 将 ONNX runtime 拆为独立产物，上游通过 `--build-arg ONNX_IMAGE=<digest>` 注入（`dockerimage.yml` 用 `scripts/build-docker-onnx.py` 解析）；我们未传该参数，导致在 `docker buildx --platform linux/amd64,linux/arm64` 内从源码编译 ONNX，v3.9.1 构建卡在 `Build the Docker image` 3.5h+。应改用上游 ONNX 产物或按平台拆分+缓存。
2. **建议改 `release-pc.yml`**：v3.9.1 上游新增 `Copy Windows elevation helper`（`app/elevator/elevator-${GOARCH}.exe` → `elevator.exe` 放 kernel 旁）；Linux 打包工具 `rpm binutils zsync`；补 `Clean Build and Kernel Directories`。
3. **建议改 `release-android.yml`**：assets 打包跟上上游 `zip -r app.zip appearance guide stage ... -x 'stage/ocr/runtime/*'` + `zip -j app.zip ../LICENSE ../THIRD_PARTY_NOTICES.md`。
4. **通用同步（`release-pc` / `release-android` / `release-ios`）**：`npm install --global --allow-scripts=pnpm`；pnpm 缓存路径改为 `pnpm store path --silent`（pnpm 12 默认 store 已非 `~/.pnpm-store`）；补 `node node_modules/electron/install.js`；action 版本 checkout@v7 / setup-go@v7 / setup-node@v7 / cache@v6 / setup-java@v6。
5. **不用改 `release-cron.yml`**：仍从 master `app/package.json` 取 version 与 packageManager，v3.9.1 的 `pnpm@12.6.0` 解析正常。

## iOS workflow 诊断（2026-12-26）

- `release-ios` 12-25、12-26 两次均 0 step 执行、约 15 分钟后 cancelled；annotations：`The job was not acquired by Runner of type hosted even after multiple attempts`、`Internal server error. Correlation ID: bb3dd571-77dc-48cf-8a99-cb8db5e17311`、`Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.`
- 结论：GitHub hosted macOS arm64 runner 获取/内部错误，非脚本问题。可选缓解：等容量恢复重跑；临时改 `macos-15-intel` 避开 arm64 池；或停用 iOS 出包（上游 v3.9.1 的 cd.yml 已无 iOS job）。
