# 协议发现结果

> **输入描述**：数据库常用协议
> **范围**：数据库客户端/服务器通信协议（约 4 项）

## 建议协议清单（按优先级）

### 1. PostgreSQL Frontend/Backend Protocol
- **摘要**：PostgreSQL 客户端与服务器之间的消息式通信协议，支持 TCP/IP 与 Unix 域套接字。
- **类型**：binary
- **典型传输**：TCP
- **默认端口**：5432
- **标准组织**：PostgreSQL

### 2. MySQL Client/Server Protocol
- **摘要**：MySQL 客户端与服务器之间的协议，包含连接握手、认证与命令执行阶段。
- **类型**：binary
- **典型传输**：TCP
- **默认端口**：3306
- **标准组织**：MySQL

### 3. MongoDB Wire Protocol
- **摘要**：MongoDB 客户端与服务器之间的 socket 请求/响应协议。
- **类型**：binary
- **典型传输**：TCP
- **默认端口**：27017
- **标准组织**：MongoDB

### 4. Redis RESP (Redis Serialization Protocol)
- **摘要**：Redis 客户端与服务器之间的序列化协议，支持 RESP2/RESP3。
- **类型**：text
- **典型传输**：TCP
- **默认端口**：N/A
- **标准组织**：Redis

---

## 参考资料（官方规范）

- PostgreSQL Frontend/Backend Protocol
  - https://www.postgresql.org/docs/current/protocol.html
- MySQL Client/Server Protocol
  - https://dev.mysql.com/doc/dev/mysql-server/latest/PAGE_PROTOCOL.html
- MongoDB Wire Protocol
  - https://www.mongodb.com/docs/manual/reference/mongodb-wire-protocol/
- Redis RESP Protocol Specification
  - https://redis.io/docs/latest/develop/reference/protocol-spec/
- IANA Service Name and Port Number Registry
  - https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml
