# 协议发现结果

> **输入描述**：实时通信常用协议
> **范围**：语音/视频/即时通信/流媒体（约 5 项）

## 建议协议清单（按优先级）

### 1. SIP
- **摘要**：会话发起协议，用于建立、修改与终止实时通信会话。
- **类型**：text
- **典型传输**：UDP/TCP/TLS
- **默认端口**：5060 / 5061
- **标准组织**：IETF

### 2. RTP
- **摘要**：实时传输协议，承载音视频等实时媒体数据。
- **类型**：binary
- **典型传输**：UDP
- **默认端口**：动态
- **标准组织**：IETF

### 3. RTSP 2.0
- **摘要**：实时流协议，用于控制流媒体服务器播放、暂停与切换。
- **类型**：text
- **典型传输**：TCP
- **默认端口**：554
- **标准组织**：IETF

### 4. WebRTC
- **摘要**：浏览器实时通信标准，包含媒体、数据通道与安全协商机制。
- **类型**：binary
- **典型传输**：UDP/TCP
- **默认端口**：动态
- **标准组织**：W3C / IETF

### 5. XMPP
- **摘要**：可扩展消息与状态协议，常用于即时通讯与实时事件推送。
- **类型**：xml
- **典型传输**：TCP
- **默认端口**：5222
- **标准组织**：IETF

---

## 参考资料（官方规范）

- SIP (RFC 3261)
  - https://www.rfc-editor.org/rfc/rfc3261
- RTP (RFC 3550)
  - https://www.rfc-editor.org/rfc/rfc3550
- RTSP 2.0 (RFC 7826)
  - https://www.rfc-editor.org/rfc/rfc7826
- WebRTC (W3C)
  - https://www.w3.org/TR/webrtc/
- XMPP (RFC 6120/6121)
  - https://www.rfc-editor.org/rfc/rfc6120
- IANA Service Name and Port Number Registry
  - https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml
