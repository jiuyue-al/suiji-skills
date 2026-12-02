# 「随记 (SuiJi)」全周期工程排障与核心架构速查

> 收录随记 `v1.0 → v1.6.9-dev`（截至 `2026-12-02`）除毛玻璃外的所有高频架构决策与踩坑根因；毛玻璃专项详见 [glassmorphism-guide.md](./glassmorphism-guide.md)。

---

## 1. 移动端体验、手势返回与防丢稿（2026-12-02 重点沉淀）

1. **手势返回直接退出 App（而非返回上一级）**
   - **根因**：单页 React 视图切换与 Modal 显隐未压入浏览器/Capacitor 历史栈，系统侧滑/物理返回直接命中应用退出。
   - **解法**：建设统一返回栈 `src/utils/mobileBack.ts`（整合 `popstate` 与 Capacitor `App.addListener('backButton')`），将所有弹窗（随手记、扫描仪、灯箱、确认框、选色器、设置、引导）与二级视图统一注册为可弹出层；按返回逐层关闭，仅首页根层提示「再按一次退出」。
2. **手机端打开无从下手 & 便签打字返回丢失**
   - **根因**：移动端入口直接铺开全套桌面模板与详尽手册，缺少「打开就能记」入口；草稿未实时暂存且返回时无保存确认反馈。
   - **解法**：新建 `src/components/MobileQuickCaptureModal.tsx`（「随手记」极速面板）与首页顶部直达栏，输入实时暂存草稿（显示「草稿已暂存」）、支持一键存为便签或笔记并弹出「已保存到便签」确认提示；首屏欢迎精简为 1 屏（选语言、明暗、立即记一条/进入首页）。
3. **手机端减负与单手交互**
   - 手机端彻底隐藏成就系统、黑胶唱机、页面关系图与智能调板；
   - 待办清单（`src/components/MobileTodoChecklistView.tsx`）与密码管理重构为苹果风模块化小块，支持自定义分组与标签配色、右滑操作、暂缓标记、平滑勾选动画与「已完成」折叠区；
   - 自研单手底部选色器 `src/components/MobileColorPickerSheet.tsx`；设置页改为手机原生风格列表点进式；排查平板视口下大纲/待办输入框聚焦与 IME 兼容性。
4. **手机端拍照扫描解码失败 & 权限漏配**
   - 仅对 `^https?://` 远程图设置 `img.crossOrigin = 'anonymous'`（禁对 `data:/blob:` 设置）；CI 自动向 `AndroidManifest.xml` 与 `Info.plist` 注入相机/相册/麦克风权限；OCR 采用「星芒 AI 视觉 + 本地离线 `Tesseract.js`」双引擎。

---

## 2. 独立副窗、参考板、分享导出与桌面系统集成

1. **参考板右键/拖放导致窗口重加载或崩溃白屏**
   - **根因**：拖放链接或误触导航未拦截 `will-navigate`；独立副窗未包裹 `ErrorBoundary` 且缺少 `ConfirmDialogHost`；高频保存并发写同一临时文件导致 JSON 损坏。
   - **解法**：主窗与独立参考板窗均监听 `will-navigate` 拦截外部跳转；`electron/main.ts` 引入 `refBoardSaveQueue` 串行落盘；`src/main.tsx` 为 `LazyRefBoard` 包裹 `AuxiliaryErrorBoundary` 并同时挂载 `ConfirmDialogHost`；补齐 `refBoardAlwaysOnTop` 置顶状态在 `blur/restore/show/maximize` 的自动守护。
2. **导出分享图片过宽、字小、底部大段空白、未跟随自定义字体**
   - **根因**：离屏渲染窗口写死 `width: 860, height: 900` 且未等待字体加载完毕，导致内容短时下方出现大片空白且回退默认字体。
   - **解法**：`renderHtmlOffscreen` 初始高改为 `200`、默认宽度收为偏长方形 `580px`、渲染前 `await document.fonts.ready`、并精准读取 `.card-shell` 的 `getBoundingClientRect().height` 设 `setContentSize`，底部栏与品牌图标贴紧右下角。
3. **Win11 无边框窗口置顶失效**
   - 统一封装 `applyWindowAlwaysOnTop(win, on)`：开启置顶传 `win.setAlwaysOnTop(true, 'screen-saver')` + `win.moveTop()` 并在 `blur/restore/show/maximize` 守护；取消置顶传无参 `win.setAlwaysOnTop(false)`。
4. **开机自动启动**
   - 主进程暴露 `app:get-auto-launch` / `app:set-auto-launch` 调用 `app.setLoginItemSettings({ openAtLogin, path: process.execPath })` 并回读验证真实生效状态。
5. **全域截图、极速贴图与高清参考板**
   - 截屏走常驻后台 Win32 原生助手 `electron/snipNative.ts`（声明 Per-Monitor DPI 感知 + 原始像素直传 Canvas + 3s 启动预热 + 首帧绘制完成再显形 = 0 闪烁）；
   - 贴图窗用无 React 轻量页 `public/pin.html`，透明边距 `≥ 36px`，滚轮缩放主进程平滑过渡并锁定左上角锚点；
   - 参考板图片按**真实屏幕像素 1:1 渲染原图**（禁用整画布 `transform: scale()`），网页拖图经主进程代理绕过 CORS/防盗链，磁吸保留 `14px` 呼吸间距（`Alt` 临时关闭）。

---

## 3. AI 全局管理、本地日历联动与多语言 / 速记防丢稿

1. **AI 助手「把文档加进待办」结果误建了新文档**
   - **根因**：AI 助手的工具意图缺少直接操作全局待办清单（增删改拆解）与工作区实体的结构化能力，退化为生成一篇文档。
   - **解法**：在 `src/components/AIAssistantDrawer.tsx` 中打通 AI 统领全局能力（可直接把指定文档的大纲大项拆解写入待办清单、管理工作区数据），并新建 `src/utils/calendarExport.ts` + `calendar:open-ics` IPC，支持桌面端与手机端一键将待办/AI 生成日程写入本地系统日历并附带闹钟提醒。
2. **AI 本地路径只读探查与笔记库迁移**
   - Electron 暴露 5 个只读 IPC（自动屏蔽 `.ssh`/浏览器配置/`System32` 等敏感路径），兼容全部 OpenAI 协议模型多轮自主探查，支持批量扫描导入 Obsidian / Notion / Logseq（解析 YAML Frontmatter、Callout、相对图片与 Notion UUID 清理）。
3. **全站四语言（简/繁/英/中英）防串码**
   - 简繁映射严禁用两条并行长字符串，改用显式 `简: 繁` 键值对字典；DOM 桥接维护 `originalTextMap` + `lastAppliedTextMap` 防止 `繁 → 英` 污染原文；用户自定义文档/文件夹名加 `data-no-i18n="true"` 隔离；所有独立副窗在 `main.tsx` 统一同步语言。
4. **速记窗自动保存防丢稿 & 防饿死落盘**
   - 速记新建保存立即回绑稳定 `id`，停顿 `800ms` 自动静默保存，切换「打开/待办/新建/关闭」前强制落盘；大工作区自动保存采用 `2s debounce + 3s maxWait` + 并发写队列 + `beforeunload` 刷盘。

---

## 4. 隐私同步、商业化开源边界与零运维反馈

1. **无第三方服务器局域网 P2P 隐私同步**
   - 桌面端主机 `electron/p2pSync.ts` + 前端客户端 `src/utils/p2pSyncClient.ts` + Android 原生 Capacitor 插件 `scripts/android-p2p-plugin/` 与 `src/utils/mobileP2P.ts`，支持电脑与手机双向发起配对口令、局域网端到端加密增量同步，数据全程不经第三方云端。
2. **核心开源层 `@suiji/core` 与 Ed25519 离线许可证**
   - 抽离可独立开源的数据模型 / 大纲树操作 / `.suiji` 格式到 `@suiji/core`（配单元测试），与完整前端/官方发行版明确区分；
   - 离线许可证 `electron/license.ts` 采用 Ed25519 非对称验签（支持设备码、到期时间、功能位、导入移除），配离线签发工具 `scripts/license-keygen.mjs` / `scripts/license-issue.mjs` 与 `docs/LICENSING.md`。
3. **私有仓库反馈分流与多级兜底**
   - Cloudflare Worker `scripts/feedback-worker.js` 将用户反馈路由至私有仓库 私有反馈仓库，自动按 Pro / 免费用户打标签（Pro 必填联系方式）；
   - 弱网/直发失败时提供 `mailto:` 预填主题正文邮件发送 + 一键复制全文 + 本机待发队列，且只缓存非空成功 `feedbackEndpoint` 防止失败锁死 6 小时；配套本地收件箱管理面板 `scripts/feedback-inbox.mjs`（`npm run feedback:inbox`）。

---

## 5. React / Electron / CI 经典铁律速查

- **React Hooks 顺序 & `contentEditable`**：严禁在 `if (...) return null` 后调用 Hooks；根组件必包 `AppErrorBoundary`；`contentEditable` 用 `useLayoutEffect` 同步 `innerHTML` 并将可见标记纳入依赖。
- **Web Streams 压缩防死锁**：生成分享码禁止先 `await writer.write(bytes)` 再读 `readable`，统一用 `new Blob([bytes]).stream().pipeThrough(new CompressionStream('gzip'))` + `new Response(...).arrayBuffer()`。
- **ASR 协议分流**：本地 `faster-whisper` 后台常驻（150–300ms）；按渠道区分 `openai-audio` 与小米 MiMo `chat-audio`，严禁失败后静默回退到无语音接口的对话模型。
- **容器自适应（禁用 `window` 断点）**：多列看板/日历/工具条挂 `ResizeObserver` 感知主内容区真实宽度，防止右侧抽屉展开挤扁左侧卡片。
- **五端 CI 与原子发版**：step 级 `if:` 禁直接写 `secrets.*`；Release job 先 `actions/checkout` 再 `download-artifact`；macOS DMG 打包 / Android `assembleDebug` / iOS `cap sync` 均配 3 次自动重试；发版前原子对齐六件套，安装包按 `随记-vX.Y.Z-<平台说明>.<后缀>` 归档至 `<release-archive-dir>/`。
