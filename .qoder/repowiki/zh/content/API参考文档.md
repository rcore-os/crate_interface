# API参考文档

<cite>
**Referenced Files in This Document**   
- [lib.rs](file://src/lib.rs)
- [Cargo.toml](file://Cargo.toml)
- [README.md](file://README.md)
- [test_crate_interface.rs](file://tests/test_crate_interface.rs)
</cite>

## 目录
1. [简介](#简介)
2. [核心宏概述](#核心宏概述)
3. [`def_interface` 宏详解](#def_interface-宏详解)
4. [`impl_interface` 宏详解](#impl_interface-宏详解)
5. [`call_interface` 宏详解](#call_interface-宏详解)
6. [底层实现与调试](#底层实现与调试)

## 简介

`crate_interface` 是一个过程宏库，旨在解决Rust项目中常见的跨Crate循环依赖问题。它允许用户在一个Crate中定义接口（trait），而在另一个完全独立的Crate中实现和调用该接口，从而打破传统上必须将定义、实现和使用集中于同一作用域的限制。

本API参考文档详细说明了该库提供的三个核心过程宏：`def_interface`、`impl_interface` 和 `call_interface` 的精确语法、使用规则、参数类型、展开逻辑以及可能触发的编译时错误。通过理解这些细节，开发者可以安全、高效地利用此库构建解耦的模块化系统。

## 核心宏概述

`crate_interface` 库的核心功能由三个过程宏构成，它们协同工作以实现跨Crate的接口调用：

1.  **`#[def_interface]`**: 用于标记一个trait，将其声明为可跨Crate实现的“接口”。
2.  **`#[impl_interface]`**: 用于标记一个trait的实现块（impl block），生成必要的外部链接符号。
3.  **`call_interface!()`**: 一个宏调用，用于在任何位置安全地调用已实现的接口方法。

这三个宏共同构成了一个完整的机制，其背后原理是利用Rust的`extern "Rust"` ABI和`#[export_name]`属性来创建可在不同Crate间链接的函数符号。

## `def_interface` 宏详解

### 基本语法与应用范围

`def_interface` 是一个属性宏，其正确语法格式为：
```rust
#[def_interface]
trait MyTrait { ... }
```

**Section sources**
- [lib.rs](file://src/lib.rs#L26-L87)

### 参数与输入要求

该宏接受两个标准的过程宏参数：
- `attr: TokenStream`: 属性本身的参数。`def_interface` **严格要求此参数为空**。
- `item: TokenStream`: 被修饰的Rust项。`def_interface` **仅能作用于trait定义**。

### 编译时错误与验证

如果使用不当，`def_interface` 会在编译时产生清晰的错误信息：

- **非空属性错误**：当提供任何属性参数时，例如 `#[def_interface(some_arg)]`，会触发编译错误：“expect an empty attribute: `#[def_interface]`”。
- **作用于非trait项错误**：若尝试将此宏应用于结构体、枚举或函数等非trait项，Rust的解析器将在宏展开前报错，因为宏的签名明确指定了 `ItemTrait` 类型。

### 展开后代码结构

当宏成功展开时，它会生成以下两部分代码：
1.  **原始trait定义**：保持用户定义的trait不变。
2.  **隐藏的外部函数模块**：生成一个名为 `__{TraitName}_mod` 的私有模块，其中包含一个 `extern "Rust"` 块。该块为trait中的每个方法声明一个对应的外部函数，函数名被修改为 `__{TraitName}_{MethodName}`，且所有`self`参数被移除。

例如，`#[def_interface] trait HelloIf { fn hello(&self); }` 将生成一个外部函数 `pub fn __HelloIf_hello();`。

此外，宏还会注入一个名为 `__MustNotAnAlias__{TraitName}` 的常量作为别名保护，防止后续实现使用trait别名。

## `impl_interface` 宏详解

### 基本语法与应用范围

`impl_interface` 同样是一个属性宏，其正确语法格式为：
```rust
#[impl_interface]
impl MyTrait for MyStruct { ... }
```

**Section sources**
- [lib.rs](file://src/lib.rs#L117-L190)

### 参数与输入要求

该宏也接受两个标准参数：
- `attr: TokenStream`: 属性参数。`impl_interface` **严格要求此参数为空**。
- `item: TokenStream`: 被修饰的Rust项。`impl_interface` **仅能作用于trait的实现块（即 `impl Trait for Type`）**。

### 对 `self` 参数的处理逻辑

这是 `impl_interface` 宏的关键逻辑之一。宏在处理每个方法时，会分析其参数列表：
- 如果方法包含 `self`、`&self` 或 `&mut self` 参数，则生成的内部`extern`函数在调用时会先创建一个实例 `_impl: MyStruct = MyStruct;`，然后通过该实例调用原方法。
- 如果方法是静态的（不包含`self`参数），则直接通过类型路径 `MyStruct::method()` 进行调用。

### 编译时错误与验证

`impl_interface` 在以下情况下会触发编译错误：
- **非空属性错误**：提供属性参数时，会报错：“expect an empty attribute: `#[impl_interface]`”。
- **作用于非impl块错误**：若宏未应用于有效的 `impl Trait for Type` 块，解析器会因无法转换为 `ItemImpl` 而报错。
- **使用trait别名错误**：如文档示例所示，若实现的是一个通过 `use Trait as Alias;` 创建的别名，宏将无法正确解析原始trait名称，导致链接失败。虽然当前实现可能不会在此阶段直接报错，但最终会导致链接时错误（linker error），这是一个重要的使用限制。

### 展开后代码结构

宏的展开结果是对原impl块的增强：
1.  **内联包装函数**：对于impl块中的每个方法，宏会重写其函数体。在原方法体执行之前，插入一个带有 `#[export_name = "__{TraitName}_{MethodName}"]` 属性的 `extern "Rust"` 函数。这个函数的签名与 `def_interface` 生成的外部声明相匹配，并负责调用实际的实现逻辑。
2.  **保留原方法体**：用户编写的方法体（`stmts`）会被保留在包装函数之后执行。
3.  **别名保护**：同样会注入 `__MustNotAnAlias__{TraitName}` 常量。

这确保了在链接时，`call_interface!` 所需的符号能够被正确找到。

## `call_interface` 宏详解

### 基本语法与调用形式

`call_interface` 是一个函数式宏，其调用语法为：
```rust
call_interface!(Trait::method(args))
// 或者无括号形式
call_interface!(Trait::method, arg1, arg2, ...)
```

**Section sources**
- [lib.rs](file://src/lib.rs#L226-L245)

### 路径解析规则

该宏期望一个以 `Trait::method` 格式开始的路径表达式。
- **路径长度验证**：宏会检查路径段（PathSegment）的数量。如果少于2段（即没有 `Trait::method` 的结构），会立即报错：“expect `Trait::func`”。
- **符号提取**：宏从路径中提取最后一个段作为方法名（`fn_name`），倒数第二个段作为trait名（`trait_name`）。

### 生成的unsafe表达式结构

`call_interface` 宏的核心是生成一个 `unsafe` 块，其结构如下：
```rust
unsafe { 
    __{TraitName}_mod::__{TraitName}_{MethodName}(arg1, arg2, ...) 
}
```
宏通过修改输入的路径，将 `Trait` 替换为 `__{TraitName}_mod`，并将方法名替换为 `__{TraitName}_{MethodName}`，然后在前面加上 `unsafe` 关键字进行调用。

### 参数与潜在错误

- **参数类型**：`call_interface` 接收一个 `TokenStream`，并使用自定义的 `CallInterface` 解析器来解析路径和参数列表。
- **主要编译时错误**：唯一在宏展开阶段可捕获的错误是路径格式不正确（段数不足）。其他错误，如trait未定义、方法未实现或签名不匹配，通常表现为链接时错误或运行时未定义行为，因此调用者必须确保接口已被正确定义和实现。

## 底层实现与调试

### 依赖库 (`syn` 和 `quote`)

`crate_interface` 的实现严重依赖于 `syn` 和 `quote` 库：
- **`syn`**: 用于解析输入的 `TokenStream` 成为抽象语法树（AST）节点，如 `ItemTrait`、`ItemImpl` 和自定义的 `CallInterface` 结构。这使得宏可以深入分析代码结构。
- **`quote`**: 用于根据分析结果反向生成新的Rust代码。它提供了直观的语法来拼接AST片段，是构建复杂代码生成逻辑的基础。

**Section sources**
- [Cargo.toml](file://Cargo.toml#L15-L17)

### 调试宏展开失败

当遇到宏展开失败时，可以遵循以下方向进行调试：
1.  **检查输入格式**：首先确认宏的使用是否符合上述语法规则，特别是属性是否为空、作用目标是否正确。
2.  **阅读编译错误**：宏产生的错误信息通常很明确，如“expect an empty attribute”或“expect `Trait::func`”，应优先解决这些直接问题。
3.  **理解展开逻辑**：参考 `README.md` 中提供的“Implementation”部分，手动推演宏的展开过程，对比预期生成的代码与实际行为。
4.  **检查链接问题**：对于 `call_interface` 调用失败，重点排查相关Crate是否已正确链接，以及 `impl_interface` 是否使用了trait别名。

通过掌握这些底层细节，开发者不仅能正确使用该库，还能在出现问题时快速定位根源。