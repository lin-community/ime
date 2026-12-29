# ime

English | [简体中文](README.zh-CN.md)

Zero-dependency pure-Lin IME (Input Method Editor) composition core for desktop, web, and terminal editors. 100% pure safe Lin (zero `unsafe`, zero FFI).

## Installation

```toml
[dependencies]
"lin-community/ime" = ">=0.1.2"
```

Requires Lin `>=0.22.0-rc.1`.

## Features

- **Deterministic IME Composition State Machine (`src/engine.lin`)**:
  - Explicit lifecycle phases (`Idle` -> `Composing` -> `Committed` / `Cancelled`) with `Acknowledge()` and `Reset()`.
  - Event semantics aligned with `window` (`ImePreedit`, `ImeCommit`, `ImeCursorRect`).
  - Configurable `FocusLossPolicy` (`CommitPreedit`, `CancelPreedit`, `KeepComposing`).
- **Strict RFC 3629 UTF-8 Safety (`src/utf8.lin`, `src/splice.lin`)**:
  - Rejects malformed UTF-8 (overlong encodings, UTF-16 surrogates) and mid-codepoint cursor/selection byte offsets (`ImeErrorKind.NotCharBoundary`).
  - `SnapFloorCharBoundary`, `SnapCeilCharBoundary`, `SplicePreedit`, and `ApplyCommit` protect multi-byte CJK and 4-byte Emoji codepoints during live editing.
- **Candidate Pagination & Dead-Key Composer (`src/types.lin`, `src/dead_key.lin`)**:
  - Bounded paginated candidate window (`NextCandidate`, `PrevCandidate`, `NextCandidatePage`, `PrevCandidatePage`, `SelectOnPage`).
  - Built-in Latin dead-key table (`´`, `` ` ``, `^`, `~`, `¨`, `¸`) with custom rule registration.
- **Host Bridge DIP (`src/bridge.lin`)**:
  - `pub trait ImeHostBridge` (`SetCursorRect`, `EnableIme`, `DisableIme`, `PollEvents`) decouples editor logic from platform windowing backends.
  - Headless `MockImeHostBridge` with rect history and fault injection.

## Quick Example

```lin
import ime

var eng = ime.ImeEngine.New()
var bridge = ime.MockImeHostBridge.New()
try eng.Enable(var bridge)
try eng.SyncCursorRect(var bridge, ime.ImeCursorRect.New(120 as I32, 40 as I32, 2 as I32, 18 as I32))
let _ = try eng.UpdatePreedit("中文", 0, 6)
let preview = try ime.SplicePreedit("前缀🚀后缀", 6, 10, eng.Preedit())
```

## Benchmarks

Verified on `Lin 0.22.0-rc.1` (`aarch64-macos`, `lin bench --opt speed --samples 5 --time 200ms`):

| Benchmark | `0.1.1` Baseline | `0.1.2` Optimized | Speedup | Memory / Allocs (`0.1.1` -> `0.1.2`) |
| --- | --- | --- | --- | --- |
| `BenchImePreeditUpdateCommit` | `2.2 us` | `959.6 ns` | **2.29×** | `219 B / 5a` -> `131 B / 2a` |

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
