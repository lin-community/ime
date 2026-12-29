# ime

[English](README.md) | 简体中文

零依赖纯 Lin 输入法（IME）组合态核心库，适用于桌面端、Web 与终端文本编辑器。100% 纯安全 Lin（零 `unsafe`、零 FFI）。

## 安装

```toml
[dependencies]
"lin-community/ime" = ">=0.1.2"
```

需要 Lin `>=0.22.0-rc.1`。

## 核心特性

- **确定性 IME 组合态状态机（`src/engine.lin`）**：
  - 清晰的生命周期状态（`Idle` -> `Composing` -> `Committed` / `Cancelled`），提供 `Acknowledge()` 与 `Reset()`。
  - 字段语义与 `window` 对齐（`ImePreedit`、`ImeCommit`、`ImeCursorRect`）。
  - 可配置的失焦策略 `FocusLossPolicy`（`CommitPreedit`、`CancelPreedit`、`KeepComposing`）。
- **严格 RFC 3629 UTF-8 安全（`src/utf8.lin`、`src/splice.lin`）**：
  - 拒绝非法 UTF-8（过长编码、UTF-16 代理项）以及落入多字节字符中间的光标/选区字节偏移（`ImeErrorKind.NotCharBoundary`）。
  - `SnapFloorCharBoundary`、`SnapCeilCharBoundary`、`SplicePreedit` 与 `ApplyCommit` 保证多字节 CJK 与 4 字节 Emoji 码点在实时编辑中永不损坏。
- **候选词分页导航与死键组合（`src/types.lin`、`src/dead_key.lin`）**：
  - 有界分页候选词窗口（`NextCandidate`、`PrevCandidate`、`NextCandidatePage`、`PrevCandidatePage`、`SelectOnPage`）。
  - 内置拉丁死键表（`´`、`` ` ``、`^`、`~`、`¨`、`¸`）并支持自定义规则扩展。
- **宿主桥接依赖倒置（`src/bridge.lin`）**：
  - `pub trait ImeHostBridge`（`SetCursorRect`、`EnableIme`、`DisableIme`、`PollEvents`）将编辑器核心与底层窗口系统解耦。
  - 内置无头 `MockImeHostBridge`，支持光标矩形历史记录与故障注入。

## 快速示例

```lin
import ime

var eng = ime.ImeEngine.New()
var bridge = ime.MockImeHostBridge.New()
try eng.Enable(var bridge)
try eng.SyncCursorRect(var bridge, ime.ImeCursorRect.New(120 as I32, 40 as I32, 2 as I32, 18 as I32))
let _ = try eng.UpdatePreedit("中文", 0, 6)
let preview = try ime.SplicePreedit("前缀🚀后缀", 6, 10, eng.Preedit())
```

## 基准测试

在 `Lin 0.22.0-rc.1`（`aarch64-macos`，`lin bench --opt speed --samples 5 --time 200ms`）上实测：

| 基准项 | `0.1.1` 基线 | `0.1.2` 优化后 | 加速比 | 内存 / 分配次数（`0.1.1` -> `0.1.2`） |
| --- | --- | --- | --- | --- |
| `BenchImePreeditUpdateCommit` | `2.2 us` | `959.6 ns` | **2.29×** | `219 B / 5a` -> `131 B / 2a` |

## 许可证

采用 Apache-2.0 许可证，详见 [LICENSE](LICENSE)。
