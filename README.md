# 云联音乐宝盒 YunMusic-Win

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
  - 原因：`main` 上可能已有新提交但 `dl_version.leno` 的 `APP_VERSION` 还没升版，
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

#### 3.4 “同时下载歌词”默认不勾选（注意：只改默认值不生效，必须做迁移）

文件 `dl_settings.leno`：`bool lyric = false`
（原版为 `true`，注释“启动时默认勾上”）。勾选框创建处
`musicdl_gui.leno` 的 `lyricBox = SDL3.createCheckBox({..., checked: cfg.lyric, ...})`
读的就是这个默认值，不用另改。

注意：只改结构体默认值 `lyric = false` 不够。装过上游版的用户其配置目录
`%APPDATA%\LenoMusicDl\settings.json` 里已存有 `lyric: true`，`load()` 读盘时会
把默认值覆盖回 `true`，表现为“默认不勾选没有生效”。因此必须同时做一次性迁移
（新版本从上游拷代码时，把下面这段迁移一并搬过来，不要只抄 `lyric = false` 一行）：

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
  注意：原版是 700×560，精简正文后若不改尺寸，窗口里只剩一行文字、其余大面积留白。
  改尺寸时弹窗创建处和 `build_body` 两处要一起改。
- 底部保留“关闭”按钮一行即可，不需要 ScrollView（正文只有一行滚不动）。

验收标准：点开关于，标题栏只有「关于」，正文只有 `云联软件科技出品@2027` 一行，
窗口明显小于主窗口、没有大片空白。

#### 3.6 没有升级检测（不要加回来）

云联音乐宝盒已按用户要求**彻底去掉升级检测**：`dl_version.leno` 只保留
`APP_VERSION` 常量供标题栏显示版本号；`musicdl_gui.leno` 里不要有
`check_update_worker` 后台线程、`updateCh` 通道、标题栏“新版本”提示和
“发现新版本”弹窗；根目录不要有 `version.txt` 服务端清单。
上游每次发版若把检测代码带回来，新版本移植时一律删掉，不要改地址继续用。

#### 3.7 README（本文件）

本仓库 README 只保留本升级指南，原软件说明已删除，不要从上游拷回。
升版时只更新本节内的版本号示例与目标分支名（如 `YunMusic-Win-v<版本号>`），
标题保持 `# 云联音乐宝盒 YunMusic-Win` 不变。

#### 3.8 云编译工作流（只改版本号，其他别动）

文件 `.github/workflows/build-windows.yml`：把三处版本号同步为新版：

- “Rename exe” 步骤里的目标名 `YunMusic-Win-v<版本号>.exe`（含 `Where-Object` 排除名判断）
- 上传产物的 `path: YunMusic-Win-v<版本号>.exe`
- artifact 名 `YunMusic-Win-v<版本号>-windows-x64`

工作流其余部分固定不变：`on: workflow_dispatch:`（**禁止加 push 触发**）、
`runs-on: windows-latest`、下载 LenoLang v0.5.5 zip 解压找 `leno.exe`、
打包命令 `leno.exe -p --onefile --pack-target=windows-x64 musicdl_gui.leno`、
重命名产物、`actions/upload-artifact@v4` 上传。不要改成多平台构建。

#### 3.9 一机一码（专用密钥，注册机单独发用户，不进仓库）

本节只在带一机一码的版本分支适用（v0.2.15.1 对应分支 `YunMusic-Winkey-v0.2.15.1`）。
后续普通升版若用户没要求去掉一机一码，授权模块、校验顺序和下面的口径全部保留，
不要因为换上游基线就把授权弄丢，也不要把阿里云盘那套密钥或注册机拷进来。

- **专用密钥，与阿里云盘不通用**：云联音乐宝盒用自己的一套 RSA-2048 密钥对，
  客户端只内置专用公钥（`dl_license.leno` 里的 `PUB_N_HEX`、`PUB_E=65537`）。
  明确禁止把 `YunAliYunPan` 的公钥、私钥或注册机签出的 `license.dat` 拿来用；
  阿里注册机签的文件在本软件验签必然失败，这是刻意隔离，不要为“方便测试”改回通用。
- **私钥红线**：专用私钥只放在注册机包里，注册机单独发用户本人，不进本仓库、
  不上传 GitHub、不写进 README/代码注释/测试文件。提交前用 `git status` 逐项核对，
  确认没有 `.pem`、私钥文本、测试 `license.dat` 混进仓库；测试签名文件只放仓库外临时目录，测完删除。
  私钥丢失的后果：必须重新生成密钥对、重新发版客户端公钥、旧授权全部作废重签，所以注册机要提醒用户妥善保管、不要外发。
- **注册机（单独交付，不进仓库）**：名称统一“云联音乐宝盒”。流程是客户在未授权弹窗或
  设置页「授权」页签复制机器码 → 发给云联软件科技（QQ:28272213）→ 用专用注册机粘贴机器码、
  选永久或限时（日期，或日期+时分）→ 生成 `license.dat` 发客户导入。注册机本体不要提交到本仓库，不要触发云编译。
- **机器码口径**（`dl_license.leno`）：格式 `YL1-<32hex>-<32hex>-<32hex>`，三段依次是
  MachineGuid、BIOS UUID、C 盘卷序列号的 SHA-256 前 16 字节大写 hex。
  读取方式：优先**进程内读取**（不经子进程）—— MachineGuid 用 Win32 注册表 API 直读
  `HKLM\SOFTWARE\Microsoft\Cryptography\MachineGuid`（普通用户可读，不需要管理员；
  判成败看返回的 `errorCode`，不要用 `handle == null` 判空，打开失败时句柄为空指针、再读会异常）；
  C 盘卷序列号用 `Sys.listVolumes()` 的 `serial`（进程内 `GetVolumeInformation`）格式化成 `XXXX-XXXX`
  （注意：`listVolumes()` 返回的是 `Array[Sys.VolumeInfo]` 结构体数组、字段直接读，不是 Dict 数组，
  按 Dict 强转 `.get()` 取值会全部取空）；
  BIOS UUID 没有进程内现成接口，才用子进程兜底（`wmic csproduct get UUID`，失败再走 PowerShell CIM 的 `-EncodedCommand`）。
  注意：`Sys.exec` 起子进程取机器码在单文件 exe 里实测读空（v0.2.15.1 前两版均出现过，
  2027-01-02 改为进程内读取，升版时不要改回“纯子进程命令读机器码”）；子进程命令里也不要嵌套 `cmd /c`、不要写转义引号。
  排查时看控制台 `[lic]` 日志行（machineGuid/bios/vol 哪段 EMPTY、括号里进程内读取的失败错误码），不要靠猜。
  若只有一段（如 BIOS）取不到、另外两段真实值能读到，机器码仍可成码显示：缺的那段用固定占位
  字符串的 SHA-256 补齐（`YUNMUSIC-UNKNOWN-*`），格式不变；占位段在与授权比对时不计真实命中，
  靠另外两段真实命中放行。升版时不要改回“任一段为空就整码为空”，否则个别机器上用户连机器码都复制不出来。
  与授权比对时三段至少命中 2 段才算同机（换一块硬件、重装系统留一段对上也能过，这是刻意的）。
- **授权文件位置**：`license.dat` 放在配置目录（与 `settings.json` 同目录，
  即 `%APPDATA%\LenoMusicDl\license.dat`）。不要改配置目录名 `LenoMusicDl` 来迁就授权文件；
  代码里用 `dirs.dirname(dlset.store_path())` 推导目录，不要另写一份路径。
- **签名原文**：`canonical_payload` 固定 7 行（format、license_id、issued_at、expires_at、
  三段机器码哈希），每行 `key=value\n`，注册机必须逐字节一致；签名是 SHA256withRSA
  （PKCS#1 v1.5），签名字节数固定 256，客户端只做公钥验签，不做私钥运算，不要加新依赖。
- **到期口径**：`expires_at` 支持 `PERMANENT`（永久）、`yyyy-MM-dd`（截止日全天有效）、
  `yyyy-MM-dd HH:mm`（精确到分钟）；`issued_at` 是签发日期，在线北京时间早于签发日判无效。
- **在线北京时间**：启动和守卫复核都用在线北京时间（多源 HTTP `Date` 头取时、两两差 ≤120 秒取中值），
  取不到时间直接停机（状态 `TIME_UNAVAILABLE`），不要改成本机系统时间放行，也不要离线放行。
- **拦截位置**：GUI 在 `musicdl_gui.leno` 建窗/托盘/定时器后、业务可用前校验，失败弹拦截浮层
  （`dl_license_win.leno`）并冻结 `onTick`，关闭浮层即真退出；限时授权每约 15 秒复核一次（120ms×125 拍），
  永久授权不守卫。CLI（`musicdl.leno`）同步拦截：`net.globalInit()` 后先校验，失败打印含机器码与 QQ 的文本并退出，不解析参数、不搜索、不下载。
- **导入**：只能走 `import_license`（先写同目录临时文件全量校验，通过才替换正式文件，替换带 `.bak` 回滚），
  不要在界面层直接覆盖 `license.dat`。设置页「授权」页签只展示状态、机器码和打开授权管理，授权不写进 `settings.json`。
- **验收方法**：无授权启动应拦截并显示机器码；导入专用注册机签的测试授权后应放行；
  改掉任意一段机器码哈希仍可过、改掉两段应失败；断网启动应提示时间不可用并停机；
  用阿里注册机签的 `license.dat` 应验签失败（这是正确结果，不要改代码让它通过）。
- **不要改**：`dl_version.leno` 仍只有 `APP_VERSION`，不要借一机一码把升级检测加回来；
  exe 产物名保持 `YunMusic-Win-v<版本号>.exe`，除非用户另行要求改名，改名要同步工作流三处版本号。

### 4. GitHub 默认分支注意事项

- GitHub 要求仓库先有默认分支，`workflow_dispatch` 也要求工作流文件存在于默认分支，
  否则报错 `workflow ... not found on the default branch`（HTTP 404）。
- 约定：**不设 `main`**。新版本分支推送后，先把仓库默认分支切到该版本分支，再触发：

```bash
gh api -X PATCH repos/Yunconnect/YunMusic-Win -f default_branch=YunMusic-Win-v<版本号>
gh workflow run build-windows.yml --repo Yunconnect/YunMusic-Win --ref YunMusic-Win-v<版本号>
```

- 触发前用 `gh workflow list --repo Yunconnect/YunMusic-Win` 确认能看到
  `Build Windows (manual)`，看到才说明默认分支已就位；看不到就先修默认分支，不要反复硬触发。

### 5. 以下内容不要改

- 配置/历史目录名 `LenoMusicDl`（`dl_settings.leno`、`dl_history.leno` 里的 `app_dir()`）：
  这是用户数据目录，改名会导致老用户设置与下载历史全部丢失。保持原样。
- 运行时模块名与版本要求：`leno.toml` 的 `[requires]`（`LenoSDL3`、`LenoMusic`、`LenoWeb` 等
  是工具链模块包名，不是显示名），以及各文件 `import "SDL3"` 等导入，一律不动。
- `APP_VERSION`：与上游 tag 保持一致，不要自己加后缀；升级检测相关代码/清单不要加回（见 3.6）。
- `macos/` 目录：本项目只做 Windows 版，macOS 构建脚本/说明不用管、不用改名。

### 6. 提交与通知口径

- 提交信息示例：`feat: 云联音乐宝盒 YunMusic-Win v<版本号>`，
  正文列明本次基线 tag 与第 3 节各项改动。
- 推送目标只有版本分支：`YunMusic-Win-v<版本号>`。不要推送 `main`。
- 手动触发成功后，通知用户三样东西：分支名、run 链接、产物名
  `YunMusic-Win-v<版本号>.exe`（在该 run 的 Artifacts 里下载）。到此结束，不追踪结果；
  用户若之后问编译结果，再去看 run 状态。
