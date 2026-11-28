# innerHTML 安全攻防

> innerHTML 是 DOM XSS 最常见的 Sink（接收端），理解其攻击向量和防御手段是 Web 安全的基础

## innerHTML 为什么危险

`innerHTML` 属性在赋值时会触发浏览器的 HTML 解析器，将字符串解析为 DOM 节点并插入到文档中。这意味着赋值给 `innerHTML` 的任何字符串都会被当作 HTML 解析——包括其中的事件处理器、脚本标签和其他可执行内容。

```javascript
// 危险：用户输入直接赋值给 innerHTML
const userInput = '<img src="x" onerror="alert(document.cookie)">'
document.getElementById('output').innerHTML = userInput
// onerror 触发，脚本执行
```

与之对比，`textContent` 将内容作为纯文本处理，不会解析 HTML：

```javascript
// 安全：textContent 不解析 HTML 标签
document.getElementById('output').textContent = userInput
// 页面显示字面字符串 '<img src="x" onerror="alert(document.cookie)">'
```

## 一、基础 XSS 攻击向量

### 1.1 script 标签注入

最直接的注入方式，但现代浏览器对通过 `innerHTML` 插入的 `<script>` 标签**不会执行**（HTML5 规范明确规定）。

```javascript
// 不会执行（浏览器限制）
element.innerHTML = '<script>alert("XSS")</script>'
```

> 这是一个常见误区：`innerHTML` 插入的 `<script>` 不执行，但**其他可执行元素**依然有效。

### 1.2 事件处理器注入

通过 HTML 元素的事件属性触发脚本执行，这是 `innerHTML` XSS 的主要攻击方式。

```javascript
// img onerror — 最经典的 XSS payload
element.innerHTML = '<img src="x" onerror="alert(document.cookie)">'

// svg onload
element.innerHTML = '<svg onload="alert(document.cookie)">'

// body onload（插入完整文档片段时）
element.innerHTML = '<body onload="alert(1)">'

// input onfocus（配合 autofocus）
element.innerHTML = '<input onfocus="alert(1)" autofocus>'

// details/ontoggle
element.innerHTML = '<details open ontoggle="alert(1)">'

// video/canvas/audio 事件
element.innerHTML = '<video src=x onerror="alert(1)">'
element.innerHTML = '<canvas id="c" onmouseover="alert(1)">'
```

### 1.3 javascript: 伪协议

通过 `href`、`src`、`action` 等属性执行 JavaScript。

```javascript
// a 标签的 href
element.innerHTML = '<a href="javascript:alert(document.cookie)">点击</a>'

// iframe src
element.innerHTML = '<iframe src="javascript:alert(1)">'

// form action
element.innerHTML = '<form action="javascript:alert(1)"><button>提交</button></form>'
```

> 注意：现代浏览器对 `javascript:` 协议有不同程度的限制，但在特定上下文中仍可绕过。

### 1.4 CSS 表达式（历史遗留，IE 专用）

```javascript
// 仅对 IE 有效，现代浏览器已不受影响
element.innerHTML = '<div style="background:url(javascript:alert(1))">'
```

## 二、高级攻击技术

### 2.1 Mutation XSS（mXSS）

mXSS 是一种利用**浏览器 HTML 解析器与 DOM 序列化器之间差异**的攻击技术。攻击者构造的 payload 在初次解析时看起来是安全的，但当浏览器将 DOM 重新序列化为 HTML 时，会产生与原始输入不同的内容，从而绕过过滤器。

**核心原理：**

```
输入字符串 → HTML 解析器 → DOM 树 → 序列化 → 输出字符串
                ↑                              ↓
            初次过滤                          变异后的内容
           （看起来安全）                  （可能包含恶意代码）
```

**典型 mXSS 向量：**

```javascript
// 利用 MathML/SVG 命名空间混淆
// 某些净化器在处理跨命名空间嵌套时会出现解析差异
element.innerHTML = '<math><mtext><table><mglyph><style><!--</style><img src=x onerror=alert(1)>'

// 利用注释节点的解析差异
element.innerHTML = '<noscript><p title="</noscript><img src=x onerror=alert(1)>">'

// 利用 HTML 解析器的状态切换
element.innerHTML = '<textarea><!--</textarea><script>alert(1)</script>-->'
```

**为什么 mXSS 难以防御：**

- 不同浏览器的 HTML 解析器实现存在细微差异
- 同一浏览器的不同版本可能有不同的解析行为
- 净化器依赖浏览器自身的解析器进行 HTML 处理，但解析器的行为可能被操纵
- DOMPurify 等主流净化器多次被 mXSS 绕过（CVE-2024-34342 等）

### 2.2 DOM Clobbering（DOM 碰撞）

DOM Clobbering 利用浏览器将带有 `id` 或 `name` 属性的 HTML 元素自动注册为 `document` 对象属性的特性，通过注入 HTML 元素来覆盖 JavaScript 变量。

**核心原理：**

```javascript
// 浏览器会自动将带 id 的元素注册到 document 上
document.getElementById('output').innerHTML = '<a id="config"></a>'
console.log(document.config) // → <a id="config"></a> 元素

// 如果代码中存在这样的引用：
if (document.config && document.config.apiUrl) {
  fetch(document.config.apiUrl) // 攻击者可控制请求目标
}
```

**常见攻击模式：**

```javascript
// 两元素碰撞链：覆盖嵌套属性
element.innerHTML = `
  <form id="location">
    <input name="href" value="https://evil.com">
  </form>
`
// document.location 可能被覆盖为表单元素
// 进一步，document.location.href 被覆盖为 input 的 value
```

```javascript
// 覆盖全局变量
element.innerHTML = '<img id="globalVar" src="x">'
// 如果代码中使用了全局变量 globalVar，此时被覆盖为 DOM 元素
```

**DOM Clobbering + innerHTML 的危害场景：**

- 覆盖配置对象（如 `config.apiUrl`）导致请求劫持
- 覆盖安全检查变量绕过逻辑
- 与原型链污染结合扩大攻击面

### 2.3 原型链污染 + innerHTML Sink

原型链污染（Prototype Pollution）是指攻击者修改 `Object.prototype` 上的属性。当污染的属性流入 `innerHTML` 这样的 Sink 时，就会触发 XSS。

**攻击链：**

```
Source（来源）         Propagation（传播）         Sink（执行）
  URL 参数    →    Object.merge() 深合并    →    innerHTML
  postMessage →    JSON.parse() + 赋值     →    outerHTML
  localStorage →   递归对象合并            →    document.write()
```

```javascript
// 原型链污染示例
// 某库存在深合并漏洞
const maliciousPayload = JSON.parse('{"__proto__": {"innerHTML": "<img src=x onerror=alert(1)>"}}')
Object.assign(target, maliciousPayload)

// 后续代码中，如果某个对象的 innerHTML 属性被读取并赋值给 DOM
element.innerHTML = someObject.innerHTML // 实际执行了攻击者注入的内容
```

### 2.4 框架特定的 innerHTML 风险

#### React：dangerouslySetInnerHTML

React 默认对 JSX 进行转义，但提供了 `dangerouslySetInnerHTML` 绕过转义机制。

```jsx
// 危险：直接使用 dangerouslySetInnerHTML
function UserBio({ bio }) {
  return <div dangerouslySetInnerHTML={{ __html: bio }} />
  // 如果 bio 来自用户输入且未净化，存在 XSS 风险
}

// 安全：先净化再使用
import DOMPurify from 'dompurify'
function UserBio({ bio }) {
  const cleanBio = DOMPurify.sanitize(bio)
  return <div dangerouslySetInnerHTML={{ __html: cleanBio }} />
}
```

#### Angular：bypassSecurityTrustHtml

Angular 默认对绑定值进行转义，但可通过 `DomSanitizer` 绕过。

```typescript
// 危险：绕过 Angular 的安全机制
import { DomSanitizer } from '@angular/platform-browser'

constructor(private sanitizer: DomSanitizer) {}

getSafeHtml(html: string) {
  return this.sanitizer.bypassSecurityTrustHtml(html)
  // 如果 html 来自用户输入，存在 XSS 风险
}
```

#### Vue：v-html 指令

```vue
<!-- 危险：v-html 直接渲染 HTML -->
<div v-html="userInput"></div>

<!-- 安全：使用文本插值 -->
{{ userInput }}
```

## 三、危险的 API 全家桶

innerHTML 不是唯一的 DOM XSS Sink，以下 API 都存在类似风险：

| API | 风险等级 | 说明 |
| --- | --- | --- |
| `element.innerHTML = ...` | 高 | 解析 HTML 并插入 DOM |
| `element.outerHTML = ...` | 高 | 替换整个元素为新的 HTML |
| `element.insertAdjacentHTML(position, text)` | 高 | 在指定位置插入 HTML |
| `document.write(text)` | 高 | 向文档流写入 HTML |
| `document.writeln(text)` | 高 | 同上，带换行符 |
| `jQuery.html(text)` | 高 | jQuery 封装的 innerHTML |
| `jQuery.append(text)` / `prepend(text)` | 高 | 解析 HTML 并追加/前置 |
| `Range.createContextualFragment(text)` | 中 | 创建文档片段 |
| `DOMParser.parseFromString(text, 'text/html')` | 中 | 解析 HTML 字符串 |

## 四、防御手段

### 4.1 优先使用 textContent

当只需要插入纯文本时，`textContent` 是最简单、最安全的选择。

```javascript
// 安全：textContent 不解析 HTML
element.textContent = userInput

// 对比：innerHTML 会解析 HTML
element.innerHTML = userInput // 危险
```

**适用场景：** 显示用户名、错误消息、日志内容等纯文本信息。

### 4.2 HTML 转义函数

当需要插入包含少量 HTML 结构的内容时，对特殊字符进行转义。

```javascript
function escapeHTML(str) {
  const div = document.createElement('div')
  div.appendChild(document.createTextNode(str))
  return div.innerHTML
}

// 使用
element.innerHTML = `<p>用户名：${escapeHTML(userInput)}</p>`
```

**转义规则：**

| 字符 | 转义结果 |
| --- | --- |
| `&` | `&amp;` |
| `<` | `&lt;` |
| `>` | `&gt;` |
| `"` | `&quot;` |
| `'` | `&#039;` |

### 4.3 DOMPurify 净化库

当需要插入富文本（允许部分 HTML 标签）时，使用 DOMPurify 进行净化。

```javascript
import DOMPurify from 'dompurify'

// 基础用法：移除所有危险内容
const clean = DOMPurify.sanitize(dirtyHTML)
element.innerHTML = clean

// 配置允许的标签和属性
const clean = DOMPurify.sanitize(dirtyHTML, {
  ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'a', 'p', 'br'],
  ALLOWED_ATTR: ['href', 'title']
})

// 禁止所有 HTML（等同于 textContent）
const clean = DOMPurify.sanitize(dirtyHTML, { ALLOWED_TAGS: [] })
```

**DOMPurify 的局限性：**

- 依赖浏览器自身的 HTML 解析器，理论上存在 mXSS 风险
- 需要定期更新以修复新发现的绕过方式
- 不能防御 DOM Clobbering（需额外处理 `id`/`name` 属性）

```javascript
// 防御 DOM Clobbering：移除 id 和 name 属性
const clean = DOMPurify.sanitize(dirtyHTML, {
  FORBID_ATTR: ['id', 'name']
})
```

### 4.4 Trusted Types API

浏览器原生的安全 API，从根本上阻止 DOM XSS Sink 接收危险字符串。

```javascript
// 配置 Trusted Types 策略
const policy = trustedTypes.createPolicy('myPolicy', {
  createHTML: (input) => {
    // 在此处进行净化
    return DOMPurify.sanitize(input)
  }
})

// 使用策略创建受信任的 HTML
element.innerHTML = policy.createHTML(userInput)

// 如果直接赋值字符串，浏览器会抛出错误
// element.innerHTML = userInput // TypeError!
```

**启用 Trusted Types（通过 CSP）：**

```http
Content-Security-Policy: require-trusted-types-for 'script'
```

**浏览器支持：** Chrome、Edge、Firefox（实验性）、Safari（实验性）。

### 4.5 Content-Security-Policy（CSP）

CSP 作为最后一道防线，即使 XSS 注入成功，也能阻止脚本执行。

```http
# 禁止内联脚本（最关键的指令）
Content-Security-Policy: default-src 'self'; script-src 'self'

# 禁止 eval 和内联事件处理器
Content-Security-Policy: script-src 'self'; script-src-attr 'none'
```

**CSP 对 innerHTML XSS 的防护效果：**

| CSP 指令 | 防护效果 |
| --- | --- |
| `script-src 'self'` | 阻止 `<script>` 标签和 `javascript:` 协议 |
| `script-src-attr 'none'` | 阻止 `onclick`、`onerror` 等内联事件处理器 |
| `require-trusted-types-for 'script'` | 强制使用 Trusted Types |
| `unsafe-inline` | **取消防护**，不要使用 |

> 注意：CSP 的 `script-src 'self'` 可以阻止大部分 innerHTML XSS，但 `script-src-attr 'none'` 才能阻止事件处理器注入。两者应同时配置。

### 4.6 框架层面的防御

```jsx
// React：默认安全，避免使用 dangerouslySetInnerHTML
function SafeComponent({ text }) {
  return <div>{text}</div> // 自动转义
}

// Vue：使用文本插值替代 v-html
// Angular：使用插值绑定替代 [innerHTML]
```

## 五、Source 与 Sink 映射

理解 XSS 需要追踪数据从 Source（来源）到 Sink（执行点）的流动路径。

### 常见 Source（数据来源）

```javascript
// URL 相关
location.href
location.hash
location.search
document.URL
document.referrer
document.documentURI

// 存储
localStorage.getItem()
sessionStorage.getItem()
document.cookie

// 通信
window.addEventListener('message', handler) // postMessage
fetch().then(r => r.text())
XMLHttpRequest.responseText

// 用户输入
input.value
textarea.value
```

### 常见 Sink（执行点）

```javascript
// DOM 操作
element.innerHTML = source
element.outerHTML = source
element.insertAdjacentHTML('beforeend', source)

// 脚本执行
eval(source)
new Function(source)
setTimeout(source, 100)
setInterval(source, 100)

// URL 导航
location.href = source
location.assign(source)
window.open(source)

// jQuery
$(source).html()
$(source).append()
```

### 危险的数据流示例

```javascript
// Source → Sink：直接流动
document.getElementById('output').innerHTML = location.hash.substring(1)

// Source → 转换 → Sink：经过处理但仍有风险
const userInput = location.search.substring(1)
const processed = userInput.replace(/script/gi, '') // 黑名单过滤，可绕过
document.getElementById('output').innerHTML = processed

// Source → 传播 → Sink：原型链污染
const config = JSON.parse('{"__proto__": {"template": "<img src=x onerror=alert(1)>"}}')
Object.assign(defaults, config)
// 后续某处
element.innerHTML = defaults.template // 或 obj.template
```

## 六、安全编码 Checklist

- [ ] 纯文本内容使用 `textContent` 而非 `innerHTML`
- [ ] 富文本场景使用 DOMPurify 净化后再赋值给 `innerHTML`
- [ ] 对用户输入进行 HTML 转义（`&` `<` `>` `"` `'`）
- [ ] 框架中使用默认转义绑定（`{text}`、`{{text}}`），避免 `dangerouslySetInnerHTML` / `v-html` / `[innerHTML]`
- [ ] 配置 CSP 策略，至少包含 `script-src 'self'` 和 `script-src-attr 'none'`
- [ ] 关注 Trusted Types API 的浏览器支持进展
- [ ] 定期更新 DOMPurify 等净化库以修复新发现的绕过方式
- [ ] 使用 Snyk / npm audit 检查依赖中的原型链污染漏洞
- [ ] 避免使用 `document.write()`、`eval()`、`new Function(string)` 等危险 API
- [ ] 对 `insertAdjacentHTML` 同样进行净化处理，它与 `innerHTML` 风险相同

## 七、检测与审计

### 手动审计

在代码中搜索以下关键字定位潜在的 XSS Sink：

```bash
# 搜索 innerHTML 赋值
grep -rn "\.innerHTML\s*=" src/
grep -rn "insertAdjacentHTML" src/

# 搜索危险的框架用法
grep -rn "dangerouslySetInnerHTML" src/
grep -rn "v-html" src/
grep -rn "bypassSecurityTrustHtml" src/

# 搜索危险的全局 API
grep -rn "document\.write" src/
grep -rn "eval(" src/
grep -rn "new Function(" src/
```

### 自动化工具

| 工具 | 类型 | 说明 |
| --- | --- | --- |
| **ESLint** `no-inner-html` | 静态分析 | 自定义规则检测 innerHTML 使用 |
| **Semgrep** | 静态分析 | 内置 XSS 检测规则 |
| **DOM Invader**（Burp Suite） | 动态分析 | 自动识别 Source→Sink 数据流 |
| **OWASP ZAP** | DAST | 自动化 XSS 漏洞扫描 |
| **Snyk** | 依赖审计 | 检测依赖中的原型链污染等漏洞 |
