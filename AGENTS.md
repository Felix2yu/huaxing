# AGENTS.md（化形 / huaxing）

跨仓库契约以 `Felix2yu/.github` 为准，尤其是 `docs/code-style.md`、`docs/makefile.md`、
`docs/repo-baseline.md`、`docs/dependabot.md`。本仓是自研 Swift 客户端，登记名 `huaxing`，
`lang=swift`。

## 项目概览

化形是 macOS 多媒体转换工具包（macOS 27+ / Swift 6.4）：用预设把视频、音频、图片转成目标格式，
用规则引擎按条件批量匹配并执行，并提供工具链自检。分为三块：纯 Swift 引擎 `HuaXingKit`、
命令行前端 `huaxingctl`、SwiftUI 图形界面（独立子包 `App/`，包名 `化形.app`）。
无 Go 后端、无 Docker 镜像：`docker` 目标按 `NO_DOCKER` 登记豁免；CI 走 `xcode-27` runner
（自建 `.github/workflows/ci.yml`），`ci_exempt` 已登记。

## 目录

- `Package.swift` / `Package.resolved`：根包定义（HuaXingKit + huaxingctl + 测试，依赖 `swift-subprocess`）
- `Sources/HuaXingKit/`：转换管线、规则引擎、命名模板、ffmpeg 封装、预设、工具链探测与 JSON 持久化
- `Sources/huaxingctl/`：CLI 子命令
- `Tests/HuaXingKitTests/`：单元测试（依赖 `ffmpeg` / `ffprobe`，部分用例依赖 `cjxl`）
- `App/`：SwiftUI 壳的独立 SwiftPM 包，依赖根包 `path: ".."`；`App/build-app.sh` 组装并 ad-hoc 签名
- `Resources/IconCandidates/`：图标候选脚本与生成物（PNG / icns 不入库）
- `.swift-format` / `.editorconfig` / `.gitattributes`：格式基线，由 `Felix2yu/.github` 的
  `scripts/sync-format-baseline.py` 分发，**禁止逐仓手改**
- `Makefile`：统一命令入口

## 命令

```bash
make build        # swift build（附 SANDBOX 参数，受限环境/CI 必需）
make dev          # make app 后打开 .build/release/化形.app
make test         # swift test（附 SANDBOX 与 TESTPLUGIN 参数）
make app          # ./build-app.sh：根包 + App 子包，组装并签名 化形.app
make doctor       # swift run huaxingctl doctor 工具链自检
make lint         # 编译期类型检查（swift build）
make lint-strict  # 追加 xcrun swift-format lint -r --strict Sources Tests App/Sources
make fmt          # xcrun swift-format format -i -r Sources Tests App/Sources
make clean        # swift package clean
```

- 不要手敲裸 `swift test`：本机只有 CommandLineTools 时缺 TestingMacros 插件路径，Makefile 的
  `TESTPLUGIN` 已固化 `-load-plugin-library`；`SANDBOX` 的双参数也必需。
- 视频/音频转换需要 `ffmpeg` + `ffprobe`；图片 JPEG XL / WebP 依赖可选的 `djxl` / `cwebp` 等。
- 统一用 `xcrun swift-format` 调用工具链自带的 `swift-format`，不要用 `command -v swift-format` 判空。

## Swift 代码约定

- 缩进 4 空格、行宽 120（`.swift-format` 固定）；`.swift-format` 的 `rules` 是整表替换，增删规则只改模板后重新分发。
- 安全规则：不要引入 `NeverForceUnwrap` / `NeverUseForceTry` / `NeverUseImplicitlyUnwrappedOptionals` 的违规；
  失败路径用 `guard let` / `do-catch` / 明确报错。
- 外部命令（ffmpeg/ffprobe/djxl 等）统一走 `HuaXingKit` 的进程封装：不要绕过参数数组拼接 shell 字符串，
  错误信息说明「哪个工具、哪个输入、失败原因」。
- 文件写入/转换结果必须走临时文件或明确的目标路径，失败时不留下半成品；不要覆盖未确认的源文件。
- 预设、规则与设置持久化在 `~/Library/Application Support/im.yufei.huaxing/`，不要写进仓库。

## 改动后自查

1. `make build`
2. `make test`（改到 ffmpeg 参数 / 管线时重点跑对应测试）
3. 新增/修改的 Swift 文件：`xcrun swift-format lint -r --strict Sources Tests App/Sources` 不应新增告警
4. 涉及 App 界面时 `make app` 并打开 `.build/release/化形.app` 目视确认
5. 改到 Makefile / 依赖更新配置后，在 `~/Git/.github` 下跑 `python3 scripts/check-repo-hygiene.py huaxing`
   与 `python3 scripts/check-repo-baseline.py huaxing` 保持全绿

## 不要做

- 不要手改 `.swift-format` / `.editorconfig` / `.gitattributes`。
- 不要提交 `.build/`、`App/.build/`、`.xcbuild/`、`default.profraw`、`化形.app` 与图标候选生成物。
- 不要为了少写几行而加入 `try!`、`as!` 或无解释的强制解包（测试里的 `XCTUnwrap` 不算）。
- 不要把真实媒体素材、工具二进制或本机路径写进仓库/测试；测试用临时目录自造夹具。
