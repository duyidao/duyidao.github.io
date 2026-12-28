# 调用第三方 MCP

## 回顾

之前学会了mcp开发各种东西，但是有的时候要做的事情，市场上已经有现成的mcp了，没要重复开发，还不一定能开发出来

## MCP 市场

mcp市场上主要有这些来源

1. 各大厂商的mcp市场，比如阿里云的mcp市场，[火山引擎的mcp市场](https://www.volcengine.com/ats)
2. 开放的[mcp市场](https://mcpmarket.cn/)，也有一些脱离厂商的自由mcp社区。
3. 一些大厂自己的mcp ，比如谷歌就有他的[chrome devtool mcp](https://modelscope.cn/mcp)。是作为一个npm包的

## 调用市场 MCP

```mermaid
flowchart LR
    A["找到你要的mcp，<br>查看mcp的介绍"] -->|sse| B["用SSEClientTransport连接"]
    A -->|本地| C["用StdioClientTransport连接"]
    A -->|streamable| D["用<br>streamableHTTPTransport<br>连接"]
```

## 示例代码

```js [test.js]
import { Client } from "@modelcontextprotocol/sdk/client/index.js"

import { SSEClientTransport } from "@modelcontextprotocol/sdk/client/sse.js"
const API_KEY = 'sk-efbe14c385924da8a9fa7df804d73e0e'
const mcpurl = 'https://dashscope.aliyuncs.com/api/v1/mcps/WebSearch/sse'
const client = new Client({
  name: "sdw",
  version: "1.0.0"
});
const transport = new SSEClientTransport(new URL(mcpurl), {
  requestInit: {
    headers: {
      'Authorization': `Bearer ${API_KEY}` // 并不是所有的api key 都放在headers里，以官方文档为准
    }
  }
})

await client.connect(transport);
// const res = await client.listTools();
const res = await client.callTool({
  name: "bailian_web_search",
  arguments: {
    query: "北京天气如何"
  }
})
console.log(res);
```