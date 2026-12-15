# oheco-packages

oheco 的软件目录、索引规范和 GitHub Pages 下载站。目录收录 oheco 包管理器、Go/Rust 原生工具链、Python、Node.js、.NET、Git、tmux 及
官方 `command-line-tools`，目标平台为 `ohos-arm64`。可用版本见
[软件下载站](https://oheco.org/)。开源适配包发布到对应仓库的 GitHub Releases；官方工具大于 GitHub 单资产限制，使用固定 R2 公共地址。

DSH 插件不属于本软件目录的收录范围。此类插件只维护各自的代码仓库，通过 DSH 插件管理页从仓库目录安装，不在这里创建软件包或 `oo` 安装入口。

移植维护者为 [Guo Wei (@kdada)](https://github.com/kdada)。

> 完整索引使用 schema v6，Pages 生成器随本次 `oheco v0.11.0` 发布升级。
> 原生包可按版本声明依赖和命令内运行环境；npm/pip 依赖仍交给对应管理器。
> v1–v5 兼容索引保留升级入口，省略不兼容的整个包，不删减运行环境或依赖语义。

## 官方域名与历史标识

官网与软件下载站统一使用 **https://oheco.org/**，安装脚本为
[https://oheco.org/install.sh](https://oheco.org/install.sh)，当前完整索引为
[https://oheco.org/index/v6/index.json](https://oheco.org/index/v6/index.json)。
网站资源和索引入口继续使用相对路径，以兼容本地预览及子路径部署。
客户端 `0.11.0` 默认使用 v6；工作流 pin 对应已验证、已发布的同版生成器提交。
安装脚本根据 `packages/oheco.json` 的 `latest` 选择客户端发行包；升级 pin 时保留
当前 CNAME、安装模板以及 v1–v5 兼容索引。

安装脚本模板取自生成器 checkout，也就是 `oheco` 仓库的 `scripts/install.sh.tmpl`；
修改安装脚本行为需要把 Pages 的 pin 升到包含该模板的提交。`site/` 页面资源和
`packages/` 描述文件不受 pin 影响，推送到 `main` 后即随 Pages 生效。

当前 v6 的 `schema/{index,package}.schema.json` 使用
`https://oheco.org/schema/` 下的 `$id`，索引到包 schema 的 `$ref` 仍为相对路径。
`schema/v1`–`schema/v5` 的历史文件保持冻结，允许保留旧域名
`https://oheco.github.io/oheco-packages/schema/vN/` 下的 `$id`；它们是历史协议标识，
不是当前推荐的网站入口，不能全局替换。GitHub 仓库与 Release 链接、Go module 路径、
软件产物 URL 和摘要，以及历史发布记录同样不因官网迁移而改写。

## 文件

- `packages/<name>.json`：人工维护的包描述，也是唯一版本信息来源。
- `schema/`：JSON Schema 2020-12 结构规范。
- `site/`：无需服务端或前端构建工具的下载网站。
- `scripts/build.sh`：调用 `oheco` 仓库内共享的 Go 校验器，生成 `public/`。
- `.github/workflows/pages.yml`：检查软件包后部署静态站，PR 仅检查而不部署。

## 网页卡片与包描述

`description` 用一至两句说明软件的功能和用途，有明确发布记录时再补充当前版本的功能变化。
`notes` 是用户实际使用时的说明，重点写依赖、命令用法、安装作用域、目录权限和功能限制，
网页默认收起为“使用说明”。不写移植过程、构建验收记录、发布制品细节或维护历史；这些内容
保留在软件仓库和发布记录中。项目的 `description` 同样描述工程用途。更新简介时核对 `latest`，
不把已有功能当作新增功能。

网页按包名排序，逐张测量卡片高度并放入当前累计高度较低的一列，同高时优先左侧。卡片按内容
自然撑高，不预留固定高度；展开说明、切换版本和改变窗口宽度时自动重新排布。卡片在 DOM 中
始终保持字母序，窄屏改为按同一顺序向下排列的单列；重新排布保留所选版本和说明展开状态。
包名右侧依次显示来源、包管理器和架构标签；长包名或窄屏可换行。
来源按软件是否面向鸿蒙开发判断：上游与项目仓库相同的自有项目标为“原生”，华为官方
`command-line-tools` 工具集也标为“原生”，其他跨平台软件标为“移植”。包管理器字段中的
`oheco` 显示为 `oo`，`npm` 和 `pip` 保留原名；架构取自 `latest` 的平台键，只显示架构部分。
标签可参与搜索。依赖只显示所选版本在当前平台需要的软件，不展示空依赖或安装状态说明。

运行 `node scripts/test-site.cjs` 检查索引加载、全部包的卡片、标签、搜索、版本切换、复制命令和
项目导出入口。该检查不启动浏览器，不代替实际渲染与截图验收。
项目卡片统一提供带 `--install` 的 `oo export` 命令，复制后可直接导出、构建签名并安装，需 oo >=0.13.0。

## 包规范 v2

包级字段：`schema_version`、`name`、`description`、`upstream`、`repository`、
`maintainers`、`license`、`latest`、`versions`，以及可选的 `notes`。
`repository` 必须属于 `https://github.com/oheco/`；负责人可以是 GitHub 用户或维护团队。
`latest` 按平台显式指向某个版本，客户端不自行推断版本大小。

版本包含 `version`、可选 `upstream_version` 和按平台映射的 `artifacts`。
同一个 `(包名, 版本, 平台)` 对应不可变产物，适配修订请分配新版本，例如
`1.0.0-ohos.1`，并保留 `upstream_version: "1.0.0"`。

每个产物包含以下必填字段：

| 字段 | 含义 |
| --- | --- |
| `url` | HTTPS 软件包地址；仅本地调试允许 loopback HTTP |
| `sha256` | 最终压缩包的 64 位小写 SHA-256 |
| `size` | 压缩包字节数，最大 8 GiB |
| `format` | `tar.gz` 或 `zip` |
| `strip_components` | 解压时明确去掉的前缀目录层数，0–8 |
| `binaries` | 命令名到解压后相对路径的映射；无命令包使用 `{}` |
| `launchers`（可选） | 需要由启动器以原名执行的命令列表，必须引用 `binaries` 中的名称 |

SDK 等新功能包使用 `schema_version: 2`；原有 v1 包仍可收录。

### 语言包制品的 URL 要求（0.8.0 起）

`npm_artifacts` / `pip_artifacts` 的 `url` 必须直连不可变的发布地址（通常是本仓库对应适配
仓库的 GitHub Release 资产），客户端据此直接下载并由 npm/pip 校验完整性。

- **pip**：`url` 的**最后一段路径必须等于 `filename`**（例如 `.../foo-1.0.0-py3-none-any.whl`）。
  在 HTML 索引下 pip 用 URL 的 basename 判定 wheel 名，文件名不一致会被静默判为无效 wheel；
  `oo-index` 现在会在构建阶段直接报错。
- **npm**：客户端把 `sha256` 转成 `integrity` 交给 npm，npm 会校验从 `url` 下载的 tarball。
- Pages 使用 `v0.11.0` 生成器，CI 同样检查产物文件名、平台和不可变下载元数据。

名字和版本不允许 `/`、`@`、空格及路径跳转。包内路径不得越界。
允许有效的包内相对软链接，不允许硬链接、特殊文件、重复条目或悬空软链接。
ZIP 额外验证 CRC，拒绝加密条目；保留目录 `.oo-launchers/` 仅由客户端生成启动器。
软件包内的可执行文件必须带执行权限；其他内容可包含 `lib/`、`share/`、源码、许可证等。
原生包安装不执行包内安装脚本。schema v5 可按版本声明原生运行依赖，由新版客户端
解析与安装；未声明的运行环境和构建工具不自动安装。随包库仍应使用可重定位布局。

例如压缩包带有 `example/` 根目录时，使用 `strip_components: 1`，
`binaries` 可为 `{"example":"bin/example"}`。
oheco 自举包固定使用 `strip_components: 0` 和 `{"oo":"bin/oo"}`。

校验器除结构校验外，还验证版本唯一性、latest 引用、平台、URL、命令全局归属和
二进制路径。安装端再次执行同样的语义校验。不同包在同一平台不能提供同名命令。
软件包的上游许可证及随包第三方许可应保留在发行包中。

## 本地生成

相邻检出 `oheco`，开发环境安装 Go 1.23 或更新版本：

```sh
sh scripts/build.sh
python3 -m http.server 8080 --directory public --bind 127.0.0.1
```

用 `OHECO_SOURCE` 指定 oheco 源码路径，用 `GO` 指定开发环境 Go 的绝对路径，
用 `OHECO_SITE_OUTPUT` 指定输出目录。构建会校验全部包描述、索引结构和自举入口，但不联网、
不下载发行产物：

```sh
sh scripts/build.sh
```

描述里的 `size` 和 `sha256` 由维护者在更新描述时自行与已上传产物核对。需要重新从远端
核对全部产物时，可另行运行 `sh scripts/build.sh --verify-artifacts`；它会下载目录中的
每一个产物（当前约 2.5 GiB），耗时很长，不进入常规发布流程。

`public/` 是生成目录，不提交到 Git。输出：

```text
public/
  index.html
  style.css
  app.js
  CNAME                       # 固化官方域名 oheco.org
  install.sh
  index/v6/index.json          # 完整索引（schema v6）
  index/v5/index.json          # v5 客户端兼容索引
  index/v4/index.json          # v4 客户端兼容索引
  index/v3/index.json          # v3 客户端兼容索引
  index/v2/index.json          # v2 客户端兼容索引
  index/v1/index.json          # 旧客户端升级入口
  schema/{package,index}.schema.json
  schema/v1/{package,index}.schema.json
  schema/v2/{package,index}.schema.json
  schema/v3/{package,index}.schema.json
  schema/v4/{package,index}.schema.json
  schema/v5/{package,index}.schema.json
  .nojekyll
```

页面和客户端读取同一份索引。安装脚本由 oheco 模板和该包当前平台的 latest 产物生成，
内嵌固定版本、URL、SHA-256 和包描述，避免脚本与索引漂移。

## 发布流程

1. 在软件对应的适配仓库创建新版本的 GitHub Release，上传完成验证及所需签名的发行包
   和校验文件。
2. 新增或更新 `packages/<name>.json`，确认维护者、项目地址、版本、平台、下载地址、
   文件大小和 SHA-256 与已发布产物一致，并设置对应平台的 `latest`。
3. 执行 `sh scripts/build.sh`，确认包描述、索引结构和自举入口通过校验（该步骤不联网，
   不下载发行产物）。
4. 将包描述提交到 `main`（通过 PR 时先完成检查和合并）。工作流构建并校验描述后
   部署；描述校验失败时不部署，PR 检查本身也不部署。
5. 确认 Pages 工作流部署成功，并在[软件下载站](https://oheco.org/)
   核对版本、下载链接和安装命令。

已发布版本的下载地址和产物不得被原地替换；适配修订应分配新版本。

### Pages 一次性配置

本仓库已使用 GitHub Actions 部署 Pages（`build_type: workflow`），后台已绑定自定义域名
`oheco.org` 并开启 Enforce HTTPS。`site/CNAME` 只在源码中固化域名；共享的 `oo-index`
会递归复制 `site/` 中的所有普通文件，因此生成输出包含 `CNAME`，无需另改复制器。
该文件不能代替 Pages 后台配置，也不能据其存在就认定域名、HTTPS 或部署已经生效。

新建同类仓库时，在 Settings → Pages 中将 Source 设为 GitHub Actions，并单独配置自定义
域名与 HTTPS；后续发布由工作流完成，无需重复设置。

## Rust 官方 OHOS 工具链

`rust` 收录 [Rust 1.98.1 官方 OHOS 工具链适配包](https://github.com/oheco/rust/releases/tag/v1.98.1-ohos.1)，
包版本为 `1.98.1-ohos.1`。包含 rustc、Cargo、rustfmt、Clippy、rust-analyzer 和 Rust 库源码。
OpenSSL 在鸿蒙原生构建并随包提供；Rust/LLVM 复用官方 OHOS 组件，未在鸿蒙上从源码自举。

```zsh
oo update
oo install python3
oo install command-line-tools
oo install rust
cargo new hello --vcs none
cd hello
cargo run
cargo test --all-targets
```

启动器需要 Python 3.11+ 和系统 zsh；编译需要 PATH 中的 SDK Clang、compiler-rt 和
`binary-sign-tool`（来自 `command-line-tools` 包），这些外部依赖不会自动安装。链接后自动签名程序、构建脚本及过程宏；
Cargo 使用系统 CA 验证 HTTPS。支持 `rustc@1.98.1-ohos.1` 和 `cargo@1.98.1-ohos.1` 等版本入口。
官方组件不包含 rustdoc，因此不支持 `cargo doc` 和文档测试。
已完成 HarmonyOS PC ARM64 上的原生编译、C 依赖、过程宏、测试、工具及迁移验收；
详见[适配说明](https://github.com/oheco/rust/blob/ohos/1.98.1/ohos/README.md)和 Release 验证附件。

## Go 原生工具链

`go` 收录 [Go 1.27.1 的 OHOS ARM64 适配发行版](https://github.com/oheco/go/releases/tag/go1.27.1-ohos.1)，
包版本为 `1.27.1-ohos.1`，对应上游版本 `1.27.1`。`go version` 显示
`go1.27.1 ohos/arm64`。安装和版本切换使用包版本 `1.27.1-ohos.1`。

```sh
oo update
oo install go
go version
```

也可指定 `oo install go@1.27.1-ohos.1`。归档中的工具已签名，包内根目录为 `go/`，
安装时使用 `strip_components: 1`，提供 `go` 和 `gofmt` 命令，并保留完整工具链布局。
使用 v1 包规范，兼容现有客户端。

构建需要 PATH 中的 `binary-sign-tool`（来自 `command-line-tools` 包，可用 `oo install command-line-tools` 安装）；
cgo 另需 OHOS SDK 的 Clang、LLD、llvm-ar 和 sysroot（`oo install command-line-tools`）。
将 `TMPDIR` 指向当前应用的私有可写目录；如配置过旧工具链的 `GOROOT`，先执行
`unset GOROOT`，让 Go 自动定位安装目录。客户端不会自动安装这些依赖。

已验证原生构建、运行、测试、cgo 等功能。完整支持范围和平台限制见
[适配说明](https://github.com/oheco/go/blob/go1.27.1-ohos.1/misc/harmony/README.md)及
[验证记录](https://github.com/oheco/go/blob/go1.27.1-ohos.1/misc/harmony/VALIDATION.md)。

## Git 原生命令行工具

`git` 收录 [Git 2.55.0 的 OHOS ARM64 适配版](https://github.com/oheco/git/releases/tag/v2.55.0-ohos.2)，
包版本为 `2.55.0-ohos.2`，`git --version` 显示 `2.55.0.ohos.2`。

```sh
oo update
oo install git
git --version
```

支持基础版本管理、merge、rebase、stash 及 SSH、HTTP/HTTPS clone/push/fetch/pull。
HTTPS 静态集成 libcurl 8.22.0 和 Mbed TLS 3.6.7 LTS，默认使用鸿蒙系统 CA 校验证书链和
主机名；私有 CA 可用 Git 的 `http.sslCAInfo` 配置。当前采用 HTTP/1.1，未包含 HTTP/2/3
和旧式 WebDAV push。SSH 使用系统 `ssh` 及用户配置的密钥。发行包已签名，保留完整辅助
程序与模板目录，运行无需额外安装 curl/TLS 库或编译工具链。
本地克隆请使用 `--no-hardlinks`；共享目录若触发仓库所有者
检查，请确认路径后配置具体的 `safe.directory`，不要关闭所有仓库的检查。

使用 v2 包规范，为各命令生成启动器，保留原始命令名；也可使用
`git@2.55.0-ohos.2` 等带版本号的命令。旧版 `2.55.0-ohos.1` 保留下载，该版本仅支持本地和
SSH 传输。完整支持范围见
[适配说明](https://github.com/oheco/git/blob/v2.55.0-ohos.2/contrib/harmony/README.md)和
[测试记录](https://github.com/oheco/git/blob/v2.55.0-ohos.2/contrib/harmony/VALIDATION.md)。

## Git LFS 大文件管理

`git-lfs` 收录 [Git LFS 3.8.0 的 OHOS ARM64 原生版](https://github.com/oheco/git-lfs/releases/tag/v3.8.0-ohos.1)，
包版本为 `3.8.0-ohos.1`。这是独立的 `git-lfs` 程序，由 `git lfs` 调用。

```sh
oo update
oo install git
oo install git-lfs
git lfs version
# 在需要使用 LFS 的仓库中启用：
git lfs install --local
git lfs track '*.psd'
```

Git 必须可从 PATH 调用；本目录已把此版本升为 schema v5，声明 `git *` 原生运行依赖，
新版客户端会自动解析，不虚构未经验证的最低版本。旧客户端的兼容索引将不再包含此 v5 包。
通常先执行 `git lfs install`
启用用户过滤器，再克隆已有 LFS 仓库；包安装本身不会改动 Git 配置和 hooks。
程序静态集成 Go 网络/TLS 和依赖，无需运行时安装 Go、curl 或 OpenSSL。已签名，
支持整体迁移及 `git-lfs@3.8.0-ohos.1 version`。内置 Git LFS 帮助可用
`git lfs help track` 查看。

已通过鸿蒙原生 Go 单元测试、clean/smudge/filter-process、HTTPS 认证上传下载、
克隆自动还原、fsck、历史迁移，以及含空格路径和本地复制回退验证。
HTTPS 默认校验系统 CA，私有 CA 可用 `http.sslCAInfo` 配置。SSH 使用系统 `ssh`；
真实 SSH/pure-SSH 和 Kerberos/NTLM 场景尚未验收。详见
[适配说明](https://github.com/oheco/git-lfs/blob/ohos/3.8.0/README.ohos.md)及
[验证记录](https://github.com/oheco/git-lfs/blob/ohos/3.8.0/ohos/VALIDATION.md)。

## tmux 终端复用器

`tmux` 收录 [tmux 3.5a 的鸿蒙原生适配版](https://github.com/oheco/tmux/releases/tag/3.5a-ohos.1)，
包版本为 `3.5a-ohos.1`。安装后可直接创建和恢复会话：

```sh
oo update
oo install tmux
tmux new-session -s work
```

Ctrl+B 后按 `%` 左右分屏、`"` 上下分屏、`c` 新建窗口、`d` 脱离会话。
重新连接使用 `tmux attach-session -t work`；也可使用版本命令 `tmux@3.5a-ohos.1`。

发行包已签名，静态集成 libevent 和 libtinfo，随包 terminfo 通过真实二进制位置自动查找，
无需另装这些库。默认 socket 位于应用私有目录
`/data/storage/el2/base/haps/entry/files/tmux-<UID>/`；其他终端环境可设置 `TMUX_TMPDIR`
或使用 `-S` 指定允许创建 Unix socket 的路径，共享目录及只读 `/tmp` 不适用。
包采用 v1 规范，`strip_components: 0`，保留 `bin/` 和 `share/` 的相对布局。

已验证分屏、窗口、中文输出、复制粘贴、缓冲区编辑、窗口缩放及断线重连。
终端应用完全退出、系统休眠或后台回收后的保活尚未验证。详细范围见
[适配说明](https://github.com/oheco/tmux/blob/3.5a-ohos.1/README.ohos.md)和
[验收记录](https://github.com/oheco/tmux/blob/3.5a-ohos.1/ohos/validation.md)。

## Python 原生解释器

`python3` 收录 [CPython 3.14.7 的鸿蒙 ARM64 社区预发布版](https://github.com/oheco/cpython/releases/tag/v3.14.7-ohos.1)，
包版本为 `3.14.7-ohos.1`，包含 pip、venv、开发头文件和自动签名的扩展编译器入口。

```sh
oo update
oo install python3
python3 -VV
python3 -m venv .venv
. .venv/bin/activate
python -m pip --version
```

支持 SSL、ctypes、SQLite、压缩库、readline/curses、子进程和多进程。使用 v2 包规范，
命令启动器保留真实安装路径，支持 `python3@3.14.7-ohos.1`、`pip3@3.14.7-ohos.1`
及 `python3-config@3.14.7-ohos.1` 等版本入口。运行包已签名，解压时移除一层根目录。

原生扩展编译需 PATH 中的 OHOS SDK Clang 和 `binary-sign-tool`（来自 `command-line-tools` 包），客户端不会自动安装
这些工具。涉及 Unix socket 或严格 POSIX 权限时，将 `TMPDIR` 指向应用私有可写目录。
本版未包含 Tk、gdbm/ndbm 和可选 libuuid 扩展；Python `uuid` 和 `dbm.sqlite3` 可用。
通用 Linux/musllinux 二进制 wheel 不兼容。仅验证了 HarmonyOS PC ARM64 原生终端，
其他架构、系统版本和手机应用沙箱未验证。

已通过 15 项原生集成检查和 7 个上游测试文件（1,153 项测试，29 项跳过）。
运行包保留 GNU Readline GPLv3 等第三方许可证，完整对应源码随 Release 发布。
详见[构建说明](https://github.com/oheco/cpython/blob/v3.14.7-ohos.1/Tools/ohos/README.md)
及[验证记录](https://github.com/oheco/cpython/blob/v3.14.7-ohos.1/Tools/ohos/VALIDATION.md)。

## Node.js 原生运行时

`nodejs` 默认安装 [Node.js 24.24.0 LTS 的鸿蒙 ARM64 社区适配版](https://github.com/oheco/node/releases/tag/v24.24.0-ohos.1)，
包版本为 `24.24.0-ohos.1`，包含 npm/npx 11.21.3、Corepack 0.37.0、开发头文件及扩展签名入口。
保留 [24.21.0-ohos.1](https://github.com/oheco/node/releases/tag/v24.21.0-ohos.1) 供并装和回切。

```sh
oo update
oo install nodejs
node --version
npm --version
node -p "process.platform + '/' + process.arch"
```

已使用旧版的用户可先并装，不改变当前启用版本：

```sh
oo update
oo install nodejs@24.24.0-ohos.1 --no-switch
node@24.24.0-ohos.1 --version
npm@24.24.0-ohos.1 prefix -g
```

确认后执行 `oo switch nodejs 24.24.0-ohos.1`，保留旧版即可用 `oo switch nodejs 24.21.0-ohos.1` 切回。
`node`、`npm`、`npx` 和 `corepack` 均提供带版本号的入口。各版 npm 的默认全局目录独立，切换不会迁移已有应用。
平台标识为 `openharmony/arm64`，运行包已签名，支持含空格的安装路径。

保留 JIT、WebAssembly、完整 ICU、Inspector、SQLite 和 OpenSSL。纯 JavaScript 使用
无需 Python 或 SDK；原生扩展需另装 Python 3、OHOS SDK Clang/LLVM 和 `binary-sign-tool`，
并使用应用私有的可写 `TMPDIR`。24.24.0 默认使用 Ninja，24.21.0 需要 GNU Make。
单独升级 npm 可能覆盖随包 node-gyp 的适配。通用 Linux ARM64 预编译扩展不兼容，手机沙箱尚未验证。

24.24.0 已在鸿蒙 PC ARM64 上通过 5,706 项上游默认测试、207 项原生扩展等测试、260 项 C++ 测试、
7 项 V8 回归和 12 项原生检查。已验证真实 npm 下载、隔离全局安装和卸载、离线编译签名与共享库迁移。
完整对应源码随 Release 提供，详见[构建与使用说明](https://github.com/oheco/node/blob/v24.24.0-ohos.1/tools/ohos/README.md)
及[验证记录](https://github.com/oheco/node/blob/v24.24.0-ohos.1/tools/ohos/VALIDATION.md)。

## .NET 10 LTS Runtime、ASP.NET Core 和 SDK

`dotnet-sdk` **10.0.401-ohos.2** 内含 .NET Runtime 与 ASP.NET Core **10.0.12**，
支持鸿蒙本机 C# 构建、CoreCLR JIT、ReadyToRun 和 NativeAOT，以及 Web 模板、
MVC/Razor、Razor Pages、Blazor 服务端、SignalR 和托管 gRPC。
仅运行 Web 应用可安装 `aspnetcore-runtime` **10.0.12-ohos.1**，使用
`aspnetcore-runtime application.dll`；仅运行普通托管应用可用 `dotnet-runtime`
**10.0.12-ohos.1**。各包包含自身所需运行时，可独立安装。

```sh
oo update
oo install command-line-tools
oo install dotnet-sdk
dotnet --info
dotnet new web -o hello-web
cd hello-web
dotnet run --urls http://127.0.0.1:5080
```

构建需 PATH 中的 `binary-sign-tool`（来自 `command-line-tools` 包），NativeAOT 还需鸿蒙 LLVM 的 Clang、LLD
和 llvm-objcopy；本描述未将这些构建工具声明为自动安装依赖。SDK 无需另装运行包。原生工具已签名，
构建/发布的本机文件自动签名，发布时保留 ICU、OpenSSL 和 C++ 运行库。
NativeAOT 保留上游限制；Web AOT 适用于支持裁剪的 Minimal API，可使用
`dotnet new webapiaot`，以 `dotnet publish -c Release -r openharmony-arm64` 发布。
MVC/Razor 和 Blazor 服务端使用 CoreCLR。

验收环境为 HarmonyOS PC ARM64 API 26、7.0.0.105、内核 1.13。支持含空格路径、
`dotnet@10.0.401-ohos.2` 与 `aspnetcore-runtime@10.0.12-ohos.1` 版本入口。
入口使用当前终端应用的私有临时目录，可通过 `DOTNET_OHOS_TMPDIR` 配置。
服务的内容、上传、日志和 Data Protection 密钥目录需要可写；部署 HTTPS 时使用
自己的证书。NuGet 支持标准 HTTP/HTTPS 代理变量。

HTTP/3 所需 MsQuic 未随包提供；IIS/HTTP.sys 属于 Windows 功能。
GUI、workloads、移动应用打包、原生 Grpc.Tools/protoc 及系统开发证书信任未验证，
Kerberos/GSSAPI 未启用。通用 Linux 原生 NuGet 依赖需要鸿蒙适配，手机沙箱未验证。
旧 SDK **10.0.401-ohos.1** 保留下载，该版本不含 ASP.NET Core。
详情见 [Runtime Release](https://github.com/oheco/dotnet-runtime/releases/tag/v10.0.12-ohos.1)、
[ASP.NET Core Release](https://github.com/oheco/dotnet-aspnetcore/releases/tag/v10.0.12-ohos.1)
和 [SDK Release](https://github.com/oheco/dotnet-sdk/releases/tag/v10.0.401-ohos.2)。

## 官方 command-line-tools

`command-line-tools@26.0.0.201` 原样镜像华为官方归档，包含 SDK 26.0.0.105 / API26、
Hvigor 7.26.8、OHPM 6.0.1、LLVM、CMake 和签名工具。归档为 tar.gz、2183292474 字节，
SHA-256 为 `60929c00ae486cc038ea48145497ad34dbd4ac6a25c3f2fa895ce74afb4607f5`，
公共地址 `https://s3.oheco.org/command-line-tools/26.0.0.201/commandline-tools-harmonyos-26.0.0.201.tar.gz`。
大于 GitHub 的单资产限制，因此 Release 提供固定外部链接；不重打归档。

安装保留 `sdk/default/{openharmony,hms}` 及组件相邻资源，提供65个原 SDK 命令和
`hvigor`、`hvigorw`、`ohpm`。`js_rawheap_translator` 退出；不新增 LLDB/CodeLinter 命令。
包内 Node/npm/npx/corepack 不创建全局命令，Hvigor/OHPM 启动器只对子进程设置私有 Node
目录、PATH 和 SDK 根。完整许可遵循华为组件条款与随包第三方 NOTICE/LICENSE。

五个旧 SDK 组件和旧 npm `@oheco/hvigor` 从所有当前兼容索引退出，历史描述移入 `retired/`。
升级不会卸载用户旧文件；`oo unlink` 可释放旧 native/toolchains 命令，保留原始收据和版本。
旧 npm 适配器按原作用域卸载。`oo sdk` 和视图卸载保护已删除，保留旧工程时保留源组件，
显式 remove/cascade/autoremove 可能使视图失效。Godot Editor 本次不迁移。

完整 v6 索引用于新版 oo 和网站，v1–v5 只保留可解码的整个包；不得删除启动环境配置
伪装成旧格式。自举包持续使用 schema1 / tar.gz，使旧客户端可以升级到0.11.0。
原始归档包含8对大小写冲突头文件，客户端保留全小写版本；需要大写变体定义的代码需另行适配。
更多说明见 [发布仓库](https://github.com/oheco/command-line-tools) 和
[oo 迁移说明](https://github.com/oheco/oheco/blob/main/docs/MIGRATION.md)。

### 按命令启动环境 v6

`artifacts.<platform>.launcher_options` 是命令到选项的映射，名称必须在 `launchers` 中。
`environment` 的值和 `path` 的条目都为包内相对路径；`interpreter` 可为 `sh`。
`arguments` 是原始参数数组，`${PACKAGE_ROOT}` 替换为实际包根，其他内容按字面传递。
这些配置仅作用于启动的进程；旧空选项启动器保持相同字节。含选项的安装收据需要状态schema3，
先升级 active oo 到0.11.0；`--no-switch` 也需要相同状态格式。

## 语言包规范 v3

v3 在包级增加 `package_manager`（`oheco`、`pip`、`npm`）。不设置时按原生包处理。
语言包必须设置 `package_name` 表示真实的 Python/npm 包名；`name` 继续作为目录名称。
`latest` 仍按目标平台指定版本。每个版本只允许一种产物字段：

| 包管理器 | 版本字段 | 内容 |
| --- | --- | --- |
| oheco | `artifacts` | 原有的平台到归档映射 |
| pip | `pip_artifacts` | 同一版本的多个 wheel，pip 按解释器、ABI 和平台选择 |
| npm | `npm_artifacts` | 单个不可变 `.tgz` 及归档中的 `package.json` |

语言产物共有 `url`、`sha256`、`size`、`filename`；Python 另有可选
`requires_python`、`requires_dist`，npm 必须有 `package_json`。包名、版本、依赖和兼容性
元数据来自实际归档，使用 oheco 的 `oo-index --inspect <文件> --package-manager pip|npm
--url <发布地址>` 生成。`sh scripts/build.sh` 只校验描述字段本身，并生成当前完整索引和
各历史版本兼容索引；历史自举入口不变。需要重新从远端核对全部产物及元数据时，可另行运行
`sh scripts/build.sh --verify-artifacts`。

语言包通过 oo 的临时源交给 pip/npm 安装，适配仓库仍属于 oheco，发行包仍使用 GitHub
Release。无需维护常驻 PyPI/npm 服务。安装环境、代理、锁文件及预编译要求见
[oheco 语言包说明](https://github.com/oheco/oheco#python-与-nodejs-包)。pip/npm 的依赖继续由
各自后端在所选环境中即时解析，不复制为版本级原生 `dependencies`，也不建立外部安装镜像。
Pages 构建器固定到已验证的 `oheco v0.11.0` 提交，支持 v6 和全部兼容索引；
后续升级同样先发布并验证生成器，再更新 pin 和部署。

## DeepSeek Harness

`deepseek-harness` 收录 [DeepSeek Harness 0.2.0-rc.2-ohos.1](https://github.com/oheco/deepseek-harness/releases/tag/v0.2.0-rc.2-ohos.1)，
提供鸿蒙 PC ARM64 上的 CLI/headless、浏览器 Web 和鸿蒙 App 连接管理工程。安装使用 oo 0.10.0 或更高版本、
Node.js 24 及 `/usr/bin/zsh`：

```sh
oo update
oo install deepseek-harness -- --global --prefix "$HOME/.local"
export PATH="$HOME/.local/bin:$PATH"
dsh --help
```

将 `DSH_HOME` 设置为可写的应用私有目录，并配置 `DEEPSEEK_API_KEY`，然后使用
`dsh --profile headless "你的任务"`，或运行 `dsh web --host 127.0.0.1 --port 0 --no-open`
并打开输出的认证地址。通过 `oo remove deepseek-harness -- --global --prefix "$HOME/.local"`
卸载。oo 0.10.0 起，不带 `--` 时 npm 默认使用全局作用域；使用 `--` 后由后端参数指定作用域，
上例显式使用 `--global` 和 `--prefix`。隔离验证请将 prefix 指向独立目录。npm 管理安装目录和命令入口；
node-pty、Koffi、sharp 及 ripgrep 的适配包作为固定版本依赖自动安装，不需要额外配置 npm 源
或运行编译脚本。

完整运行包保留已验证的 Host、Client、Web 和原生系统扩展构建，之后单独更新 CLI 与客户端资源；
最终提交未全量重建。Rust 工具链和部分打包器使用官方鸿蒙预编译包；图片与 CSS 引擎等复用固定的上游 WASM。

`app` 工程指向独立更新的 App `0.2.0-rc.2-ohos.2`，支持保存本地与远程连接，并原样接入 broker 0.5 SDK，
包含账号刷新持久化、最近页面保留与本地端口优先复用。CLI/Web 运行包版本仍为 `0.2.0-rc.2-ohos.1`。
导出后由用户自行构建和签名：

```sh
oo export deepseek-harness app --output ./DeepseekHarnessApp
```

App versionCode `1000006` 已在电脑和手机完成安装，物理验收仅覆盖安装；未启动应用、执行 UI 操作或
验证网络续传。个人签名 HAP 和设备签名资料不作为公开附件，详情见
[App 验证记录](https://github.com/oheco/deepseek-harness/releases/download/app-v0.2.0-rc.2-ohos.2/deepseek-harness-app-0.2.0-rc.2-ohos.2-validation.json)。

鸿蒙默认使用 zsh、完整文件系统和进程权限，关闭审批；此平台未提供沙箱。
持久终端需要带 `termios` 的 Python 3。发行版基于上游候选版本，不包含 Electron 和
Python SDK；本地确定性模型和 Web 验收已通过，真实远程模型调用未验收。功能和原生验收范围见
[适配说明](https://github.com/oheco/deepseek-harness/blob/ohos/0.2.0-rc.2/ohos/README.zh.md)与
[发行验证记录](https://github.com/oheco/deepseek-harness/releases/download/v0.2.0-rc.2-ohos.1/deepseek-harness-0.2.0-rc.2-ohos.1-validation.json)。

## DevEco 项目规范 v4

v4 在每个版本中增加可选的 `projects`，与 `artifacts` 并列。项目以名称为键，
值描述不可变项目归档，供 `oo export` 下载、校验和解压。原生版本允许只提供项目，
或同时提供安装产物和项目；pip/npm 版本也可额外提供项目。

项目描述包含 `url`、`sha256`、`size`、`format`、`strip_components` 和可选的
`description`，字段含义与安装归档一致。项目名使用字母/数字开头，允许字母、数字、点、
下划线、加号和连字符，最多 128 字符；不声明 `binaries` 或 `launchers`。
支持 `zip` 和 `tar.gz`，大小、摘要、解压层级和路径限制沿用安装归档规则；
项目中的大小写冲突在解压验证时直接拒绝，保留源码完整性。可选的 `--verify-artifacts`
会实际下载项目，核对摘要和大小，并在隔离临时目录解压验证；目录验证不执行项目代码。

`latest` 继续按目标平台填写版本；只含项目的版本也可被引用。`oo export` 默认取
当前平台的 latest；在其他平台导出时，如果各平台 latest 指向同一版本也可直接引用，存在歧义时指定版本。
只有一个项目可省略项目名，多项目需要指定。以下以 `example-project` 为示例包名，
使用时替换为目录中实际收录的包及版本：

```sh
oo export example-project --output ./ExampleProject
oo export example-project@1.0.0-ohos.1 editor --output './Example Project'
```

输出目录默认当前目录，现有同名顶层文件/目录会导致导出失败，不覆盖或合并。
项目导出后由用户在 DevEco 中构建、签名和安装，不计入 `oo list` 或 `oo remove`。
归档必须保留许可证，包含构建所需资源，并排除个人账号、签名证书和本机 SDK 路径。

仅使用项目功能的包继续采用 `schema_version: 4`；新增原生安装依赖时才升到 v5。
当前网站读取 v6，v1–v5 索引仅保留各自能够读取的完整包描述。

## 原生软件依赖规范 v5

在**每个版本**中可选声明 `dependencies`，不是包级全版本通用字段。例如 Git LFS 的真实
运行要求使用 `{"name":"git","constraint":"*"}`；不把 Go、LLVM、SDK 等构建工具批量附加为运行依赖。
以下只是版本字段片段，完整版本还必须含合法的 `artifacts`：

```json
{
  "version": "1.2.0-ohos.1",
  "dependencies": [
    {"name": "runtime", "constraint": ">=2 <3 OR =4.0", "version_basis": "upstream", "platforms": ["ohos-arm64"]}
  ]
}
```

示例中的 `runtime` 是占位名称；真实声明必须引用目录中有匹配产物的原生包。

- `name`、`constraint` 必填；`version_basis` 省略默认 `package`，按目标的 `version` 判断。
  `upstream` 按显式 `upstream_version` 判断，缺失报错，不猜测或去除 `-ohos.N`。
- `platforms` 省略或 `[]` 表示源版本所有产物平台；显式列表不可重复，必须属于源版本的
  `artifacts`。目标在每个适用平台都必须至少有一个满足约束的可安装版本，不要求都是 latest。
- 字段存在即需包 schema 5；字段必须是数组，不接受 `null`。源版本必须有原生 `artifacts`，
  项目专用版本、pip/npm 版本不能声明；引用目标也不能是语言包或项目专用产物。
- 同一版本按依赖名称去重，禁止自身引用。约束冲突及**实际选择**的版本图循环由安装 resolver
  判断；目录校验不把所有可选版本边合并后误报循环。精确依赖和范围都不会触发外部安装器。
- 支持 `>`、`>=`、`=`、`==`、`!=`、`<`、`<=`、裸精确版本和 `*`。空白、逗号、`AND`/`&&`
  表示 AND，`OR`/`||` 表示 OR，AND 优先；所有分支都验证，不支持括号、局部通配符、`^` 或 `~`。
- 不是全局 SemVer：数值核心任意段，忽略前导/尾随补零；`1 == 01.0.0`、四段 SDK 按数字比较。
  `3.5 < 3.5a < 3.5b < 3.6`；预发布早于同版本正式版，标识大小写敏感且数字自然排序，
  如 `26.0.0.35-Beta2 < 26.0.0.35-Beta10 < 26.0.0.35`。
  `-ohos.N` 在基础版本之后按数字修订比较，未声明相当于 0；`ohos.10 > ohos.2`。
  其他 opaque 字符串仅精确/不等/`*` 匹配，涉及范围明确拒绝；`v` 前缀和 `+metadata` 没有特殊语义。

JSON Schema 定义结构门槛；完整约束语法、按名称重复、自引用、引用目标与逐平台可满足性由
共享的 Go `oo-index` 执行。根 `schema/` 对应 v6，`schema/v1`–`schema/v5` 冻结旧协议。
网站展示所有 manager，切换版本会更新对应依赖；`<由npm管理>` / `<由pip管理>` 仅表示管理归属，
不声称已经安装，不创建外部安装状态镜像。oo 0.10.0 起，`oo install/remove` 在没有 `--` 时为 npm
使用默认全局作用域；pip 默认装进所选解释器环境。使用 `--` 后不注入默认作用域，其后参数原样传给后端。
要指定 npm 安装目录可写 `oo install deepseek-harness -- --global --prefix "$HOME/.local"`，
卸载用相同参数；隔离验证请将 prefix 指向独立目录。`oo npm` /
`oo pip` 子命令已移除；安装之后直接用原生 `npm` / `pip` 查询和管理。升级后的 state schema 2 禁止旧客户端再管理
同一 root；`installed.v1.backup.json` 仅供参考，不是修改安装目录后可直接恢复的快照。
原生 `--autoremove` / `--cascade` 不适用于外部包，`-y` 不隐含清理；后端即时解析也不保证
跨 root 的反向依赖保护，pip 卸载后的依赖保留由 pip 决定。

离线开发验证（不下载发行产物）可以运行：

```sh
GOPROXY=off GOSUMDB=off sh scripts/build.sh
python3 scripts/test-v5.py --output public
node scripts/test-site.cjs
```

发布仍须另行完成原生安装验收；本轮只做本地验证，不联网、不提交、不发布。
