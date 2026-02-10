# 协议发现结果

> **输入描述**：工业控制常用协议
> **范围**：工控现场通信与控制（约 4 项）

## 建议协议清单（按优先级）

### 1. Modbus TCP
- **摘要**：工业现场总线协议的 TCP/IP 版本，广泛用于 PLC 与工业设备通信。
- **类型**：binary
- **典型传输**：TCP
- **默认端口**：502
- **标准组织**：Modbus Organization

### 2. OPC UA
- **摘要**：开放的平台通信架构，用于工业自动化与数据交换。
- **类型**：binary/text
- **典型传输**：TCP/HTTPS
- **默认端口**：4840
- **标准组织**：OPC Foundation

### 3. DNP3 (IEEE 1815)
- **摘要**：分布式网络协议，常用于电力系统的监控与遥测。
- **类型**：binary
- **典型传输**：TCP/UDP/Serial
- **默认端口**：N/A
- **标准组织**：IEEE

### 4. EtherNet/IP
- **摘要**：基于 CIP 的工业以太网协议，支持实时控制与数据交换。
- **类型**：binary
- **典型传输**：TCP/UDP
- **默认端口**：N/A
- **标准组织**：ODVA

---

## 参考资料（官方规范）

- Modbus TCP
  - https://www.beckhoff.com/en-us/support/download-finder/software-and-tools/modbus-tcp-udp-protocol/
- OPC UA Specifications
  - https://reference.opcfoundation.org/
- IEEE 1815 (DNP3)
  - https://standards.ieee.org/ieee/1815/7043/
- EtherNet/IP
  - https://www.odva.org/technology-standards/key-technologies/ethernet-ip/
