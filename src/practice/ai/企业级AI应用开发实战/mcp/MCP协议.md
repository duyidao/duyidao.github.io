# MCP 协议

## 引言

### 思考

在之前做了function tool和rag，来试想下面一个场景

假设开发了一个搜索公司员工信息的function tool。

查员工信息的这个操作很常见，公司其他的ai也想用用这个function tool。不想重复开发

问题来了，他们是直接复制代码过去吗？

### 解决方案


首先单独起一个http服务，function tool的列表和function tool对应的逻辑操作都写在这个服务上。

准备两个接口，listTool-用来获取到所有的工具，callTool-执行指定的工具。

这样就能把function tool独立出来作为一个服务，这样别人不就可以直接发请求就可以使用到事先准备好的function tool吗？

```js [httpdemo.js]
app.get('/listTool', (req, res) => {
  res.json(toolList)
})

app.post('/callTool', async (req, res) => {
  const { toolname, arg } = res.body
  cosnt result = await toolHandleMap[toolname]?.(arg)
  res.json(result)
})
```

### 进阶问题

随着公司的规模越来越大，公司很多ai应用之间都会彼此借用function tool。于是就产生了一些问题：

不用团队的定义服务和接口返回的格式不一样，使用者得频繁的处理数据，把别的团队的返回格式转化为适合本地项目的格式。

> 那是不是可以约定一个规范？大家按统一的格式做服务器，按统一的格式输入和返回？

## MCP

这种统一的格式就是mcp协议。协议协议，就是大家商量好都按一种规则。

所以mcp说白了不是什么新技术，是一种大家共同的协定。大家按一种规则定义http服务器，做function tool和RAG等与上下文有关的内容。所以mcp中文全名叫做模型上下文协议

mcp说白了就是一个http服务，只不过约定了共同规范而已。用来返回开发客户端所需要提供给大模型的上下文

### 实现方式

库 @modelcontextprotocol/sdk

做mcp要构建一个mcp服务和mcp客户端，两个都可以通过@modelcontextprotocol/sdk库构建

@modelcontextprotocol/sdk只是提供协议，不提供http服务，得自己用nodejs开http服务

### 起服务流程

```mermaid
graph TD
    A["mcp客户端请求/mcp接口"] -->|"实际上是请求到了<br>express服务"| B["express定义一个http<br>服务并准备一个接口/mcp"]
    B -->|"接口里把req和res传递"| C["连上了transport的server"]
    
    C --> D["引入McpServer类<br>并且实例化"]
    D --> E["设置好function tool等"]
    E --> F["在引入McpTransport类<br>并实例化"]
    F --> G["得到transport对象"]
    G -->|"调用connect方法，连接"| C
    
    C -->|"返回mcp执行结果"| A

    %% 设置红色文字样式
    style C color:red,stroke:red
```
```js [mcpServer.js]
import express from 'express'
import cors from 'cors'
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js'
import { StreamableHTTPServerTransport } from '@modelcontextprotocol/sdk/server/streamableHttpServerTransport.js'

const app = express()

app.use(cors())
app.use(express.json())

app.post('/mcp', (req, res) => {
  const server = new McpServer({
    name: 'mymcp',
    version: '1.0.0'
  })
  // 基于server对象，设置function tool之类的上下文
  const transport = new StreamableHTTPServerTransport()
  await server.connect(transport) // 异步，要等待它连接
  await transport.handleRequest(req, res, req.body) // 把req和res传递，返回mcp执行结果
})

app.listen(3001, () => {
  console.log('start at http://localhost:3001')
})
```
### 客户端流程
```mermaid
graph TD
    A["创建一个ClientTransport，<br>url设置为我们上面定义的\mcp这个地址"]
    B["创建一个Client对象"]
    
    B -->|"调用connect方法连接"| A
    
    A --> C["一个连上了transport的<br>Client对象"]
    B --> C
    
    C --> D["调用方法请求mcp的各种东西<br>比如listTools获取到function tool列表<br>callTool调用某个具体的function tool"]

    %% 设置红色文字样式
    style C color:red,stroke:red
```
```js [mcpClient.js]
import { Client } from '@modelcontextprotocol/sdk/server/mcp.js'
import { StreamableHTTPServerTransport } from '@modelcontextprotocol/sdk/server/streamableHttpServerTransport.js'

const client = new Client({
  name: 'sdw',
  version: '1.0.0' // 注意版本要和server的一致
})
// 创建一个ClientTransport，url设置为上面定义的\mcp这个地址
const transport = new StreamableHTTPServerTransport('http://localhost:3000/mcp')
await client.connect(transport) // 连上transport的client对象
```

本质上还是发http请求，因此调试的时候，可以通过fetch拦截一下，查看它发送了什么东西。

### mcp服务的两种方式

上述的方法其实是mcp的最新方案，streamhttp方案，但是还有另一种sse方案。这是比较早期的mcp规范，但是现在依然有很多mcp在用。

- streamHttp

    ```mermaid
    graph TD
        C["后续的调用工具，列举工具都请求同一个接口"]
        A["调用者长连接到服务器"]
        B["建立一个接口，假设接口地址为<br>/api（一般不用sse结尾）"]

        %% 连线关系
        A --> C
        C --> B
        A --> B
        B -->|"长连接"| A

        %% 样式调整：还原原图的深蓝色背景和白色文字
        style A fill:#4472C4,color:#fff,stroke:#fff
        style B fill:#4472C4,color:#fff,stroke:#fff
        style C fill:#4472C4,color:#fff,stroke:#fff
    ```

- sse

    ```mermaid
    graph TD
        Top["用第一次请求返回的地址，再次发一个请求<br>比如请求api\\message?sessionId=12asdasd<br>body携带参数说明要调用某个工具"]
        
        Left["调用者请求到接口"]
        Right["做一个流式返回接口<br>（一般以sse结尾）<br>假设为api\\sse"]
        
        Mid["通过之前的长连接返回结果"]
        
        Bottom["建立sse长连接，并返回一个endpoint<br>一般长这样<br>api\\message?sessionId=12asdasd"]
        
        %% 连线关系
        Left --> Top
        Top --> Right
        Left --> Right
        Right --> Bottom
        Bottom -->|"长连接"| Left
        Mid --> Left
        
        %% 样式调整：还原原图颜色
        %% 深蓝色节点 (Top, Mid, Bottom)
        style Top fill:#4472C4,color:#fff,stroke:#fff
        style Mid fill:#4472C4,color:#fff,stroke:#fff
        style Bottom fill:#4472C4,color:#fff,stroke:#fff
        
        %% 浅蓝色节点 (Left, Right)
        style Left fill:#5B9BD5,color:#fff,stroke:#fff
        style Right fill:#5B9BD5,color:#fff,stroke:#fff
    ```

    > sse方案虽然是老方案，但是很多存量市场还是这个方案，比如阿里云的mcp市场都是sse，还是得知道这类mcp是怎么工作的。
