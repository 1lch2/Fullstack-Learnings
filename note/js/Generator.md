# Generator （生成器）

Generator 允许定义一个潜在的无限数据结构，并且只有在需要时才会计算值。

语法：`*function`。

调用生成器函数时，它不会立即执行代码，而是返回一个特殊的迭代器对象，称为生成器。通过调用生成器的 next() 方法，可以逐步执行生成器函数，直到遇到 `yield` 关键字。

Generator 是 Iterator 的子类，类似的可以用for-of循环遍历，例如：

```js
const foo = function* () {
  yield "a";
  yield "b";
  yield "c";
};

let str = "";
for (const val of foo()) {
  str = str + val;
}

console.log(str); // abc
```

类似 Iterator，可以直接调用 next() 函数逐步执行：

```js
function* generator() {
  yield 1;
  yield 2;
  yield 3;
}
const gen = generator();
console.log(gen.next().value); // 1
console.log(gen.next().value); // 2
console.log(gen.next().value); // 3
```

## yield 表达式

`yield` 本身是一个暂停标志，其返回值由下一次 `next()` 调用的参数决定。

```js
function* gen() {
  const a = yield 1; // 第一次 next() 返回 1，a 的值由第二次 next(arg) 的 arg 决定
  console.log(a); // 'hello'
  const b = yield 2;
  console.log(b); // 'world'
}

const g = gen();
console.log(g.next()); // { value: 1, done: false } — 不传参，yield 1 返回 undefined
console.log(g.next("hello")); // { value: 2, done: false } — "hello" 赋给 a
console.log(g.next("world")); // { value: undefined, done: true } — "world" 赋给 b
```

核心机制：

- `g.next(value)` 中的 `value` 会作为上一个 `yield` 表达式的返回值
- 第一次调用 `next()` 时传入的参数会被忽略（因为没有对应的 yield 接收）
- `yield` 右边的值作为 `next()` 返回对象的 `value` 属性

## Generator 作为状态机

Generator 可以表示有限状态机，每个 `yield` 是一个状态，通过 `next()` 驱动状态转换：

```js
function* trafficLight() {
  while (true) {
    yield "红灯";
    yield "绿灯";
    yield "黄灯";
  }
}

const light = trafficLight();
console.log(light.next().value); // "红灯"
console.log(light.next().value); // "绿灯"
console.log(light.next().value); // "黄灯"
console.log(light.next().value); // "红灯" — 循环回到初始状态
```

与普通函数模拟状态机相比，Generator 的执行流可以中途暂停和恢复，状态变量无需显式维护在外部作用域中。

## 实例方法

### next()

恢复 Generator 函数的执行，返回一个 `{ value, done }` 对象。

- `value`：当前 `yield` 后面表达式的值，或者是 `return` 语句的值
- `done`：`false` 表示尚未执行完毕，`true` 表示已执行完毕

`next()` 接受一个可选参数，该参数会作为上一个 `yield` 表达式的返回值：

```js
function* gen() {
  const a = yield 1;
  const b = yield a + 10;
  return b;
}

const g = gen();
console.log(g.next()); // { value: 1, done: false } — 无上一个 yield，参数无效
console.log(g.next(5)); // { value: 15, done: false } — yield 1 返回 5，a = 5
console.log(g.next(20)); // { value: 20, done: true }  — yield (a+10) 返回 20，b = 20，执行 return b
```

Generator 函数内部的执行流程：

1. 首次调用 `next()`，函数体开始执行，直到遇到第一个 `yield` 暂停
2. 后续调用 `next(value)`，上一个 `yield` 表达式的整体结果为 `value`，从暂停处继续执行，直到遇到下一个 `yield` 或 `return`
3. 遇到 `return` 时，返回 `{ value: return值, done: true }`
4. 函数体执行完毕（无 return），返回 `{ value: undefined, done: true }`

```js
function* gen() {
  console.log("step 1");
  yield "a";
  console.log("step 2");
  yield "b";
  console.log("step 3");
}

const g = gen();

g.next(); // 输出 "step 1" → { value: "a", done: false }
g.next(); // 输出 "step 2" → { value: "b", done: false }
g.next(); // 输出 "step 3" → { value: undefined, done: true }
```

> `next()` 的参数机制是 Generator 实现异步流程控制的关键：异步操作完成后将结果作为参数传入 `next()`，Generator 函数内部即可获取该结果继续执行。

### return()

在当前位置插入 return 语句，结束生成器函数并执行清理任务。

```js
function* gen() {
  yield 1;
  yield 2;
  yield 3;
}

const g = gen();
console.log(g.next()); // { value: 1, done: false }
console.log(g.return("end")); // { value: "end", done: true } — 直接结束
console.log(g.next()); // { value: undefined, done: true }
```

### throw()

在当前位置插入 throw 语句，抛出错误。Generator 函数内部可以捕获该错误：

```js
function* gen() {
  try {
    yield 1;
  } catch (e) {
    console.log("捕获错误:", e);
  }
  yield 2;
}

const g = gen();
console.log(g.next()); // { value: 1, done: false }
console.log(g.throw("err")); // "捕获错误: err" → { value: 2, done: false }
```

## Generator 与 async/await 的关系

`async` 函数本质上是 Generator 函数的语法糖，两者的转换关系：

```js
// Generator + co
const gen = function* () {
  const f1 = yield readFile("/etc/fstab");
  const f2 = yield readFile("/etc/shells");
  console.log(f1.toString());
  console.log(f2.toString());
};

// 等价的 async 写法
const asyncReadFile = async function () {
  const f1 = await readFile("/etc/fstab");
  const f2 = await readFile("/etc/shells");
  console.log(f1.toString());
  console.log(f2.toString());
};
```

转换规则：

- `*` 替换为 `async`
- `yield` 替换为 `await`

`async` 函数的实现原理是将 Generator 函数和自动执行器包装在一起：

```js
async function fn(args) {
  // ...
}

// 等同于
function fn(args) {
  return spawn(function* () {
    // ...
  });
}

// spawn 即自动执行器
function spawn(genF) {
  return new Promise(function (resolve, reject) {
    const gen = genF();
    function step(nextF) {
      try {
        var next = nextF();
      } catch (e) {
        return reject(e);
      }
      if (next.done) return resolve(next.value);
      Promise.resolve(next.value).then(
        function (v) {
          step(function () {
            return gen.next(v);
          });
        },
        function (e) {
          step(function () {
            return gen.throw(e);
          });
        },
      );
    }
    step(function () {
      return gen.next(undefined);
    });
  });
}
```

**Generator 与 async 的区别**：

- `async` 自带执行器，Generator 需要外部执行器（手写或 co）
- `await` 后面可以是原始值，`yield` 要求必须是 Thunk 函数或 Promise
- Generator 更灵活——可以配合不同的执行器实现不同的控制流（如并发执行），而 `await` 默认是继发执行

## Generator 与异步编程

Generator 函数可以暂停执行，这一特性使其能够用于异步流程控制。核心思路：在 `yield` 处暂停，异步操作完成后通过 `next()` 恢复执行。

### Thunk 函数方案

**Thunk 函数** 是"传名调用"的实现策略。在 JavaScript 中，Thunk 函数将多参数函数转换为只接受回调函数的单参数版本：

```js
// 原始调用
fs.readFile(fileName, callback);

// Thunk 版本
const Thunk = function (fileName) {
  return function (callback) {
    return fs.readFile(fileName, callback);
  };
};

const readFileThunk = Thunk(fileName);
readFileThunk(callback);
```

生产环境推荐使用 `thunkify` 模块：

```js
const thunkify = require("thunkify");
const fs = require("fs");
const readFile = thunkify(fs.readFile);

readFile("package.json")(function (err, str) {
  // 处理结果
});
```

结合 Generator 和 Thunk 函数，可以实现自动流程管理的执行器：

```js
function run(fn) {
  const gen = fn();

  function next(err, data) {
    const result = gen.next(data);
    if (result.done) return;
    result.value(next); // Thunk 函数执行完毕后回调 next，驱动 Generator 继续
  }

  next();
}

// 使用方式
const gen = function* () {
  const f1 = yield readFile("fileA");
  console.log(f1.toString());
  const f2 = yield readFile("fileB");
  console.log(f2.toString());
};

run(gen);
```

执行器的逻辑：调用 `gen.next()` 获取下一个 Thunk 函数，将 `next` 自身作为回调传入 Thunk 函数，异步操作完成后回调触发，再次调用 `gen.next(data)` 恢复执行，如此循环直到 `done` 为 `true`。

### Promise 方案

yield 后面跟 Promise 对象，同样可以实现自动执行：

```js
const fs = require("fs");

const readFile = function (fileName) {
  return new Promise(function (resolve, reject) {
    fs.readFile(fileName, function (error, data) {
      if (error) reject(error);
      resolve(data);
    });
  });
};

const gen = function* () {
  const f1 = yield readFile("/etc/fstab");
  const f2 = yield readFile("/etc/shells");
  console.log(f1.toString());
  console.log(f2.toString());
};
```

基于 Promise 的自动执行器：

```js
function run(gen) {
  const g = gen();

  function next(data) {
    const result = g.next(data);
    if (result.done) return result.value;
    result.value.then(function (data) {
      next(data);
    });
  }

  next();
}

run(gen);
```

与 Thunk 方案的区别：Thunk 通过回调函数交回执行权，Promise 通过 `then` 方法交回执行权。
