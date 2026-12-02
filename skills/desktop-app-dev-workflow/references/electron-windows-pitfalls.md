# Electron + React + Windows + 多端开发排障速查手册

沉淀自桌面端与五端知识软件 **「随记 / SuiJi」（`v1.0 → v1.6.9-dev`）** 的真实根因与落地解法。

## 1. Windows 11 无边框主窗与辅助悬浮窗黑边/残影
- **现象**：拖动缩放主窗口或辅助悬浮窗（速记窗、层级导航、聚光灯）时出现黑边、灰框、系统标题栏按钮残影或白块遮挡弹窗。
- **根因**：`titleBarOverlay` + DirectComposition GPU 交换链在 Win11 快速缩放时不同步；辅助悬浮窗使用了与主窗不一致的临时 `BrowserWindow` 参数。
- **解法**：
  - 在 `app.whenReady()` 前调用 `app.commandLine.appendSwitch('disable-direct-composition')` 消除缩放黑缝。
  - 主窗与所有悬浮窗共用**同一套窗口材质预设**（`frame: false, thickFrame: true`、Win11 亚克力/云母材质、系统阴影、自绘窗口按钮、同步 `backgroundColor`）。
  - 确保 `html, body, #root` 为 `width: 100%; height: 100%; margin: 0; overflow: hidden; background: var(--app-bg);`（优先用 `h-full` 而非 `h-dvh`）。
  - Canvas/SVG 视图（思维导图、关系图谱）挂 `ResizeObserver` 随窗口缩放实时重绘。

## 2. 单实例锁与「双击桌面图标没反应」
- **现象**：用户双击桌面快捷方式毫无反应，但任务管理器里已有进程。
- **根因**：
  1. 后台终端以 `SW_HIDE` 启动了旧 `electron` 进程并占住了 `app.requestSingleInstanceLock()`，前台双击被直接拦截退出。
  2. `show: false` 仅依赖 `ready-to-show`，在部分 GPU/DWM 状态下偶发不触发。
- **解法**：
  - `app.whenReady()` 前加 `if (!gotLock) return;`。
  - 同时监听 `ready-to-show`、`did-finish-load`、`did-fail-load` 并加 `1200ms` 兜底定时器显示窗口。
  - 在 `second-instance` 与托盘点击中依次调用 `setSkipTaskbar(false); show(); restore(); focus(); moveTop();`。
  - Windows 托盘图标优先用 PNG 缩放生成（`nativeImage.createFromPath(png).resize({ width: 32, height: 32 })`），比原始 `.ico` 更稳。

## 3. React `contentEditable` 标题空白、高亮无法取消与 Hook 白屏
- **Hook 白屏**：在 `if (!visible) return null;` 后调用 `useMemo` / `useEffect` 会在状态切换时触发 React Error #310 整页白屏。所有 Hooks 必须前置到条件返回之前，根部包 `AppErrorBoundary`。
- **`contentEditable` 变空白**：搜索/标签筛选导致节点卸载重挂时，`useEffect(() => { el.innerHTML = content }, [content])` 因 `content` 未变不会重跑。改为 `useLayoutEffect` 并把可见状态/挂载标记放进依赖数组。
- **多色高亮无法取消**：内联高亮必须检测选区是否已带该颜色标记，二次点击时执行**解包移除（toggle-off）**而非嵌套 `<mark>`。

## 4. 右键菜单偏移、框选穿透、误触发拖放与粘鼠标
- **菜单偏移/悬空**：严禁写死 `menuHeight`（如 `400`）。通过 `createPortal(..., document.body)` 渲染并在 `useLayoutEffect` 中读 `getBoundingClientRect()` 贴边钳制。
- **框选偏移与浮窗穿透**：
  - `@container` 或动画 `transform` 祖先会偏移 `position: fixed`，框选框与批量操作栏一律 Portal 到 `document.body`。
  - 编辑器内的悬浮面板加 `data-suiji-floating-panel` + `e.stopPropagation()`，框选起点忽略此类节点，防拖动面板选中底层文字。
- **划选文字误触发拖放层**：不要监听泛 `dragover`，必须检查 `e.dataTransfer.types` 是否包含专属 MIME（如 `application/x-mubu-doc`、`application/x-mubu-folder`）或 `Files`。
- **跨 `<iframe>` 粘鼠标**：把 `pointermove`/`pointerup` 绑在 `window` 上，拖动期铺透明指针遮罩，且 `e.buttons === 0` 时立即释放。
- **时间轴越界**：时间轴行轨道容器加 `overflow-hidden`，防止早于可视起始日的排期条向左盖住标题列。

## 5. Electron 语音转写（ASR）协议分流与光标复位
- **冷启动慢 & 404 静默回退陷阱**：Electron 无 Google Web Speech 密钥；每次说话冷启 Python/Whisper 耗时 2–4s；本地失败静默回退到当前对话模型（DeepSeek/Ollama 等）必报 404。
- **非 OpenAI 音频协议**：小米 MiMo（`mimo-v2.5-asr`）不走 `/audio/transcriptions`，而是走 `POST /chat/completions` + `input_audio`（wav/mp3，Base64 ≤ 10MB）。
- **解法**：
  - 本地 `faster-whisper` 改为**常驻内存后台服务**（150–300ms 响应，空闲约 10 分钟休眠），配合滑动窗口预览 + `beam_size=5` 精校 + 静默整理（支持 `Ctrl+Z` 撤销）。
  - 移除跨引擎静默回退；按渠道维护 `supportsSpeechToText`、`speechModel` 与 `asrProtocol: 'openai-audio' | 'chat-audio'`，切换渠道时清空手动模型覆写。
  - 编程写入 `contentEditable` 后显式将光标移至末尾（`moveCaretToEndOfNode`）；右侧悬浮语音按钮的识别浮层固定向**内侧（左侧）**展开。

## 6. 连续输入导致自动保存「饿死」
- **现象**：连续语音听写或高速打字时顶栏一直显示「保存中…」，崩溃时易丢内容。
- **根因**：纯 `debounce(save, 2000)` 被每 30–120ms 到来的流式字词不断重置，永远不落盘。
- **解法**：`debounce` 必须搭配**硬性 `maxWait`（如 `3000ms`）必写上限** + 串行写队列 + `beforeunload` 刷盘；顶栏平时保持安静，仅报错时提示。

## 7. Win11 / macOS 原生系统毛玻璃、截屏大圆角液态玻璃与 12 条排障速查
- **毛玻璃三层结构与选型铁律**：底层真实背景模糊（系统材质或截屏模糊）+ 中层玻璃本体（可真调白/色纱 + 发丝边 + 顶部 1px 镜面高光）+ 顶层 ClearType 保锐层。Windows 上**「DWM 原生材质」与「自定义大圆角」互斥**：接受 ~8px 系统圆角走 DWM `'acrylic'`；要 22–26px 大圆角、边缘色散或底部不留空玻璃走「截屏底图 + blur」方案；长文卡片走 100% 不透明微渐变「假玻璃」保 ClearType。
- **原生系统毛玻璃五大核心坑（实机排查根因）**：
  1. **Win11 失焦切 WCA 致窗口纯黑**：在 `blur` 切调 `SetWindowCompositionAttribute` 会将 `DWMWA_SYSTEMBACKDROP_TYPE` 重置为 `AUTO`，helper 异常即纯黑屏。**解法**：Win11 统一走官方 `backgroundMaterial: 'acrylic'`，绝不切 WCA；失焦仅轻发 `PostMessage(hwnd, WM_NCACTIVATE, 1, 0)` 保活，用 `DWMWA_COLOR_NONE (0xfffffffe)` 去深色 1px 硬边；仅 Win10 走 WCA 回退。
  2. **磨砂档误用 `'tabbed'`（Mica Alt）变死灰塑料板**：实测 Mica Alt 近乎不透明，叠白纱整块死灰。**解法**：磨砂档也统一用 `'acrylic'`，浓淡全交渲染层单层纱层控制。
  3. **代码藏保底值导致滑块「没反应」**：渲染层若写 `Math.max(0.22 / 0.12 / 0.14, alpha)`，滑块拉到 0 仍有厚白纱。**解法**：彻底删除保底值，让滑块 `0%–85%` 真实直通纱层 alpha。
  4. **毛玻璃模式调用 `win.setOpacity(...)`（哪怕传 `1`）秒杀 DWM 模糊**：Windows 上调 `setOpacity` 会给 HWND 挂 `WS_EX_LAYERED | LWA_ALPHA`，立刻变成「纯透明无模糊」。**解法**：玻璃态严禁调用 `setOpacity`；仅实色模式 `< 1` 时调 `setOpacity`，切回玻璃前必调 Win32 `ClearLayered`（`SetWindowLong(h, GWL_EXSTYLE, ex & ~WS_EX_LAYERED)` + `SetWindowPos(..., SWP_FRAMECHANGED)`）。
  5. **双层错位圆角、暗色污染与假控件**：Win 原生材质窗必须 `transparent: false, thickFrame: true, backgroundColor: '#00000000'` 且渲染层设 `rounded-none`（macOS 用 `vibrancy: 'popover' | 'under-window'` + `visualEffectState: 'active'`）；需独立于主程序暗色的便签窗须锁 `DWMWA_USE_IMMERSIVE_DARK_MODE = 0`（主窗切主题后 80ms 再锁一次）且渲染层不挂 `.dark`；移除未接通底层的假「模糊强度」滑块与粗糙 `feTurbulence` 噪点层。
- **截屏大圆角液态玻璃与子浮层透穿排障**：
  - **重影 / 底图空白**：打开前若已可见先 `hide()` 等 `60ms` 再截屏；多屏 DPI 换算必须传窗口句柄 `screen.dipToScreenRect(win, rect)`（禁传 `null`）+ `scaleFactor` 兜底，截取最大展开区高度（如 470px），渲染层挂载后主动拉取缓存防 `React.lazy` 丢首帧消息。
  - **外阴影被裁成暗黑边 & 下方空玻璃**：卡片铺满透明窗时**必须去掉外阴影**改用浅色发丝边 + `inset` 内高光；用 `ResizeObserver` 读 `offsetHeight`（勿用 `getBoundingClientRect`，防弹入 `scale` 报小高度）同步窗口高度；边缘色散仅限 2–4px 且彩带透明度 ≤ 5%（中段透明）。
  - **透明窗内设置弹层文字透穿**：打开子浮层前截取当前窗口区域作精准对齐底图 + `blur(18px)` + ~55% 纱层，同时叠加 `backdrop-filter`。
  - **网页/组件级毛玻璃 Tab 残影**：`.glass-pill` 与激活实色底切换禁用 `transition-all`（防双蓝残影与焦点框），改用 `transition-colors duration-150 focus:outline-none`；正文切态禁叠 `filter: blur`。
- **Dev 与 Build 分流**：只改 `src/**` 样式/交互走 Vite HMR 秒级热更；改 `electron/**` 仅跑 `npm run build:electron` + 重启 dev 态 Electron；仅需测独立 `.exe` 运行包时再跑 `electron-builder --win --dir` 同步 `app.asar`。
- **点上传文件弹窗就消失 & 消失生硬**：`dialog.showOpenDialog()` 前设 `isPickingFile = true` 锁住 `blur` 隐藏；关闭前先发 `closing` IPC 给渲染层播 ~150ms 退出动画再 `win.hide()`。

## 8. 无限 2D 画布、主题平滑切换与字体卫生
- **无限画布卡顿**：平移与滚轮缩放拖动期间直接改 CSS `transform: translate3d(...) scale(...)` 并加 `select-none`，松手再提交状态，附一键居中适应。
- **切换明暗卡顿**：避免全树 `transition: all`，仅在切换瞬间对背景/表面 token 应用短时交叉淡入类并及时移除。
- **字体范围、纸张纹理与中文回退**：导入字体按作用范围穿透 `--app-font`；保留牛皮纸等独立纹理层不被背景色覆盖；自定义字体栈末尾强制拼完整系统 CJK 回退。

## 9. Electron 内嵌音视频与本地图片导出
- **音乐/视频 iframe 报 403**：通过 `webRequest.onBeforeSendHeaders` 补齐 `Referer`/`Origin`，或由主进程 IPC 解析直链。
- **Canvas / Excalidraw 中的 `file:///` 图片**：白板/导图/长图导出时严禁直接丢弃 `file:///`，必要时通过 IPC 转为 Data URL 避免画布污染。

## 10. GitHub Actions 五端 CI 踩坑（Win / macOS / Linux / Android / iOS）
- **Step `if: ${{ secrets.X != '' }}` 报 422**：GitHub Actions 禁止在 step `if` 中直接引用 `secrets`，改在 job 级 `env:` 注入并用 `if: env.X != ''`。
- **Release 零资产（`checkout` 清空产物）**：Release job 先 `download-artifact` 再 `actions/checkout` 会把已下载产物清光。必须**先 `actions/checkout`**（如提取 `CHANGELOG.md`），再下载各端产物。
- **macOS DMG 随机报 `hdiutil eject Resource busy`**：Spotlight/Finder 偶发占锁虚拟卷导致整个 Release 跳过。给 macOS 打包包一层 3 次重试循环，重试前强制卸载残留 `/Volumes/<AppName>*` 卷。
- **私有库不支持 `macos-14` / `macos-15` Apple Silicon**：改用 `macos-15-intel` 通过 `electron-builder` 交叉编译 `x64` 与 `arm64` 双 `.dmg`。
- **Linux 打包与命名对齐**：产出 `x86_64.AppImage` 与 `amd64.deb`，确保 README 与 `latest.json` 下载名与实际产物逐字一致。
- **`android-actions/setup-android@v3` 报 `sdkmanager tools` 不存在**：移除该 action，直接使用 runner 预装 Android SDK。
- **`concurrency.cancel-in-progress` 误杀构建**：上一轮未结束勿重复触发；推前用 `actionlint` 本地静态校验。
- **如实标注移动端边界**：Capacitor 打包 `dist/` 很稳，但桌面 IPC 能力（本地文件系统、docx/pdf 互转、离线 `faster-whisper`）需另补原生插件，务必在文档中诚实说明。

## 11. 纯净分发与开发环境数据隔离
- 便携版通过 `PORTABLE_EXECUTABLE_DIR` 读写同级 `SuijiData`，保证新机器 100% 纯净启动；交付前务必删除本机测试产生的 `SuijiData`。
- 品牌更名（修改 `productName`）时，加入一次性旧 `userData` 目录迁移逻辑防止老用户丢数据。

## 12. 手机/平板适配与零后端运维踩坑
- **窄屏工具条「一字一行」与双栏设置溢出**：`< 768px` 隐藏长描述、工具条加 `overflow-x-auto whitespace-nowrap` 横向滑动；设置弹窗移动端改单栏 + 顶部横向 Tab（`88dvh`）。
- **底部 Tab 双高亮与死代码**：AI 图标颜色随激活态动态变化，打开抽屉时清空页面 Tab 高亮；替换导航栏后立刻清理旧 CSS 动画死代码。
- **硬编码版本号漂移**：严禁组件内手写 `"v1.5.x"`，通过 Vite `define` 注入 `__APP_VERSION__` 并在 `global.d.ts` 声明。
- **反馈中转安全、残留守卫与热切换**：前端绝不藏 GitHub Token，走 Cloudflare Worker 代持受限 `GITHUB_TOKEN`（仅 Issues 读写）；支持从 `latest.json` 动态读 `feedbackEndpoint` 热切换与弱网多端点回退/本地待发队列；默认启用直发时排查并清理旧 guard，且始终保留「一键发送 + 前往 GitHub + 复制全文」降级兜底。

## 13. 目录树自动定位「反客为主」弹回 & 悬停热区闪烁断触
- **现象**：
  1. 选中文档 A 后，手动点开其他文件夹浏览时，左侧目录树强行把滚动条又拽回文档 A。
  2. 右侧导览刻度条或级联子菜单鼠标滑过时频繁闪烁、断触或斜向移往子菜单瞬间意外关闭。
- **根因**：
  1. 自动定位 `useEffect` 把 `expandedFolders` 放进了依赖数组，导致任意折叠/展开都会重触发 `scrollIntoView`。
  2. 刻度条/菜单项视觉窄且彼此有间隙（存在死区），缺少连续热区与子菜单安全三角（Safe Triangle）。
- **解法**：
  - 自动滚动改为**一次性意图消费**（`pendingScrollTargetRef`）：仅在 `activeDocumentId` / `mainView` 真正变更时入队，目标节点挂载并定位完成后立即清空 `ref`。
  - 交互热区比视觉元素大一圈、相邻热区连续无死区缝隙；级联子菜单与悬浮预览实现**安全三角**（或斜向容错 + `120ms/220ms` 防抖），悬停仅做 `translate3d` 轻量跟随预览，点击再展开完整面板。

## 14. 跳过预览直接打包返工、「改了代码 `.exe` 看不到」与 PowerShell 5.1 语法
- **现象**：
  1. 改完 UI/Bug 未在浏览器或开发态预览就盲目跑 `electron-builder` 打包，结果包里带入肉眼可见的卡片溢出、英文残留、冗余解释小字或热区问题，反复打包耗时返工。
  2. 只跑 `npm run build` 没同步本地免解压目录 `resources\app.asar`，导致用户双击桌面 `随记.exe` 看不到改动；或串联命令用 `&&` 在 PowerShell 5.1 报错。
- **解法**：
  - **严格先预览实测再打包**：修完 Bug 先起 `npm run dev` 预览实测（核验渲染、去 AI 味、热区、溢出、明暗对比与控制台零报错），确认无误后再按需打包。
  - PowerShell 5.1 命令串联统一写成 `cmd1; if ($LASTEXITCODE -eq 0) { cmd2 }`。
  - 预览通过、需要同步用户本地桌面测试包时，执行 `npx electron-builder --win --dir` 并用 `try / catch` 复制 `release\win-unpacked\resources\app.asar` 到运行目录；被占用时回报 `SYNC_LOCKED` 请用户先退出托盘（勿强杀损数据）。

## 15. 「重置」误触清掉 API Key 与偏好无法撤回
- **现象**：用户误点「重置」或「恢复默认」无二次确认，且直接把 AI API Key、排版偏好和引导状态全部清空，按 `Ctrl+Z` 也无法挽回。
- **解法**：
  - 一切「恢复默认 / 重置外观 / 重置调板 / 恢复默认标签」统一强制弹 `ConfirmDialog`。
  - **分层重置**：`resetSettings()` 仅重置 UI 排版与视觉样式，严格保留 `aiProviders` / API Key、自定义字体、模板标签与首次引导标记。
  - 偏好变更与重置操作同步写入全局 `undoStack`（保留 30 步，满足 ≥ 22 步 `Ctrl+Z` 撤回）。

## 16. 「AI 味」冗余文案、原生 `<select>` 割裂与字重缩放失效
- **现象**：设置页/预览板充斥复述标题的副标题、每张卡片底下挂说明小字、机械照抄参考图英文标签且文字溢出；Windows 原生 `<select>` 弹出突兀系统蓝；默认字重偏细且修改「UI 缩放 / 整体字号」不生效。
- **解法**：
  - 严格执行「去 AI 味 6 条」：删副标题复述、删模块说明小字、免责声明页脚一次、按钮直写动作、空状态一句话+按钮、必要解释塞进 `ⓘ` 气泡。
  - 配色预览板全中文汉化并渲染软件真实控件；原生 `<select>` 统一换主题化圆角毛玻璃菜单；用矢量 SVG 替代系统 Emoji 品牌图标。
  - 操作栏与次级标签默认 `≥ 12px` + `font-medium`/`font-semibold`；确保 `uiScale` / `uiFontSize` 穿透根容器，并排查窄按钮文字溢出（如回收站自定义天数）。

## 17. Electron 全域截图、无边框贴图置顶、脱离参考板与跨源拖图（底层深坑）
- **截屏呼出慢（数百毫秒）且闪黑/残留旧帧**：
  - **根因**：`desktopCapturer` 截整屏 + PNG 编解码耗时高；每按 `F1` 冷启 PowerShell 识别窗口；`ready-to-show` 早于 `<canvas>` 首帧绘制完就显窗。
  - **解法**：改用**常驻后台 Win32 原生截屏助手**（2560×1440 仅 16–43ms）+ 原始像素直传 Canvas（零 PNG 编解码）+ 软件启动 3s 预热隐藏窗 + 先透明显窗待 `<canvas>` 画完再变不透明实现 0 闪烁。
- **自动识别窗口整体向左上偏移并缩小**：
  - **根因**：未声明 DPI 感知的子进程返回已被 Windows 缩放过的坐标，主进程/渲染层又除以了一次 `scaleFactor` 造成双重缩放。
  - **解法**：在常驻 Win32 原生助手中声明 Per-Monitor DPI 感知，统一返回未二次缩放的精确坐标系。
- **透明贴图窗外圈出现「白色矩形块」或阴影被裁成暗框**：
  - **根因**：全局 `index.css` 给 `#root` 设了不透明 `background: var(--app-bg)` 垫在透明阴影区下方；或窗口透明边距（如 18px）小于阴影扩散半径。
  - **解法**：贴图窗用极简无 React 独立页（如 `pin.html`），强制 `html/body/#root` 透明，透明边距扩至 ≥36px 并调柔阴影；截图压暗遮罩用整块遮罩替代 4 条拼接（消除拼接暗缝）。
- **贴图滚轮缩放抖动 & 全局 `F1`/`F3` 无反应**：
  - **解法**：滚轮缩放改主进程平滑过渡并锁定**图片左上角锚点**（与 Snipaste 一致）；若本机已运行 Snipaste 占用全局 `F1`/`F3` 导致 `globalShortcut.register` 静默返回 `false`，实时把冲突状态显示在快捷键设置页并提供软件内 `F1` 兜底。
- **参考板拖入高清大图放大变糊 & 切换棋盘格瞬间变暗**：
  - **根因**：对整画布套 CSS `transform: scale()` 导致浏览器按小图（如 340px）光栅化后再强行拉伸；棋盘格按钮误联动了暗色主题开关；独立参考板窗漏接统一亚克力窗框工厂。
  - **解法**：参考板图片按**真实屏幕像素 1:1 渲染原图**（放大 500% 依然锐利）；将「亮/暗主题」与「画布底纹（点阵/纯色/PS 棋盘格/自选色）」彻底解耦；脱离窗统一走 `getUnifiedResizableWindowChrome`；网页拖图经主进程代理绕过 CORS/防盗链。
- **非无缝笔记背景图拼贴硬缝 & 自定义色盘单项微调重置**：
  - **解法**：非无缝纹理在离屏画布生成 **2×2 水平/垂直镜像超瓦片**并 2× 补偿 `backgroundSize` 消除硬接缝；自定义调色盘实时继承当前选中色卡的全部 6 项色值，微调单项保留其余项。

## 18. 弱网缓存锁死、中文 IME 误提交与多端数据保全
- **反馈空缓存锁死 6 小时**：仅缓存成功拿到的非空 `feedbackEndpoint`，失败绝不写缓存；配多端点 6s 超时自动回退 + 本机 20 条待发队列（回到反馈页自动补发）。
- **中文输入法选词按回车误提交**：所有 `Enter` 提交处理器（导图、AI 助手、侧栏预览、便利贴）统一拦截 `e.nativeEvent.isComposing || e.keyCode === 229`。
- **卸载删数据、Android 覆盖安装冲突与 CI 偶发超时**：Electron 打包配 `deleteAppDataOnUninstall: false`；Android 构建期按 `package.json` 自动单调递增同步 `versionCode`；Android `assembleDebug` 加 3 次自动重试抵御 Maven Central 偶发超时。
- **手绘颗粒笔刷缩放雪花闪烁 & 关系图谱划过频闪 & 分享码过长**：手绘颗粒笔迹保存固定种子并用 `mulberry32(seed)` 确定性渲染，缩放平移零闪烁；关系图谱加 `500ms` 悬停驻留判定 + 节点可见度平滑插值；单篇分享剥离大图并用原生 `CompressionStream('gzip')` 压成短口令。

## 19. ClearType 文字防糊三定律、流式死锁、DWM 置顶降级、看板自适应与移动端相机扫描（v1.6.2–v1.6.7）
- **`CompressionStream` / `DecompressionStream` 大文档流式死锁**：
  - **根因**：先 `await writer.write(bigChunk)` 再读取 `readable` 时，大于 64KB 的笔记会撑满 TransformStream 内部背压缓冲区导致永久挂起。
  - **解法**：严禁串行先写完再读！统一改用 `new Blob([bytes]).stream().pipeThrough(new CompressionStream('gzip'))`（或 `Promise.all([write, read])` 并发读写）。
- **Win10/11 无边框窗口 `setAlwaysOnTop(true)` 被 DWM 静默降级失效**：
  - **根因**：`frame: false` + 透明/亚克力窗口仅传布尔 `true`（默认 `'normal'` 层级）在切换焦点后会被其他普通窗口重新盖住；且取消置顶时若仍传第 2 参数 `level`，部分 Electron 版本无法退出置顶组。
  - **解法**：开启置顶统一传 `win.setAlwaysOnTop(true, 'screen-saver')` 并紧跟 `win.moveTop()`；取消置顶必须传**无第 2 参数**的 `win.setAlwaysOnTop(false)`。
- **Chromium 桌面文字发虚模糊（ClearType 亚像素渲染保卫三定律）**：
  - **根因**：① 卡片底色使用 `rgba(..., < 1)` 半透明或 `backdrop-filter` 会直接迫使 Chromium 放弃 RGB ClearType 退化为灰度抗锯齿；② 画布容器套 `transform: scale()` 会把 DOM 按 1x 位图光栅化后再拉伸；③ 拟物卡片微倾 `rotate(±1.5deg)` 在悬停阅读时令横平竖直的汉字笔画跨像素格发虚。
  - **解法**：① 文字卡片一律改用**不透明实色微渐变底**（`1.0 alpha`），严禁半透明玻璃底承载长文；② 便利贴/卡片画布缩放优先用 CSS `zoom`（每档重新矢量排版并保留 ClearType）；③ 微倾卡片在 `:hover` / `:focus-within` 时回正 `transform: none !important`。
- **`overflow-y-auto` 容器内悬停 `scale()` 引发滚动条闪烁震颤死循环**：
  - **根因**：贴边网格元素 `:hover` 触发 `scale(1.04)` 撑宽溢出盒 1–2px 唤出滚动条 → 滚动条挤压视口令鼠标脱离 `:hover` → 缩回隐藏滚动条 → 再次命中 `:hover`，形成高频鬼畜抖动。
  - **解法**：滚动容器内贴边卡片禁用悬停 `scale` 几何外扩，改用不改变盒尺寸的 `brightness` 提亮 + `ring-inset` 内发光环；看板拖拽预览用离屏克隆圆角节点传入 `e.dataTransfer.setDragImage(ghost, x, y)` 消除原生直角白底残影。
- **右侧抽屉展开导致同屏网格重叠挤扁（禁用 `window` 断点）**：
  - **根因**：Tailwind `md:/lg:` 媒体查询只看整个 `window` 宽度，右侧展开 AI 助手/版本历史抽屉挤占 360px 后主画布已极窄，但媒体查询仍按宽屏多列排版。
  - **解法**：主工作区网格/看板容器挂载 `ResizeObserver` 实测容器真实像素宽度，动态切换列数、卡片间距或横向滚动。
- **手机端拍照扫描 `HTMLImageElement` 解码失败与原生打包权限漏配**：
  - **根因**：无条件设置 `img.crossOrigin = 'anonymous'` 在部分 Android WebView / iOS WKWebView 中会导致 `data:` / `blob:` 本地相册图片解码直接触发 `onerror`；Capacitor 云端生成原生工程默认不带相机权限声明。
  - **解法**：仅对 `^https?://` 远程地址设置 `crossOrigin = 'anonymous'`；在 `.github/workflows/build-all-platforms.yml` 构建期用幂等脚本自动向 `AndroidManifest.xml` 注入 `CAMERA` 权限与可选 `hardware.camera` feature，向 iOS `Info.plist` 注入 `NSCameraUsageDescription` 与 `NSPhotoLibraryUsageDescription`；OCR 采用「多模态视觉大模型优先 + 本地离线 `tesseract.js` 兜底」双引擎并附 `AbortController` 取消保护。
- **五端云端发版「六件套原子对齐」铁律**：
  - **根因**：仅改 `package.json` 或根目录 `开发日志.md`，漏改 `docs/开发日志.md`（`README.md` 超链接入口）、`latest.json` 或 `CHANGELOG.md`，会导致仓库文档页仍显示旧版本号、客户端检查更新读到旧版或下载链接 404。
  - **解法**：每次发版提交前原子同步对齐 `package.json`、`CHANGELOG.md`、`开发日志.md`、`docs/开发日志.md`、`README.md`、`latest.json` 六处版本号与变更说明，并在 `git push` 后触发一次 `workflow_dispatch`（`publish_release: true`）。

## 20. 移动端手势返回、独立副窗稳定性、离屏导出图与网页交互排障（v1.6.8–v1.6.9-dev）
- **移动端侧滑/物理返回键直接退出 App & 便签输入丢失**：
  - **根因**：SPA 模态/抽屉未压入历史栈导致系统返回直达退出；输入草稿未实时暂存且返回时无保存确认反馈。
  - **解法**：建设统一 `mobileBack.ts` 返回栈（接管 `popstate` 与 Capacitor `backButton`），全部弹层/子页入栈逐层关闭；首页置顶「随手记」极速入口并实时暂存草稿 + 显式保存 Toast 提示。
- **独立副窗（如参考板）右键/拖放误触重载、并发写坏与异常白屏**：
  - **根因**：未拦截 `will-navigate` 导致拖放链接直接导航离开应用；高频保存并发写同一临时文件互相覆盖；独立副窗缺 `ErrorBoundary` 与 `ConfirmDialogHost`。
  - **解法**：主/副窗均注册 `will-navigate` 拦截；副窗持久化走串行队列（`refBoardSaveQueue`）；独立窗外层包 `AuxiliaryErrorBoundary` 并挂载 `ConfirmDialogHost`，补齐 `alwaysOnTop` 失焦/恢复守护。
- **离屏导出分享长图过宽、字小、底部大段空白、未用自定义字体**：
  - **根因**：隐藏 `BrowserWindow` 写死 `width: 860, height: 900` 且未等 `document.fonts.ready` 就截屏。
  - **解法**：初始窗口高度设为 `200`、宽度收为偏长方形（如 `580px`），截屏前 `await document.fonts.ready`，实测 `.card-shell` 的 `getBoundingClientRect().height` 动态 `setContentSize`，底部栏贴紧右下角。
- **选色器/弹层点空白无法关闭 & 官网帮助中心切文跳顶/分栏掉底**：
  - **解法**：全站所有选色器/浮层/下拉菜单强制实现点击外部空白与 `Esc` 关闭；帮助中心切文章严禁调用 `window.scrollTo({ top: 0 })`，并将双栏断点下调至 `768px` 避免分栏视口下正文被挤至底部。
- **开机自启与 AI 助手操作全局实体**：
  - **解法**：开机自启走 `app.setLoginItemSettings({ openAtLogin, path: process.execPath })` 并回读核验；AI 助手需具备操作全局待办/工作区的显式结构化能力（防用户让“把文档加入待办”却误建新文档），并可导出 `.ics` 调用系统本地日历与闹钟。
