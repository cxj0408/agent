# MCP 连接问题诊断与修复

## 当前问题

根据 `check_env.py` 的输出,发现以下问题:

1. **网络连通性**: 访问 `dashscope.aliyuncs.com` 返回 HTTP 404
2. **依赖包版本**: 部分包显示为"未知"

## 解决步骤

### 第一步:运行详细包检查

```powershell
python check_packages.py
```

这会显示所有关键依赖的确切版本号。

### 第二步:测试不同的 MCP URL

```powershell
python test_mcp_urls.py
```

这会测试多个可能的 MCP 端点 URL,找出哪个是可用的。

### 第三步:根据测试结果采取行动

#### 情况 A: 如果所有 URL 都返回 404

说明 MCP 服务路径不正确。请:

1. 登录阿里百炼控制台: https://dashscope.console.aliyun.com/
2. 查看 MCP 服务的正确端点地址
3. 在 `.env` 文件中设置正确的 URL:
   ```env
   MCP_URL=正确的MCP端点地址
   ```

#### 情况 B: 如果某个 URL 返回 401/403

说明 API Key 有问题。请:

1. 确认 API Key 是否正确复制
2. 确认 API Key 未过期
3. 确认账户有足够的配额

#### 情况 C: 如果某个 URL 可以访问(200或其他成功状态码)

1. 记录这个 URL
2. 在 `.env` 文件中设置:
   ```env
   MCP_URL=这个可用的URL
   ```

### 第四步:安装缺失的依赖

如果 `check_packages.py` 显示某些包未安装:

```powershell
pip install langchain-mcp-adapters dashscope mcp anyio python-dotenv redis
```

### 第五步:重新测试

```powershell
python test_mcp.py
```

如果成功,会显示获取到的工具列表。

### 第六步:启动应用

```powershell
streamlit run app.py
```

## 常见问题

### Q: 为什么浏览器可以访问但程序不行?

A: 可能是:
- 防火墙阻止了 Python 的网络请求
- 需要配置代理
- SSL 证书问题

### Q: 如何配置代理?

A: 在运行前设置环境变量:
```powershell
$env:HTTP_PROXY="http://your-proxy:port"
$env:HTTPS_PROXY="http://your-proxy:port"
python app.py
```

### Q: API Key 在哪里获取?

A: 
1. 访问 https://dashscope.console.aliyun.com/
2. 登录阿里云账号
3. 进入 API-KEY 管理页面
4. 创建或查看已有的 API Key

### Q: 如何确认 API Key 有效?

A: 可以使用 curl 测试:
```bash
curl -X GET "https://dashscope.aliyuncs.com/api/v1/services/aigc/text-generation/generation" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json"
```

## 联系支持

如果以上步骤都无法解决问题,请提供:
1. `python check_packages.py` 的完整输出
2. `python test_mcp_urls.py` 的完整输出
3. `python test_mcp.py` 的错误信息
