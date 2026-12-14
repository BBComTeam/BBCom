# BBCom MCP Server 安装指南

## 安装并连接

1. 下载或克隆 [BBCom 仓库](https://github.com/BBComTeam/BBCom)，保留完整的 `bbcom-mcp` 目录。安装 [uv](https://docs.astral.sh/uv/) 或使用 Python 3.10 及以上版本。
2. 启动 BBCom。在终端模式中选择 TCP 服务器，监听 `127.0.0.1` 和一个空闲端口，启用镜像并连接。镜像可以控制设备和写入文件，请仅允许可信客户端访问。终端及其他 Plus 功能需要相应授权。
3. 配置支持 stdio 的 MCP 客户端，更新后重启 MCP 服务。使用 Python 直接启动的方法见[英文指南](README.md#configuration)。

## CodeBuddy 配置

在 `~/.codebuddy/mcp.json` 中添加：

```json
{
  "mcpServers": {
    "bbcom": {
      "type": "stdio",
      "command": "uv",
      "args": ["--directory", "<bbcom-mcp-path>", "run", "bbcom-mcp"],
      "description": "BBCom Serial Communication MCP Server"
    }
  }
}
```

将 `<bbcom-mcp-path>` 替换为 bbcom-mcp 目录的实际路径。

## 常用工具

| 工具 | 说明 |
|------|------|
| `bbcom_capabilities` | 查询当前实例支持的操作及参数 |
| `bbcom_protocol_templates` / `bbcom_protocol_start` | 获取模板，启动串口传输，可指定启动指令和设备路径 |
| `bbcom_protocol_status` / `bbcom_protocol_wait` / `bbcom_protocol_cancel` | 按会话查询、等待、取消 |
| `bbcom_logs` / `bbcom_notes` / `bbcom_waveform` | 读取日志，操作笔记、波形标记和图表 |
| `bbcom_status` | 查询 BBCom 连接状态 |
| `bbcom_list_ports` | 列出可用串口 |
| `bbcom_get_config` | 获取当前配置 |
| `bbcom_set_baud_rate` | 设置波特率 |
| `bbcom_set_display_mode` | 设置显示模式 (ASCII/HEX) |
| `bbcom_connect` | 连接串口（通过 Mirror TCP 控制命令） |
| `bbcom_disconnect` | 断开串口连接 |
| `bbcom_set_signals` | 设置 RTS/DTR 控制信号 |
| `bbcom_set_serial_config` | 设置完整串口配置（数据位/校验/停止位/流控） |
| `bbcom_mirror_status` | 查询镜像模式状态 |
| `bbcom_mirror_read` | 读取镜像数据（支持 raw 模式获取原始串口字节） |
| `bbcom_mirror_send` | 发送数据到串口（支持 raw 模式发送精确字节） |
| `bbcom_mirror_send_and_read` | 发送并读取响应（支持 raw 模式） |
| `bbcom_mirror_read_until` | 读取直到匹配条件（支持 raw 模式） |
| `bbcom_mirror_send_and_read_until` | 发送并读取直到匹配条件（支持 raw 模式） |
| `bbcom_mirror_monitor` | 监控串口数据流（支持 raw 模式） |
| `bbcom_serial_status` | 查询串口详细状态 |

## Raw 模式

所有 Mirror 读写工具都支持 `raw` 参数。当 `raw=True` 时：

- **读取**：返回原始串口字节（hex 格式），不含 BBCom 添加的方向标签、时间戳、delta time 或额外换行符。实现串口到 TCP Mirror 的 1:1 映射。
- **发送**：发送精确字节，不添加换行符后缀。配合 `hex_data=True` 可发送二进制数据（如 `"AA BB CC"` 发送字节 0xAA, 0xBB, 0xCC）。

### Raw 模式典型场景

- **二进制协议通信**：发送/接收精确的二进制帧
- **固件烧录**：通过串口发送固件数据块
- **协议分析**：捕获原始字节流进行分析
- **ESP32 操作**：配合 `bbcom_set_signals` 实现下载模式切换和固件烧录

## 验证安装

先调用 `bbcom_status` 确认镜像状态，再调用 `bbcom_capabilities` 查看 `result.operations`。应用与 MCP 可以独立更新，请以实际返回的操作和参数为准。

MCP 1.3.0 配合新版 BBCom v2.1.1 提供以下选项。

- `bbcom_protocol_start` 的 `startup_header` 可填 `xsnd {target}`，`target` 填设备路径，`path` 填电脑端路径。默认在新行发送指令。设备已经准备好时，省略启动指令和目标参数。
- `bbcom_notes` 的 `configure` 操作可传 `{"fourClicks":true}` 选择四击插入。用 `status` 读取笔记的 `key`，再向 `marker` 传 `{"key":"实际键值","visible":false}` 隐藏该笔记的波形标记。此操作只改变本机显示偏好。

更多示例见[工具和 CLI 指南](FEATURES.md)。
