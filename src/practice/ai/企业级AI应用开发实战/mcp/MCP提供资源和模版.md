# MCP 提供资源和模版

# 回顾

之前用mcp做了function tool，这是mcp最常见的用法。但是既然mcp叫模型上下文协议，必然不只是提供个function tool这么简单。

上下文总共包括以下三种：

- system提示词
- 对话记录
- tools列表

MCP 还可以提供资源和模板。

## 提供资源

### 服务端

提供资源需要用之前创建的 `server` 变量，调用 `registerResource()` 方法注册资源。该方法接收三个参数：

1. 资源名字
2. 资源定位符。注意是定位符而不是地址
3. 资源标题 `title`、描述 `description`、类型 `mimeType`
4. 方法，通过参数读取资源返回给客户端。返回的格式也要和前面一致，返回一个对象，包含 `contents` 数组对象，每个对象有 `uri` 资源地址、`blob` 资源转成的 base64 字符、`text` 资源转成的文本

    > [!warning] 注意
    > `blob` 和 `etxt` 互斥。前者一般用于图片，后者一般用于文档。

```js [mcpServer.js]
server.registerResource('pic', 'image://pic.png', {
  title: '示例图片',
  description: '示例图片',
  mimeType: 'image/png'
}, async (uri) => {
  // 读取对应资源，返回给客户端
  const url = uri.href.replace('image://', './img/')
  const buf = fs.readFileSync(url)
  return {
    contents: [
      {
        uri: 'image://pic.png',
        blob: buf.toString('base64')
      }
    ]
  }
})

server.registerResource('zd', 'text://规章制度.txt', {
  title: '规章制度',
  description: '规章制度',
  mimeType: 'text/plain'
}, async (uri) => {
  // 读取对应资源，返回给客户端
  const url = uri.href.replace('text://', './doc/')
  const buf = fs.readFileSync(url)
  return {
    contents: [
      {
        uri: 'text://规章制度.txt',
        text: buf.toString()
      }
    ]
  }
})
```

### MCP客户端

```js [mcpClient.js]
const resouceList = await client.listResources() // 列举有哪些资源
await client.readResource({
  uri: 'text://规章制度.txt' // 资源定位符
})
```

### 作用

你在一家大型ai客户端开发公司，你们公司有很多ai客户端项目。

你们这些项目都需要用到一些公用资源，比如公司的制度文档，公司的技术文档，公司的logo图片等等

起初你把这些资源copy下来，放到你的agent本地（就像我们之前做的那样）。

后来公司觉得不对，老是有团队来找公司要这些文档，logo，公司一个个给很累

而且每次文档更新，你得通知到每个团队，替换一下本地的。不然就拿到过时信息了。

所以我们是不是可以开一个公司层面的mcp服务，把这些很多团队都要用的文档，放在mcp服务里，统一用mcp服务返回呢？

## 提供模板

### 格式

::: code-group
```js
server.registerPrompt("模板名称",{
  title: "模板标题",
  description: "模板描述",
  argsSchema: {/*客户端入参schema*/ }
},
async (arg) => {
   //arg：客户端调用时发来的入参
   return {
     //messages里可以按openai规范返回一段对话记录模板列表
     messages: [
       {
         role: "user",
         content: {
           type: "text",
           text: ""
         }
       }
     ],
   };
  }
);
```
```js
//列举所有模板
const d = await client.listPrompts()
//调用某个模板
const e = await client.getPrompt({
  name: "要调用的模板名称",
  arguments: {/*额外携带的参数*/ }
})
```
:::

### 服务端

```js [mcpServer.js]
server.registerPrompt("通用上下文",{
  title: "a",
  description: "b",
  argsSchema: {
    number: z.number().default(5),
    name: z.string().describe('名字')
  }
},
async (arg) => {
  const { number, name } = arg
   return {
     messages: [
       {
         role: "system",
         content: {
           type: "text",
           text: `我叫${name}，今年${number}岁`
         }
       }
     ],
   };
  }
);
```

### MCP客户端

```js [mcpClient.js]
//列举所有模板
const d = await client.listPrompts()
//调用某个模板
const e = await client.getPrompt({
  name: "通用上下文",
  arguments: {
    name: '刀刀',
    number: 26
  }
})
```