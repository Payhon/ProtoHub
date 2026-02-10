# 协议发现结果

> **输入描述**：常用计算机协议（通用互联网与网络通信）
> **范围**：基础/高频协议（约 16 项）

## 建议协议清单（按优先级）

### 1. IP (IPv4)
- **摘要**：互联网协议，提供无连接的分组投递与寻址，是网络层的基础协议。
- **类型**：binary
- **典型传输**：N/A
- **默认端口**：N/A
- **标准组织**：IETF

### 2. TCP
- **摘要**：面向连接、可靠传输的传输层协议，提供顺序与重传机制。
- **类型**：binary
- **典型传输**：IP
- **默认端口**：N/A
- **标准组织**：IETF

### 3. UDP
- **摘要**：无连接的传输层协议，提供尽力而为的报文传输。
- **类型**：binary
- **典型传输**：IP
- **默认端口**：N/A
- **标准组织**：IETF

### 4. QUIC
- **摘要**：基于 UDP 的安全传输协议，提供多路复用、0-RTT 与连接迁移能力。
- **类型**：binary
- **典型传输**：UDP
- **默认端口**：443 (常见)
- **标准组织**：IETF

### 5. TLS 1.3
- **摘要**：应用层安全协议，为客户端与服务器通信提供加密与身份认证。
- **类型**：binary
- **典型传输**：TCP/UDP
- **默认端口**：N/A
- **标准组织**：IETF

### 6. HTTP
- **摘要**：应用层的请求-响应协议，是 Web 的基础传输协议。
- **类型**：text
- **典型传输**：TCP/TLS
- **默认端口**：80 / 443
- **标准组织**：IETF

### 7. DNS
- **摘要**：域名系统协议，负责将域名解析为 IP 地址等资源记录。
- **类型**：binary
- **典型传输**：UDP/TCP
- **默认端口**：53
- **标准组织**：IETF

### 8. DHCP
- **摘要**：动态主机配置协议，为主机自动分配 IP、网关、DNS 等配置。
- **类型**：binary
- **典型传输**：UDP
- **默认端口**：67/68
- **标准组织**：IETF

### 9. NTP
- **摘要**：网络时间协议，提供分布式时间同步能力。
- **类型**：binary
- **典型传输**：UDP
- **默认端口**：123
- **标准组织**：IETF

### 10. SMTP
- **摘要**：简单邮件传输协议，用于邮件服务器间的邮件投递。
- **类型**：text
- **典型传输**：TCP
- **默认端口**：25
- **标准组织**：IETF

### 11. IMAP4rev2
- **摘要**：邮件访问协议，支持在服务器端管理邮件与多设备同步。
- **类型**：text
- **典型传输**：TCP
- **默认端口**：143
- **标准组织**：IETF

### 12. POP3
- **摘要**：邮局协议，用于从服务器拉取邮件到本地。
- **类型**：text
- **典型传输**：TCP
- **默认端口**：110
- **标准组织**：IETF

### 13. SSH
- **摘要**：安全外壳协议，用于安全远程登录与安全隧道传输。
- **类型**：binary
- **典型传输**：TCP
- **默认端口**：22
- **标准组织**：IETF

### 14. FTP
- **摘要**：文件传输协议，支持上传下载与目录管理。
- **类型**：text
- **典型传输**：TCP
- **默认端口**：21
- **标准组织**：IETF

### 15. WebSocket
- **摘要**：建立在 HTTP 握手上的全双工通信协议，支持长连接实时通信。
- **类型**：text
- **典型传输**：TCP
- **默认端口**：80 / 443
- **标准组织**：IETF

### 16. RTP
- **摘要**：实时传输协议，广泛用于音视频流媒体。
- **类型**：binary
- **典型传输**：UDP
- **默认端口**：动态
- **标准组织**：IETF

---

## 参考资料（官方规范）

- RFC 791: Internet Protocol (IPv4)
  - https://www.rfc-editor.org/rfc/rfc791
- RFC 793: Transmission Control Protocol (TCP)
  - https://www.rfc-editor.org/rfc/rfc793
- RFC 768: User Datagram Protocol (UDP)
  - https://www.rfc-editor.org/rfc/rfc768
- RFC 9000: QUIC: A UDP-Based Multiplexed and Secure Transport
  - https://www.rfc-editor.org/rfc/rfc9000
- RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3
  - https://www.rfc-editor.org/rfc/rfc8446
- RFC 9110: HTTP Semantics
  - https://www.rfc-editor.org/rfc/rfc9110
- RFC 1035: Domain Names - Implementation and Specification (DNS)
  - https://www.rfc-editor.org/rfc/rfc1035
- RFC 2131: Dynamic Host Configuration Protocol (DHCP)
  - https://www.rfc-editor.org/rfc/rfc2131
- RFC 5905: Network Time Protocol Version 4 (NTPv4)
  - https://www.rfc-editor.org/rfc/rfc5905
- RFC 5321: Simple Mail Transfer Protocol (SMTP)
  - https://www.rfc-editor.org/rfc/rfc5321
- RFC 9051: Internet Message Access Protocol (IMAP4rev2)
  - https://www.rfc-editor.org/rfc/rfc9051
- RFC 1939: Post Office Protocol - Version 3 (POP3)
  - https://www.rfc-editor.org/rfc/rfc1939
- RFC 4253: The Secure Shell (SSH) Transport Layer Protocol
  - https://www.rfc-editor.org/rfc/rfc4253
- RFC 959: File Transfer Protocol (FTP)
  - https://www.rfc-editor.org/rfc/rfc959
- RFC 6455: The WebSocket Protocol
  - https://www.rfc-editor.org/rfc/rfc6455
- RFC 3550: RTP: A Transport Protocol for Real-Time Applications
  - https://www.rfc-editor.org/rfc/rfc3550
