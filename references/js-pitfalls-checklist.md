# JS 常见陷阱检查清单

## isNaN 陷阱
- 任何使用 `isNaN()` 的地方，先确认变量初始值不会是 `null` 或 `undefined`
  - `isNaN(null) === false` → 会误判 null 为有效数字
  - `isNaN(undefined) === true` → 看起来对了，但语义不清晰
- **优先做法**：
  - 判空：`变量 !== null && 变量 !== undefined`
  - 判数字：`typeof 变量 === 'number'`
  - 综合：`Number.isFinite(变量)`（ES6 推荐）

## 浮点数/进制陷阱
- 检查 `.toFixed()`、`parseFloat()`、`parseInt()` 的参数是否被误写
  - ❌ 错误写法：`toFixed(4/2)` → 实际上是 `toFixed(2)`，但优先放外面
  - ✅ 正确写法：`(数值 / 2).toFixed(4)` 或 `(num / 2).toFixed(2)`
- 检查 parseInt 是否遗漏了 radix 参数
  - ❌ `parseInt("08")` → 旧引擎可能当成八进制
  - ✅ `parseInt("08", 10)` → 明确指定十进制

## 类型转换陷阱
- `==` 是否该用 `===` 代替？
- 字符串 + 数字是否意外拼接而不是相加？
- 数组/对象的引用传递是否有副作用？
- `0` / `""` / `null` / `undefined` 的布尔判断是否精确？

## 异步陷阱
- Promise 链是否有未捕获的 reject？
- async/await 是否有遗漏的 try-catch？
- setTimeout/setInterval 回调中是否有过时闭包引用？
