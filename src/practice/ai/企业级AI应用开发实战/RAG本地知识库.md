# RAG本地知识库

## 前情提要

假设公司需要开发一个公司内部使用的助手ai。

既然是公司专属的，那么肯定需要知道公司内部的内容，如员工信息、考勤制度、绩效方案、开发技术等等。

把公司的各种信息，做成文档都给到ai的system上下文里，这样公司就能知道公司很多信息，从而精准做出回答。

但是一收集，发现公司各种文档大大小小50多篇，洋洋洒洒一百万字，要是全部作为上下文，每次提问给到ai，token直接爆炸。

实际上，用户每次提问其实只和少数几个本地文档有关，比如请假，只需要把请假相关的文档给ai；再比如绩效，只需要把绩效的文档给ai。

## 过程

### 读取文档转字符串

```js [utils.js]
export async function readFileToText(path) {
  const result = fs.readFileSync(path)
  return result
}
export async function readDocToText(path = './doc') {
  const result = await fs.readdirSync(path) // 直接读整个目录
  for(let i = 0; i < result.length; i++) {
    // 读取每一个文件，读取为文本
    const filename = result[i]
    const filePath = './doc/' + filename
    const file = await readFileToText(filePath)
    return file
  }
}
```

> [!info] 提示
> 这个只做了最简单的txt文档，但实际工作中还会出现excel文档、word文档等，所以读取不是简单的fs读取，需要使用对应的库去读取。

### 切割文档内容

切割方案：
1. 直接按长度切，比如固定每10个字符切一刀

    不行，容易把完整语义的句子切断

2. 用库 @langchain/textsplitters

    设定分隔符以及重叠，最大程度保证语义完整

::: code-group
```js [utils.js]
import { RecursiveCharacterTextSplitter } from '@langchain/textsplitters' // [!code ++]

export async function readDocToText(path = './doc') {
  const result = await fs.readdirSync(path) // 直接读整个目录
  const docArr = [] // [!code ++]
  for(let i = 0; i < result.length; i++) {
    // 读取每一个文件，读取为文本
    const filename = result[i]
    const filePath = './doc/' + filename
    const file = await readFileToText(filePath)
    docArr.push(file) // [!code ++]
  }
  return docArr // [!code ++]
}
// [!code ++]
export async function spiltDoc(docText) {
  // [!code ++]
  const spliter = new RecursiveCharacterTextSplitter({
    chunkSize: 100, // 最大容量 // [!code ++]
    chunkOverlap: 20, // 允许重叠的字符数，允许重叠越多，完整性越大 // [!code ++]
    separators: ['\n\n', '\n', '.', '。', ',', '，', ' '], // 分割符优先级，优先到哪个分隔符分割，越靠前优先级越高 // [!code ++]
  }) // [!code ++]
  const chunks = await spliter.splitText(docText) // [!code ++]
  return chunks // [!code ++]
} // [!code ++]
```
```js [text.js]
import { readDocToText, spiltDoc } from './utils.js'

const arr = await readDocToText()
for (let i = 0; i < arr.length; i++) {
  const resultArr = await spiltDoc(arr[i])
  console.log(resultArr)
}
```
:::

### 文本转化向量存入向量数据库

```js [text.js]
import { readDocToText, spiltDoc } from './utils.js'

const arr = await readDocToText()
for (let i = 0; i < arr.length; i++) {
  const resultArr = await spiltDoc(arr[i])
  for (let j = 0; j < resultArr.length; j++) {
    const text = resultArr[j]
    await storeIn(text)
  }
}
```

### 收到提问找出相关文档，把文档作为system上下文给到大模型

::: code-group
```js [utils.js]

```
:::