# HTTP 文件发送调用链

## 概述

LocalSend 的 HTTP 文件传输底层是 **Rust + Dart 两套混用**：

- **控制面**（注册、预上传、取消）→ Rust `reqwest` + `rustls`
- **数据面**（实际文件数据传输）→ Dart `rhttp`

Rust 侧已经实现了 `upload()` 方法，但实际文件发送仍走旧的 Dart isolate 通道。属于 Rust 迁移过程中的半成品状态。

## 完整调用链

```
UI: 用户点击发送
  │
  ▼
app/lib/pages/tabs/send_tab_vm.dart
  onTapDevice / onTapAddress / onTapFavorite
  └─ sendProvider.startSession()

app/lib/provider/network/send_provider.dart
  SendNotifier.startSession()
    │
    ├── [控制面] Rust reqwest
    │   │
    │   │  app/lib/provider/http_provider.dart
    │   │    createClient(privateKey, cert, version: v2)
    │   │    └─ FFI ─────────────────────────────┐
    │   │                                         │
    │   │  app/rust/src/api/http.rs              │
    │   │    RsHttpClient                          │
    │   │    ├─ .register()                       │
    │   │    ├─ .prepare_upload()                 │
    │   │    └─ .cancel()                         │
    │   │    └─ localsend::http::client::LsHttpClient
    │   │                                         │
    │   │  core/src/http/client/mod.rs            │
    │   │    LsHttpClient (enum V2 / V3)          │
    │   │    └─ 分发到 V2 或 V3 实现              │
    │   │                                         │
    │   │  core/src/http/client/v2.rs             │
    │   │    LsHttpClientV2                       │
    │   │    ├─ register()                        │
    │   │    │    POST /api/localsend/v2/register │
    │   │    ├─ prepare_upload()                  │
    │   │    │    POST /api/localsend/v2/         │
    │   │    │        prepare-upload              │
    │   │    └─ cancel()                          │
    │   │         POST /api/localsend/v2/cancel   │
    │   │                                         │
    │   │    [底层: reqwest + rustls (mTLS)]      │
    │   │
    │   └── [数据面] Dart rhttp ← 文件实际传输走这条
    │       │
    │       │  send_provider.dart
    │       │    IsolateHttpUploadAction (跨 isolate)
    │       │    └─ common/lib/src/isolate/
    │       │           child/upload_isolate.dart
    │       │
    │       │  common/lib/src/task/upload/
    │       │      http_upload.dart
    │       │    HttpUploadService.upload()
    │       │    └─ _client.postStream()
    │       │
    │       │  app/lib/util/rhttp.dart
    │       │    RhttpWrapper.postStream()
    │       │    └─ _client.request()
    │       │         method: POST
    │       │         url: /api/localsend/v2/upload
    │       │         body: HttpBody.stream(fileStream)
    │       │
    │       │    [底层: rhttp → dart:io HttpClient
    │       │            + TLS ClientCertificate]
    │       │
    │       │  ════ 实际 HTTP 请求 ════
    │       │  POST /api/localsend/v2/upload
    │       │      ?sessionId=...&fileId=...&token=...
    │       │  Body: 文件二进制流
```

## 分层对照

| 阶段 | 实现语言 | 所在文件 | 底层库 |
|------|----------|----------|--------|
| 注册 | Rust | `core/src/http/client/v2.rs` | `reqwest` + `rustls` |
| 预上传 | Rust | `core/src/http/client/v2.rs` | `reqwest` + `rustls` |
| **文件上传** | **Dart** | `common/lib/src/task/upload/http_upload.dart` | **`rhttp`** + `dart:io` |
| 取消 | Rust | `core/src/http/client/v2.rs` | `reqwest` + `rustls` |

## 协议 API 端点 (V2)

| 操作 | 方法 | 路径 |
|------|------|------|
| 注册 | POST | `/api/localsend/v2/register` |
| 预上传 | POST | `/api/localsend/v2/prepare-upload` |
| 上传文件 | POST | `/api/localsend/v2/upload?sessionId=&fileId=&token=` |
| 取消 | POST | `/api/localsend/v2/cancel?sessionId=` |

## FFI 桥接层

```
Dart (app/lib/rust/api/http.dart)
  │ flutter_rust_bridge 自动生成
  │
  ▼
Rust (app/rust/src/api/http.rs)
  │ RsHttpClient → LsHttpClient
  │
  ▼
Rust (core/src/http/client/)
  │ LsHttpClientV2 / LsHttpClientV3
  │ reqwest 发出 HTTP 请求
```

## TODO / 已知问题

- `send_provider.dart:155` — `publicKey: null`，公钥配对验证未实现
- Rust 侧已有 `upload()` 方法但实际文件传输未走 Rust 通道，属于迁移中的半成品
- `signaling_provider.dart:79` — 每次重连生成新密钥对，应使用持久化密钥
