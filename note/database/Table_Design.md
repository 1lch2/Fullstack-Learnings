# 数据表设计

数据表（Table）是存储一类数据的结构，每张表有多个字段（Column），多条记录（Row），以及一个表示唯一记录的主键（Primary Key）。

以用户数据为例，假设有这么一张 `user` 表

| id  | username | email               | created_at |
| --- | -------- | ------------------- | ---------- |
| 1   | alice    | alice@example.com   | 2026-11-01 |
| 2   | bob      | bob@example.com     | 2026-11-02 |
| 3   | charlie  | charlie@example.com | 2026-11-03 |

表的 schema 类似 TS 中的接口定义

```ts
interface User {
  id: number;
  username: string;
  email: string;
  createdAt: string;
}

const users: User[] = [];
```

数据表需要额外考虑字段的是否可空，是否可重复，如何关联多张表

## 设计思路

以如下经典商城应用场景为例：

1. 用户可以注册账号。
2. 商城可以展示商品。
3. 用户可以购买多个商品。
4. 用户可以查询自己的历史订单。

### 1. 分析业务需求，识别实体

先确定几类需要长期保存的实体，在这个商城场景中主要是以下几类：

- users：用户账户信息
- orders：单笔订单的概览信息，包括下单账号，购买的商品，总价等
- products：商城中可购买的商品
- order_items：单笔订单中具体购买的商品，数量，购买时价格

这里没有直接将单笔订单的所有细节都放进 orders 实体中，是因为订单和其中商品是多对多的关系，即一个订单可能会对应多个商品，而一个商品也可能会出现在多个订单中。

这种情况无法用一个外键表达完整关系，需要一张中间表，具体在后文阐述。

### 2. 理解表之间的对应关系

关系型数据库中常见的数据关系有三种：

- 一对一（1:1）
- 一对多（1:N）
- 多对多（N:M）

#### 一对一

例如一个用户只对应一份资料

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) NOT NULL
);
```

### 一对多

例如一个用户可以创建多个订单，但每个订单只属于一个用户

对应数据表结构：

```sql
CREATE TABLE orders (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

这里在 orders 表中使用了 **外键（Foreign Key）**，用于表示订单属于哪个用户，同时可以通过数据库约束防止订单引用不存在的用户。

> 数据库外键（Foreign Key）是一种约束，用于确保一个表中的某列值必须对应另一个表的主键或唯一键，从而保证数据的一致性与完整性。
>
> 一张表可以有多个外键指向不同表

查询 id 为 1 的用户的所有订单记录，就可以用如下SQL

```sql
SELECT *
FROM orders
WHERE user_id = 1;
```

### 多对多

一个订单中包含多个商品，而一个商品也可能对应多个订单。

这种情况下不能用一个外键保证对应对应关系，所以需要一张中间表，也就是上面的 order_items

这张中间表需要两个外键来分别在两张表种建立约束，SQL如下

```sql
CREATE TABLE order_items (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    order_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    quantity INT NOT NULL,

    FOREIGN KEY (order_id) REFERENCES orders(id),
    FOREIGN KEY (product_id) REFERENCES products(id)
);
```

如果硬是要让订单表包含订单种商品的详情，比如塞一个 JSON 格式的字段进去，那也不是不行，变成这样

```json
{
  "id": 101,
  "products": [
    { "productId": 10, "quantity": 2 },
    { "productId": 20, "quantity": 1 }
  ]
}
```

但当你要查询某个商品出现在哪些订单里，或者某个商品的订单销售数量时候，就会变得很麻烦。改成独立的表可以方便建立索引和查询。

### 3. 设计字段类型和字段约束

前面其实已经设计过表的字段类型了，这里展开一点，以 products 表为例。

```sql
CREATE TABLE products (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    stock INT NOT NULL DEFAULT 0,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

先过一遍SQL中的基本数据类型和约束。数据类型差不多就是对应各种语言中的基本变量类型，而约束是用来保证数据符合某种规则的。

> SQL 基本数据类型
>
> | 类型          | 作用                                 | 典型用途           |
> | ------------- | ------------------------------------ | ------------------ |
> | INT           | 整数                                 | 库存、数量         |
> | BIGINT        | 大整数                               | 主键 ID            |
> | VARCHAR(n)    | 变长字符串                           | 用户名、标题       |
> | TEXT          | 较长文本                             | 文章内容、商品描述 |
> | DECIMAL(10,2) | 精确小数                             | 金额               |
> | DATETIME      | 日期和时间                           | 创建时间、更新时间 |
> | BOOLEAN       | 布尔值（MySQL 中通常映射为 TINYINT） | 启用状态           |

> SQL 中的数据约束
>
> | 约束        | 含义                       |
> | ----------- | -------------------------- |
> | PRIMARY KEY | 主键，不允许重复、不能为空 |
> | NOT NULL    | 不允许为空                 |
> | UNIQUE      | 唯一约束                   |
> | DEFAULT     | 提供默认值                 |
> | FOREIGN KEY | 外键约束                   |
> | CHECK       | 检查数据是否满足条件       |

如果需要限制价格的属性非负，则对应字段的行为

```sql
price DECIMAL(10, 2) NOT NULL
    CHECK (price >= 0)
```

### 4. 数据库规范化（Normalization）

规范化（Normalization）的核心目的，是**减少重复数据，避免修改一处数据时其他地方不一致**。

举个例子，我们设计订单表：

| order_id | username | user_phone  | product_name |
| -------- | -------- | ----------- | ------------ |
| 101      | Alice    | 13800000001 | 键盘         |
| 102      | Alice    | 13800000001 | 鼠标         |
| 103      | Bob      | 13800000002 | 显示器       |

这里有一个问题：Alice 修改手机号之后，可能需要修改多条订单记录。

如果只修改了一部分，就会出现数据不一致。

所以我们将其拆分为两个表，

users

| id  | name  | phone       |
| --- | ----- | ----------- |
| 1   | Alice | 13800000001 |
| 2   | Bob   | 13800000002 |

orders

| id  | user_id |
| --- | ------- |
| 101 | 1       |
| 102 | 1       |
| 103 | 2       |

用户的当前手机号只保存在用户表中。订单通过 user_id 找到对应用户。

这就是规范化想解决的问题。

### 5. 根据查询需求设计索引

TODO：待续
