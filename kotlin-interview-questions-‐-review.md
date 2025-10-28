## ✅ lateinit & by lazy 完整对比⚡

lateinit 只能 var, 不可为 null, 手动稍后赋值, Android View / DI（需要先创建对象）,未初始化会抛异常
val by lazy {} 只能 Val, 不可为 null, 第一次访问时自动计算, 重成本对象或计算（避免浪费）,一定已初始化
lateinit 适用于必须之后赋值但在使用前一定会完成初始化的对象。
lazy 则用于昂贵对象的延迟构建执行，只执行一次。


## ✅ inline function — 高级但高频问法！
📌 一句话概念

编译器会把函数体展开到调用处 → 没有真正的函数调用

📌 为啥？
✅ 消除高阶函数带来的开销
✅ 避免创建 lambda 对象
✅ 在多次调用的小函数上性能受益明显

```
inline fun runTwice(block: () -> Unit) {
    block()
    block()
}
```

noinline → 不想被 inline 的 lambda
crossinline → 禁止 return 跳出外层


