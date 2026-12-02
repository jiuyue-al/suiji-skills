# 随记「毛玻璃效果」实现全解与排障手册

> 融合自 随记毛玻璃实机对照实验与源码核验（含实机对照实验与源码核验）及官网/组件级毛玻璃实战踩坑。

---

## 1. 一句话本质与选型决策树

毛玻璃**不是一个 CSS 属性**，而是**三层协同结构**：
1. **底层真实背景模糊**：交给系统合成器（Win11 DWM Acrylic / Win10 WCA / macOS Vibrancy），或采用「打开前截屏 + 高斯模糊」伪造；
2. **中层玻璃本体**：0–85% 可真调的白/色纱层 + `1px` 发丝亮边 + 顶部 `1px` 镜面高光 + 细腻内阴影；
3. **顶层文字保锐层**：严禁给承载正文的整块玻璃加半透明黑底或整层 `filter: blur`，防止 Windows ClearType 退化发灰发糊。

```text
需要「透出背后真实操作系统桌面 / 其他软件」吗？
├─ 需要
│  ├─ 接受系统默认材质与圆角（Win11 ~8px）→ 路线 A：原生系统材质
│  │    • Win11 22H2+ (Build ≥ 22621) : backgroundMaterial: 'acrylic'
│  │    • Win10                       : SetWindowCompositionAttribute (ACCENT_ENABLE_ACRYLICBLURBEHIND)
│  │    • macOS                       : vibrancy: 'popover' / 'under-window' + visualEffectState: 'active'
│  └─ 需要自定义大圆角 (22–26px) / 边缘色散 / 底部不能留空玻璃 → 路线 B：截屏底图 + blur + 自绘卡片
└─ 不需要（仅页内视觉层次）
   ├─ 背后是页内其他内容（导航栏/菜单/弹层）→ 路线 C：CSS backdrop-filter
   └─ 卡片承载长文/大量小字、要求极致锐利 → 路线 D：不透明微渐变「假玻璃」（ClearType 绝对安全）
```

> **核心规律**：Windows 上 **「DWM 原生材质」与「自定义大圆角」互斥**。走 DWM 只能用系统 ~8px 圆角；要 26px 大圆角且窗口严格贴合卡片高度不留空玻璃，必须走「打开前截屏底图」方案。

---

## 2. 四条技术路线对照

| 路线 | 背后真桌面 | 圆角自由度 | 失焦表现 | 致命坑与代价 | 随记落地场景 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Win11 DWM Acrylic** (`'acrylic'`) | ✅ 实时 | 系统 ~8px | DWM 可微降一档，绝不黑屏；可补发 `WM_NCACTIVATE` 保活 | 必须 `transparent:false` + `thickFrame:true` + `backgroundColor:'#00000000'`；**严禁调 `setOpacity`** | 浮动速记便签窗、桌面级毛玻璃提醒窗、统一悬浮窗材质 |
| **Win11 Mica / Tabbed** (`'mica'` / `'tabbed'`) | ❌ 仅采样壁纸 | 系统 ~8px | 稳定 | **`'tabbed'`（Mica Alt）实测整块死灰近乎不透明，叠白纱像塑料灰板** | ❌ 已从便签磨砂档彻底移除 |
| **Win10 WCA Acrylic** | ✅ 实时 | 自绘 | 可保持 | 须清理 `WS_EX_LAYERED`、`DWMSBT_AUTO(0)`、`DwmExtendFrameIntoClientArea(-1)`、ABGR 预乘色；**绝不可在 Win11 上与 DWMSBT 来回切换** | 仅 Win10 回退分支 |
| **macOS Vibrancy** | ✅ 实时 | 系统圆角 | 稳定 | 配 `visualEffectState: 'active'`；不放假模糊滑块与粗糙噪点 | macOS 浮动速记窗 |
| **截屏底图 + blur** | ✅ 静态快照 | **任意圆角** | 始终保持模糊 | 快照不随背后视频动；须先 `hide + 60ms` 防拍自己；多屏 DPI 须传 `win` 调 `dipToScreenRect` | 智能调板 (`Ctrl+Space`)、速记窗设置弹层 |
| **CSS `backdrop-filter`** | ❌ 仅页内 | 任意 | — | 透明独立窗采样不到桌面；Tab 切态忌 `transition-all`（双蓝残影）；忌叠 `filter: blur` 糊字 | 官网顶栏、密码保险箱玻璃块、页内毛玻璃菜单 |
| **不透明微渐变「假玻璃」** | ❌ | 任意 | 稳定 | 无真实透光，靠高光/发丝边/柔和阴影表达质感 | 便利贴墙「苹果磨砂玻璃」卡片（48 张同屏不卡、字极锐） |

---

## 3. 随记三套可复用标准配方

### 配方 A：Win11 / Win10 / macOS 原生系统真毛玻璃（浮动速记便签窗）
参考源码：`electron/main.ts`（`createQuickNoteWindow` / `applyQuickNoteAlwaysActiveGlass`）、`electron/snipNative.ts`、`src/components/QuickNotePopup.tsx`

```ts
// 1. Win11 (Build >= 22621) BrowserWindow 构造铁律
const win = new BrowserWindow({
  frame: false,
  transparent: false,          // 关键：原生材质必须 false
  thickFrame: true,            // 保留系统阴影与缩放边框
  hasShadow: true,
  backgroundColor: '#00000000',// 关键：显式全透明底，否则不透明默认底会盖死亚克力
  backgroundMaterial: 'acrylic',
});
```

- **渲染层圆角**：Windows 上容器设 **`rounded-none`**，绝不叠内层 20px 圆角（否则与 DWM 8px 圆角错位出双层边）；macOS 可配 `rounded-[12px]`。
- **玻璃态 vs 实色态双通道（防 `WS_EX_LAYERED` 杀模糊）**：
  - **玻璃态（`mode !== 'solid'`）**：**绝对禁止调用 `win.setOpacity(...)`（哪怕传 `1`！）**——Electron 在 Windows 上调 `setOpacity` 会给 HWND 挂 `WS_EX_LAYERED | LWA_ALPHA`，直接杀掉 DWM 模糊变成「纯透明无模糊」。滑块仅控制渲染层纱层 alpha（`0%–85%` 直通，**禁止 `Math.max(0.22, ...)` 等隐藏保底值**）。
  - **实色态（`mode === 'solid'`）**：仅当不透明度 `< 1` 时调 `win.setOpacity(val)`；从实色切回玻璃态时，先 `win.setOpacity(1)` 再调用 Win32 `ClearLayered(hwnd)`（`SetWindowLong(h, GWL_EXSTYLE, ex & ~WS_EX_LAYERED)` + `SetWindowPos(..., SWP_FRAMECHANGED)`）。
- **Win11 失焦处理（防黑屏）**：
  - **严禁**在 Win11 失焦 `blur` 时切换调 `SetWindowCompositionAttribute`（会重置 `DWMWA_SYSTEMBACKDROP_TYPE` 为 `AUTO`，helper 异常即纯黑屏）。
  - 统一只用 `win.setBackgroundMaterial('acrylic')` + `DWMWA_COLOR_NONE (0xfffffffe)` 去深色 1px 硬边；失焦时可轻发 `PostMessage(hwnd, WM_NCACTIVATE, 1, 0)` 尝试保活而不抢其他软件焦点。
- **玻璃本体内高光与暗色隔离**：
  ```css
  /* 纱层：rgba(255,255,255, veil) 或染色 rgb + veil，0%–85% 真实直通 */
  box-shadow:
    inset 0 1px 0 rgba(255,255,255,0.72),   /* 顶部镜面高光 */
    inset 0 -1px 0 rgba(255,255,255,0.42),  /* 底部回光 */
    inset 0 0 0 1px rgba(15,23,42,0.06);    /* 极细发丝内边 */
  ```
  - 便签窗始终锁定 `DWMWA_USE_IMMERSIVE_DARK_MODE = 0`（主窗切换主题后 80ms 再锁一次），渲染层不挂 `.dark`，确保不受主程序暗色模式污染。

### 配方 B：自定义大圆角 + 液态玻璃克制色散（智能调板 `Ctrl+Space`）
参考源码：`electron/main.ts`（`createSpotlightWindow` / `captureBackdrop`）、`src/components/SpotlightPopup.tsx`

1. **主进程「先隐身、再截屏、再显形」链路**：
   - 若窗已可见先 `hide()` 并等 `60ms`（防把自己拍进底图产生重影）；
   - 通过 `screen.dipToScreenRect(win, rect)`（**必传 `win`，禁传 `null`**，并保留 `scaleFactor` 兜底）按最大展开区域（如 `capH = Math.min(470, workAreaBottom - y)`）用 Win32 `BitBlt`（~10ms，失败退 `desktopCapturer`）截屏，缩半宽 JPEG 85 转 DataURL；
   - `show()` + 推送 `spotlight:backdrop`，同时渲染层挂载后主动 `getSpotlightBackdrop()` 拉一次防 `React.lazy` 丢首帧事件。
2. **渲染层「窗口即卡片」+ 液态玻璃三层配方**：
   - **底图层**：`backgroundSize: "${innerWidth}px 470px"` + `filter: 'blur(18px) saturate(1.35) brightness(1.02)'` + `transform: 'scale(1.03)'`（防高斯模糊边缘露白边）；
   - **斜向通透纱层**：`linear-gradient(155deg, top略浓, mid通透 50%, bottom回亮)`；
   - **卡片外框**：`background: 'transparent'` + 浅色发丝边（`rgba(255,255,255,0.55)`）+ **仅留内高光，严禁加外阴影**（卡片铺满窗口时外阴影会被窗口边缘裁成一圈暗黑边！）；
   - **克制色散层**：斜向极淡彩带（冰蓝 ≤ 5%、紫 ≤ 4%、暖金 ≤ 5%，中段完全透明）+ 2–3px 青/琥珀内描边光晕；**只做边缘光学暗示，绝不把整条染成彩虹渐变**。
     > 注：`SpotlightPopup.tsx` 中已预定义 `#suiji-liquid-dispersion` SVG RGB 通道偏移滤镜但未直接挂载（因全卡实时 SVG 滤镜 GPU 合成开销大，低端机慎用）。
   - **窗口高度反向同步**：`ResizeObserver` 监听卡片 `offsetHeight`（**勿用 `getBoundingClientRect()`**，避免入场 `scale(0.92)` 动画报小高度）→ IPC `spotlight:set-height` → `setBounds` 钳制在 `96–470px`，彻底杜绝下方空玻璃。

### 配方 C：独立透明窗内的子浮层防透穿（速记窗「外观设置」弹窗）
- 在透明/亚克力主容器内，子弹窗单靠半透明背景会让底层文字透穿干扰阅读，而 CSS `backdrop-filter` 又采不到桌面。
- **标准解法**：打开子浮层前先截当前窗口区域作对齐底图（`background-position` 精准对齐）+ `blur(18px) saturate(1.25)` + 约 `55%` 柔和纱层（亮 `rgba(255,255,255,0.55)` / 暗 `rgba(24,26,34,0.56)`），同时叠加 `backdrop-filter: blur(28px) saturate(170%)` 模糊窗内元素。

### 配方 D：ClearType 绝对锐利「假玻璃」（便利贴卡片）与网页玻璃避坑
- **便利贴苹果玻璃卡**（`src/components/StickyNotesView.tsx`）：
  ```css
  background: linear-gradient(160deg, #ffffff 0%, #f5f7fb 100%); /* 100% 不透明，保 ClearType */
  border: 1px solid rgba(203, 213, 225, 0.78);
  border-radius: 16px;
  box-shadow:
    0 10px 28px rgba(15, 23, 42, 0.12),
    0 1px 3px rgba(15, 23, 42, 0.06),
    inset 0 1px 0 rgba(255, 255, 255, 0.95),
    inset 0 0 0 1px rgba(15, 23, 42, 0.05);
  ```
- **网页/组件级毛玻璃避坑（官网顶栏、Tab、密码玻璃块）**：
  - 毛玻璃 Tab 在 `.glass-pill` 与激活实色底之间切换时，**严禁 `transition-all`**（会产生双蓝残影与难看焦点框），统一改 `transition-colors duration-150 focus:outline-none`；
  - 切换内容区时**严禁给文字容器叠 `filter: blur(...)` 过渡**，否则快速点击文字全程发糊；
  - 移除未接通底层的假「模糊强度」滑块与粗糙 `feTurbulence` SVG 噪点层。

---

## 4. 毛玻璃 12 条高频故障速查表

| # | 故障现象 | 真实根因 | 标准修法 |
| :-: | :--- | :--- | :--- |
| 1 | 玻璃窗突然变**纯黑** | Win11 失焦切 WCA 重置了 `DWMSBT` 为 `AUTO` 且 helper 未生效 | Win11 禁切 WCA，全程统一 DWM Acrylic + 轻发 `WM_NCACTIVATE` |
| 2 | 玻璃变**纯白/死灰塑料板**无模糊 | 磨砂档误用 `'tabbed'`（Mica Alt）或叠加了多层不透明白底 | 统一用 `'acrylic'`，渲染层只保留一层真实纱层 |
| 3 | 透明度滑块拖到 0 还有厚白纱 | 代码藏了 `Math.max(0.22 / 0.12 / 0.14, alpha)` 隐形保底 | 删掉隐藏保底，滑块 `0%–85%` 真实直通纱层 alpha |
| 4 | 窗口变**全透明但毫无模糊**（桌面图标清晰锐利） | 玻璃态下调了 `win.setOpacity()`（含传 `1`）挂上 `WS_EX_LAYERED` | 玻璃态严禁 `setOpacity`；实色切回玻璃前必调 Win32 `ClearLayered` |
| 5 | 卡片/调板四周出现一圈**黑边/暗框** | 卡片铺满透明窗却保留了外阴影 `box-shadow`，被窗口边缘截断 | 去掉外阴影，改用浅色发丝边 + `inset` 内高光 |
| 6 | 圆角处露出**双层错位硬边** | DWM ~8px 系统圆角内又叠了 CSS `rounded-[20px]` | Win 原生材质窗容器设 `rounded-none`；要大圆角整窗改截屏方案 |
| 7 | 失焦后整窗发灰发暗 | `DWMWA_USE_IMMERSIVE_DARK_MODE` 随系统变暗或 DWM 失焦降档 | 便签窗进程侧锁浅色 `=0`（切主题后 80ms 重锁）；要永久恒定模糊走截屏方案 |
| 8 | 调板背后背景完全清晰未模糊 | `dipToScreenRect(null)` 抛错被静默吞掉导致 `backdropUrl` 为空 | 必传 `win` 句柄 + `scaleFactor` 兜底 + 渲染层挂载主动拉取缓存 |
| 9 | 截屏底图里出现**窗体重影** | 截屏前窗口尚未隐藏或延迟不足 | 先 `hide()` 等 `60ms` 再 `BitBlt` 截屏 |
| 10 | 设置弹层底层文字**透穿**干扰阅读 | 浮层仅设半透明背景未加模糊层 | 加对齐截屏底图 + `blur(18px)` + 55% 柔雾纱层 |
| 11 | 色散看起来脏或像土味彩虹 | 色散层覆盖全卡且饱和度/透明度过高 | 限制在边缘 2–4px 内发光，彩带透明度 `≤ 5%` 且中段透明 |
| 12 | 玻璃卡/网页 Tab 切换字糊或双蓝残影 | 文本卡用 `rgba(<1)` 杀 ClearType；Tab 用 `transition-all` 或内容叠 `filter: blur` | 文本卡用不透明微渐变；Tab 用 `transition-colors`；内容切态只用 `y + opacity` |
