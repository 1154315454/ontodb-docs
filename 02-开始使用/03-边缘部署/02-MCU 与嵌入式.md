# MCU 与嵌入式

面向 MCU / 嵌入式 Linux 的轻量形态属于边缘三级中的 **L1 / L2**。仓库已有 `crates/onto-edge-esp32`（ESP32）与 `crates/onto-edge` / `onto-edge-bin`（Linux ARM 边缘二进制）。

## 设计原则

- **统一数据模型与 API**：与云端 OntoDB 语义对齐，减少协议分叉。  
- **资源预算**：MCU 侧重采集与轻量逻辑；完整存储、向量索引与重推理放在 L2/L3。  
- **事件化上送**：高频原始传感建议事件化后再进入本体推理路径。  
- **地理就近**：ESP32 示例含 `GeoRouter`，按 GPS 匹配最近节点再 HTTP 上报。

## L1：ESP32（`onto-edge-esp32`）

crate README 要点：

| 项 | 说明 |
|----|------|
| 运行时 | `#![no_std]` + `alloc`，无 tokio，同步执行 |
| 内存 | README 声称占用 **&lt;100KB** |
| 能力 | GPS + 传感器采集、HTTP 上报、地理路由 |

支持的传感器（摘自 README）：

| 传感器 | 接口 | 数据 |
|--------|------|------|
| DHT22 | GPIO | 温度、湿度 |
| BMP280 | I2C | 气压、温度 |
| GPS | UART | 经纬度 |
| PM2.5 | UART | 颗粒物浓度 |
| 压力传感器 | ADC | 压力值 |

构建与烧录：

```bash
cargo install espup && espup install
cargo build --release --target xtensa-esp32-none-elf
espflash flash target/xtensa-esp32-none-elf/release/esp32-demo
```

采集与上报骨架（与 crate 示例一致）：

```rust
use onto_edge_esp32::{SensorCollector, GpsCollector, DataReporter, GeoRouter};

fn main() {
    let mut sensors = SensorCollector::new();
    let mut gps = GpsCollector::new();
    let reporter = DataReporter::new("device_001", "http://hub:7915");
    let router = GeoRouter::new();

    gps.record(34.7466, 113.6253);
    let _node = router.find_nearest(34.7466, 113.6253);

    sensors.record("temp", "temperature", 25.3, "°C");
    sensors.record("humi", "humidity", 65.2, "%");
    let _report = reporter.build_report(sensors.readings(), gps.location());
}
```

> 示例里的 `7915` 是 ValueHub / 枢纽侧示例端口，**不是** `ontodb-server` 默认的 `7912` HTTP。对接完整服务器时请改成你的 HTTP 入口。

## L2：嵌入式 Linux / ARM64

```bash
# 交叉编译 onto-edge 到 aarch64（见 Dockerfile.edge-arm64）
docker build -f Dockerfile.edge-arm64 -t onto-edge:arm64 .
# 镜像内二进制路径：/onto-edge
```

网关职责建议：缓冲传感事件、做地理围栏 / 简单规则、再转发到 L3 `ontodb-server`（`--http …:7912`，`--listen …:7913` 为 TCP CLI）。

## 建议落地顺序

1. 在 L3 跑通完整实例与本体。  
2. L2 网关做缓存 / 转发 / 局部查询。  
3. L1 按 `onto-edge-esp32` 接入；字段映射与认证头以枢纽实现为准（**待核实** 是否有统一设备证书方案）。

## 相关链接

- [边缘部署概述](01-概述.md)
- [边缘服务器](03-边缘服务器.md)
- [onto-edge-esp32](https://github.com/jianzhuguo/ontodb/blob/main/crates/onto-edge-esp32/README.md)
- [Dockerfile.edge-arm64](https://github.com/jianzhuguo/ontodb/blob/main/Dockerfile.edge-arm64)
