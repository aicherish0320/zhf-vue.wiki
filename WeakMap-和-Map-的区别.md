## 垃圾回收机制
我们知道，程序运行中会有一些垃圾数据不再使用，需要及时释放出去，如果我们没有及时释放，这就是内存泄漏

JS 中的垃圾数据都是由垃圾回收（Garbage Collection，缩写为 GC）器自动回收的，不需要手动释放，它是如何做的呢？

很简单，JS引擎中有一个后台进程称为垃圾回收器，它监视所有对象，观察对象是否可被访问，然后按照固定的时间间隔周期性的删除掉那些不可访问的对象即可

现在各大浏览器通常采用的垃圾回收有两种方法：
- 引用计数
- 标记清除

## 引用计数
最早最简单的垃圾回收机制，就是给一个占用物理空间的对象附加一个引用计数器，当有其它对象引用这个对象时，这个对象的引用计数加一，反之解除时就减一，当该对象引用计数为0时就会被回收。

该方式很简单，但会引起内存泄漏：
```js
// 循环引用问题
function temp() {
  var a = {}
  var b = {}
  a.o = b
  b.o = a
}
```
这种情况下每次调用`temp`函数，a 和 b的引用计数都是2，会使这部分内存永远不会被释放，即内存泄漏。

## 标记清除
V8中主垃圾回收器就采用标记清除法进行垃圾回收。主要流程如下：
- 标记：遍历调用栈，看老生代区域堆中的对象是否被引用，被引用的对象标记为活动对象，没有被引用的对象标记为垃圾数据
- 垃圾清理：将所有垃圾数据清理掉

在开发过程中，如果我们想要让垃圾回收器回收某一个对象，就将对象的引用直接设置为 null
```js
var a = {} // {} 可访问，a 是其引用
a = null // 引用设置为 null，{} 将会被从内存里清理出去
```

但如果一个对象被多次引用时，例如作为另一个对象的键、值或子元素，将该对象引用设置为 null 时，该对象是不会被回收的，依然存在
```js
var a = {}
var arr = [a]
a = null
console.log(arr)
// [{}]
```

如果作为 Map 的键呢？
```js
    var a = {}
    var map = new Map()
    map.set(a, 'Hello')
    a = null
    console.log(map.keys())
    console.log(map.values())
```
如果想让 a 置为 null 时，该对象被回收，该怎么做呢？

## weakMap vs Map
ES6 考虑到了这一点，推出了：WeakMap。它对于值的引用都是不计入垃圾回收机制的。所以名字里面才会有一个 Weak，表示这是弱引用（对对象的弱引用是指该对象应该被 GC 回收时不会阻止 GC 的回收行为）

Map 相当于 WeakMap
- Map 的键可以是任意类型，WeakMap只接受对象作为键
- Map 的键实际上是跟内存地址绑定的，只要内存地址不一样，就视为两个键：WeakMap 的键是弱引用，键所指向的对象可以被垃圾回收，此时键是无效的
- Map 可以被遍历，WeakMap 不能被遍历

#### 通过`process.memoryUsage`测试
```js
global.gc()

function usedSize() {
  const used = process.memoryUsage().heapUsed
  return Math.round((used / 1024 / 1024) * 100) / 100 + 'M'
}

console.log(usedSize())

var map = new Map()
// var map = new WeakMap()
var b = new Array(5 * 1024 * 1024)

map.set(b, 1)

global.gc()
console.log(usedSize())

b = null
global.gc()

console.log(usedSize())
```
## WeakMap
WeakMap 对象是一组健值对的集合，其中的键是弱引用对象，而值可以是任意。

注意，WeakMap 弱引用的只是键名，而不是键值。键值依然是正常引用。