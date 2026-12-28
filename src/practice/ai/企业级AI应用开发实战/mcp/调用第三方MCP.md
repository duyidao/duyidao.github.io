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

::: code-group
```js [config.js]
const API_KEY = 'sk-efbe14c385924da8a9fa7df804d73e0e'
export const mcpList = [
  {
    name: "mymcp",
    type: "streamablehttp",
    url: " http://localhost:3001/mcp"
  },
  {
    url: "http://localhost:3002/mcp",
    type: "streamablehttp",
    name: "mymcp2"
  },
  {
    name: "web_search",
    type: "sse",
    url: "https://dashscope.aliyuncs.com/api/v1/mcps/WebSearch/sse",
    header: {
      'Authorization': `Bearer ${API_KEY}`
    }
  },
  {
    name: "chrome-devtools",
    type: "stdio",
    commandArg: {
      command: "npx",
      args: ["chrome-devtools-mcp@latest"]
    }
  }
]
```
```js [utils.js]
export async function linkMcpAndListTool() {
    let clientMap = {}
    let toolMap = {}
    let toolList = []
    for (let i = 0; i < mcpList.length; i++) {
        const mcpServer = mcpList[i];
        const { type, header = {}, commandArg = {} } = mcpServer
        const client = new Client({
            name: "mcp" + i,
            version: "1.0.0"
        });
        let transport = null;
        if (type === 'streamablehttp') {
            transport = new StreamableHTTPClientTransport(mcpServer.url, {
                requestInit: {
                    headers: header
                }
            });
        } else if (type === 'sse') {
            transport = new SSEClientTransport(new URL(mcpServer.url), {
                requestInit: {
                    headers: header
                }
            })
        } else if (type === 'stdio') {
            transport = new StdioClientTransport(commandArg)
        }

        await client.connect(transport)
        //1，用服务名字储存client
        clientMap[mcpServer.name] = {
            client, transport
        }
        const openaiTypeList = transformToOpenAi(await client.listTools())
        openaiTypeList.forEach((tool) => {
            //记录每一个工具它对应的服务名字，到时候大模型说要调用哪个工具，用工具明就能找到对应的服务client
            toolMap[tool.function.name] = mcpServer.name
            //加入到toolList方便return
            toolList.push(tool);
        })

    }
    return {
        clientMap,
        toolMap,
        toolList
    }
}
```
:::

## 展望

我们见识到了现在如雨后春笋的mcp市场

未来的很多的企业都会开发自己的mcp提供到市场上，就像当年他们开发app一样

未来可能app的终极形态，是一个超大的ai agent，他支持你拓展各种mcp或者skills。你作为开发者，就是去开发各种mcp，就像今天开发web和app一样

未来开发mcp和skills去市场上开源收赞助或者收费使用也是一门生意
