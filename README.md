# 飞带 · FlyDive

飞带是桌面操作助手,动动嘴就能让 AI 操作电脑、跨软件干活，国内直接用，Mac 和 Windows 都支持。
图形客户端提供苹果芯片 Mac（macOS 14 及以上）和 Windows x64 内测包。以下先介绍 Mac，Windows 的安装及构建见下文。

<img width="426" height="240" alt="12月16日(2)" src="https://github.com/user-attachments/assets/ede778fa-7969-4871-a47b-b23aea04c613" />




内测申请，开发交流可进飞书群
<img width="487" height="496" alt="image" src="https://github.com/user-attachments/assets/7c9640c1-af8d-4fba-8c34-f676538328f0" />



## 开始使用

1. 内测包适用于 Apple 芯片 Mac。打开 DMG，将飞带拖入“应用程序”，从固定位置启动。无需另装 Python。临时签名构建未通过苹果公证，换版本可能需要重新授权。源码开发可用 `make app`，开发版依赖项目中的 `.venv`。
2. 首次设置填入飞图合汇密钥，依次确认录屏、辅助功能和共享范围。录屏用于看画面，辅助功能用于点击和输入。点击输入条左侧的 F 可以直接查看当前进程的权限。开关已开却显示未授权时，先退出旧版本，在系统隐私设置中只移除飞带旧记录，重新添加实际使用的飞带，再重开。
3. 默认使用后台模式并共享当前整个屏幕。点 F 菜单中的“共享范围”可以仅共享一个应用。单独打开已安装的应用由本机处理，无需模型或截图。明确要求打开浏览器的文字任务会将浏览器带到前台。当前预演、指导模式和单应用范围仍然生效。
4. 输入文字按回车发送。点击麦克风开启持续语音，首次使用需要在 F 菜单的“语音服务密钥”中保存音视频密钥。密钥保存在本机登录钥匙串。
5. 长任务显示云朵、任务名和停止按钮。点击停止或连按两次退出键停止任务。点程序坞图标恢复输入条，右键点图标选择退出，或聚焦飞带后按 ⌘Q。接管模式需另行授权。

## 画面与声音

| 入口 | 数据流向 |
| --- | --- |
| 文字指令 | 本机连续采集共享范围，每轮规划发送任务、所需画面与相关界面文字。预演也发送画面并可能计费。 |
| 持续语音 | 默认每次停顿后把语音片段发给云端识别，同时在本机刷新画面。识别服务只接收声音。指令按文字模式执行，规划模型可使用最新画面。语音识别期间切换窗口时，依赖当前窗口的指令会停止。说“结束语音”或点击停止即可结束。波形显示实际输入音量。静音、暂时超时和长句不触发动作，下一句可以继续说。 |

飞图合汇默认地址为 `https://uniapi.flytoai.com.cn/v1`，密钥名为 `UNI_API_KEY`，默认模型编号为 `deepseek-v4.1-flash`。请以当前服务商实际授权的图像输入能力为准。仅支持文本的路由无法分析画面。可以改用已授权的视觉模型，也可以选择本地模型。

仅共享指定应用可以减少无关信息外发。请在共享前检查内容，不要展示密码和私人聊天。启用云端朗读或附加服务时请核对数据接收方。

## 音视频接入

内测 DMG 使用直连模式。默认在停顿后识别分句，语音和手动输入共用任务路径。Mac 在设置中另提供“实时看屏对话（实验）”，启用后持续传送共享画面和声音，需要单独的服务权限。普通转写可用不能证明实时通道可用。凭证需要有对应服务权限。请为测试人员分配可单独撤销并设有额度上限的密钥。禁止把公司凭证、私钥或可逆密文打入安装包。

## Windows 客户端

运行当前用户级安装包，点击 F 设置模型和语音密钥。配置由 Windows 当前用户的 DPAPI 保护。用 Ctrl + Alt + 空格唤出输入条，按回车发送文字，点击麦克风开始连续识别。先用无敏感信息的测试窗口试用。窗口变化时任务会停止。支持本机打开应用、浏览器搜索、视觉操作与任务停止。Mac 专有的实时看屏实验开关、后台控制和系统权限流程不适用于 Windows。

用 Python 3.12、Pillow、fonttools、Zig、GNU Make 和 NSIS 构建。以下命令在 Mac 上交叉构建，使用独立目录缓存经过摘要核对的运行时、字体、依赖和媒体工具。使用对应平台真机验收后再对外分发。

```sh
python3 -m unittest discover -s clients/winapp
python3 clients/winapp/build.py --cache "$HOME/Library/Caches/FlyDive-win" --out app/build
```

## 桌面执行与结果检查

- 语音纠错只匹配已安装应用，避免替换正文或搜索词。同名、相似度不足、授权或前台窗口发生变化时，不根据旧画面继续输入。
- 模型生成操作后，客户端校验当前窗口和控件。页面变化使旧位置失效。任务级记录阻止重复点击和重复输入。独立检查最新画面，不能证实的动作不会标成完成。导航恢复有次数上限，写入结果不明确时不重发。
- 说“剪掉视频开头两秒”或“给录音降噪”，在系统选择框明确选文件。本机生成新副本，不覆盖原件。Windows 使用包内独立 FFmpeg 工具，来源和重建方式随安装包提供。
- 任务蓝云原图在 `app/Resources/TaskCloud.png`。替换方形图标源图 `app/Resources/FlyDive.png` 后运行 `swift app/scripts/brand-icon.swift`，提交更新后的 ICNS。两个系统从同一份资源构建。
- `scripts/benchmark_desktop.py` 使用本地 MLX 视觉模型、合成界面和虚拟执行器检查导航与异常处理。统计应分开报告可达目标、预期阻断和误报完成，不能作为全场景成功率。

## 开发

安装苹果命令行开发工具与 Python 3.11 或更高版本。首次配置可用 `make app`。已配置当前虚拟环境时，可用以下命令重新构建并测试。

```sh
app/scripts/bundle.sh
app/scripts/test.sh
.venv/bin/python -m pytest
```

本地服务默认使用 `ws://127.0.0.1:18766/v1/session`。配置文件位于 `~/.config/flydive/config.toml`。命令行入口为 `.venv/bin/flydive`。

## 快捷指令

在“后台”或“接管”模式下，明确要求通过百度搜索时直接打开经过编码的搜索链接。北京天气优先读取[中国气象局北京站实况](https://weather.cma.cn/web/weather/54511.html)，校验站号、观测时间和气温。服务不可用时改查 [Open-Meteo](https://open-meteo.com/)，由系统朗读。天气请求仅使用固定站号或城市坐标。

“打开 WorkBuddy，新建任务”仅定位已安装应用中的新建任务入口，确认选中后结束。不会替用户提交任务。语音服务由客户端优先使用已保存的语音服务密钥连接。设置中的语音状态会显示最近一次失败原因。语音识别结果和文字使用同一组快捷指令。

## 内测打包与签名更新

完成依赖安装后执行 `app/scripts/dmg.sh`。构建脚本将本地服务独立封装，生成 `app/build/FlyDive-版本号-arm64.dmg`，只读挂载并测试包内服务。正式分发需要有效的 Developer ID 签名及苹果公证。

更新检查使用独立的 Ed25519 签名。首次在发布机初始化密钥，之后妥善备份并沿用原密钥。团队构建只需要将公钥通过 `FLYDIVE_UPDATE_PUBLIC_KEY` 传给打包脚本。既未配置公钥又没有发布私钥时不检查更新。更新签名不能代替苹果签名。

```sh
mkdir -p "$HOME/.config/flydive"
key="$HOME/.config/flydive/release-1.key"
# 仅首次创建，已有密钥时跳过此行
swift app/scripts/sign-update.swift init "$key"
# 发布机设置 FREEFALL_SIGN_ID 和 FLYDIVE_NOTARY_PROFILE，后者为钥匙串凭据名称
app/scripts/dmg.sh --check-release
# 仅在授权向苹果提交公证的发布机执行下方命令
app/scripts/dmg.sh --release
version="$(plutil -extract CFBundleShortVersionString raw app/Resources/Freefall-Info.plist)"
build="$(plutil -extract CFBundleVersion raw app/Resources/Freefall-Info.plist)"
image="app/build/FlyDive-$version-arm64-notarized.dmg"
app/scripts/check-distribution.sh "$image" || exit 1
mkdir -p app/build/publish
target="app/build/publish/FlyDive-$build-arm64.dmg"
cp "$image" "$target" && swift app/scripts/sign-update.swift sign "$key" "$build" 1 "$target" > app/build/publish/manifest.json
```

示例自动读取构建号，1 为最低支持构建号。发布新版本时递增 Info.plist 中的构建号，按需修改最低支持构建号。只将对应 DMG 和签名清单放到 [GitHub 主目录](https://github.com/shenziru/FlyDive/tree/main/download) 和[飞图备用目录](https://uniapi.flytoai.com/download/)，先传安装包再传清单。客户端先读取 GitHub 原始文件，失败后读取备用目录。低于有效签名清单规定的最低版本时显示下载或退出提示，下载后检查 SHA-256，交由用户安装。没有可用的签名清单时遵守本机已缓存的最低版本。

## 许可

基于 [Freefall 上游快照](https://github.com/walidboulanouar/freefall/tree/8921e06d6e568c18507f24c5beaf840bd7038c04) 开发。分发时保留 [原版权与许可声明](LICENSE)。打包脚本会将声明复制到应用资源目录中。第三方依赖、模型服务及品牌标识分别适用各自条款。
