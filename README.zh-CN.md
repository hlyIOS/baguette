# Baguette（中文说明）

一个 Swift CLI 工具 **`baguette`**，用于在 **不打开 Simulator.app GUI** 的情况下，管理 iOS 模拟器并注入输入事件（面向 iOS 26）。

它可以：
- 创建 / 启动 / 关闭模拟器
- 以 60fps 流式传输屏幕
- 注入 `tap` / `swipe` / 多指触控等输入
- 可选启动本地 Web UI（`localhost`）在浏览器控制任意已启动模拟器

---

## 项目作用

`Baguette` 的核心定位是：
- **无头（headless）模拟器控制**：在命令行或服务端流程里管理模拟器生命周期
- **主机侧 HID 注入**：直接从 Mac 侧向 iOS 26 模拟器发送触控/按钮/滚轮等事件
- **统一控制平面**：CLI、stdin 协议、WebSocket、Web UI 使用同一套输入与流媒体管线

---

## 主要功能

- **画面流媒体**
  - 支持 MJPEG 或 H.264/AVCC
  - 输出到 stdout 或 WebSocket
  - 运行时动态调整码率 / fps / scale
- **主机侧输入注入**
  - 点击、滑动、1 指/2 指流式手势、按键（home/lock/power/action/volume 部分）、Mac 键盘、滚轮
  - 基于 Xcode 26 preview-kit 的 9 参数 `IndigoHIDMessageForMouseNSEvent`
- **可访问性树**
  - `baguette describe-ui` 输出屏幕 AX 树 JSON
  - 支持按坐标命中测试（`--x --y`）
- **实时日志流**
  - `baguette logs --udid <X>` 按行输出模拟器统一日志
  - WebSocket 同步推送日志
- **独立 Web UI**
  - `baguette serve` 提供 `/simulators` 单设备控制页
  - 提供 `/farm` 多设备仪表盘
- **测试驱动和分层架构**
  - Domain / Infrastructure / App 分层
  - 大量 Swift Testing 用例和 `MockXxx` 假对象

---

## 安装

```bash
brew install tddworks/tap/baguette
```

要求：
- 仅支持 Apple Silicon
- 需要 Xcode 26（依赖 Xcode 内私有框架：SimulatorKit / CoreSimulator）

---

## 快速开始

```bash
# 启动 Web UI
baguette serve

# 单设备面板
open http://localhost:8421/simulators

# 设备农场（多设备并排）
open http://localhost:8421/farm
```

命令行也可直接使用：

```bash
baguette list
baguette boot --udid <UDID>
baguette tap --udid <UDID> --x 219 --y 478 --width 438 --height 954
```

---

## 从源码构建

```bash
make
swift test
```

构建方式是混合链路：SPM 拉依赖，`swiftc` 用 ObjC bridging header 编译并链接 Xcode 私有框架。

---

## CLI 命令总览

```text
baguette <command> [options]

list [--json]                              列出设备（可输出 JSON）
boot     --udid <UDID>                     无头启动
shutdown --udid <UDID>                     关闭
stream   --udid <UDID> [--fps 60] [--format mjpeg|avcc]
                                            向 stdout 流式输出帧
screenshot --udid <UDID> [--output <path>] [--quality 0.85] [--scale 1]
                                            捕获单帧 JPEG（默认 stdout）
describe-ui --udid <UDID> [--x <px> --y <px>] [--output <path>]
                                            导出 AX 树 JSON 或命中测试结果
logs --udid <UDID> [--level info|debug|default]
                   [--style default|compact|json|ndjson|syslog]
                   [--predicate <NSPredicate>] [--bundle-id <id>]
                                            输出模拟器统一日志流
input    --udid <UDID>                     从 stdin 读取 JSON 手势
serve    [--port 8421] [--host 127.0.0.1] [--device-set <path>]
                                            启动 Web UI
chrome layout    --udid <UDID>             输出边框布局 JSON
chrome composite --udid <UDID>             输出合成 PNG 到 stdout
tap / swipe / pinch / pan / press          一次性手势/按钮指令
```

---

## `baguette serve`（Web UI）

```bash
baguette serve --port 8421
# [baguette] listening on http://127.0.0.1:8421/simulators
```

访问 `http://localhost:8421/simulators`：
- 设备列表（RUNNING / AVAILABLE）
- Boot / Shutdown
- 每设备流页面（实时画面 + 手势输入 + 设备边框）

`BAGUETTE_WEB_DIR` 可覆盖静态资源根目录，便于前端热迭代（无需重编译）。

---

## 路由（无 `/api/` 前缀）

- `GET /` -> 302 到 `/simulators`
- `GET /simulators` -> 列表 HTML
- `GET /simulators.json` -> `{running, available}`
- `GET /simulators/:udid` -> 单设备流页面
- `POST /simulators/:udid/boot` -> 启动
- `POST /simulators/:udid/shutdown` -> 关闭
- `GET /simulators/:udid/chrome.json` -> 设备边框布局
- `GET /simulators/:udid/bezel.png` -> 边框 PNG
- `GET /simulators/:udid/screenshot.jpg` -> 单帧截图
- `WS /simulators/:udid/stream?format=mjpeg|avcc` -> 画面 + 控制 + 输入
- `WS /simulators/:udid/logs?...` -> 实时日志
- `GET /farm` -> 设备农场页面

---

## 一条双向 WebSocket 承载整个会话

- **Server -> Browser（二进制）**
  - MJPEG：每条消息一帧 JPEG
  - AVCC：首字节类型 + payload（`0x01/0x02/0x03/0x04`）
- **Browser -> Server（JSON 文本）**
  - 流控制：`set_bitrate` / `set_fps` / `set_scale` / `force_idr` / `snapshot`
  - 手势输入：与 `baguette input` 相同协议

---

## Device Farm（多设备仪表盘）

访问：

```bash
baguette serve
open http://localhost:8421/farm
```

能力：
- Grid / Wall / List 三种视图
- 按设备家族、系统版本、状态过滤和排序
- 点击卡片聚焦：聚焦设备高质量流，缩略图低码率继续播放
- 聚焦设备支持手势与硬件按钮输入（复用 CLI 同一输入链路）
- 默认带设备边框；无资源时使用 9-slice 回退

---

## 输入线协议（`baguette input`）

stdin 传入按行 JSON；stdout 按行返回 ack：
- `{"ok":true}`
- `{"ok":false,"error":...}`

示例（节选）：

```json
{"type":"tap",   "x":219, "y":478, "width":438, "height":954, "duration":0.05}
{"type":"swipe", "startX":219,"startY":760, "endX":219,"endY":190, "width":438,"height":954, "duration":0.3}
{"type":"touch1-down", "x":219, "y":478, "width":438,"height":954}
{"type":"touch2-down", "x1":175,"y1":478, "x2":263,"y2":478, "width":438,"height":954}
{"type":"button", "button":"home"}
{"type":"scroll", "deltaX":0, "deltaY":-50}
{"type":"pinch", "cx":219,"cy":478, "startSpread":60,"endSpread":240, "width":438,"height":954, "duration":0.6}
{"type":"pan", "x1":175,"y1":478, "x2":263,"y2":478, "dx":0,"dy":200, "width":438,"height":954, "duration":0.5}
```

坐标约定：
- 所有坐标是 **device points（设备点）**，不是 0~1 归一化值
- `width` / `height` 也是同单位

尚未接通：
- `key` / `type`（键盘路径仍在完善）
- `siri` 按钮（当前路径会导致 `backboardd` 崩溃）

---

## `baguette stream`

```bash
baguette stream --udid <UDID> --format avcc --fps 60 | ffplay -
```

stdout 输出 length-prefixed 二进制帧。AVCC 前缀含义：
- `0x01`：avcC 描述
- `0x02`：关键帧（IDR）
- `0x03`：增量帧
- `0x04`：JPEG 预览帧

流期间可通过 stdin 写 JSON 动态调参：

```json
{"type":"set_bitrate","bps":4000000}
{"type":"set_fps","fps":30}
{"type":"set_scale","scale":2}
{"type":"force_idr"}
{"type":"snapshot"}
```

---

## `baguette chrome`（DeviceKit 边框）

```bash
baguette chrome layout --device-name "iPhone 17 Pro" | jq .
baguette chrome composite --device-name "iPhone 17 Pro" > iphone17pro.png
```

读取系统 DeviceKit 资源并输出：
- 边框布局 JSON
- 或合成后的 PNG

---

## 源码结构（简述）

- `Sources/Baguette/App/`：CLI 命令分发与用例编排
- `Sources/Baguette/Domain/`：纯 Swift 领域模型与协议
- `Sources/Baguette/Infrastructure/`：私有 API 适配实现
- `Sources/Baguette/Resources/Web/`：`serve` 的静态前端
- `Tests/BaguetteTests/`：按上下文镜像组织的测试

---

## 测试与开发原则

- **TDD 是硬规则**：先写失败测试，再写最小实现，再重构
- 使用 **Swift Testing**（`@Suite`/`@Test`/`#expect`），不是 XCTest
- 外部边界通过 `@Mockable` 协议隔离，测试以状态断言为主

常用命令：

```bash
swift test
swift test --filter Simulators
swift test --filter "GestureRegistry/parses tap"
```

---

## 为什么它在 iOS 26.4 能工作

iOS 26 改了 `SimulatorHID` 线协议。很多旧工具仍调用 5 参数版本的 `IndigoHIDMessageForMouseNSEvent`，事件会被丢弃或导致 `backboardd` 异常。  
`Baguette` 使用 Xcode 26 preview-kit 的 **9 参数签名**，走 iOS 26 仍可用的 digitizer 目标（`0x32`）。

---

## 许可证

Apache License 2.0（见 `LICENSE`）。
