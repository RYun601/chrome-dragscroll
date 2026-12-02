# 滚动截图 · 拖拽即滚 — 设计文档

> 日期：2026-08-11 ｜ 状态：v0.1 设计定稿（用户不在场，由助手自主决策，待用户复核）

## 背景与调研结论

- 用户想做一个 Chrome 截图插件，支持两种「拖动」：
  1. 当前屏内拖动框选（调整宽高）——主流插件都支持
  2. **继续向下/向边缘拖动 → 页面滚动 → 框选区域跨越视口**——用户以为没有插件支持
- 经核实，**该功能已有插件实现**（用户判断有误）：
  - Chrome：「Full Page Screenshot - Scroll, Area & Full Capture」（开源，`axagon79/full-page-screenshot`），明确支持 *"drag past the edge of the screen and the page follows you"*
  - Edge：「滚动截屏 / ScrollSnap」也支持 *"supports scrolling during selection"*
- **但是**：用户实测发现现有插件在「固定布局 + 内部滚动容器」页面会失效，例如 `http://projm.gooddr.loc/project-requirement/list` 无法向下滚动。

## 失效根因

此类后台列表页是「固定外壳 + 内部滚动」布局：侧边栏/顶栏固定，真正滚动的是主内容区一个 `<div style="overflow:auto">`，**`window` 本身不滚动**。现有插件默认对 `window` 调用滚动，自然无效；其对「滚动容器智能检测」的兜底也不够健壮。

## 本插件差异化定位

**「容器感知」的拖拽式滚动截图**：

- 按下瞬间，通过 `document.elementsFromPoint` 找到光标下真正的可滚动元素（任意嵌套 div，纵向/横向均可），对其执行滚动；
- 找不到局部滚动容器时回退到 `window` 滚动；
- 拖动中滚动鼠标滚轮 → 手动滚动（上下左右），选区在文档坐标系中持续增长；
- 释放后按「滚动 + 截屏 + 拼接」的方式生成跨屏长图。

### 滚动容器识别（findScroller）

真实后台页（如 `projm.gooddr.loc` 的 Color Admin 模板）常用 **PerfectScrollbar** 等自定义滚动条库：滚动容器被设为 `overflow:hidden`，由 JS 接管滚动。因此识别逻辑需要：

1. **兼容 `overflow:hidden` 容器**：只要 `scrollHeight/scrollWidth` 有实际溢出、`scrollTop/scrollLeft` 可编程设置，就视为可滚动（自动滚动本就通过 JS 设置 scrollTop/Left，与原生滚动条无关）；
2. **纵向优先**：向上遍历时，只「横向溢出」的容器（如宽表格 `table-responsive`，`maxY=0`）不阻断查找，继续向上找「纵向可滚动」的祖先，否则会误选导致向下拖不动；
3. **横向兜底**：若没有纵向容器，仍回退到最近的仅横向容器，保证纯横向截图可用。
4. 以上都找不到才回退 `window` 滚动。

## 技术方案（Manifest V3）

- 权限最小化：`activeTab`、`scripting`、`storage`、`downloads`、`clipboardWrite`，无 `<all_urls>`。
- 点击工具栏图标 / `Alt+Shift+S` → 注入 `content.js` 并发送 `START` 消息。
- 内容脚本用 **Shadow DOM** 承载覆盖层，避免被页面样式污染。
- 覆盖层视觉（2026-08-11 优化）：柔和暗色遮罩（`.ss-layer` `rgba(15,23,42,.12)` + 选区外 `rgba(15,23,42,.30)`）；选区框为圆角蓝框 + 四角手柄 + 微光晕；悬浮信息卡为玻璃拟态（白底半透明 + `backdrop-filter: blur`），突出显示尺寸 + 提示；另有跟随选区右下角的尺寸浮标（超出视口自动夹紧）。
- 滚动容器抽象：`window` 与元素两种 scroller 统一接口（`scrollLeft/Top`、`maxX/Y`、`viewBox`）。
- 选区坐标模型：文档坐标 = 视口坐标 + 容器滚动偏移；滚轮滚动后换算选区终点，选区随内容增长。
- 拼合：按容器 client 尺寸分块滚动并 `chrome.tabs.captureVisibleTab`，按设备像素比裁剪后画到目标 canvas。
- 固定/悬浮元素：**首块瓦片保留**与容器视框重叠的 `fixed/sticky` 元素（侧栏/顶栏至少出现一次），从第二块瓦片起临时 `visibility:hidden`，完成后恢复；单块瓦片不隐藏。这样既避免长图里重复出现页头/侧栏，也不会让整窗口截图丢失导航。
- **产出**：保存 PNG（`chrome.downloads`）+ 复制剪贴板（`navigator.clipboard` + `ClipboardItem`），**默认手动**：截图完成后在结果面板点按钮才保存/复制，不自动弹窗；「复制」仅在安全上下文（HTTPS/localhost）时显示。

### 截图捕获阶段的坑（2026-08-11 修复）

真实页面上捕获时发现三连问题，均源于「**截图期间覆盖层未隐藏**」：

1. **整体偏色**：覆盖层 `.ss-layer` 的暗色蒙层 `rgba(15,23,42,.14)` 进入每块瓦片，整图被压暗偏蓝；
2. **行间亮度不一致**：选区框 `.ss-selection` 的 `box-shadow: 0 0 0 9999px rgba(15,23,42,.35)` 固定在某视口位置，随内容滚动，不同瓦片里行被不同程度压暗，出现亮度分界（表现为「某行之后样式不一致」）；
3. **大片黑色/缺行**：9999px 巨型投影在某些环境下导致 `captureVisibleTab` 返回黑帧/失败，瓦片被跳过，canvas 未绘制区域保存后呈黑色。

修复：

- **捕获期间隐藏覆盖层**（`els.layer.style.background='transparent'` + `els.sel.style.display='none'`），完成后恢复；
- **捕获失败自动重试**（`requestCapture` 重试 3 次），仍失败则抛出明确错误而非静默保存残缺图；
- **`settle()` 加超时兜底**（`settleDelay*6`），避免标签页后台/不可见时 rAF 被节流导致截图卡死。

### 隐藏固定/悬浮元素误伤表格固定列（2026-08-11 追加修复）

`hideFixedElements` 原逻辑会隐藏所有与容器视框重叠的 `position: fixed/sticky` 元素。
但在「宽表格 + 固定操作列」的后台页（如 projm 页 `.col-actions` 是 `position: sticky`）会**误删表格列**：

- `hideFixedElements` 在拖拽结束时的滚动位置（已滚到底部）执行，此时第 8 行起的操作列单元格恰好与视框重叠 → 被 `visibility:hidden`；
- 该隐藏状态贯穿整个捕获 → 截图里**第 8 行起的「操作」列变空白**，而前 7 行（视框上方）正常 → 表现为「前 7 行对、第 8 行开始样式与页面不一致」。

修复：`hideFixedElements` 只隐藏相对「被捕获的滚动容器」粘住的 sticky 元素
（会随滚动在该容器内重复出现）；若 sticky 元素粘在更内层的容器
（如宽表格的固定列，`nearestScrollContainer(el) !== sc.el`），则属于内容、随内容滚动，不隐藏。
`position: fixed`（相对视口，如页头/侧边栏）仍照常隐藏。

### DataTables FixedColumns 左固定列拖拽失效（2026-08-11 追加修复）

DataTables 插件（`FixedColumns`）会在表格左侧生成**主表的克隆列**（`DTFC_LeftBodyLiner` 等），
用于固定左侧列。该克隆列是独立的滚动容器，且几乎不可滚（横向 maxX≈1）：

- 此前在左固定列区域按下拖拽 → `findScroller` 命中 `DTFC_LeftBodyLiner` 克隆 → 滚动的只是克隆本身，
  **主表完全不动**（上下左右四向均失效），表现为「拖到最右/最下后表格滚动条没滚动」。
- 修复：新增 `normalizeScroller(el)`。若命中元素类名以 `DTFC_Left` 开头、或其祖先含 `.DTFC_LeftWrapper`，
  则沿 `DTFC_LeftWrapper → parentElement` 找到真正的 `.dataTables_scrollBody` 主表并返回；
  找不到或相同则原样返回。`findScroller` 的两条返回路径（纵向优先 / 横向兜底）均套用该归一化。

验证（`admin.drs.cn` DataTables + FixedColumns 页，双向 4 项拖拽矩阵）：

| 拖拽起点 | 方向 | 修复前 | 修复后 |
| --- | --- | --- | --- |
| 左固定列 | 拖下 | ❌ 主表 scrollTop 恒 0 | ✓ 0→1201（识别到 `DIV.dataTables_scrollBody`） |
| 左固定列 | 拖右 | ❌ 克隆 maxX≈1 无效果 | ✓ scrollLeft 0→1216 |
| 主体 | 拖下 | ✓ | ✓ 0→1202（无回归） |
| 主体 | 拖右 | ✓ | ✓ 0→1199（无回归） |

**捕获对齐（Fix ② 评估为不需要）**：DTFC 左列克隆跟随主表滚动的同步延迟实测仅 5–19ms
（1~2 个 rAF 帧内），远小于 `settle()` 的 130ms 稳定等待 → 开始捕获时左列必然已对齐，
拼接长图中左固定列不会错位，无需在捕获期间隐藏克隆或额外等待。

### 拖拽方向锁定：只做单轴长图，不做 2D 矩形（2026-08-11）

**问题**：横纵都可滚的页面（如 admin 的 `.dataTables_scrollBody`，clientW=1330×clientH=379，
内容 maxX=6469×maxY=2895），对角线拖拽会同时触发横+纵自动滚动 → 选区变成 2D 矩形 →
瓦片数 = `ceil(2895/379)≈8 行 × ceil(6469/1330)≈5 列 ≈ 40 块`。40 次连续快速
`chrome.tabs.captureVisibleTab` 在带 sticky 固定列/DataTables 的重页上会偶发返回 lastError，
当前 `requestCapture` 只重试 3 次（150/300/450ms），单块连续失败即中止整图，弹「有区域未能捕获」。

**决策**：**不支持「横+纵」双向长图**——一次拖拽只锁一个方向（纵向或横向），
产物永远是 1 维长条，便于查看与处理；同时也把瓦片数降到单列/单行（≤ 每屏一块），
从根上消除 2D 网格瓦片过多导致的截屏失败。

**实现（content.js）**：
- 新增 `state.axis`（'v' / 'h' / null）。**不在按下时按手势抢锁**，而是**首次触发边缘自动滚动时**锁定：
  - 只有纵向自动滚动 → `axis='v'`；只有横向 → `axis='h'`；两者同时（拖到角落）→ 按速度较大者，默认纵向。
  - 这样「先横向拖动设定宽度、再往下滚」的纵向自定义宽度用法不受影响（屏内横向移动不触发自动滚动）。
- 锁定后**只滚单轴**（`tick`/`updateAutoScroll` 把另一轴速度置 0），但不改写非滚动方向的选区坐标，保留用户手动拖出的宽高。
- 提示条显示「纵向长图 / 横向长图 · …」，锁定瞬间即出现。
- `__scrollshotDebug` 增加 `axis`/`hint` 字段便于测试。

**验证（admin 页，真实容器）**：

| 拖拽手势 | 锁定轴 | 自动滚动 | 选区 | 结果 |
| --- | --- | --- | --- | --- |
| 对角线→右下 | `v` | 仅纵向（bodySL 恒 0） | 单列 | ✓ 纵向长图 |
| 纯横向拖右 | `h` | 仅横向（bodyST 恒 0） | 单行 | ✓ 横向长图 |
| 纯纵向拖下 | `v` | 仅纵向 | 单列 | ✓ 纵向长图 |

> 当前保留「先设宽度再向下滚」的自定义选区行为；方向锁定只影响自动滚动轴。

完整捕获链路 `drag-end → capture-start → capture-done`，无错误。

### 保留手动选区宽高（2026-08-31 修复）

**问题**：纵向自动滚动触发方向锁定后，选区被强制扩展为滚动容器的全部内容宽度，覆盖了用户手动拖出的宽度。

**决策**：选区宽高始终由用户手动拖拽决定。方向锁定只让自动滚动沿单轴进行，避免生成 2D 网格；选区不再自动变为全宽或全高。

**实现（content.js）**：
- `finishDrag` 和 `updateSelection` 保留手动计算的 `x/y/w/h`。
- `tooSmall` 始终要求用户拖出有效的宽高，避免“只向下拖”产生零宽截图。
- 提示条改为「纵向长图」/「横向长图」，不再宣称全宽/全高。

**验证**：先横向拖出 100px，再拖到下边缘触发纵向滚动，`drag-end.rect.w` 仍为 100px；反向操作同理，手动高度不会被横向滚动改写。

### 捕获可靠性加固（2026-08-11，真实扩展仍报「有区域未能捕获」）

即使做了单轴锁定，真实 Chrome 里 admin 页（8 块单列瓦片）仍会偶发报「截图过程中有区域未能捕获」，
即某块瓦片的 `chrome.tabs.captureVisibleTab` 连续失败。加固措施：

1. **捕获期间隐藏信息卡 `.ss-badge`**（`display:none`）：
   - 它带 `backdrop-filter: blur`，某些 Chrome 版本对含 backdrop-filter 的固定元素 `captureVisibleTab`
     会返回空/报错；
   - 且卡片会污染每块瓦片（拼合长图左上角会重复出现提示卡）。改为捕获时隐藏。
2. **瓦片失败不中止整图**：`captureRegion` 改为「瓦片列表 + 第 1 遍 + 失败瓦片第 2 遍」——
   失败瓦片先滚走再滚回（强制合成器重新出帧）后重试；第 2 遍仍失败才抛错，并附带真实浏览器错误。
3. **`requestCapture` 指数退避重试**（150/250/400/650/1000ms，5 次），并记录 `state.lastCaptureError`；
   若错误是「窗口未聚焦」（`captureVisibleTab` 要求活动窗口在前台）则重试无用，立即抛明确中文提示。
4. **background 打印真实 lastError**：`console.error('[scrollshot] captureVisibleTab 失败：…')`，
   便于在 Service Worker 控制台定位根因。

## 实测验证结果（2026-08-11，集成浏览器）

通过 `test/*.html`（`__CAPTURE_TEST__` 模式直接跑 `content.js`，跳过真实截屏）验证：

| 验证项 | 结果 |
| --- | --- |
| 嵌套滚动容器识别 | ✓ `#scroller` 被识别为滚动容器 |
| 纵向边缘自动滚动 | ✓ 拖到容器底边，`scrollTop` 持续增长 |
| 横向边缘自动滚动 | ✓ 拖到容器右边，`scrollLeft` 增长到 985 |
| 选区跨屏增长 | ✓ 文档坐标选区长到 1867×1624 |
| 窗口滚动回退 | ✓ `container:"window"`，`window.scrollY` 增长 |
| 复刻页（固定布局+内部滚动） | ✓ `demo-page.html`（overflow:auto）容器滚动 1107px，`window.scrollY` 始终为 0 |
| **PerfectScrollbar 场景**（修复回归） | ✓ `perfect-scrollbar.html`：光标在宽表格上按下，识别到 `overflow:hidden` 的 `#app-content`（而非横向容器），拖到底边 `scrollTop` 0→296 持续增长，`window.scrollY` 恒为 0 |
| 横向容器兜底 | ✓ 无纵向祖先时仍识别仅横向容器（保留横向截图能力） |
| **捕获时隐藏覆盖层**（修复回归） | ✓ 捕获中 `layer.background=transparent`、选区框隐藏，完成后恢复，消除偏色与行间亮度分界 |
| **捕获完成链路**（修复回归） | ✓ `drag-end → capture-start → capture-done`，结果面板正常；`settle` 超时兜底使不可见标签页也能完成 |
| **表格固定列不被误隐藏**（修复回归） | ✓ 真实捕获全宽选区：第 8 行起「操作」列暗像素比例与 1-7 行一致（~0.05-0.09），不再空白 |
| 拼合尺寸 | ✓ 输出 = 选区 × DPR（如 200×1880 → 250×2350） |
| **DataTables FixedColumns 左固定列**（修复回归） | ✓ 左固定列区域按下：主表纵向/横向均正常滚动；主体拖拽无回归 |
| **拖拽方向锁定**（单轴长图） | ✓ 对角线拖拽不再 2D：锁定纵向/横向单轴 |
| **纵向自定义宽度** | ✓ 先横向拖出 100px 再向下滚，`drag-end.rect.w` 仍为 100px |
| **捕获可靠性重构**（回归） | ✓ `capture-done` 正常、结果面板显示；瓦片失败走第 2 遍重试路径，捕获期间信息卡隐藏 |
| Esc 取消 | ✓ 框选中和结果面板均可用 |

> 真实 `chrome.tabs.captureVisibleTab` 截屏与拼图需装扩展后在真实页面验证（见 README 安装与使用）。

## 已知限制（v1 明确不做）

- 虚拟滚动/懒加载列表：滚到哪才渲染到哪，跨屏拼接可能出现空白（可调大「滚动稳定等待」缓解，但无法根治）。
- 页面内容在 Shadow DOM 内部（如某些 Web Component 应用）：`elementsFromPoint` 无法穿透，可能识别不到内部滚动容器。
- 超大长图（单边 > 32000px 或选区 > 64,000,000 像素）：canvas 内存限制，会给出提示。
- 无限滚动（永远滚不到底）：由用户手动控制滚多少（这正是「拖拽式」相比「自动滚到底」的优势）。
- iframe 内滚动、跨域：v1 不处理。

## 体验目标

- 点图标即进入框选，拖动中滚轮滚动，松手出图。
- 结果面板：缩略图 + 尺寸 + 保存/复制/关闭。
- Esc 随时取消。

## 2026-09-03 Task 5 补录：文档、测试页与最终验收

### 问题根因

- README 中的权限、兼容性、输出预算和取消/保存状态描述已经落后于实现，仍保留旧的 2.5 亿像素说法。
- `test/capture-engine.html` 只有基础读数，不足以在浏览器里判断最近事件和 `capture-start → capture-done` 的顺序。
- `test/capture-cancel-regression.html` 的固定等待过短，会在 `settleDelay` 和 rAF 节流存在时误判为失败。

### 设计约束

- Offscreen API 只做本地 Blob URL 的创建/释放；Service Worker 不调用 `URL.createObjectURL()`。
- 兼容 Chrome 109+，不依赖 Chrome 148 才有的 structured clone 消息序列化，仍保持 JSON 消息链路。
- 下载链路使用 JSON-safe base64 分块：内容脚本把 PNG Blob 切块，经 `runtime.Port` 发给 Service Worker，再转交 offscreen 文档重组 Blob 并生成临时 object URL。
- 截图队列是全局共享的 550ms 节流队列，调用 `tabs.get()` 先确认活动标签仍然有效，再执行 `captureVisibleTab`。
- 取消链路必须覆盖显式取消、标签切换和活动窗口失焦：`Esc` / `pagehide` 走即时清理；标签切换则在下一次 `captureVisibleTab` 边界检查原截图标签是否仍为活动标签，若已切换就取消当前会话，避免错图。
- 保存状态要区分内部阶段与可见文案：内部链路是准备、传输、浏览器正在保存、已保存和失败；结果面板只展示“正在准备保存… / 浏览器正在保存… / 已保存 ✓ / 保存失败…”，不单独显示传输阶段。
- 输出预算与设置归一化要在内容脚本和设置页两端各自做一次，避免同步存储带来的越界值传播。

### 验收记录

- 已执行：`node --test test/reliability-contract.test.js`，已通过。
- 已执行：`capture-budget-regression.html`，PASS，16000×16000 CSS @ DPR≈2 时被预算规则拒绝。
- 已执行：`selection-width-regression.html`，PASS，纵向滚动后选区宽度保持 100px，输出约 113×343。
- 已执行：`selection-height-regression.html`，PASS，横向滚动后选区高度保持 100px，输出约 343×113。
- 已执行：`capture-cancel-regression.html`，PASS，显式停止与 `pagehide` 两条取消入口都恢复了原始滚动位置，且没有迟到结果。
- 已执行：`capture-engine.html`，PASS，测试模式提示可见，事件顺序读数显示 `capture-start → capture-done`。
- 已执行：`demo-page.html`，PASS，`#scroller` 识别正常并持续边缘滚动。
- 已执行：`perfect-scrollbar.html`，PASS，`#app-content` 识别正常并持续边缘滚动。
- 已执行：`window-scroll.html`，PASS，回退到了 `window` 滚动。
- 已执行：`options.html`，语义标签与主区域结构正确，`HTTP/file` 环境下剪贴板 API 不可用属于预期；浏览器可访问性快照为 `100`。
- 待验收：Chrome 真实扩展加载后的 `captureVisibleTab` 真实截屏、分块下载、真实 PNG 保存、标签切换取消、`Esc` 恢复原始滚动位置，以及下载状态在结果面板中的最终显示。

## 2026-09-22 保存与复制链路修复（HTTP 后台页实测）

### 问题现象

- 在 `http://adm.idr.loc/home/index` 等页面上：截图完成后结果面板**没有「复制」按钮**；点「保存 PNG」提示**保存失败**（无具体原因）。

### 根因（两条互不相关）

1. **保存失败：MV3 Service Worker 没有 `URL.createObjectURL`。**
   旧 `background.js` 的 `DOWNLOAD` 分支执行 `URL.createObjectURL(msg.blob)`，在 Service Worker 上下文里必然抛
   `TypeError: URL.createObjectURL is not a function`（已实测确认，`URL.revokeObjectURL` 同样不存在）。
   监听器抛错后内容脚本只收到空响应，`savePng` 于是显示不带原因的「保存失败」。**该失败与页面无关，所有页面保存都会失败**，
   只是用户在 HTTP 页面上同时遇到「没有复制按钮」，把两个问题一起报了出来。
   现行实现已改为「base64 分块经 Port 传给 Service Worker → Offscreen Document（扩展页，有 `URL.createObjectURL`）
   重组 Blob 并持有 objectURL → `chrome.downloads.download`」，本次实测确认保存链路在安全/非安全源均正常。
2. **没有复制按钮：普通 HTTP 页面不是安全上下文。**
   `navigator.clipboard` 与 `ClipboardItem` 在非安全上下文里整个 API 都不存在（实测 `window.isSecureContext === false`），
   旧逻辑据此直接隐藏按钮。

### 复制兜底方案选型（Chrome 153 实测，共 10 组对照）

| 方案 | 实测结果 | 结论 |
| --- | --- | --- |
| `document.execCommand('copy')` + 选中临时 `<img>` | 只写入 `text/html`，**不写入 `image/png`**；测试了可见/opacity/屏外/visibility、blob URL 与 data URL、isolated world 与主 world、offscreen 文档共 10 种组合，全部只有 HTML | 放弃 |
| Offscreen Document 内 `navigator.clipboard.write` | 报 `Document is not focused`；offscreen 文档永远没有焦点（即使浏览器窗口已聚焦，`document.hasFocus()` 仍为 false） | 放弃 |
| Blob 直接经 `chrome.runtime.sendMessage` 传递 | 到达接收方即变成空对象（实测 `msg.blob.size === undefined`） | 必须走 base64 分块 |
| **聚焦的扩展弹窗页**（`copy.html`）代写 | 扩展页是安全上下文 + `clipboardWrite` 权限 + 窗口聚焦即可写入；实测读回剪贴板为 `image/png`，尺寸与像素和截图一致 | **采用** |

### 实现

- 新增 `copy.html` / `copy.js`：复制中介页。通过 `chrome.tabs.sendMessage` 向内容脚本**分批**索取 base64 分块
  （每批 8 × 192KB，与下载分块一致），重组为 Blob 后 `navigator.clipboard.write`，结果回传内容脚本并自动关闭（成功约 0.3s）。
- `background.js` 新增 `OPEN_COPY_WINDOW`：`chrome.windows.create({type:'popup', focused:true})` 打开上述页面，
  图片数据不经过 Service Worker。
- `content/content.js`：`copyPng` 改为「剪贴板 API 优先 → 弹窗代写兜底」；结果面板**不再按安全上下文隐藏**「复制」按钮；
  新增 `copy` 传输会话与 `COPY_CHUNKS` / `COPY_RESULT` 消息，`teardown` 时清理。
- 无新增权限（`chrome.windows.create` 无需权限；`clipboardWrite` 已有）。

### 验收记录（2026-09-22，Chrome 153 实测）

- 非安全源（`http://192.168.2.10:8899` 复刻后台页，与 `adm.idr.loc` 同为 HTTP 非安全上下文）：
  - 保存 PNG → 面板「已保存 ✓」，Offscreen Document 正常创建；
  - 复制 → 按钮存在，面板「已复制到剪贴板 ✓」，弹窗自校验剪贴板为 `image/png` 250×3126（与截图尺寸一致）。
- 安全源（`http://127.0.0.1:8899`）：保存 → 「已保存 ✓」；复制 → 直连剪贴板（无弹窗），读回 `image/png` 250×3126。
- `test/*.html` 六个测试页：结果面板三按钮齐全，测试模式复制提示「测试模式：未真正复制」，事件顺序 `capture-start → capture-done` 正常。
- `node --check background.js`、`node --check content/content.js`、`node --check copy.js` 均通过。
- 待用户复核：真实 `adm.idr.loc` 需登录（短信验证码），本机无法进入；已用同协议的本地 HTTP 页面等价复现两类问题并验证修复。

## 2026-09-23 Service Worker 保活与建连重试

### 问题现象

真实页面（`http://adm.idr.loc/home/index`）截图完成后，过一会儿再点结果面板按钮：

- 保存 PNG → `保存失败：Could not establish connection. Receiving end does not exist.`
- 复制 → `复制失败：The message port closed before a response was received.`

### 根因

两条错误都是 Chrome 扩展消息通道错误，指向 **MV3 Service Worker 不可达**：

1. Chrome 会在 Service Worker **空闲约 30 秒后回收它**。从截图完成到用户点按钮往往超过 30 秒，
   此时后台已被杀掉；
2. `chrome.runtime.connect()` / `chrome.runtime.sendMessage()` 通常能把 SW 唤醒并投递消息，
   但在 **SW 正在关闭的瞬间**存在竞态窗口，建连会直接失败并返回上述两种错误；
3. 保存链路用 `runtime.Port` 传分块数据，端口在 `DOWNLOAD_STARTED` 确认前断开；
   复制链路用 `sendMessage` 请求弹窗，消息在 SW 冷启动途中被丢弃。

> 本地验证时若用 DevTools/CDP 附加到 Service Worker，SW 永远不会被回收，问题不会复现；
> 必须脱离调试会话后静置 >30s 才能复现（已实测：静置 45s 后 SW target 消失）。

### 修复（两层防护）

1. **心跳保活**：结果面板打开期间，内容脚本每 20s 向后台发一次 `PING`。
   每条消息都会重置 SW 的空闲计时器，面板开着后台就不会被回收，从根上消除竞态；
   面板关闭（teardown）时停掉心跳。
2. **建连重试**：即便竞态仍然发生也不直接失败——
   保存在端口未确认下载创建时整体重试（最多 3 次，退避 0/300/600ms）；
   复制在遇到通道类错误（connection / Receiving end / port closed）时重试，
   业务错误不重试（避免重复弹出复制窗口）。

### 验收记录（2026-09-23，Chrome 153，非安全上下文 HTTP 页实测）

- 修复前：静置 45s 后 SW target 消失（已被回收）；
- 修复后：同样静置 45s，`SW target 仍存在: true`（心跳生效），保存显示「已保存 ✓」；
- 复制在同样条件下显示「已复制到剪贴板 ✓」，弹窗自校验剪贴板为 `image/png` 250×3125（与截图尺寸一致）；
- `test/*.html` 六个测试页回归通过（三按钮齐全、测试模式提示正确）；
- `node --test test/reliability-contract.test.js` 12/12 通过；`node --check` 三个 JS 文件通过。

## 2026-12-02 滚轮手动滚动、smooth 抖动与固定元素首屏保留

### 现象

真实后台页 `http://adm.hy.cn/home`（左侧固定侧栏 + sticky 顶栏，window 滚动）：

1. 拖拽到边缘后页面只以约 9–22px/s 前进（视频中选区高度 6 秒仅增长约 134px），同时伴随顿挫/抖动，无法快速滚到底；
2. 框选整个窗口生成的 2495×1629 长图，左侧约 300px、顶部约 80px 是空白，侧栏和顶栏消失；
3. 用户希望不依赖“拖到屏幕底部”，而是用鼠标滚轮手动控制上下滚动。

### 根因

1. **平滑滚动被逐帧重启**：该后台主题的 `app.min.css` / `app.css:213-217` 设置了
   `@media (prefers-reduced-motion: no-preference) { :root { scroll-behavior: smooth; } }`。
   `content.js` 的 `tick()` 每帧调用 `sc.setScroll()`，window 分支最终是 `window.scrollTo(x, y)`；
   smooth 下每次调用都会重启平滑动画，scrollTop 每 2–3 帧才前进几像素，远低于设置值。
2. **固定元素在第一块瓦片前就被隐藏**：`hideFixedElements()` 把所有与容器视框重叠的
   `fixed/sticky` 元素设为 `visibility:hidden`，而 `runCapture()` 在首块瓦片截图前就调用了它；
   该页 `.sidenav-menu` 是 `position:fixed`（240px），`.app-topbar` 是 `position:sticky`（65px），
   所以首块瓦片也是空白，成图正好留出侧栏/顶栏尺寸的空带。
3. 原覆盖层对 wheel 只做 `preventDefault()`，滚轮完全不可用。

### 修复

1. **显式即时滚动**：`makeScroller()` 的 window 与元素两个 `setScroll` 都改为
   `scrollTo({ left, top, behavior: 'instant' })`。`instant` 会绕过 CSS 的 smooth，
   不再需要提前改/恢复 `scroll-behavior`。捕获阶段的 `setInstantScroll()` 继续保留作双保险。
2. **滚轮手动滚动**：新增 `onWheel()`，替换原来只 `preventDefault` 的 wheel 监听。
   - 拖动中使用按下时确定的 scroller；未拖动时按光标位置识别 scroller；都找不到回退 window。
   - 用 `deltaMode` 归一化 px，支持 Shift+滚轮横向；立即 `setScroll` 后把选区终点换算到新的内容坐标。
   - 始终 `preventDefault + stopPropagation`，避免页面原生滚轮/自定义 wheel 处理叠加。
   - 保留原有“拖到边缘自动滚动”；滚轮发生时清空 `autoScrollDir`，避免光标停在边缘时两者互相打架，
     下一次 `pointermove` 会重新计算边缘方向。
3. **固定元素首屏保留**：`hideFixedElements()` 从 `runCapture()` 移到 `captureRegion()` 首块瓦片绘制完成之后；
   仅当 `tiles.length > 1 && settings.hideFixed` 时隐藏，单块瓦片不隐藏。隐藏列表仍由
   `cleanupCaptureSession()` 恢复，取消/报错也会恢复。
4. 设置文案改为「长图中只保留首屏固定元素」；README 增加滚轮用法、固定元素取舍和兼容性说明。
5. 新增回归页：
   - `test/wheel-scroll.html`：`:root{scroll-behavior:smooth}` + 长页面，验证滚轮和边缘自动滚动速度；
   - `test/fixed-elements.html`：固定侧栏 240px + sticky 顶栏 65px，记录 visibility 变化，
     验证多屏首屏保留、后续隐藏、结束恢复；单屏不隐藏。

### 验证记录（2026-12-02，本机 Chrome 158 / ego-browser）

- 最小复现（800px/s，2 秒）：`:root` smooth 时只推进 **527px**；inline auto 为 **1497px**；
  `window.scrollTo({ behavior: 'instant' })` 为 **1575px**（理论 1600px）；元素容器同场景为 **1585px**。
- `test/wheel-scroll.html`：拖到底边 1 秒推进 **778px**（设置 800px/s）；滚轮 420px 后
  `scrollTop` 从 0→420，选区高度 200→620；松开后结果面板正常。
  光标停在底边时向上滚 300px，`scrollTop` 立即回落且随后 500ms 不再被边缘自动滚动拉走。
- `test/demo-page.html`：拖动中滚轮 300px，`#scroller.scrollTop` 0→300，选区高度 100→400；
  松开后滚动位置恢复 0。
- `test/fixed-elements.html`：多屏选区事件顺序 `drag-end → capture-start → fixed-hidden → capture-done`，
  visibility 日志 `visible → hidden → visible`；单屏选区无 `fixed-hidden`，保持 `visible`。
- `node --check content/content.js`、`node --check background.js`、`node --check options.js` 通过；
  `node --test test/reliability-contract.test.js` 12/12 通过。
- 待用户复核：`adm.hy.cn` 需短信验证码，无法在本机登录；真实扩展的 `captureVisibleTab` 长图需在已登录 Chrome 中复验。

### 已知取舍

固定侧栏在长图中只出现在首屏；页面为侧栏预留的 240px 列在后续瓦片中仍是页面背景空白。
如果用户希望完全去掉这列空白，可从内容区开始框选，或后续增加“裁剪到内容区 / 填充侧栏背景”的选项；
不建议为了填满而重复导航内容。

## 2026-12-02 选区右侧回缩修复（追加）

### 现象

选定整个屏幕宽度后，向下拖到屏幕边缘，松手时选区/成图右侧会突然缩回一段；
该段宽度与本机 Chrome 的原生纵向滚动条宽度一致（测试环境 innerWidth=1862、clientWidth=1848，
差 14px）。

### 根因

1. `contentX()` / `contentY()` 直接返回 `scrollLeft + (clientX - vb.left)`，没有限制在滚动内容范围内。
   光标拖到窗口最右侧的原生滚动条区域时，live 选区可以算到 `window.innerWidth`（1862）。
2. 覆盖层宽度等于 `clientWidth`（1848），右侧滚动条区域不在覆盖层内；live 选区本来就被视觉裁剪。
3. `finishDrag()` 才用 `sc.contentW`（window 下为 `scrollWidth`，不含滚动条）夹紧 `rect.w`，
   于是 live 宽度 1851 → drag-end 宽度 1838，视觉上右侧跳回 13px。
4. `onWheel()` 之前会用 wheel 事件的 `clientX/clientY` 覆盖 `lastMouse`；光标在原生滚动条附近时
   坐标可能不同，也会把选区右边缘突然拉回。

### 修复

- `contentX()` / `contentY()` 直接用 `clamp(..., 0, sc.contentW/contentH)`，让 live 选区、
  `drag-end` 和最终 canvas 使用同一个内容边界；拖到滚动条/页面外时选区停在可截取内容边缘，不再松手跳变。
- `onWheel()` 不再用 wheel 事件坐标覆盖 `lastMouse`，只按当前鼠标位置换算滚动后的内容坐标。
- 单测/回归页：`test/selection-clamp-regression.html`。

### 验证记录

- `test/selection-clamp-regression.html`：`innerWidth=1862`、`clientWidth/scrollWidth=1848`，
  从 x=10 拖到 x=1861，PASS：live 宽度 **1838**、`drag-end.rect.w` **1838**，右侧无回缩。
- 全宽拖拽 + 滚轮：选区宽度保持 1838；滚轮在内容区正常更新选区高度。
- `node --check content/content.js` 通过；`selection-width/height`、`capture-cancel`、
  `capture-budget` 回归页 PASS；`node --test test/reliability-contract.test.js` 12/12 通过。
- 说明：窗口原生滚动条不属于页面可截取内容，选区宽度以 `clientWidth/scrollWidth` 为上限；
  如果要把滚动条区域也计入，需要改为覆盖滚动条并接受成图右侧空白，不建议。

### 追加修复：window 可滚动时优先整窗

上面的 `contentW` 夹紧只解决“原生滚动条 14px”的小回缩。真实反馈的截图/GIF 里回缩达到 **300px 以上**，
阴影部分是主内容区之外的右侧栏：

- 页面窗口本身可滚动，但 `findScroller()` 命中了较窄的主内容/内部滚动容器（`contentW` 约 1480–1633px）；
- 选区被夹到该容器宽度，窗口右侧的 About/侧栏进入阴影，看起来像“整窗选区被截断”。

修复：新增 `windowCanScrollVertically()` 和 `makePreferredScroller()`。
window 可纵向滚动时直接以 window 为 scroller；只有 window 不可滚（固定外壳 + `body{overflow:hidden}` 的后台页）
才回退 `findScroller()` 的内部容器。现有 `demo-page`、`perfect-scrollbar`、`capture-engine` 的 window
均不可滚，仍走内部容器。

验证：`test/window-preference.html` PASS：光标在内部 `#inner` 上开始拖拽，容器仍为 `window`，
选区宽度 1608px（内部容器 685px），`window.scrollY` 正常增长。

### 已知取舍

- 原生滚动条区域不可被选入截图；选区右边缘停在内容边界（页面可视区的右侧内边缘）。
- window 可滚动时优先整窗；如果页面是“window 不滚动、多个独立分栏各自滚动”的布局，
  选区仍以光标所在滚动面板为边界，整窗合成需要单独设计。
- 如果后续需要在“整个窗口含滚动条”语义下截图，应单独设计窗口级合成，而不是放宽 `contentW`。

## 2026-12-02 扩展重载后旧内容脚本仍存活（构建号与热升级）

### 现象

代码已修改并推送，但用户在 `chrome://extensions/` 重载扩展后，行为仍像旧版。

### 根因

Chrome 的已打开标签页会保留扩展注入的旧 content script 闭包。旧版开头是：

```js
if (window.__SCROLLSHOT_INJECTED__) return;
window.__SCROLLSHOT_INJECTED__ = true;
```

重载扩展后再次执行新文件，会直接 return；随后后台发送的 `START` 仍由旧 runtime 监听器处理。
所以“扩展已重载”不等于“当前标签页已加载新脚本”。

### 修复

- 引入 `BUILD_ID = '2026-12-02.5-wheel-only'`，`__SCROLLSHOT_INJECTED__` 从 boolean 改为构建号；
- 覆盖层宿主增加 `data-ss-build`，`__scrollshotDebug()` 增加 `build`，便于确认当前实际运行的构建；
- 带 `instanceToken` 的版本支持热升级：旧实例先 `__scrollshotStop()`，再替换 token；旧 runtime 监听器检查 token 后忽略后续消息，避免双覆盖层；
- 历史 boolean 版本无法安全移除旧监听器，检测到后设置 `window.__SCROLLSHOT_NEEDS_REFRESH__ = true` 并在控制台提示刷新页面；
- `manifest.json` 版本提升到 `0.1.5`；README 增加“更新扩展后刷新目标页面”的说明。

### 验证

- 空白页注入当前脚本：`__SCROLLSHOT_INJECTED__`、宿主 `data-ss-build`、debug.build 均为当前构建，宿主数量 1；
- 同页注入下一个构建号：旧实例清理、新实例接管，宿主数量仍为 1；
- 先注入历史 boolean 版本再注入当前版本：`needsRefresh=true`，不会生成第二个宿主；
- GitHub 仓库页 1920×1080 等效视口复现：容器 `window`，live 宽度 1727，滚轮滚动后宽度始终 1727，`drag-end.rect.w=1727`；
- `window-preference`、`selection-clamp`、`selection-width/height`、`capture-cancel`、`capture-budget` 回归页 PASS；
- `node --test test/reliability-contract.test.js` 12/12 通过。

## 2026-12-02 移除边缘自动滚动，滚轮成为唯一滚动入口

### 决策

边缘自动滚动与整窗选区/内部容器宽度问题反复冲突，用户明确改为：**拖动过程中只用鼠标滚轮控制滚动，拖到屏幕边缘不再自动滚动。**
这样选区宽度完全由手动拖拽决定，不会因为边缘滚动的 scroller 选择或内容边界变化而突然回缩。

### 实现

- 删除 `tick()`、`edgeVelocity()`、`updateAutoScroll()`、`state.autoScrollDir`、`state.axis`、`state.rafId`、`state.lastTs`；
- `onPointerDown` 不再启动 rAF 自动滚动，只保留拖拽框选；
- `onPointerMove` 只更新选区终点；
- `onWheel` 成为唯一滚动入口：先在 `contentX/contentY` 中夹紧到内容边界，再把内容滚动换算为选区变化；
- 提示文案改为「按住左键拖动 · 滚动鼠标滚轮 · Esc 取消」「滚轮滚动中 · Esc 取消」；
- 删除设置项「边缘触发距离」「滚动速度」及对应默认值/归一化逻辑；
- `manifest.json` 版本提升到 **0.1.5**。

### 验证

- `test/selection-width-regression.html`：滚轮纵向滚动后选区宽度保持 100，PASS；
- `test/selection-height-regression.html`：滚轮横向滚动后选区高度保持 100，PASS；
- `test/window-preference.html`：光标停在底边 300ms 不自滚动；滚轮后 `window.scrollY=500`，容器仍为 `window`，PASS；
- `selection-clamp`、`capture-cancel`、`capture-budget` 回归页 PASS；
- `node --check content/content.js`、`node --check options.js` 通过；
- `node --test test/reliability-contract.test.js` 12/12 通过。

### 已知取舍

- 不再支持「拖到边缘自动滚」；长距离滚动需要持续滚轮。
- 滚轮可横纵双向滚动，选区可能变成 2D 网格；长图拼接仍按行列瓦片处理，超大选区请缩小范围。

