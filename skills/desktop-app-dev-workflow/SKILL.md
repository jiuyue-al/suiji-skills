---
name: desktop-app-dev-workflow
description: >-
  【桌面端与多端应用开发工作流】用于开发、重构、排障或打包 Electron + React + TypeScript
  桌面软件（含 Capacitor 手机端 / 平板三阶适配 / 离线 PWA / 五端 GitHub Actions 云端打包），
  特别适用于多轮 UI/UX 迭代与「去 AI 味」界面打磨、点击热区与安全三角交互、美学配色与全局撤回安全护栏、
  Win11 窗口材质与截屏/贴图/参考板多窗口、本地/云端语音转写（ASR）与 AI 集成、
  以及检查更新和 Cloudflare Worker 反馈中转等零运维能力。
---

# 桌面端与多端应用迭代开发工作流（Desktop App Dev Workflow）

本技能沉淀自本地优先五端知识软件 **「随记 / SuiJi」（`v1.0 → v1.6.9-dev`）** 的完整实战经验，覆盖 Windows、macOS、Linux、Android、iOS 与离线 PWA 全流程（涉及「随记」自身视觉规范与专属红线时，请配合激活 `suiji-app-dev` 技能）。

---

## 1. 会话与上下文卫生（防止上下文膨胀）

跨模块的大批量需求容易让单轮工具调用暴涨（80+ 步）并迅速耗尽上下文窗口：

1. **按批次切分任务**：单轮对话优先聚焦 1–3 个关联功能或缺陷；若用户一次提出 6 项以上跨模块需求，用 `update_steps` 按顺序分阶段推进：
   `数据与崩溃安全 → 核心交互与布局 → 新功能 → 主题与视觉打磨 → 构建、同步本地运行包与验证`。
2. **复杂动效先出独立 HTML 原型**：遇到定制动画或典藏彩蛋 UI（如 Steam 成就弹窗、多层黑胶唱机、彩蛋特效），先生成轻量单文件 HTML 预览页供用户确认视觉与对比度，再深度接入 Electron 状态管理。
3. **跨窗口交接清单**：结束长对话前，输出可直接复制的交接摘要，包含：
   - 项目源码绝对路径、本地运行/测试包路径与数据目录路径
   - 技术栈与核心文件地图（`main`、`preload`、`store`、核心视图）
   - 已完成项与明确的**已知缺口**（绝不把未验证/未同步到运行包的功能标为完成）
   - 精确的校验/构建/同步/打包命令
4. **适时建议 `/compact`**：当会话经历大量文件读取变长时，在新一轮开发前主动建议用户执行 `/compact`。

---

## 2. UI / UX 工程红线

每次新增或修改桌面端/多端界面时，严格遵守以下规范：

### 2.1 「去 AI 味」文案与信息降噪铁律（最高优先级）
AI 生成界面最容易显得吵闹廉价的根源是**泛滥的解释性小字**。写任何页面、卡片、设置项、弹窗时必须自检并删除：
1. **不要给标题配一句复述它的副标题**：例如「数据概览」下不要写「在这里查看你的数据概览和关键指标」。
2. **不要在每个模块/指标/设置项下面加说明小字**：控件标题与标签本身能说明白的内容，直接删掉底下冗余解释。
3. **免责声明、数据口径与更新时间只在页脚出现一次**：严禁每张卡片都重复挂一句「仅供参考 / 可能存在延迟」。
4. **按钮文字直接写清动作，不要再加「点击按钮即可…」**：用「导出报告」「新建项目」替代「确定」+ 上方一行操作提示。
5. **空状态只写一句话，再直接给一个操作按钮**：禁止三行说教式长文却不给行动入口。
6. **确有必要的解释收进 `ⓘ` 提示气泡（Tooltip），默认不显示**：保持界面安静留白，信息一点不少。

### 2.2 点击热区（Hit Area）、安全三角与悬停交互
1. **扩大可点热区、消除相邻缝隙**：可点击/悬停热区应比视觉轮廓大一圈；相邻交互项（导览刻度条、菜单行、工具栏按钮）之间**严禁留死区缝隙**，防止鼠标划过时闪烁断触。
2. **子菜单与浮层加安全三角（Safe Triangle）**：鼠标悬停触发的级联子菜单、浮动预览卡片，需实现安全三角（或斜向移动轨迹容错 + 合理延迟），斜向滑向子菜单时不误关；悬停优先做轻量预览（`translate3d` 丝滑跟随），点击再展开重面板。
3. **自动滚动采用「一次性意图消费」**：目录/文档树自动定位当前文档时，仅在目标 ID 真正切换时写入 `pendingScrollTargetRef`，定位后立刻清空；**严禁把折叠/展开状态放进 `useEffect` 依赖**，避免用户点开其他文件夹时被强制拽回当前文档。
4. **侧边栏收起动画双思路（杜绝「一收起文字换行、图标乱跑」）**：
   - **选型判据**：看「内容是否适合压缩成图标」——图标自解释性强用**思路一**，文字信息量大（目录树、长列表）用**思路二**，实际项目可左右/上下混合使用。
   - **思路一：收成图标栏（适合图标一眼能认的导航）**：
     - 图标固定左锚位**原地不动**，栏宽仅收紧到包住图标；
     - **分步时序防挤断**：收起时**先藏文字再收窄宽度**，展开时**先变宽再出文字**（文字加 `whitespace-nowrap`），杜绝动画途中文字折行跳动；
     - 分组标题收起后改为数字/指示小圆点，完整名称放入悬停提示（Tooltip）。
   - **思路二：整块滑走（适合目录树和长列表）**：
     - 侧栏**整块平移移出**（`transform: translateX(...)`），内部列表不做逐项压缩重排；
     - 展开/收起开关按钮**留在原地不动**，保证随时一键召回；
     - 右侧详情面板同样整块收走，同时把高频元数据（如状态、负责人/分类）顺滑挪到主标题下方。
   - **标准实现口令**：
     - 图标栏：「侧边栏默认折叠为图标，悬停/点击展开到全宽并显示文字标签，图标原地不动，收起时先藏字再收窄，展开时先变宽再出字」
     - 整块滑走：「侧边栏整块滑走，开关留在原地，右侧详情面板整块收走，状态和关键元数据挪到标题下方」
5. **侧边栏选中高亮动效：组内滑动、跨组淡入淡出**：
   - **动效规则**：选中高亮（Active Pill/Indicator）**仅在同一分组内滑动过渡，跨分组切换时自动淡入淡出**，避免长侧边栏跨组滑动扫过大量无关菜单项分散注意力。
   - **极简 CSS 实现**：借助 CSS `view-transition-name` 为每个分组的激活高亮设置独立名称（如 `nav-active-<groupId>`）——同名元素之间自动滑动过渡，不同名元素之间自动淡入淡出（或在 Framer Motion / 自研过渡中按 `layoutId="nav-active-<groupId>"` 同理分治）。
   - **适用边界**：侧边栏较长、分组清晰且跨度大时收益最明显；若侧边栏很短、条目极少，可根据实际布局灵活选择全局连续滑动或分组过渡。

### 2.3 视觉美学统一、参考图边界与可读性
1. **参考图只取美学规范、严禁机械照抄**：对照设计参考图开发配色预览板或设置页时，必须基于**本软件真实存在的控件**落地，且**默认全中文汉化**，绝不照搬无意义的英文占位标签或溢出卡片。
2. **单一主题变量体系、多风格配色、全局饱和度与色盘继承**：
   - 将语义化 CSS 变量（`--app-bg`、`--ui-sidebar-bg`、`--ui-chrome-bg`、`--ui-accent`、`--ui-secondary`、`--ui-danger`）集中定义在一处（`index.css` / `colors.ts`），支持多套美学预设、独立文件标注色板、**全局色彩饱和度（如 50%–180%，不伤图片）**、侧边栏高亮随主题联动（可单独定制）以及色卡 JSON / `#hex` 一键导入导出。
   - **自定义色盘继承原则**：自定义调色盘的各项色值必须实时继承当前激活色卡（含饱和度），微调其中单项时保留其余全部色值，严禁重置回默认黑灰。
   - 严禁在组件内硬编码刺眼高饱和按钮色（如 `bg-purple-600`、`bg-black`）；暗色模式过滤亮色自定义底色；画布底纹（点阵 / 纯色 / PS 透明棋盘格）必须与亮/暗主题彻底解耦；主题切换用轻量交叉淡入，禁止全树 `transition: all`。
3. **消灭突兀原生控件、混搭图标与千篇一律卡片**：
   - 桌面端严禁暴露默认系统蓝的原生 `<select>` 下拉框，统一替换为跟随主题变量的圆角毛玻璃菜单。
   - 品牌/AI 图标统一用项目矢量 SVG 组件，禁止混用系统彩色 Emoji 冒充品牌图标；快捷工具栏按钮统一等宽网格；多预设功能卡片（如 AI 润色 4 项）按语义设计差异化图标与色系，消除文字截断。
4. **字重、可读性、超宽屏与全局缩放**：
   - 杜绝默认偏细偏小、低对比度的「灰细字」；文档操作栏、次级按钮与标签字号优先 `≥ 12px` 且 `font-medium` / `font-semibold`。
   - 「整体软件字号 / UI 缩放」设置必须全量穿透生效，且同步排查固定宽按钮/胶囊（如回收站天数按钮）防止文字换行溢出；文档总览/模板中心在 2K/4K/带鱼屏解除过窄上限（如放宽至 `max-w-[2200px]` `auto-fill` 网格）。
   - 用户选择「全界面应用字体」时全量穿透，且自定义字体栈末尾强制拼接完整系统 CJK 中文回退栈，杜绝生僻字方框；内联多色高亮支持二次点击取消（toggle-off）且不丢选区。
5. **自定义背景图与窗口缩放适配（含 2×2 镜像无缝拼贴）**：
   - 支持**单篇笔记 / 全局**切换，并针对不同长宽比与窗口缩放提供 4 种模式：**智能填充（Cover）**、**双层高斯模糊衬底（Blur-Fill，底层同图模糊补边 + 前景原比例居中）**、**拉伸（Stretch）**、**材质拼贴（Tile，支持 `clamp()` 随窗口动态适配密度及「2×2 离屏镜像超瓦片 + 2× `backgroundSize` 补偿」彻底消除非无缝图硬接缝）**，配合透明度、柔化模糊与明暗自动护眼遮罩。

### 2.4 Portal 弹层、60fps 拖拽与三阶响应式
1. **弹层与框选框必须 Portal 化 + 真实尺寸贴边 + 事件隔离**：
   - 严禁在包含 `transform`、`@container`、`overflow: hidden` 或 `backdrop-blur` 的容器内渲染右键菜单、批量操作栏、框选框或气泡弹窗。
   - 一律用 `ReactDOM.createPortal(..., document.body)` 挂载，在 `useLayoutEffect` 中测量真实 `getBoundingClientRect()` 贴边防溢出，**严禁写死 `menuHeight`**。
   - 编辑器内悬浮面板统一加哨兵属性（如 `data-floating-panel`）并在 `mousedown` 调 `stopPropagation()` 防穿透框选；拖放区 `dragover`/`drop` 严格校验专属 MIME（如 `application/x-app-doc`、`Files`）防划选文字误触发。
2. **60fps 拖拽 / 无限画布 / 磁吸悬浮控件**：
   - 拖拽监听挂 `window` 级 `PointerEvent`（`pointermove` / `pointerup`），拖拽期禁文字选中，`e.buttons === 0` 自动释放（防跨 `<iframe>` 粘鼠标）。
   - 悬浮面板、无限 2D 画布（便利贴墙、自由参考图看板、层级导航）在 `pointermove` 中直接改 DOM `transform`，仅在 `pointerup` 写回 React 状态。
   - 悬浮按钮监听 `window.resize` 约束在可视区内，支持磁性吸附与一键归位，状态气泡向内侧展开；时间轴行容器加 `overflow-hidden` 防左越界盖住标题列。
3. **6 种标准拖拽交互模式及提示词（Drag & Drop 完整交互套路）**：
   设计列表排序、看板移卡、大纲节点重组、时间轴跨行移动或文件拖放时，按场景组合以下 6 种标准模式（支持直接用对应英文提示词唤起）：
   1. **Drag Handle（拖拽手柄）**｜提示词：`Drag Handle`  
      用户通过特定的手柄区域（如六点抓手图标、卡片顶栏把手）拖动元素；手柄热区大且配 `cursor-grab / active:cursor-grabbing`，与正文编辑/点击热区隔离，防止划选文字误触发拖拽。
   2. **Drag Preview（拖拽预览）**｜提示词：`Drag Preview`  
      拖动过程中跟随光标显示半透明/微抬升预览副本；自定义拖拽实体块一律 `createPortal(..., document.body)` 像素跟手（防祖先 `transform` 偏移），原生 HTML5 `draggable` 在 `onDragStart` 构造圆角阴影节点调 `setDragImage` 消除直角白框。
   3. **Drop Indicator（放置指示器）**｜提示词：`Drop Indicator`  
      在目标落点处显示高对比主题色插入线（带圆点端点或发光引导线），明确指示「插在上方 / 下方 / 设为子级」，减少落点歧义。
   4. **Drag Placeholder（拖拽占位符）**｜提示词：`Drag Placeholder`  
      拖动时在原位置（及目标让位处）保留柔和虚线/浅底占位符；采用常驻可折叠占位槽（`height + margin + opacity`，`240ms cubic-bezier(0.22, 1, 0.36, 1)`）平滑让位，严禁条件挂载导致列表瞬跳。
   5. **Drop Zone（放置区域）**｜提示词：`Drop Zone`  
      明确定义可放置目标的有效区域，拖入时高亮显示清透半透明底色（`color-mix(in srgb, var(--ui-accent) 14%, transparent)`）+ 虚线强调边框，并严格校验专属 MIME / 文件类型防误触发。
   6. **Autoscroll（自动滚动）**｜提示词：`Autoscroll`  
      拖动元素靠近可滚动容器（列表、看板列、文档树、时间轴）上/下/左/右边缘热区（如距边缘 `48–72px`）时，通过 `requestAnimationFrame` 按接近边缘的距离平滑变速自动滚动，松手或离开边缘立即停止。
4. **三阶响应式布局与移动端相机扫描/触控减负（`mobile` / `tablet` / `desktop`）**：
   - 明确划分 `mobile`（`< 768px`）、`tablet`（`768–1179px` 或触屏）、`desktop`（`≥ 1180px`）。
   - `mobile` 端双栏弹窗折叠为单栏 + 顶部横向滑动 Tab（`88dvh`）；编辑器顶部低频按钮收合进「更多 / 收起」可折叠栏；触控端移除悬停 `title` 气泡干扰、折叠无子项空白槽、隐藏无意义的电脑本地导出路径与 `Ctrl+Enter` 键鼠提示；工具栏横向滚动严禁挤成「一字一行」；底部 Tab 激活态互斥，动效遵循 `prefers-reduced-motion`，替换旧导航后立刻清理死代码。
   - **移动端相机扫描与双引擎 OCR**：WebView/浏览器解码相机或相册 `data:/blob:` 图片时，**严禁对 `HTMLImageElement` 无条件设置 `crossOrigin='anonymous'`**（仅对 `http(s):` 设置，否则部分移动 WebView 直接解码失败）；OCR 同时提供云端视觉模型与本地离线 `Tesseract.js` 双引擎兜底；Capacitor 云端构建必须自动向 Android `AndroidManifest.xml`（`CAMERA` / `RECORD_AUDIO`）与 iOS `Info.plist` 注入原生权限声明。

### 2.5 安全防误触、分层重置、全局撤回与首次引导
1. **所有破坏性及重置操作强制二次确认**：
   - 不仅是删除/清空，**所有「恢复默认 / 重置外观 / 重置调板 / 恢复默认标签」按钮也必须弹出 `ConfirmDialog` 确认弹窗**，防止误触。
2. **重置范围严格分层（严禁误删用户资产）**：
   - 「重置偏好/外观」**只重置 UI 排版与视觉设置**，绝不清空 AI API Key、自定义导入字体、自定义模板标签、用户文档或首次引导状态；出厂级清空必须单独隔离并双层警示。
3. **全局撤回覆盖偏好修改（至少 22–30 步）**：
   - 将编辑器操作与偏好设置/重置操作一并纳入全局 `undoStack`（建议保留 `30` 步，满足 ≥ 22 步用户操作撤回），误改设置或误点重置后按 `Ctrl+Z` 可立即撤回。
4. **首次启动引导「内容完整、节奏克制」**：
   - 控制在 3–4 步且顶部可自由点击跳转或一键跳过，覆盖：高频用法与快捷键、外观配色偏好、写作纸张/视图、以及**数据导出备份 / 自动检查更新 / 旧包迁移**指引。

### 2.6 容器响应、防饿死自动保存与零后端运维
1. **容器尺寸响应与防饿死自动保存**：
   - 卡片网格列数基于内容区实际宽度（`ResizeObserver`）计算，而非 `window.innerWidth`。
   - 大型本地 JSON 工作区**严禁只用纯 debounce**——必须采用 **`1.5–2s` 防抖 + 最长 `3s` `maxWait` 必写兜底** + 并发写队列 + `beforeunload` 刷盘；顶栏保持安静，仅保存失败时提示。
2. **零后端运维模式（版本号、静态检查更新与 Worker 反馈中转）**：
   - 通过 Vite `define` 在构建期从 `package.json` 注入 `__APP_VERSION__`，**严禁在 UI 组件中硬编码版本号**。
   - 随 Release 托管静态 `latest.json` 驱动应用内检查更新与热切换配置（如 `feedbackEndpoint`）。
   - 零登录反馈走极简 Cloudflare Worker 代持受限 `GITHUB_TOKEN`，前端保留完整降级链：**Worker 一键直发 → 本地待发队列/重试 → 系统分享/复制全文 → GitHub 预填 Issue 页**（可并列直达仓库、商务合作与打赏支持模块）。

---

## 3. Electron + React + Windows + 多端踩坑速查

修改 React 编辑器、Electron 窗口配置、截屏/贴图/参考板、ASR 语音管线或 GitHub Actions CI 前，务必查阅详细排障清单：[electron-windows-pitfalls.md](./references/electron-windows-pitfalls.md)。

核心不可违背铁律：
- **React Hooks 顺序**：严禁把 `useMemo` / `useEffect` / `useState` 写在 `if (...) return null` 之后；根组件必须包 `AppErrorBoundary`。
- **`contentEditable` 同步与光标**：用 `useLayoutEffect` 同步 `innerHTML` 并把可见/挂载状态放进依赖；编程写字后显式将 `Selection` 折叠至文本末尾；中文 IME 组合输入期拦截 `Enter` 防误提交。
- **主窗与辅助窗材质统一**：主窗口与所有辅助悬浮窗（速记窗、层级导航、聚光灯、脱离式参考图看板）共用同一套 Win11 窗口材质配置（亚克力/云母、`thickFrame`、系统阴影、自绘按钮、DirectComposition 策略），杜绝拉伸黑框。
- **Windows 无边框窗口置顶防失效铁律**：Win10/11 无边框 / `thickFrame` / 亚克力窗口调用 `setAlwaysOnTop(true, 'floating')` 易在点击其他软件时被 DWM 静默降级，且取消置顶时传 `'floating'` 会导致状态异常；必须封装统一 `applyWindowAlwaysOnTop(win, on)`——置顶时 Windows 使用 `'screen-saver'` + `moveTop()`，取消置顶调用无参 `setAlwaysOnTop(false)`，并在 `blur / restore / show / maximize` 事件中守护置顶态。
- **Web Streams 压缩死锁铁律**：使用 `CompressionStream` / `DecompressionStream` 生成或解析分享链接时，严禁先 `await writer.write(bytes)` 再读取 `readable`（大文本必死锁转圈）；一律用 `new Blob([bytes]).stream().pipeThrough(new CompressionStream('gzip'))` + `new Response(...).arrayBuffer()` 毫秒级完成。
- **双系统原生毛玻璃、截屏大圆角液态玻璃与 ClearType 三层架构铁律**：
  - 毛玻璃是「底层真实背景模糊 + 中层玻璃本体（可真调白/色纱 + 发丝边 + 顶部镜面高光）+ 顶层 ClearType 保锐层」的三层叠加，按场景严格分四路：
    1. **原生系统材质（透真桌面、接受系统 ~8px 圆角）**：Win11 22H2+（Build ≥ 22621）用 `backgroundMaterial: 'acrylic'`（`transparent: false, thickFrame: true, hasShadow: true, backgroundColor: '#00000000'`，渲染层在 Windows 上设 `rounded-none` 避免与 DWM 圆角错位）；**绝不对便签磨砂档使用 `'tabbed'`（Mica Alt 实测整块死灰）**；**绝不在 Win11 失焦时切调 WCA（会重置 `DWMSBT` 致纯黑屏）**，失焦仅轻发 `WM_NCACTIVATE` 保活；**玻璃态严禁调用 `win.setOpacity(...)`（哪怕传 `1`）**（挂 `WS_EX_LAYERED` 立刻杀模糊），纱层透明度 `0%–85%` 直通不藏保底值，实色切回玻璃前必调 Win32 `ClearLayered`；Win10 才走 WCA 回退；macOS 用原生 `vibrancy: 'popover' | 'under-window'` + `visualEffectState: 'active'`；不放假模糊滑块与粗糙 `feTurbulence` 噪点层。
    2. **截屏底图 + 离屏模糊（透真桌面 + 自定义大圆角 22–26px / 边缘色散 / 底部无空玻璃）**：`hide() → 等 60ms → dipToScreenRect(win, rect) + Win32 BitBlt 截最大展开区 → 缩半宽 JPEG85 → show() + 推送/主动拉取底图`；底图 `blur(18px) saturate(1.35) scale(1.03)` + 透明卡底 + 发丝边与内高光（**严禁加外阴影，会被透明窗裁成暗黑边**）；色散仅限边缘 2–4px 且透明度 ≤5%；用 `ResizeObserver` 读 `offsetHeight`（勿用 `getBoundingClientRect`）反向同步窗口高度；透明/亚克力窗内的子设置浮层也须加对齐截屏底图 + ~55% 纱层防底层文字透穿。
    3. **页内 CSS `backdrop-filter`（顶栏/菜单/玻璃块）**：Tab 切态严禁 `transition-all`（防双蓝残影与焦点框，改用 `transition-colors`）；正文切态严禁叠 `filter: blur` 防糊字。
    4. **ClearType 安全「假玻璃」（长文/密字卡片）**：用 100% 不透明微渐变底 + 发丝边 + 顶部 `1px` 内高光，严禁半透明 `rgba(<1)` + `backdrop-filter` 杀 ClearType。
  - **独立浮窗暗色隔离**：不需要随主程序变黑的悬浮便签/桌面便利贴，须在主进程锁 `DWMWA_USE_IMMERSIVE_DARK_MODE = 0`（主题切换后 80ms 再锁一次）且渲染层不挂 `.dark`。
- **全域截图、极速贴图置顶、原生 OCR 与高清参考板**：
  - 全域截图与窗口识别避免耗时的 Electron `desktopCapturer` + PNG 编解码与每次冷启 PowerShell，改用**常驻后台 Win32 原生助手**（声明 Per-Monitor DPI 感知 + 原始像素直传 Canvas + 启动预热隐藏窗 + 透明首帧画完再显形 = 0 闪烁）。
  - 独立透明贴图窗用极简无 React 页（如 `pin.html`），强制 `html/body/#root` 透明并预留 ≥36px 透明阴影边距防白块/暗框；滚轮缩放走主进程平滑过渡并锁定左上角锚点。
  - 所有全局快捷键（如 `F1` 截屏、`F3` 贴图、`Ctrl+Space` 智能调板）统一纳入设置页可自定义，冲突（如本机已开 Snipaste）时明确标出并保留软件内兜底。
  - 自由参考图看板（PureRef 类）**严禁对整画布套 CSS `transform: scale()`**（会导致按小图光栅化再拉伸发糊），必须按**真实屏幕像素 1:1 渲染原图**；网页拖图经 Electron 主进程代理绕过 CORS/防盗链；独立脱离窗口接入统一 Win11 材质工厂。
- **卸载与覆盖安装保数据**：Electron 打包配置 `deleteAppDataOnUninstall: false`；Android 构建期按 `package.json` 自动单调递增同步 `versionCode`；反馈端点仅缓存非空成功结果（防止失败写入空缓存锁死数小时）。
- **单实例锁与窗口显示**：`show: false` 必须配合 `did-finish-load` + `1.2s` 兜底显示 + `moveTop()`；**严禁在隐藏后台终端里常驻启动单实例 GUI 进程**。
- **ASR 协议显式分流**：禁止本地 ASR 失败后静默回退到纯对话接口（必报 404）。按渠道标注 `supportsSpeechToText` 与 `asrProtocol`（`'openai-audio'` vs 小米 MiMo 的 `'chat-audio'`）。
- **多端 CI 稳定性**：推送前校验 workflow YAML；step 级 `if:` 禁止直接写 `secrets.*`；Release job 必须先 `actions/checkout` 再 `download-artifact`；macOS DMG 打包加 3 次重试并先卸载残留 `/Volumes/*` 卷；Android `assembleDebug` 加 3 次重试防 Maven 偶发超时；iOS `npx cap sync ios` 加 3 次重试防 `cdn.cocoapods.org` 偶发网络抖动；私有库 macOS 改用 `macos-15-intel` 交叉编译双架构；如实记录 Capacitor 移动端与桌面 IPC 边界。

---

## 4. 「Dev 快迭代 → 阶段校验 → 热更同步 → 正式打包」闭环

**核心红线：分清 `dev` 与 `build`——小修改严禁每次都跑全量 `electron-builder` 打包或重复跑重型终检；但发版/交付前必须完成预览实测与自检！**

0. **零级：Dev 态快节奏迭代铁律（日常微调默认走这里，秒级反馈）**：
   - **只改渲染层 UI / 样式 / React 逻辑（`src/**`）**：直接走 **Vite HMR 热更新**，无需重启主进程，**严禁**触发 `npm run build` 或 `electron-builder` 全量 `asar` 打包。
   - **改了主进程 / 预加载 / 原生模块（`electron/**`）**：仅执行秒级 `npm run build:electron`（~10ms）并重启 dev 态 Electron（连接 Vite dev server），同样不跑全量 `electron-builder` 打包。
   - **禁止对每次小修改重复跑重型全量终检脚本**：保留到阶段性功能闭环或交付前集中验收一次。

1. **一级：类型与编译校验（阶段改动收口时必跑）**：
   > 注意：Windows PowerShell 5.1 不支持 `&&`，串联命令请统一用 `; if ($LASTEXITCODE -eq 0) { ... }`。
   ```powershell
   npx tsc --noEmit; if ($LASTEXITCODE -eq 0) { npm run build }
   ```
   修复所有 TypeScript 与构建报错后再进入预览。
2. **二级：实时预览与全链路 Bug / 功能主动自检（每次改完必做，禁止跳过直奔打包）**：
   - **不要一改完代码就直接跑 `electron-builder` 打包**——打包耗时且会把肉眼可见的溢出、错位、英文残留、冗余小字、热区断触及隐藏逻辑 Bug 直接封进包里返工。
   - **每次修改完必须主动排查以下 6 类功能与 Bug 问题**（先起 `npm run dev` 在真实视口中实操验证，必要时配开发态 Electron 联调）：
     1. **主流程端到端实操**：走通「打开 → 交互操作 → 保存/生效 → 关闭/取消/二次打开」完整闭环，不只看静态代码或首屏。
     2. **边界、极值与高频操作**：测空状态、超长文本/窄容器、连续快速点击/拖拽、中英文 IME 输入、`Ctrl+Z`/`Ctrl+Y` 撤回重做、窗口缩放与侧栏展开挤占。
     3. **持久化与状态隔离**：验证刷新页面/重启后修改是否真正落盘不丢；切换文档、切换视图、切换浅/暗色与主题色后状态不串台、不闪烁、不丢失焦点。
     4. **关联模块回归排查**：逐一核对共享 Store、全局快捷键、全局事件监听（`mousedown`/`keydown`/`dragover`）、`z-index` 层叠与 CSS 变量的周边功能是否被改坏。
     5. **运行时控制台零红字**：检查 DevTools Console / Terminal 无未捕获异常、无 React Warning（Hooks 顺序、重复 key、受控/非受控切换）、无资源 404 或死循环重渲染。
     6. **发现即修、未测明说**：自检揪出的缺陷当场修复并复测闭环；涉及真机系统级交互（如全局热键、截屏、贴图阴影）无法自动测到的项，交付时如实列出待用户核验清单。
   - 预览测完后清理临时 dev server，勿留孤儿后台进程。
3. **三级：本地桌面端热更同步（预览通过、且用户需要测桌面版时执行）**：
   - 确认预览无缺陷后（或用户明确要求同步桌面版），再执行免打包目录构建，并将最新 `release\win-unpacked\resources\app.asar` 同步到用户本地运行目录：
     - 先查进程（`Get-Process`），若软件在运行勿强杀破坏数据，通过 `try / catch` 捕获锁并明确提示用户从系统托盘退出。
     ```powershell
     npx electron-builder --win --dir
     if ($LASTEXITCODE -eq 0) {
       try {
         Copy-Item "release\win-unpacked\resources\app.asar" "<本地运行目录>\resources\app.asar" -Force -ErrorAction Stop
         Write-Output "SYNC_OK"
       } catch {
         Write-Output "SYNC_LOCKED: $($_.Exception.Message)"
       }
     }
     ```
   - 确认 `SYNC_OK` 且无后台残留单实例锁进程后，再请用户双击运行验证（切忌只跑 `npm run build` 却误以为用户的 `.exe` 已更新）。
4. **四级：正式发行版打包（全部预览与用户验收通过后）**：
   - **原子发版六件套必齐铁律**：每次推送新版本或触发 GitHub Release **之前**，必须在同一次提交中一次性对齐 `package.json` 版本号、`CHANGELOG.md`（面向用户的桌面+手机完整中文更新日志）、根目录 `开发日志.md` 与 `docs/开发日志.md`（两处必须同步拷贝一致，因 `README.md` 索引超链接指向 `docs/开发日志.md`）、`README.md` 下载表与 `latest.json`（防止仓库文档页停留旧版、自动生成的 Release 漏抓日志或检查更新误报已是最新）；同时核验 `git ls-files` 不含任何私人/测试数据，清理旧 `release/` 产物及便携版旁边的测试 `SuijiData` 目录，执行：
     ```powershell
     npm run pack:win
     ```
   - 五端云端发布（Win / macOS / Linux / Android / iOS）：推送代码后单次触发经校验的 workflow（注意 `concurrency.cancel-in-progress`，勿在运行中重复触发）；Release 生成后，将全平台安装包（Win setup/portable、macOS arm64/x64、Linux AppImage/deb、Android apk、iOS ipa 及离线 PWA zip）统一按 `随记-vX.Y.Z-<平台说明>.<后缀>` 清晰带版本号命名并归档至本地 `<release-archive-dir>/`。
   - 核验全部产物存在并回报可点击文件链接与准确大小。

---

### 4.5 桌面端高频交互与视觉统一补充铁律

1. **严禁原生 `window.confirm` / `window.alert`**：所有删除、移除标签、清空、重置偏好操作必须统一调用顶层挂载的 `ConfirmDialog`（Portal 渲染，覆盖主窗与独立参考板窗口，遵循主题色/危险色、`Enter` 确认、`Esc` 取消），绝不允许出现突兀的系统默认弹窗。
2. **行内选字格式浮条（`FloatingFormatBar`）严格作用域与销毁**：
   - 必须同时校验 `anchorNode`、`focusNode` 与 `range.commonAncestorContainer` 均严格位于同一个 `isContentEditable` 的编辑节点内，严禁在嵌入视频卡片标题或非编辑区误触发；
   - 当编辑器空白处为框选（marquee）调用 `e.preventDefault()` 时，**必须**同步执行 `window.getSelection()?.removeAllRanges()`，并在浮条内监听捕获阶段 `mousedown`（点击浮条外部立即关闭）与 `Escape`，防止点击空白后浮条永久悬空不消失。
3. **品牌 AI 图标全站统一**：侧栏、文档顶栏（`AI 智能整理`）、总览页（`AI 创建`）、底部润色卡片等所有 AI 入口必须统一使用品牌专属 SVG（`CloverAIIcon`），禁止部分按钮混用 Lucide `<Sparkles />` 与杂乱底色。
4. **Windows ClearType 终极清晰度、点击动态置顶与浮动栏贴边收折**：
   - **基础层级与动态置顶铁律（绝不可犯）**：任何点击展开的顶栏下拉菜单、右键菜单、选择器与侧栏弹层**必须位于全画布最顶层**（例如画板中 `.excalidraw .layer-ui__wrapper` 设为 `z-index: 30` 压过二级浮动条 `z-18` 与手绘层 `z-3`），并支持「点哪个浮动栏哪个临时切顶层」；横长浮动工具条拖至画布左/右边缘时（同时检测面板边缘与光标），先显虚线磁吸预览，松手后用 `max-width`（`300ms cubic-bezier`）平滑渐进收折为紧凑方形面板；
   - **ClearType 防糊三定律**：① 静止卡片禁挂 `will-change: transform` / `translate3d`；② Windows Chromium 下半透明 `rgba(..., < 1)` 背景也会强制关闭 ClearType 亚像素抗锯齿（磨砂玻璃卡应改用 100% 不透明微渐变纯色底）；③ 无限画布缩小优先采用原生 CSS `zoom` 而非 `transform: scale(...)`（防位图双线性降采样发虚），若开启卡片微倾装饰，必须在 `:hover, :focus-within` 强制 `transform: none !important` 自动摆正以恢复锐利阅读；
   - **原生拖拽圆角拖影与 Portal 浮块**：所有跟随光标的自定义拖拽实体块必须 `createPortal(..., document.body)`（防动画祖先偏移 `fixed` 坐标）；使用 HTML5 原生 `draggable` 的圆角胶囊须在 `onDragStart` 动态构造圆角阴影节点调用 `setDragImage` 消除 Chromium 默认直角方框；
   - 小字较多的设置面板应用浅色圆角分组底块 + 左侧主题色小竖条区分区块，并保证最小可读对比度（浅色下辅助字不低于 `slate-500`）。
5. **超宽屏版心自定义与知识图谱交互防闪烁**：
   - 文档编辑页除「窄/中/宽/全宽」四档预设外，提供 `640px–1800px` 连续滑块微调版心宽度，消除宽屏下列表页与文档页切换的尺寸割裂感；
   - 力导向关系图谱：选中态使用柔和同色光晕 + 白/深色内分隔环 + 同色细外环（禁用生硬黑圈）；拖拽后的节点置为 `pinned = true` 固定在落点不回弹（点「重新分散整理布局」再释放）；悬停高亮必须加入 **500ms 驻留延迟** 与平滑透明度插值，避免鼠标划过时画面频繁闪烁。
6. **全站统一 `ThemedSelect`、防竖向换行与右下角防遮挡**：
   - 所有下拉菜单统一复用 `ThemedSelect`（圆角浮层、主题色选中勾选、自动向上避让视口底部、明暗适配），严禁裸写 `<select>`；工具栏与笔刷胶囊按钮一律加 `whitespace-nowrap shrink-0` 防止文字竖向折行；
   - 独立画布（参考板/导图）的缩放 HUD 置左下角，彻底避开全局右下角星芒 AI 助手与悬浮语音球；全站文案与 SVG 插图同步统一品牌名（如「随记星芒 AI」），不留旧名或彩色 Emoji。
7. **参考板磁吸呼吸间距与半透明框选**：
   - 磁吸对齐需提供显式工具栏开关（持久化）与 `Alt` 临时关闭；同边对齐与相邻并排统一留出 **14px 呼吸间距**，严禁对边 0px 贴死产生压迫感；
   - 框选矩形与拖入高亮层禁止用不透明 `--ui-accent-soft`，必须采用 `color-mix(in srgb, var(--ui-accent) 14%, transparent)` 清透半透明底色。
8. **真材质自由画板笔刷引擎与用户手绘保护**：
   - 纯矢量平滑曲线无法呈现真实画材肌理；应叠加与视口 1:1 同步的高分 Canvas 材质笔刷层（确定性 PRNG 种子防平移缩放闪烁，覆盖石墨铅笔、速度压感钢笔、35° 斜切酒精马克笔、正片叠底荧光笔、油画棒蜡笔与橡皮擦），并在左侧提供连续大小/透明度滑块与实时笔尖预览；
   - 切换自动排版或装饰开关时，**必须完整保留用户的手绘笔迹**，禁止无预警清空。
9. **内置智能图片压缩、跨行时间轴拖拽与全局拖拽导入**：
   - 笔记/参考板导入大图时按设置档位（关闭 / 无损级 / 高清均衡 / 极致轻量）自动瘦身（跳过 GIF/SVG 且仅体积变小时替换）；工具箱支持 WebP / PNG / JPG 批量互转，PNG 通过 4×4 Bayer 有序抖动色彩量化实现可控压缩比；
   - 思维导图 `+` 端口居中置右并支持拖线随落点新建与挂载；内嵌导图采用独立节点树并支持中键平移与全屏专注；项目时间轴主条与日程块均支持跨行自由拖拽；全局拖入 `.suiji / .md / .opml` 时，已打开文档直接写入当前文档，否则自动新建。
10. **AI 本地路径只读桥接、全站多语言副窗同步与速记防丢稿**：
    - **内置 AI 本地路径只读探查**：通过 Electron 只读 IPC（自动屏蔽 `.ssh`/浏览器配置/`System32` 等敏感目录）+ 结构化多轮探查协议兼容所有 OpenAI 兼容模型，支持批量扫描并导入 Obsidian / Notion / Logseq 目录（解析 YAML Frontmatter / Callout / 相对路径图片与 Notion UUID 标题清理）。
    - **全站多语言（简/繁/英/中英）防错位与防挤压**：简繁转换严禁两条并行长字符串（易漏字整体错位），必须使用显式 `简: 繁` 键值对字典；DOM 桥接须同时维护 `originalTextMap` 与 `lastAppliedTextMap` 防止 `繁 → 英` 切换污染原文；用户自定义文档/文件夹名加 `data-no-i18n="true"` 隔离；所有独立副窗（调板/速记/参考板）在 `main.tsx` 统一监听 `storage`/`focus` 同步语言；英文/中英模式下自动放宽侧栏与弹窗宽度。
    - **浮动速记窗防丢稿与分享卡明确选路**：速记新建保存必须立即回绑稳定 `id` 防重复，输入停顿 `800ms` 自动静默保存，且切换「打开/待办/新建/关闭」前先强制落盘；分享卡片图提供预览弹窗明确区分「原生剪贴板复制」与「原生另存为 PNG」。
    - **样式预设持久化高亮**：多参数预设按钮（如智能调板 5 款预设）须持久化记录 `presetLabel` 并在切换时清零旧预设残留色值，避免微调滑块或切预设后选中高亮丢失。
11. **移动端返回栈、副窗隔离、离屏导出自适应、隐私 P2P 与零信任商业化闭环**：
    - **所有弹窗/选色器点击空白必关 + 移动端手势返回栈**：任何浮层/选色板/下拉菜单均须支持点击外部空白与 `Esc` 关闭；移动端（Web/Capacitor）必须维护统一返回栈（`popstate` + `App.addListener('backButton')`），逐层关闭弹窗/抽屉/详情页而非一键退回桌面；手机端选色用单手底部抽屉、设置用列表点进式，果断隐藏桌面专属重模块。
    - **独立副窗崩溃隔离与防重加载**：主窗与全部辅助窗拦截 `will-navigate` 防止误跳重载；副窗挂载专属 `ErrorBoundary` 与 `ConfirmDialogHost`；副窗 JSON 写盘走串行 Promise 队列防并发损坏；侧栏展开优先浮层覆盖不挤压主画布防卡顿；折叠面板用 CSS Grid `0fr → 1fr` 双向对称过渡。
    - **离屏分享图自适应高度与自定义字体穿透**：`BrowserWindow` 离屏截图必须先 `await document.fonts.ready`、采用偏长方形默认宽（如 `580px`）与小初始高（`200px`），按真实 `.card-shell` 高度 `setContentSize` 裁图，底部标识紧贴右下角，彻底消除底部大片留白。
    - **隐私优先同步、离线许可与私有反馈**：局域网 P2P 同步（桌面主机 + 移动端原生插件双向配对加密同步）、核心模块独立抽离开源（如 `@suiji/core`）+ Ed25519 离线设备许可证验签、反馈路由至私有仓库按 Pro/免费打标签并提供 `mailto:` 邮箱/复制兜底与本地收件箱；系统级能力补齐 `app.setLoginItemSettings` 开机自启与 `.ics` 本地日历闹钟拉起。

---

## 5. 每次修改后强制自检门禁

每次修改完代码、向用户回报前，**必须逐项完成功能与 Bug 自检**（并在回复中简要说明已自检项与发现修复的问题）：
- [ ] `npx tsc --noEmit` 返回 0 且 `npm run build` 成功。
- [ ] **全链路功能与 Bug 回归自检（每次改完必做）**：已在真实渲染页面实操走通本次修改主路径，主动排查了边界/空态/超长文本、刷新持久化、撤回重做、浅暗模式与缩放、关联周边模块回归，以及控制台零报错/零 React 警告；发现的问题已当场修复复测，未跳过预览直接打包；涉及 Agent 看不到的真机系统交互时如实列出待核验项。
- [ ] **去 AI 味自检**：无复述标题的副标题、无堆砌的模块解释小字、无重复免责声明、无「点击按钮即可…」废话、空状态一句话配按钮、必要说明已收进 `ⓘ` 气泡。
- [ ] **热区与交互自检**：按钮/刻度条热区大于视觉且相邻无死区缝隙；悬停级联子菜单/浮层有安全三角或防闪烁缓冲；自动滚动为一次性消费，展开其他目录不会弹回；侧边栏收起按「收成图标栏（先藏字再收窄、图标不动）」或「整块滑走（开关不动、详情元数据移至标题下）」实现，严禁收起途中文字换行、图标乱跑；长侧边栏高亮切换遵循「组内滑动、跨组淡入淡出（按分组设置独立 `view-transition-name`）」。
- [ ] **视觉与汉化自检**：新面板全中文汉化、贴合本软件真实控件；无突兀系统蓝原生 `<select>`、无 Emoji 冒充品牌图标；字重清晰不偏细、全局缩放生效、窄胶囊不溢出。
- [ ] **安全与撤回自检**：所有删除/重置/恢复默认按钮均带 `ConfirmDialog`；重置外观不清空 API Key 与用户资产；偏好修改已接入全局 `undoStack`（≥ 22 步 `Ctrl+Z`）。
- [ ] 修改过的 React 组件中无条件返回之后的 Hooks；新增弹层均 Portal + 真实尺寸贴边 + `data-floating-panel` 事件隔离；主窗与悬浮窗共用统一 Win11 材质。
- [ ] 浅色/暗色模式与 `mobile` / `tablet` / `desktop` 三阶布局清晰无挤压；连续听写/输入能稳定触发 `maxWait` 落盘；拖放区按专属 MIME 过滤。
- [ ] **侧边栏挤占与容器宽度自检（严禁只靠视口断点）**：当右侧预览栏或 AI 助手展开时，主内容区会被压缩至 500–760px，而视口断点（`sm:` / `lg:` / `xl:`）仍按整窗宽度生效。所有多列看板、日历格、顶部工具条必须结合 `ResizeObserver` 容器实宽或 `@container` 动态降级列数与单格排布（隐藏次要文案、切出顶部公共星期栏、单元格 `min-w-0 overflow-hidden`、按钮允许 `flex-wrap`），杜绝文字重叠、跨格溢出或控件被截断。
- [ ] **防悬停抖动与丝滑让位动效自检**：
  - 严禁在 `overflow-y-auto` 容器内对悬停项使用 `scale(...)` 放大（会触发布局溢出/滚动条闪烁进而导致 `mouseenter`/`mouseleave` 死循环抖动，且破坏 Windows ClearType）；悬停反馈统一使用不改变几何尺寸的 `brightness` + `ring-inset` / 阴影变化。
  - 卡片/模块拖拽让位严禁条件挂载瞬跳，必须采用常驻可折叠占位槽（`height` + `margin` + `opacity` 配合 `240ms cubic-bezier(0.22, 1, 0.36, 1)` 过渡），让相邻块自然上下滑动让位。
- [ ] 界面版本号全部来自 `__APP_VERSION__`；更新与反馈离线可降级；无旧品牌名残留、无废弃 CSS 死代码、无残留测试 `SuijiData` 或隐藏后台锁进程。
