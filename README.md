# 云联音乐宝盒 YunMusic-Win — 音乐下载器

多音源的音乐搜索、**边下边播**与下载工具。Windows / Linux 都是**单文件**，双击即用，不需要安装运行时。

![LenoMusic 截图](docs/screenshot.png)

## 功能

- **多音源搜索**：酷我 / 网易云 / 酷狗 / QQ / 音乐库一起搜；可按歌名、歌手、专辑筛选
- **下载**：Range 分片 + 断点续传 + 暂停 / 继续 / 取消 + 多首并行；可只下歌词
- **播放**：内置播放条与歌词浮层（逐字 / 译文 / 纯文本都能放）；双击任意一行 = 从这一行起播，没下过的**边下边播**
- **下载管理**：下载窗口分「任务 / 历史 / 已下载」三页，右键可定位文件、复制文件名、删除、整理歌词
- **歌词**：双语 / 只要原文 / 只要译文；`.lrc` 不带逐字标签（跟唱用的逐字时间另存 `.lrcx`）
- **文件名**：歌名 - 歌手 / 歌手 - 歌名 可切换，已下载文件支持批量改名
- **导入歌单**：粘贴网易云 / QQ 音乐 / 酷狗公开歌单链接，或导入 CSV / M3U / M3U8 / TXT 清单；批量搜索 → 打分分档 → 手动确认 → 加入下载队列（窗口内可「下载模板…」）
- **音乐库**：扫描目录 → 查重（移到 `.recycle`）/ 音质升级 / 按目录与文件名模板整理迁移（只处理下载历史里能匹配到的文件，并同步更新下载记录）
- **目录与命名模板**：平铺 / 按歌手 / 按歌手+专辑 / 按平台 / 按歌单，文件名模板可选并实时预览
- **界面**：字号三档（小 / 标准 / 大）；设置、关于、确认框都是窗口内浮层

## 下载

到 [Releases](../../releases) 下载：

| 平台 | 文件 | 用法 |
| --- | --- | --- |
| Windows x64 | `YunMusic-Win-v0.2.15.1.exe` | 双击运行 |
| Linux x64 | `YunMusic-Win-v0.2.15.1-linux-x64` | `chmod +x LenoMusic-linux-x64` 后运行 |
| macOS（Intel / Apple Silicon） | 见社区原生客户端 | [skywong-55/LenoMusic-for-Mac](https://github.com/skywong-55/LenoMusic-for-Mac) |

单文件内嵌图标、原生库和资源，首次运行解包到用户缓存目录。

## 从源码运行

Intel Mac（macOS 15 及以上）可双击 `macos/build.command` 构建 `LenoMusic.app`，详见 [macOS 构建说明](macos/README.md)。

社区维护的原生 macOS 客户端（Intel + Apple Silicon，Release `v0.2.10-mac.1`）与源码、构建脚本见 [skywong-55/LenoMusic-for-Mac](https://github.com/skywong-55/LenoMusic-for-Mac)。

需要 [LenoLang](https://github.com/cheng8214/LenoLang) 的运行时与 `leno_module/`（LenoSDL3、LenoWeb、LenoMusic 等）；Leno 官网 <https://s4.v100.vip:19416/>（下载页 <https://s4.v100.vip:19416/download.html>）。

```bat
:: GUI
leno.exe musicdl_gui.leno

:: CLI
leno.exe musicdl.leno 周杰伦 晴天
```

CLI 其它用法：`-n 3` 下前三首、`-s` 只搜索、`-o D:\Music` 指定目录、`--lyric-only` 只下歌词、`--help` 看全部。

## 打包

```bat
leno.exe -p --onefile musicdl_gui.leno
```

产物在 `dist/`：Windows 是一个 `.exe`，Linux 是单文件（另附桌面图标与入口）。

### Linux 桌面集成

Linux 上图标不内嵌在可执行文件里（ELF 没有"内嵌图标"的概念），桌面环境靠**窗口应用身份**（app_id / WM_CLASS）匹配 `.desktop` 文件来显示图标。本应用已把身份与文件名解耦：代码里 `SDL3.setAppId("LenoMusic")`（`musicdl_gui.leno` 的 `main()`），`resource.toml` 的 `[pack] app_id = "LenoMusic"` 让打包器产出同名的 `LenoMusic.desktop` + `LenoMusic.png`。

打包后按提示安装（把 `dist/` 换成你的实际路径）：

```bash
cp dist/LenoMusic.png      ~/.local/share/icons/hicolor/48x48/apps/
cp dist/LenoMusic.desktop  ~/.local/share/applications/
update-desktop-database ~/.local/share/applications/ 2>/dev/null || true
```

之后从应用菜单/dock 启动即可看到图标；直接运行二进制（哪怕改了名）身份也来自代码，图标不会丢。验证：`WAYLAND_DEBUG=1 ./dist/LenoMusic` 后在日志里找 `xdg_toplevel.set_app_id("LenoMusic")`。

> 注：`[pack] app_id` 与 `setAppId()` 两处必须写同一个值（打包器看不到应用代码，一致性由开发者保证）。

## 支持作者

如果 LenoMusic 帮到了你，欢迎在[爱发电](https://afdian.com/a/lenolang)上捐助，用于服务器开销与持续开发。

## 说明

- 本工具只负责按你的要求取直链并保存到本地；不提供内容分发，仓库里也不含音频。
- 下载内容的版权归各平台与权利人所有，请仅用于个人学习、试听与已购内容的备份，并遵守平台服务条款。
- 许可：[Apache-2.0](LICENSE)。代码源自 [LenoLang](https://github.com/cheng8214/LenoLang)（Apache-2.0），派生部分的版权声明继续保留。

开发相关：`test/` 下是可直接运行的离线回归脚本；`--check` 可做静态语义检查。

---

<!-- ===== 新版本升级指南：每次新版本前必读，改动清单同步维护在此 ===== -->

### 新版本升级指南（给 AI / 下一次直接照做）

> 本节在版本分支的 README 里 `YunMusic-Win-v0.2.15.1` 上。下一次拿到新版本号时，
> 按本文从第 2 节开始执行即可，不要重新摸索、不要本地编译、不要盯云编译进度。

### 0. 固定约定（每次不变）

| 项 | 值 |
|---|---|
| 上游仓库 | `cheng8214/LenoMusic`（Leno 音乐下载器原仓库） |
| 目标仓库 | `Yunconnect/YunMusic-Win`（https://github.com/Yunconnect/YunMusic-Win ） |
| 目标分支命名 | `YunMusic-Win-v<版本号>`，例：`YunMusic-Win-v0.2.15.1` |
| 软件显示名 | 云联音乐宝盒 |
| 英文显示名 | `YunMusic`（凡界面显示的 `LenoMusic` 一律改 `YunMusic`） |
| exe 产物名 | `YunMusic-Win-v<版本号>.exe`，例：`YunMusic-Win-v0.2.15.1.exe` |
| 只编译 | Windows 版本（不要编 Linux / macOS） |
| 云编译触发 | **只有手动触发**（`workflow_dispatch`）。push 永远不触发，不要加 `push:`/`release:` 触发器 |
| 本地编译 | **不要**在本地跑 Wine / leno 打包验证（用户明确要求：只改代码推仓库云编译） |
| 触发后行为 | 触发成功就立刻通知用户（含 run 链接），**不要盯进度、不要轮询等完成**。以后皆是如此 |
| 默认分支 | **没有 `main`，且不要建 `main`**。默认分支 = 当前版本分支（原因见第 4 节 GitHub 限制） |

### 1. 基线版本口径

- 以原仓库**最新正式版 tag** 为基线（例：`v0.2.15.1`），不是 `main` HEAD 的未发布提交。
  - 原因：`main` 上可能已有新提交但 `version.txt` / `dl_version.leno` 的 `APP_VERSION` 还没升版，
    直接拿 HEAD 会出现“版本号对不上内容”的情况。用户说“最新版”默认指最新 tag；
    若用户明确说要 `main` 最新提交，再改用 `main`，并在提交说明里写清。
- 工具链：LenoLang Windows 包，当前锁定 `v0.5.5`
  （`https://github.com/cheng8214/LenoLang/releases/download/v0.5.5/LenoLang-v0.5.5-win64.zip`）。
  升版时若上游出了更新的 LenoLang，先看原仓库该 tag 的关于页/`leno.toml` 要求再决定是否跟着升，
  不要无脑追新（模块版本不满足会在打包时直接报错）。

### 2. 新版本操作步骤（照顺序执行）

```bash
# 1) 克隆上游并切到最新 tag（版本号以用户给的为准，如 v0.2.15.1）
git clone https://github.com/cheng8214/LenoMusic.git
cd LenoMusic
git checkout v<版本号>            # 例：git checkout v0.2.15.1

# 2) 从该 tag 新建目标分支
git checkout -b YunMusic-Win-v<版本号>

# 3) 按第 3 节清单逐项修改（改完跑校验 grep）
# 4) 更新 .github/workflows/build-windows.yml 里的版本号（第 3 节最后一项）
# 5) 提交并推送到目标仓库的版本分支（不要推 main）
git remote add YunMusic-Win https://github.com/Yunconnect/YunMusic-Win.git
git push YunMusic-Win YunMusic-Win-v<版本号>

# 6) 确认默认分支 = 本版本分支（第 4 节），然后手动触发云编译
gh workflow run build-windows.yml --repo Yunconnect/YunMusic-Win --ref YunMusic-Win-v<版本号>

# 7) 通知用户：已推送 + 已触发 + run 链接。不盯进度，到此结束。
```

推送本身**不会**触发编译（工作流没有 `push` 触发器），第 6 步的手动触发不可省略。

### 3. 必改清单（每次新版本都要核对一遍，不要只改版本号）

上游每次发版都可能改动这些文件/行号会漂移，**一律按搜索字符串定位**，不要按旧行号盲改。

#### 3.1 显示名：`Leno 音乐下载器` → `云联音乐宝盒`（共 5 处）

文件 `musicdl_gui.leno`：

- 标题栏更新提示：`titleBar.set_title("Leno 音乐下载器  v" ...)`（含“新版本 v”那行）
- 标题栏初始标题：`title: "Leno 音乐下载器  v" + ver.APP_VERSION`
- 窗口标题：`SDL3.createWindow({title: "Leno 音乐下载器", ...})`

文件 `dl_about_win.leno`：

- 关于浮层标题：`title: "关于"`（只有两字，见 3.5，不要写全称）
- 关于页头部大标题：`text: "Leno 音乐下载器"` → `云联音乐宝盒`

文件 `musicdl.leno`（CLI）：`musicdl (Leno) v` → `musicdl (YunMusic) v`（两处打印），
且帮助首行 `— 音乐下载器，` → `— 云联音乐宝盒，`。

校验（改完应为 0 命中，`macos/` 目录除外）：

```bash
grep -rn "Leno 音乐下载器" --include="*.leno" . | grep -v "^./macos/"
```

#### 3.2 英文显示名：`LenoMusic` → `YunMusic`（仅限“显示/身份”用途）

文件 `musicdl_gui.leno`：

- `SDL3.showMessageBox("LenoMusic", ...)` → `"YunMusic"`
- 托盘提示：`tray.init(..., "LenoMusic")` → `"YunMusic"`
- 应用身份（`main()` 开头两行）：`SDL3.setAppId("LenoMusic")` / `SDL3.setAppName("YunMusic")`
  两处都改成 `YunMusic`，且必须与 `resource.toml` 的 `[pack] app_id` 一致（见 3.6）。

文件 `resource.toml`：`app_id = "YunMusic"`（连同上方注释里的示例名一起同步）。

#### 3.3 默认黑夜模式

文件 `dl_settings.leno`：`DlSettings` 结构体里 `bool dark = true`
（原版为 `false`，注释写“默认关”；改后注释口径为“云联音乐宝盒默认开（老配置缺字段走黑夜 ✓）”）。
同文件 `load()` 里 `if m.has("dark")` 那行只是回读配置，不用动（缺键时保持结构体默认值 `true` 即生效）。

同步测试：`test/test_settings.leno` 中黑夜模式一段的初始断言
`assert_eq(dk0.dark, false)` → `assert_eq(dk0.dark, true)`，注释同步改口径。
注意：该测试后半段“默认对象存盘后回读”的断言应为 `dark == true`（存盘值就是默认值 true）；`test_settings.leno` 里另有 `lyric` 的存盘回读断言一并核对（见 3.4）。

#### 3.4 “同时下载歌词”默认不勾选（⚠️ 有坑：只改默认值不生效）

文件 `dl_settings.leno`：`bool lyric = false`
（原版为 `true`，注释“启动时默认勾上”）。勾选框创建处
`musicdl_gui.leno` 的 `lyricBox = SDL3.createCheckBox({..., checked: cfg.lyric, ...})`
读的就是这个默认值，不用另改。

⚠️ **血泪教训（v0.2.15.1 已实测踩过）**：只改结构体默认值 `lyric = false` **不够**。
老用户（以及任何装过上游版的用户）配置目录 `%APPDATA%\LenoMusicDl\settings.json`
里已存着上游默认写下的 `lyric: true`，`load()` 读盘时会把默认值覆盖回 `true`，
看起来就像“没改”。必须同时做**一次性迁移**（已在 v0.2.15.1 修复提交里实现，
新版本从上游拷代码时要把这段迁移一起搬过来，不要只抄 `lyric = false` 一行）：

- `load()` 里：`int cfgver = jsons.get_int(m, "cfgver", 1)`；
  `cfgver < 2`（老配置）→ 强制 `s.lyric = false`；`cfgver >= 2` → 才按存盘的
  `lyric` 回读（这样用户之后自己勾上、存盘后不会再被强制改回去）。
- `save()` 的写盘字典里加 `cfgver: 2`（与 `version: 1` 并列，`version` 是老的格式版本别动）。
- 同步测试 `test/test_settings.leno`：默认对象 `lyric == false`、存盘回读仍 `false`、
  手动置 `true` 存盘后回读 `true` 三条断言。

验收方法：用一份含 `"lyric": true` 且无 `cfgver` 的旧 `settings.json` 启动，
“同时下载歌词”应为不勾选；之后手动勾上、保存、重开，应仍为勾选（迁移只跑一次）。

#### 3.5 关于页：标题只有「关于」两字、正文只有出品行、窗口要小

文件 `dl_about_win.leno`（整文件已在 v0.2.15.1 修复提交里重写，新版本直接沿用该文件，不要从上游拷回）：

- 弹窗标题：`title: "关于"` —— **只有「关于」两个字**，不要写“关于云联音乐宝盒”全称。
- 正文：只有一个 Label，内容常量 `ABOUT_TEXT = "云联软件科技出品@2027"`。
  **不显示版本号、不显示致谢、不显示免责声明**，头部图标+软件名+版本行也不要了。
- 窗口尺寸：`w: 340, h: 180`（按一行文字收小；`build_body` 的 `dw/dh` 同步 340/180）。
  ⚠️ 原版是 700×560，精简正文后若不改尺寸会出现截图那样大面积留白（用户已投诉过），
  改尺寸时弹窗创建处和 `build_body` 两处要一起改。
- 底部保留“关闭”按钮一行即可，不需要 ScrollView（正文只有一行滚不动）。

验收标准：点开关于，标题栏只有「关于」，正文只有 `云联软件科技出品@2027` 一行，
窗口明显小于主窗口、没有大片空白。

#### 3.6 版本检查指向新仓库（避免误报上游新版本）

文件 `dl_version.leno`：

- `APP_VERSION` **不要改**，保持与上游 tag 一致的版本号字符串（如 `"0.2.15.1"`）。
- `VERSION_URLS`：指向新仓库本版本分支的 `version.txt`：
  `https://raw.githubusercontent.com/Yunconnect/YunMusic-Win/YunMusic-Win-v<版本号>/version.txt`
  （升版时更新这里的版本号段；备用地址给同样的新仓库地址即可，原版的 gitee/GitHub 上游地址必须删掉，
  否则会误报原仓库的新版本）。
- `DOWNLOAD_URL` → `https://github.com/Yunconnect/YunMusic-Win/releases`

文件 `version.txt`（仓库根目录）：`url` 字段 → `https://github.com/Yunconnect/YunMusic-Win/releases`。
版本号和 `note` 保持上游原样。

#### 3.7 README 显示名

文件 `README.md`：标题 `# 云联音乐宝盒 YunMusic-Win — 音乐下载器`；
“下载”表里 Windows 行文件名改 `YunMusic-Win-v<版本号>.exe`（Linux 行同步改名，只为文档一致，不实际编译）。

#### 3.8 云编译工作流（只改版本号，其他别动）

文件 `.github/workflows/build-windows.yml`：把三处版本号同步为新版：

- “Rename exe” 步骤里的目标名 `YunMusic-Win-v<版本号>.exe`（含 `Where-Object` 排除名判断）
- 上传产物的 `path: YunMusic-Win-v<版本号>.exe`
- artifact 名 `YunMusic-Win-v<版本号>-windows-x64`

工作流其余部分固定不变：`on: workflow_dispatch:`（**禁止加 push 触发**）、
`runs-on: windows-latest`、下载 LenoLang v0.5.5 zip 解压找 `leno.exe`、
打包命令 `leno.exe -p --onefile --pack-target=windows-x64 musicdl_gui.leno`、
重命名产物、`actions/upload-artifact@v4` 上传。不要改成多平台构建。

### 4. GitHub 默认分支的坑（曾经踩过，必看）

- GitHub 要求仓库先有默认分支，`workflow_dispatch` 也要求工作流文件存在于默认分支，
  否则报错 `workflow ... not found on the default branch`（HTTP 404）。
- 约定：**不设 `main`**。新版本分支推送后，先把仓库默认分支切到该版本分支，再触发：

```bash
gh api -X PATCH repos/Yunconnect/YunMusic-Win -f default_branch=YunMusic-Win-v<版本号>
gh workflow run build-windows.yml --repo Yunconnect/YunMusic-Win --ref YunMusic-Win-v<版本号>
```

- 触发前用 `gh workflow list --repo Yunconnect/YunMusic-Win` 确认能看到
  `Build Windows (manual)`，看到才说明默认分支已就位；看不到就先修默认分支，不要反复硬触发。

### 5. 千万不要改的东西（改了会出事）

- 配置/历史目录名 `LenoMusicDl`（`dl_settings.leno`、`dl_history.leno` 里的 `app_dir()`）：
  这是用户数据目录，改名会导致老用户设置与下载历史全部丢失。保持原样。
- 运行时模块名与版本要求：`leno.toml` 的 `[requires]`（`LenoSDL3`、`LenoMusic`、`LenoWeb` 等
  是工具链模块包名，不是显示名），以及各文件 `import "SDL3"` 等导入，一律不动。
- `APP_VERSION` / `version.txt` 的版本号：与上游 tag 保持一致，不要自己加后缀。
- `macos/` 目录：本项目只做 Windows 版，macOS 构建脚本/说明不用管、不用改名。

### 6. 提交与通知口径

- 提交信息示例：`feat: 云联音乐宝盒 YunMusic-Win v<版本号>`，
  正文列明本次基线 tag 与第 3 节各项改动。
- 推送目标只有版本分支：`YunMusic-Win-v<版本号>`。不要推送 `main`。
- 手动触发成功后，通知用户三样东西：分支名、run 链接、产物名
  `YunMusic-Win-v<版本号>.exe`（在该 run 的 Artifacts 里下载）。到此结束，不追踪结果；
  用户若之后问编译结果，再去看 run 状态。
