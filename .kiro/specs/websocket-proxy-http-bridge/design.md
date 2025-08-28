# Design Document

## Overview

这个系统设计为一个基于mitmproxy的WebSocket代理桥接服务，它结合了mitmproxy的WebSocket拦截能力和内置HTTP服务器，实现WebSocket流量的透明代理和外部HTTP控制接口。

系统的核心架构包括：
- mitmproxy WebSocket拦截器：负责拦截和转发WebSocket消息
- HTTP API服务器：提供外部控制接口
- 连接管理器：管理活跃的WebSocket连接
- 消息路由器：处理消息的路由和转发

## Architecture

```mermaid
graph TB
    Client[原始客户端] --> Proxy[mitmproxy代理]
    Proxy --> Server[目标服务端]
    Server --> Proxy
    Proxy --> Client
    
    HTTP[外部HTTP请求] --> API[HTTP API服务器]
    API --> Manager[连接管理器]
    Manager --> Proxy
    
    Proxy --> Logger[日志记录]
    Manager --> Logger
```

### 核心组件交互流程

1. **WebSocket连接建立**：客户端连接通过mitmproxy建立到服务端
2. **连接注册**：mitmproxy将新连接注册到连接管理器
3. **消息转发**：所有WebSocket消息在客户端和服务端之间透明转发
4. **HTTP接口调用**：外部系统通过HTTP API发送消息
5. **消息注入**：HTTP API将消息通过连接管理器注入到指定WebSocket连接

## Components and Interfaces

### 1. WebSocket拦截器 (WebSocketInterceptor)

**职责**：
- 拦截WebSocket连接的建立、消息传输和关闭
- 维护客户端和服务端的连接状态
- 透明转发双向消息

**接口**：
```python
class WebSocketInterceptor:
    def websocket_start(self, flow): pass
    def websocket_message(self, flow): pass  
    def websocket_end(self, flow): pass
```

### 2. 连接管理器 (ConnectionManager)

**职责**：
- 管理活跃WebSocket连接的注册表
- 提供连接查找和消息发送功能
- 处理连接的生命周期管理

**接口**：
```python
class ConnectionManager:
    def register_connection(self, connection_id, flow): pass
    def unregister_connection(self, connection_id): pass
    def send_message(self, connection_id, message): pass
    def get_active_connections(self): pass
```

### 3. HTTP API服务器 (HTTPAPIServer)

**职责**：
- 提供RESTful HTTP接口
- 处理外部消息发送请求
- 返回连接状态信息

**API端点**：
- `POST /send` - 发送消息到指定WebSocket连接
- `GET /connections` - 获取活跃连接列表
- `DELETE /connections/{id}` - 断开指定连接

## Data Models

### WebSocket连接模型
```python
@dataclass
class WebSocketConnection:
    connection_id: str          # 连接唯一标识
    client_address: str         # 客户端地址
    server_address: str         # 服务端地址
    created_at: datetime        # 连接建立时间
    flow: mitmproxy.Flow       # mitmproxy流对象
    is_active: bool            # 连接状态
```

### HTTP请求模型
```python
@dataclass
class SendMessageRequest:
    connection_id: str         # 目标连接ID
    message: str              # 要发送的消息内容
    message_type: str = "text" # 消息类型 (text/binary)
```

## Error Handling

### 错误类型和处理策略

1. **连接不存在错误**
   - 返回HTTP 404状态码
   - 提供详细错误信息

2. **消息格式错误**
   - 返回HTTP 400状态码
   - 验证JSON格式和必需字段

3. **WebSocket连接异常**
   - 记录详细错误日志
   - 自动清理无效连接
   - 通知相关组件连接状态变化

4. **HTTP服务器错误**
   - 返回HTTP 500状态码
   - 记录服务器内部错误
   - 保持服务可用性

## Testing Strategy

### 单元测试
- 连接管理器的连接注册/注销功能
- HTTP API端点的请求处理逻辑
- 消息格式验证和错误处理

### 集成测试
- WebSocket连接的完整生命周期
- HTTP到WebSocket的消息传递
- 多连接并发处理

### 端到端测试
- 真实WebSocket客户端和服务端通信
- 外部HTTP请求的完整流程
- 错误场景的恢复机制

## Implementation Details

### 技术栈
- **mitmproxy**: WebSocket拦截和代理
- **asyncio**: 异步编程支持
- **aiohttp**: HTTP服务器框架
- **threading**: 多线程支持

### 配置参数
```python
CONFIG = {
    'proxy_port': 8999,        # mitmproxy监听端口
    'api_port': 8998,          # HTTP API端口
    'log_level': 'INFO',       # 日志级别
    'max_connections': 100,    # 最大连接数
}
```

### 部署要求
- Python 3.12
- mitmproxy库
- aiohttp库
- 网络端口8999和8998可用
