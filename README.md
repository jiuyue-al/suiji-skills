# Suiji Skills · 随记开源 AI Agent 技能集

[![License: MIT](https://img.shields.io/badge/License-MIT-5e6ad2.svg)](./LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent_Skills-2_Skills-3b82f6.svg)](#技能清单)

沉淀自本地优先五端知识工作台 **「随记 / SuiJi」**（Windows / macOS / Linux / Android / iOS / PWA）真实高频迭代与排障经验的开源 AI Agent Skills，兼容 **Antigravity / Claude Code / Codex / Cursor** 等主流 Agent Skills 规范。

---

## 技能清单

| Skill 名称 | 定位与适用场景 | 核心内容 |
| :--- | :--- | :--- |
| **[`desktop-app-dev-workflow`](./skills/desktop-app-dev-workflow/SKILL.md)** | 通用桌面端与多端应用开发工作流（Electron + React + TypeScript + Capacitor） | 「去 AI 味」UI 铁律、点击热区与安全三角、**6 种拖拽交互模式及提示词**、Win11/macOS 双系统真毛玻璃与截屏大圆角方案、ClearType 防糊三定律、Dev/Build 分流、五端 GitHub Actions CI 排障手册（[references/electron-windows-pitfalls.md](./skills/desktop-app-dev-workflow/references/electron-windows-pitfalls.md)） |
| **[`suiji-app-dev`](./skills/suiji-app-dev/SKILL.md)** | 「随记 (SuiJi)」专属开发与视觉设计技能（渐进披露三手册架构） | 16 条高频基础防遗忘铁律 + 10 项出厂自检，配套三份深度参考手册：<br>• [视觉设计与交互规范](./skills/suiji-app-dev/references/visual-design-spec.md)（含 6 种拖拽提示词）<br>• [毛玻璃实现全解与 12 条排障速查](./skills/suiji-app-dev/references/glassmorphism-guide.md)<br>• [全周期工程排障与核心架构速查](./skills/suiji-app-dev/references/suiji-pitfalls-ledger.md) |

---

## 核心亮点

### 1. 毛玻璃效果完整工程方法论（4 条路线 + 12 条排障速查）
- **三层叠加本质**：底层真实背景模糊 + 中层可真调纱层/发丝边/镜面高光 + 顶层 ClearType 保锐层。
- **四路线选型树**：
  - Win11 原生 DWM `acrylic`（含 `WS_EX_LAYERED` 杀模糊、`tabbed` 死灰板、失焦切 WCA 黑屏三大根因与 Win32 `ClearLayered` 解法）& macOS `vibrancy`；
  - 独立透明窗自定义大圆角 + 液态玻璃克制色散（`hide + 60ms` 截屏底图 + `offsetHeight` 反同步窗高 + 去外阴影改发丝边）；
  - 页内 CSS `backdrop-filter`（Tab 禁 `transition-all` 消双蓝残影、切正文禁 `filter: blur`）；
  - 长文卡片 ClearType 绝对锐利「假玻璃」（100% 不透明微渐变 + CSS `zoom`）。

### 2. 6 种标准拖拽交互模式及提示词
可直接用对应英文提示词组合指令，驱动 AI 产出完整、丝滑、防误触的拖拽体验：
1. **`Drag Handle`**（拖拽手柄）— 专属抓手热区，与正文选字隔离
2. **`Drag Preview`**（拖拽预览）— Portal 像素跟手副本 / 圆角自定义 `setDragImage`
3. **`Drop Indicator`**（放置指示器）— 高对比主题色落点插入线与层级指示
4. **`Drag Placeholder`**（拖拽占位符）— 常驻可折叠平滑占位槽（`240ms cubic-bezier`）杜绝列表瞬跳
5. **`Drop Zone`**（放置区域）— 半透明清透主题色高亮 + 专属 MIME 校验
6. **`Autoscroll`**（自动滚动）— 靠边 `requestAnimationFrame` 平滑变速滚动

### 3. 去 AI 味与高频基础防遗忘红线
- 弹窗 / 选色器 / 菜单点击外部空白与 `Esc` 必关；
- 桌面端与移动端严格边界（移动端手势返回栈、单手选色抽屉、列表点进式设置）；
- 双向对称丝滑折叠动画（CSS Grid `0fr → 1fr`）、侧栏浮层覆盖防挤压、滚动容器禁 `hover:scale` 防抖动；
- 安全护栏：全局 `ConfirmDialog`、分层重置不误删 API Key、全局 `Ctrl+Z` 撤回栈与 `debounce + maxWait` 防饿死落盘。

---

## 快速安装

### 方式一：使用 `skills` CLI 一键安装
```bash
# 安装全部技能
npx skills add jiuyue-al/suiji-skills

# 或按需安装单个技能
npx skills add jiuyue-al/suiji-skills --skill desktop-app-dev-workflow
npx skills add jiuyue-al/suiji-skills --skill suiji-app-dev
```

### 方式二：手动复制到项目目录
将本仓库 `skills/` 下的对应文件夹复制到你的项目 `.agents/skills/`（或 `~/.gemini/config/skills/`）目录中即可被自动发现：

```text
your-project/
└── .agents/
    └── skills/
        ├── desktop-app-dev-workflow/
        └── suiji-app-dev/
```

---

## 相关开源仓库

- **随记公开主页与五端发布**：[jiuyue-al/suiji](https://github.com/jiuyue-al/suiji)
- **随记开源核心组件（`@suiji/core`）**：[jiuyue-al/suiji-core](https://github.com/jiuyue-al/suiji-core)
- **随记产品宣传动画 Remotion 工程**：[jiuyue-al/suiji-promo-remotion](https://github.com/jiuyue-al/suiji-promo-remotion)

---

## License

本项目采用 [MIT License](./LICENSE) 开源，欢迎学习、复用与改进。
