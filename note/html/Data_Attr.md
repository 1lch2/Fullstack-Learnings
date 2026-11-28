# HTML 的 data-* 属性

data-* 属性可以在 HTML 元素中存储额外的信息。

## 为什么需要 data-* 属性

### HTML 规范不允许自定义非标准属性

HTML 规范明确规定，任何非标准的自定义属性（如 `data-columns` 以外的 `columns`）都是不合法的。`data-*` 是规范中唯一允许的自定义数据存储方式，浏览器原生支持，不会触发验证错误。

### 避免滥用已有属性存储数据

在 `data-*` 出现之前，开发者常用一些 hack 手段存储自定义数据，这些做法都有明显缺陷：

| hack 手段              | 缺陷                                                     |
| ---------------------- | -------------------------------------------------------- |
| 在 `class` 中塞入数据  | 语义混乱，CSS 选择器匹配时可能误命中                      |
| 使用 `title` 属性      | 鼠标悬停时会显示 tooltip，干扰用户体验                     |
| 使用隐藏的 `input` 元素 | 增加不必要的 DOM 节点，结构变得臃肿                        |
| 使用非标准自定义属性   | HTML 验证不通过，未来浏览器可能产生命名冲突                |

`data-*` 从根本上解决了这些问题：它有独立的命名空间，不影响元素的默认行为，也不会与已有属性冲突。

### 语义清晰，关注点分离

`data-*` 属性明确表达了"这是附加到元素上的自定义数据"，与元素的语义属性（`href`、`src`）、表现属性（`class`、`style`）区分开了。代码审查时，看到 `data-*` 就能立刻知道这是供 JavaScript 消费的额外数据。

### 实际应用场景

- **前端框架内部通信**：Vue 的 scoped style 实现依赖 `data-v-xxxx` 属性标记组件作用域
- **自动化测试**：测试框架常用 `data-testid` 定位元素，避免与业务 `class` / `id` 耦合
- **列表渲染状态管理**：在不引入前端框架的情况下，给列表项附加 `data-id` 等信息，事件委托时通过 `event.target.dataset.id` 获取对应数据
- **CSS 条件样式**：如下面的用法示例，根据 `data-tax-free` 值有条件地添加样式

## 语法
在元素上以data-开头的属性为数据属性

```html
<article
  id="electriccars"
  data-columns="3"
  data-index-number="12314"
  data-parent="cars">
...
</article>
```

## JS 读取数据
有两种方法，使用 `getAttribute` 方法传入完整属性名获取对应的值，或者使用 `dataset` 对象获取数据属性。示例如下：

```js
var article = document.querySelector('#electriccars');

article.dataset.columns // "3"
article.dataset.indexNumber // "12314"
article.dataset.parent // "cars"
```

## CSS 读取数据
使用 attr() 函数，示例如下：
```css
article::before {
  content: attr(data-parent);
}
```

## 用法示例
在表格的表头部分为免税商品显式个蓝色标记
```html
<table>
    <caption>Price List</caption>
    <thead>
        <th>Product</th>
        <th>Price per 1000 kgs</th>
    </thead>
    <tbody>
        <tr data-tax-free="false">
            <td>Cotton</td>
            <td>$1411.65</td>
        </tr>
        <tr data-tax-free="false">
            <td>Jute</td>
            <td>$838.43</td>
        </tr>
        <tr data-tax-free="true">
            <td>Wheat</td>
            <td>$212.99</td>
        </tr>
        <tr data-tax-free="true">
            <td>Rice</td>
            <td>$388.78</td>
        </tr>
    </tbody>
</table>
```

```css
table,
th,
td {
    border: 1px solid black;
}

th,
td {
    padding: 6px;
}

tr[data-tax-free="true"] > td:first-child:after {
    content: "(free tax)";
    color: blue;
}
```

效果如下所示：

![img](../static/Data_Attr.png)