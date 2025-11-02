TypeScript 的编译实质上采用的是 JavaScript 的编译器，所以我们要先将文件转换为 JavaScript 的格式：

```
tsc your-file.ts
```

然后再使用 Node.js 运行 JavaScript 文件

```
node your-file.js
```
