# ZYNQ 裸机 + Vivado 2018 SDK lwIP TCP 示例（red-pitaya 125-14 Z7020）

## 目标
使用 Vivado 2018 SDK 自带的 lwIP 模板/例子，在 **red-pitaya 125-14 (Z7020)** 上创建一个裸机 TCP 应用，让板子与 PC 之间通过 TCP 完成最小化的数据发送与接收（回显/双向测试）。

## 前置条件
- Vivado 2018.x + SDK 安装完成。
- 已有基于 ZYNQ 的硬件设计（PS7 + DDR + ETH），且 **以太网 MIO 已启用**。
- 可正常生成 bitstream、导出硬件（含 bitstream）到 SDK。
- PC 与板子在同一网段（使用直连或通过交换机）。

## 推荐流程（基于 SDK 模板）
1. **导出硬件到 SDK**
   - 在 Vivado 中 **File → Export Hardware**，勾选 *Include bitstream*。
   - 启动 SDK。

2. **新建 BSP**
   - 在 SDK 中创建 **Board Support Package**，选择 `standalone` OS。
   - 勾选 lwIP（常见为 `lwip141`）。

3. **基于 lwIP Echo Server 模板创建应用**
   - 新建 Application Project，选择模板：
     - `lwIP Echo Server`（RAW API），或 `lwIP TCP Perf Server`。
   - 选择目标处理器 `ps7_cortexa9_0`（或实际使用核）。

4. **设置静态 IP**（默认示例通常在 `lwipopts.h` / `main.c` 中）
   - 在 `main.c` 里指定板子 IP/网关/子网掩码。
   - 参考 `src/main.c` 中示例常量。

5. **编译并下载到板子**
   - 生成 `.elf` 并运行。
   - 在串口终端查看启动日志，确认网卡初始化成功。

6. **PC 侧验证**
   - 使用 `nc` 或 Python socket 建立连接并测试收发。
   - 见下方 **PC 侧测试脚本**。

## 示例代码说明（最小可用 TCP 服务器）
- `src/main.c` 提供一个 RAW API TCP 服务器：
  - 监听固定端口（默认 5001）。
  - 接收到数据后原样回显。
  - 可作为 PC ↔ 板子收发验证的最小化示例。
- 该示例与 SDK 模板 `lwIP Echo Server` 结构一致，便于替换到你的 SDK 工程。

## PC 侧测试脚本
使用 Python（Windows/Linux 均可）：

```python
import socket

HOST = "192.168.1.10"   # 板子 IP
PORT = 5001

with socket.create_connection((HOST, PORT), timeout=5) as s:
    s.sendall(b"hello red-pitaya\n")
    data = s.recv(1024)
    print("recv:", data)
```

也可以使用 netcat：

```bash
nc 192.168.1.10 5001
```

## 常见问题
- **无法 ping 通**：检查板子 IP 配置、PC 网段、网线连接与 MAC 地址配置。
- **无串口输出**：确认 BSP 使用正确 UART，且串口波特率与板子一致。
- **接收不到数据**：确认 TCP 端口一致；检查防火墙；确认 lwIP 线程在主循环中轮询。

