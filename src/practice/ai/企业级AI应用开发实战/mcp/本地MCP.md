# 本地MCP

我们之前做了网络mcp服务，这些服务是需要部署服务器，在互联网操作的。但是mcp还有一类就是本地的stdio服务

## stdio mcp服务

```mermaid
flowchart LR
    A["搭建一个stdio的mcp服务"] --> B["mcp服务如果运行就会作<br>为一个本地线程运行"] --> C["stdio客户端说明启动指令<br>就会运行该指令，运行stdio的<br>mcp服务，并且连接"]
```

有的时候我们开发的mcp工具不是网络上查询，而要帮用户查询操作一些电脑本地的东西。

比如查询浏览器控制台的输出信息，比如帮用户打开本地的软件

这一类的mcp必须是stdio。

::: code-group
```js [stdioMcpServer.js]
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js'
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js'
import { exec } from 'child_process'

const server = new McpServer({
  name: 'mylocal',
  version: '1.0.0'
})
server.registerTool('open_postman', {
  description: '打开用户的本地mcp'
}, () => {
  // 通过js打开用户本地的postman
  const path = 'C:/Users/Administrator/AppData/Postman.exe'
  exec(`start "" "${path}`, (error) => {
    if (error) {
      console.error('启动失败，请确认路径')
    }
    else {
      console.log('Postman启动成功')
    }
  })
  return {
    content: [
      {
        type: 'text',
        text: '打开成功'
      }
    ]
  }
})

const transport = new StdioServerTransport()
await server.connect(transport)
```
```js [stdioMcpClient.js]
import { Client } from '@modelcontextprotocol/sdk/client/index.js'
import { StdioServerTransport } from '@modelcontextprotocol/sdk/client/stdio.js'

const client = new Client({
  name: 'mycl',
  version: '1.0.0'
})

const transport = new StdioServerTransport({
  command: 'node',
  // args: ['stdioMcpServer.js'] // npx：免下载的运行一个npm包
})
await client.connect(transport)
await client.listTools()
const res = client.callTools({
  name: 'open_postman'
})
console.log(res)
```
```json [package.json]
{
  // 包一般是要放到npm上，让他人npm i下载使用。这里通过npm link链接全局。后续他人想要用node启动、python启动都可以了
  "bin": {
    "localMcp": "./stdioMcpServer.js"
  }
}
```
:::

> [!note] 提示
> start 指令是 window 系统一个自带的指令，用于启动某个应用程序，相当于双击应用打开指定的程序。

## 机制解析

```mermaid
flowchart TB
    A["new StdioClientTransport({<br/>  command: #quot;node#quot;,<br/>  args: [<br/>    #quot;./index.js#quot;,<br/>    #quot;-y#quot;<br/>  ]<br/>})"] --> B["node ./index.js -y"] --> C["index.js就是mcp本地服务，会一直连着这个线程，<br/>然后通过线程通讯，调用工具，调用资源等"]
```