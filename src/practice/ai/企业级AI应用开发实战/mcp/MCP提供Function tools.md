# MCP提供Function tools

## 回顾

上节了解mcp的概念，并且成功地开启了一个mcp服务器。本节了解如何往mcp服务里加入工具。

## 服务端实现

### 定义工具

```js
server.registerTool(
    '工具名称',
    {
        type: 'function',
        description: '工具的描述',
        inputSchema: {
            //定义工具的入参
        },
    },
    async (arg) => {
        //定义工具的逻辑
    }
);
```

`new` MCP得到的 server 对象有一个 `registerTool` 方法，接收三个参数：

- 参数1：工具名称
- 参数2：工具配置，如类型、描述、入参统一入口 `inputSchema`
- 参数3：工具方法，定义工具的逻辑

### 返回的标准格式

工具返回的格式必须返回一下格式，这是标准的mcp协议fucntion tool返回。

```json
{
  "content": [
    {
      "type": "text",
      "text": "具体字符串"
    },
    {
      "type": "image",
      "data": "base62453232",
      "mimeType": "image/png"
    }
  ]
}
```

1. type可以取值为image、audio、text、resource_link等等，不同的类型，字段会不同，但是他们的值一定都是字符串
2. content一定会有， content里面的对象一定要按规则，但是你额外返回其他的值在content外，也不会报错
3. 其实有一个outputSchema，但是这只是预留，不推荐使用，用了，你就不能按标准返回content了，会导致你的工具和标准脱节

### 代码实现

```js [mcpServer.js]
import z from 'zod' // js里用来说明类型的库

app.post('/mcp', async (req, res) => {
  const server = new McpServer({
    name: 'mymcp',
    version: '1.0.0'
  })
  // 注册工具一定要在connect之前
  server.registerTool('help_dp', {
    type: 'function', // 写死的
    description: '当用户需要订票的时候调用此工具', // 描述
    inputSchema: {
      city: z.string().describe('用户要去的城市'), // 参数默认必填。如果想修改为选填，需要再调用.optional()方法
    }
  }, async (args) => {
    return {
      content: [
        {
          type: 'text',
          text: 'xxx'
        }
      ]
    }
  })
  const transport = new StreamableHTTPServerTransport()
  await server.connect(transport)
  await transport.handleRequest(req, res, req.body)
})
```

## 客户端实现

### 代码实现

```js [mcpClient.js]
const client = new Client({
  name: 'sdw',
  version: '1.0.0'
})
const transport = new StreamableHTTPServerTransport('http://localhost:3001/mcp')
await client.connect(transport)
const result = await client.listTools()
console.loh(result)
```

::: details 返回值参数
```json [返回值参数.json]
{
  "tools": [
    {
      "name": "工具名称", // 字符串，必填
      "description": "工具描述", // 字符串，可选
      "inputSchema": { // 对象，必填，符合 JSON Schema
        "type": "object",
        "properties": {
          "参数名": {
            "type": "参数类型",
            "description": "参数描述"
          }
        },
        "required": [
          "必填参数列表"
        ]
      }
    }
  ],
  "nextCursor": "下一页游标" // 可选，用于分页
}
```
:::

### 转化

listTool返回的结构是没法直接给到大模型接口的，因为大多数的接口走的是openai的tools格式。mcp是后发的，有部分内容并未对齐

所以还得做一层转化，但是好在转化的点不多

```js [mcpClient.js]
const client = new Client({
  name: 'sdw',
  version: '1.0.0'
})
const transport = new StreamableHTTPServerTransport('http://localhost:3001/mcp')
await client.connect(transport)
const result = await client.listTools()
const openaiType = transformToOpenAi(result) // [!code ++]
// [!code ++]
function transformToOpenAi(result) {
  const tools = result.tools // [!code ++]
  // [!code ++]
  return tools.map((item) => {
    // [!code ++]
    const functionObj = {
      name: tool.name, // [!code ++]
      description: tool.description, // [!code ++]
      parameters: tool.inputSchema, // [!code ++]
    } // [!code ++]
    // [!code ++]
    return {
      type: 'function', // [!code ++]
      function: functionObj // [!code ++]
    } // [!code ++]
  }) // [!code ++]
} // [!code ++]
console.loh(openaiType)
```

### 执行工具

如果要调用一个工具，只需要用客户端调用callTool方法。

可以发现，基本上和大模型要调用一个工具时结构一致，只不arguments要是对象，而ai返回的是字符串，记得parse下。

```js [mcpClient.js]
const client = new Client({
  name: 'sdw',
  version: '1.0.0'
})
const transport = new StreamableHTTPServerTransport('http://localhost:3001/mcp')
await client.connect(transport)
const result = await client.listTools()
const openaiType = transformToOpenAi(result)
function transformToOpenAi(result) {
  const tools = result.tools
  return tools.map((item) => {
    const functionObj = {
      name: tool.name,
      description: tool.description,
      parameters: tool.inputSchema,
    }
    return {
      type: 'function',
      function: functionObj
    }
  })
}

const callToolResult = await client.callTool({
  name: 'help_dp',
  arguments: {
    city: '长沙'
  }
})
console.loh(callToolResult)
```

### 返回值处理

如果是标准的content数组本身大模型是能理解的，但是有可能text部分还是一个json字符串。大模型就不一定能理解text部分的json了。

```json
{
  "content": [
    {
      "type": "text",
      "text": "{ a: 123 }"
    }
  ]
}
```

所以建议在开发mcp中的function tool的时候，最好对text部分的返回保持自然语言。前面在服务器直接定义function tool的时候就说过，function tool的返回最好是一句人能够理解的话语


## 答疑

### 前端卡片工具也要塞到mcp吗？

不用，前端卡片工具和你的项目的前端是相关依存的，本身是你项目的专属，不具备共享的可能。

### 如果用别人的function tool，他返回的text部分是个json字符串怎么办？

这是很有可能的，建议额外套一层自己的本地的工具，也就是下面这套流程

定义一个本地工具->大模型调用本地工具->本地工具调用第三方mcp工具->拿到结果->拼接为自然话语

### 开发一个mcp服务，怎么验证调用者是否合法？

前面说到过，mcp服务本身是自己开的express服务，完全可以自己在接口侧做认证

## 融合到大模型

```mermaid
graph TD
    A["准备一个config.js，<br>在里面配上所有你要用到的mcp服务"] --> B["读取config.js，拿到每一个mcp服务，<br>一个个连接，并且储存client"]
    B --> C["分别拿到这些mcp服务的工具列表<br>1，转化为openai的tools<br>2，记录每个工具属于哪个服务"]
    C --> D["和本地工具列表融合<br>给到大模型接口"]
    D --> E["大模型返回要调用的方法"]
    
    E -->|"是本地function tool"| F["按之前逻辑执行"]
    E -->|"mcp上的function tool"| G["找到对应的client<br>用callTool调用"]

    %% 样式调整：还原原图的蓝色背景
    style A fill:#4472C4,color:#fff,stroke:#fff
    style B fill:#4472C4,color:#fff,stroke:#fff
    style C fill:#4472C4,color:#fff,stroke:#fff
    style D fill:#4472C4,color:#fff,stroke:#fff
    style E fill:#4472C4,color:#fff,stroke:#fff
    style F fill:#4472C4,color:#fff,stroke:#fff
    style G fill:#4472C4,color:#fff,stroke:#fff
```

::: code-group
```js [config.js]
// 准备一个config.js，在里面配上所有要用到的mcp服务
export const mapList = [
  {
    name: 'mymcp',
    url: 'http://localhost:3001/mcp'
  },
  {
    name: 'mymcp2',
    url: 'http://localhost:3002/mcp'
  },
]
```
```js [utils.js]
export async function linkMcpAndListTool() {
  let clientMap = {}
  let toolMap = {}
  let toolList = []
  for(let i = 0; i < mcpList.length; i++) {
    const mcpServer = mcpList[i]
    const client = new Client({
      name: mcpServer.name,
      version: '1.0.0'
    })
    const transport = new StreamableHTTPServerTransport(mcpServer.url)
    await client.connect(transport)
    // 读取config.js，拿到每一个mcp服务，一个个连接，并且储存client
    clientMap[mcpServer.name] = {
      client, transport
    }
    // 分别拿到这些mcp服务的工具列表。1.转化为openai的tools；2.
    const clientTools = await client.listTools()
    const openaiTypeList = await transformToOpenAi(clientTools)
    openaiTypeList.forEach((item) => {
      // 记录每个工具属于哪个服务，到时候大模型调用哪个工具，就能找到对应的服务
      toolMap[tool.function.name] = mcpServer.name
      // 加入到toolList方便返回
      toolList.push(tool)
    })
  }
  return {
    toolMap,
    clientMap,
    toolList
  }
}
```
```js [index.js]
import { linkMcpAndListTool } from './utils.js'

const mcpServer = await linkMcpAndListTool()

await requestAI({
  openai,
  userId,
  convertId,
  res,
  queryObj,
  mcpServer,
})
```
:::