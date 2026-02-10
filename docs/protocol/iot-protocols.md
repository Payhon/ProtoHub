# 协议发现结果

> **输入描述**：IoT 物联网常用协议
> **范围**：设备接入与轻量消息协议（约 4 项）

## 建议协议清单（按优先级）

### 1. MQTT
- **摘要**：轻量级发布/订阅消息协议，适用于低带宽、受限设备场景。
- **类型**：text
- **典型传输**：TCP
- **默认端口**：1883
- **标准组织**：OASIS

### 2. CoAP
- **摘要**：面向受限设备的应用层协议，采用类 REST 的请求/响应模型。
- **类型**：binary
- **典型传输**：UDP
- **默认端口**：5683 / 5684
- **标准组织**：IETF

### 3. LwM2M
- **摘要**：用于设备管理与服务使能的轻量级 M2M 协议。
- **类型**：text/json
- **典型传输**：UDP
- **默认端口**：N/A
- **标准组织**：OMA SpecWorks

### 4. LoRaWAN
- **摘要**：低功耗广域网协议，用于远距离、低带宽的 IoT 连接。
- **类型**：binary
- **典型传输**：LoRa PHY
- **默认端口**：N/A
- **标准组织**：LoRa Alliance

---

## 参考资料（官方规范）

- MQTT (OASIS)
  - https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html
- CoAP (RFC 7252)
  - https://www.rfc-editor.org/rfc/rfc7252
- LwM2M (OMA SpecWorks)
  - https://omaspecworks.org/what-is-oma-specworks/iot/lightweight-m2m-lwm2m/
- LoRaWAN
  - https://lora-alliance.org/lorawan-for-developers/
- IANA Service Name and Port Number Registry
  - https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml
