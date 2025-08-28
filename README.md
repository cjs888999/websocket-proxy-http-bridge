# WebSocket代理桥接服务

一个基于mitmproxy的WebSocket代理桥接系统，能够拦截WebSocket连接，保持原始客户端与服务端的正常通信，同时提供HTTP接口，允许外部系统通过HTTP请求向原始客户端发送WebSocket消息。

## 功能特性

- ✅ **WebSocket拦截**: 使用mitmproxy拦截WebSocket连接，透明代理所有消息
- ✅ **连接管理**: 自动管理WebSocket连接的生命周期，支持多连接并发
- ✅ **HTTP API**: 提供RESTful接口用于外部系统控制
- ✅ **消息路由**: 支持将HTTP请求转换为WebSocket消息发送给指定客户端
- ✅ **详细日志**: 完整的中文日志记录，支持多级别日志输出
- ✅ **错误处理**: 完善的错误处理和异常恢复机制
- ✅ **配置灵活**: 支持命令行参数和配置文件
- ✅ **监控统计**: 内置系统监控和性能统计

## 系统架构

```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│   原始客户端  │◄──►│  mitmproxy   │◄──►│  目标服务端   │
└─────────────┘    │   代理服务    │    └─────────────┘
                   └──────┬───────┘
                          │
                   ┌──────▼───────┐
                   │ 连接管理器     │
                   └──────┬───────┘
                          │
┌─────────────┐    ┌──────▼───────┐
│  外部HTTP   │◄──►│ HTTP API     │
│   请求      │    │   服务器      │
└─────────────┘    └──────────────┘
```

## 快速开始

### 1. 安装依赖

```bash
pip install mitmproxy aiohttp
```

### 2. 启动服务

```bash
# 使用默认配置启动
python websocket_proxy_bridge.py

# 指定端口启动
python websocket_proxy_bridge.py --proxy-port 8080 --api-port 8081

# 使用配置文件
python websocket_proxy_bridge.py --config config.json
```

### 3. 配置客户端代理

将WebSocket客户端配置为使用HTTP代理：
- 代理地址: `127.0.0.1:8999` (默认)
- 支持HTTP和HTTPS代理

### 4. 使用HTTP API

```bash
# 查看活跃连接
curl http://127.0.0.1:8998/connections

# 发送消息到指定连接
curl -X POST http://127.0.0.1:8998/send \
  -H "Content-Type: application/json" \
  -d '{"connection_id": "连接ID", "message": "Hello WebSocket!"}'

# 健康检查
curl http://127.0.0.1:8998/health
```

## 配置选项

### 命令行参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `--proxy-port` | 8999 | mitmproxy监听端口 |
| `--api-port` | 8998 | HTTP API端口 |
| `--host` | 127.0.0.1 | 服务器绑定地址 |
| `--log-level` | INFO | 日志级别 (DEBUG/INFO/WARNING/ERROR) |
| `--max-connections` | 100 | 最大WebSocket连接数 |
| `--config` | - | 配置文件路径 |
| `--create-config` | - | 创建默认配置文件 |

### 配置文件示例

```json
{
  "proxy_port": 8999,
  "api_port": 8998,
  "log_level": "INFO",
  "max_connections": 100,
  "host": "127.0.0.1"
}
```

## HTTP API 接口

### 1. 健康检查
```http
GET /health
```

响应示例:
```json
{
  "status": "healthy",
  "active_connections": 3,
  "timestamp": "2024-01-01T12:00:00"
}
```

### 2. 获取连接列表
```http
GET /connections
```

响应示例:
```json
{
  "success": true,
  "count": 2,
  "connections": [
    {
      "connection_id": "uuid-1234",
      "client_address": "192.168.1.100:54321",
      "server_address": "example.com:443",
      "created_at": "2024-01-01T12:00:00",
      "is_active": true
    }
  ]
}
```

### 3. 发送消息
```http
POST /send
Content-Type: application/json

{
  "connection_id": "uuid-1234",
  "message": "Hello WebSocket!",
  "message_type": "text"
}
```

响应示例:
```json
{
  "success": true,
  "message": "Message sent successfully",
  "connection_id": "uuid-1234"
}
```

### 4. 断开连接
```http
DELETE /connections/{connection_id}
```

响应示例:
```json
{
  "success": true,
  "message": "Connection disconnected successfully",
  "connection_id": "uuid-1234"
}
```

## 测试工具

项目包含完整的测试工具套件：

### 1. WebSocket测试服务器
```bash
python test_websocket_server.py --host 127.0.0.1 --port 8765
```

### 2. WebSocket测试客户端
```bash
python test_websocket_client.py --url ws://127.0.0.1:8765
```

### 3. HTTP API测试工具
```bash
# 综合测试
python test_http_api.py --api-url http://127.0.0.1:8998

# 单项测试
python test_http_api.py --test-type health
python test_http_api.py --test-type connections
```

### 4. 集成测试运行器
```bash
# 基本功能测试
python run_tests.py --test-type basic

# 完整测试套件
python run_tests.py --test-type all
```

## 使用场景

1. **WebSocket消息注入**: 通过HTTP接口向WebSocket客户端注入消息
2. **流量监控**: 监控和记录WebSocket通信内容
3. **调试工具**: 用于WebSocket应用的调试和测试
4. **消息广播**: 向多个WebSocket连接广播消息
5. **协议转换**: HTTP到WebSocket的协议桥接

## 日志文件

- `websocket_proxy.log`: 详细的运行日志
- `websocket_proxy_errors.log`: 错误日志

## 注意事项

1. **代理配置**: 客户端需要配置HTTP代理才能被拦截
2. **HTTPS支持**: 对于WSS连接，可能需要安装mitmproxy的CA证书
3. **性能考虑**: 大量并发连接时注意调整`max_connections`参数
4. **安全性**: 生产环境使用时请考虑访问控制和认证

## 故障排除

### 常见问题

1. **连接无法建立**
   - 检查代理配置是否正确
   - 确认端口未被占用
   - 查看日志文件获取详细错误信息

2. **消息发送失败**
   - 确认连接ID是否正确
   - 检查连接是否仍然活跃
   - 验证消息格式是否正确

3. **性能问题**
   - 调整最大连接数限制
   - 检查系统资源使用情况
   - 考虑使用更高性能的服务器

### 调试模式

启用DEBUG日志级别获取详细信息：
```bash
python websocket_proxy_bridge.py --log-level DEBUG
```

## 许可证

本项目采用MIT许可证。

## 贡献

欢迎提交Issue和Pull Request来改进这个项目。

## 更新日志

### v1.0.0
- 初始版本发布
- 支持WebSocket拦截和HTTP API
- 完整的测试套件
- 详细的中文文档和注释