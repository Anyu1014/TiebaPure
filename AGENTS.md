# TiebaPure 双端工作区

继续已有工作或核对验收状态时，阅读 `docs/PROGRESS.md` 对应条目，并对照当前代码。

- `original-source/` 是只读原仓库；编辑 `ios/` 与 `android/`。来源与固定提交见 `docs/UPSTREAM.md`。
- 本机工具统一使用 `/Users/y/toolchains`，非交互命令先加载其 `env.sh`。
- 品牌、应用标识和版本以 `app-config.json` 为准；iOS 构建前运行 `tool/tiebapure/sync-config.mjs`。
- 协议变更同步 iOS/Android schema、映射与独立 wire fixture。账号切换应取消并隔离旧账号写操作。
- 网络保留 HTTPS、目标域名、重定向、响应体积与内容类型校验；凭据不进入日志、源码或备份。
- 修改后按影响做静态检查与已授权的针对性测试；编译检查、打包和安装遵守全局授权规则。区分编译、安装、启动、模拟数据测试与真实接口测试。
- 构建说明见 `docs/BUILD_IOS.md`、`docs/BUILD_ANDROID.md`；功能差异见 `docs/FEATURES.md`。
- 本地开发不代表已获打包许可。打包、真机安装、推送、发布附件和切换默认分支须有覆盖该操作的本次明确授权，以下是获准发版后的顺序。
- 每次发版固定顺序：分支名用版本号（如 `2.4`）→ 推送 → 发对应 tag 的 Release 并附安装包与 `SHA256SUMS` → 最后把仓库默认分支切到该版本分支（`gh api -X PATCH /repos/Anyu1014/TiebaPure -f default_branch=<版本号>`，或在网页 Settings → Branches 修改）。默认分支始终指向最新发版。
