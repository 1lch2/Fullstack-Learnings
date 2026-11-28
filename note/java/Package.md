# Java 的包（Package）

## 包的作用

包（Package）是 Java 管理类和接口的机制，核心作用有三点：

1. **命名空间管理**：不同包中可以存在同名类，避免命名冲突
2. **访问控制**：包是访问权限的边界，`default` 和 `protected` 修饰符以包为单位控制可见性
3. **代码组织**：将功能相关的类归入同一包，便于维护和查找

## 声明包

`package` 语句必须放在 `.java` 文件的第一行（注释除外），一个文件只能有一个 `package` 声明：

```java
package com.example.myapp;

public class Main {
    // ...
}
```

包名必须与文件系统目录结构一致。上述类文件的路径应为 `com/example/myapp/Main.java`。

## 命名规范

采用**逆序域名**命名法，全部小写，不使用保留字：

| 包名 | 说明 |
|------|------|
| `com.google.gson` | 公司域名反转 |
| `org.apache.commons` | 组织域名反转 |
| `com.example.project.module` | 项目 + 模块细分 |

## 导入包

使用 `import` 语句导入其他包中的类，放在 `package` 声明之后、类定义之前：

```java
package com.example.myapp;

import java.util.ArrayList;      // 导入单个类
import java.util.List;           // 导入单个类
import java.io.*;                 // 通配符导入包内所有类

import static java.lang.Math.PI; // 静态导入：直接使用 PI 而非 Math.PI

public class Main {
    // ...
}
```

### 注意事项

- `java.lang` 包自动导入，无需显式声明（如 `String`、`Math`、`System` 等）
- 同包类之间不需要 `import`
- 通配符 `*` 导入不会影响运行性能（编译器只加载实际使用的类），但可能引起命名冲突

```java
// 典型的命名冲突：java.util.Date 和 java.sql.Date 同时导入后无法区分
import java.util.*;
import java.sql.*;  // Date 指代不明确，编译报错

// 解决方式：显式导入需要的类
import java.util.Date;
import java.sql.Connection;
```

## 包与访问权限

包是访问控制的重要边界，详见 [Random_Notes.md - Java 类的访问权限](Random_Notes.md)：

| 修饰符 | 同类 | 同包子类 | 同包非子类 | 跨包子类 | 跨包非子类 |
|--------|------|---------|-----------|---------|-----------|
| `public` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `protected` | ✅ | ✅ | ✅ | ✅ | ❌ |
| `default`（无修饰符） | ✅ | ✅ | ✅ | ❌ | ❌ |
| `private` | ✅ | ❌ | ❌ | ❌ | ❌ |

`protected` 的特殊之处：跨包子类可以访问继承自父类的 `protected` 成员，但不能通过父类实例访问。

## 常见问题

**`default` 访问修饰符与包的关系**

没有显式修饰符的成员具有包级访问权限（package-private），仅同包内的类可以访问。这是包作为访问控制边界的直接体现。

**运行有包名的类**

编译和运行时需要注意包路径。假设类声明为 `package sample`：

```bash
# 编译：-d 指定输出目录
javac -d out sample/Hello.java

# 运行：-cp 指定 classpath，使用全限定类名
java -cp out sample.Hello
```

不能在 `.class` 文件所在目录直接运行 `java Hello`，必须退回上层目录使用 `sample.Hello` 或 `sample/Hello` 的形式。
