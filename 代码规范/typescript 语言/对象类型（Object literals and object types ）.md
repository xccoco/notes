TypeScript 中，可以使用对象类型快速捆绑数据：

```ts
let point: { x: number, y: number } = { x: 5, y: 2 };
```
可以把其看作一个低配版的类（class），它不能定义方法，无法继承，且会在编译后消失。

但它也确实写起来更简单，特别是在函数返回多个值时：

```ts
function div(a:number, b:number) {quotient:number, remainder:number} {
	return {
		quotient:..., //result of dividing a by b
		remainder:... //remainder after dividing a by b
	}
}
```

