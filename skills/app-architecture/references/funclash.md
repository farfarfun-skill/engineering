# FunClash 的实际边界

本例记录已有实现。审查时仍按三层约束逐条核对，图中的宿主与传输路径不授权前端直接调用引擎。

依据 funclash-dev 工作区的 Cargo 清单、平台入口、控制端和宿主契约整理。下图表示可选调用路径，各主机有自己的配置和运行实例。

```mermaid
flowchart TD
    Panel["多设备控制端 / 浏览器 / ArkWeb"] -->|认证| Host["目标原生应用 PanelHost"]
    Host --> App["Flutter 原生应用"]
    App -->|桌面 IPC| Child["FunClashCore 子进程"]
    App -->|Android 平台通道| VPN["ServiceState / VPN 服务"]
    Child --> Native["funclash-api/native"]
    VPN -->|JNI| Native
    Panel -->|WebSocket /bridge| Server["目标主机 CLI + funclash-api"]
    Server --> Service["funclash-api/service"]
    Native --> E1["本机 FunRoute 实例"]
    Service --> E2["服务端 FunRoute 实例"]
```

## 三个逻辑层与两种运行方式

- **前端层**。funclash-client 含 Flutter 原生应用和独立的 controller 包。应用内远程控制与浏览器面板可复用控制能力。controller/lib/remote/device.dart 中每个 Device 持有自己的客户端。切换设备改变观察对象，代理流量留在目标主机。HarmonyOS 还有 ArkUI 与 ArkWeb，本机 VPN 路径涉及 N-API、系统授权和隧道句柄，需要单独做真机验收。
- **业务 API 层（Rust）**。client/core/src/lib.rs 导出 funclash_native::Core，桌面与 Android 使用 native 会话。另一条路径由 funclash-cli 启动，api/src/lib.rs 接受 /bridge 请求并接入 service。native 与 service 各持有运行句柄，复用 common 等模块。profile 承担订阅转换和规则合并。新增能力时先看两条路径是否都需要，不能假定改一套路由就覆盖全端。
- **技术核心层（Rust）**。FunRoute 处理监听、DNS、匹配与转发。按 HOST_API.md 使用公开接口。客户端目录里的 core 是宿主入口，真正的引擎可以单独演进。原生调用不要求启动独立 Web 服务。
- **构建发布**。funclash-dev 固定子模块提交，根 Cargo workspace 覆盖 API 相关 crate 与 CLI。客户端与引擎有各自的构建边界。funclash 承担产品组装、签名与发布。发布仓不参与运行时请求。

## 状态与故障边界

| 状态 | 权威方 | 需要防止的问题 |
|---|---|---|
| 当前设备和连接 | controller 的 DeviceDirectory 与各 Device | 上一台设备的事件更新当前页面 |
| 桌面子进程与退出确认 | client/lib/core/desktop/lifecycle.dart 与进程租约 | 丢失连接后启动第二个独占实例 |
| Android 启停意图 | ServiceState 与平台状态机 | 将服务回调当成一次新的用户启动 |
| 引擎会话与运行句柄 | 对应主机的 native 或 service | 将请求成功当成运行状态的永久保证 |
| 真实流量处理 | 对应 FunRoute 实例 | 以控制端缓存代替引擎快照 |

## 值得复用的取舍

| 收益 | 代价 | 新项目怎么选 |
|---|---|---|
| Rust 引擎和业务逻辑可跨端复用 | 多目标编译、绑定、线程与资源释放仍需逐端验证 | 分别复用 API 业务规则与核心技术能力，保留薄平台入口 |
| 本机离线使用与独立托管可并存 | 两个会话实现可能出现配置、错误或事件差异 | 先做一条路径，第二条接入时共用行为样例 |
| 子进程隔离故障和权限 | 增加启动、IPC、版本匹配和回收成本 | 有隔离要求才拆进程，高频数据批量传递 |
| 多设备控制可复用同一 UI | 扩大认证与数据隔离范围 | 按设备隔离凭据、缓存、重试和订阅 |
| 分仓可隔离私有引擎和公开客户端 | 跨仓变更需要协调提交、锁文件和 CI | 初期按 crate 分层，出现独立交付需求再分仓 |

优先检查两条路径上同一操作的结果是否一致。例如对无效配置，分别记录返回错误、旧会话是否存活、客户端重连后看到的版本。差异先判断是否源于权限或平台能力，再决定是否下沉共享逻辑。表中列出的是风险，未断言项目已有这些故障。
