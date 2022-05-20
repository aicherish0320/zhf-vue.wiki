Proxy 对象用于创建一个对象中的代理，从而实现基本操作的拦截和自定义（如属性查找、赋值、枚举、函数、调用等）
## 语法
```js
  const p = new Proxy(target, handler)
```
### 参数
- target
  要使用 `Proxy` 包装的目标对象（可以是任意类型的对象，包括原声数组、函数、甚至另一个代理）
- handler
  一个通常以函数作为属性的对象，各属性中的函数分别定义了在执行各种操作时代理 `p` 的行为
### handler 对象的方法
`handler`对象是一个容纳一批特定属性的占位符对象。它包含有 `Proxy` 的各个捕获器（trap），所有的捕获器都是可选的。如果没有定义某个捕获器，那么就会保留对象的默认行为。

- `handler.get()`：属性读取操作的捕获器
- `handler.set()`：属性设置操作的捕获器 
- `handler.constructor`：`new`操作符的捕捉器

## 示例
当对象中不存在属性名时，默认返回值为 37
```js
    const handler = {
      get: function (obj, prop) {
        return prop in obj ? obj[prop] : 37
      }
    }
    const p = new Proxy({}, handler)
    p.a = 1
    p.b = undefined
    console.log(p.a, p.b)
    console.log('c' in p, p.c)
```
无操作转发代理
```js
    const target = {}
    const p = new Proxy(target, {})
    p.a = 37
    console.log(target.a)
```