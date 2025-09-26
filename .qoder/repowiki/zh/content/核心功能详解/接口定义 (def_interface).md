# 接口定义 (def_interface)

<cite>
**Referenced Files in This Document **   
- [lib.rs](file://src/lib.rs)
- [test_crate_interface.rs](file://tests/test_crate_interface.rs)
- [Cargo.toml](file://Cargo.toml)
- [README.md](file://README.md)
</cite>

## 目录
1. [简介](#简介)
2. [核心功能与设计原理](#核心功能与设计原理)
3. [宏展开机制详解](#宏展开机制详解)
4. [输入输出示例分析](#输入输出示例分析)
5. [边界情况处理](#边界情况处理)
6. [与其他宏的协作关系](#与其他宏的协作关系)
7. [安全防护机制](#安全防护机制)
8. [作用域与可见性控制](#作用域与可见性控制)
9. [总结](#总结)

## 简介

`def_interface` 是一个过程宏（proc macro），用于在 Rust 项目中定义跨 crate 的接口契约。它允许开发者在一个 crate 中声明 trait 接口，而在其他任意 crate 中实现和调用该接口，从而有效解决模块间的循环依赖问题。此宏通过编译期代码生成技术，在 AST 层面解析被标记的 trait 定义，并自动生成必要的外部函数符号和私有模块结构。

**Section sources**
- [lib.rs](file://src/lib.rs#L17-L85)
- [README.md](file://README.md#L1-L86)

## 核心功能与设计原理

`def_interface` 宏的核心职责是将用户定义的 trait 转换为可在多个 crate 间安全共享的接口契约。其工作流程如下：

1. **语法树解析**：使用 `syn` 库解析输入的 TokenStream，将其转换为 `ItemTrait` 类型的抽象语法树（AST）节点。
2. **方法遍历与重命名**：遍历 trait 中的所有方法声明，对每个方法生成以 `__{Trait}_{fn}` 格式命名的外部函数符号。
3. **extern 块生成**：利用 `quote!` 模板构建包含所有重命名后函数声明的 `extern "Rust"` 块。
4. **私有模块封装**：创建名为 `__{Trait}_mod` 的私有模块，将生成的 extern 函数集中管理。
5. **别名防护注入**：向原始 trait 注入一个特殊常量 `__MustNotAnAlias__{Trait}`，防止通过类型别名绕过类型检查。

该机制确保了即使在不同 crate 中也能正确链接到实际实现，同时保持类型安全性。

**Section sources**
- [lib.rs](file://src/lib.rs#L17-L85)

## 宏展开机制详解

### AST 解析与输入验证

宏首先验证属性参数为空（即仅支持 `#[def_interface]` 形式），然后使用 `syn::parse_macro_input!` 将输入解析为 `ItemTrait` 结构体实例。这一步捕获了 trait 的名称、可见性（`vis`）、泛型参数、超 trait 边界以及所有成员项。

```mermaid
flowchart TD
Start([开始]) --> ParseInput["解析输入 TokenStream"]
ParseInput --> ValidateAttr["验证属性为空"]
ValidateAttr --> ParseAST["解析为 ItemTrait AST"]
ParseAST --> ExtractInfo["提取 trait 名称与可见性"]
ExtractInfo --> ProcessMethods["遍历并处理每个方法"]
ProcessMethods --> GenerateExtern["生成 extern 函数列表"]
GenerateExtern --> InjectGuard["注入别名防护常量"]
InjectGuard --> CreateMod["创建 __{Trait}_mod 模块"]
CreateMod --> Output["输出最终生成的代码"]
Output --> End([结束])
```

**Diagram sources **
- [lib.rs](file://src/lib.rs#L17-L85)

### 方法重命名与 extern 函数生成

对于 trait 中的每一个方法：
- 提取原方法签名（`sig`）
- 将方法名重命名为 `__{TraitName}_{MethodName}`
- 清除 `self` 参数（因为 extern 函数不支持接收者）
- 保留所有非 `self` 的参数（如 `&self`, `&mut self`, 或命名参数）
- 使用 `quote!` 构造 `pub #sig;` 形式的外部函数声明

这些声明被收集到 `extern_fn_list` 向量中，供后续插入到 `extern "Rust"` 块内。

**Section sources**
- [lib.rs](file://src/lib.rs#L45-L65)

### 私有模块与代码生成

最终生成的代码包含两个主要部分：
1. 原始的 trait 定义（已注入防护常量）
2. 一个带有 `#[doc(hidden)]` 和 `#[allow(non_snake_case)]` 属性的私有模块

该模块使用 `use super::*;` 导入外部作用域内容，并在其内部声明 `extern "Rust"` 块，其中包含所有重命名后的函数原型。这种结构保证了函数符号的全局唯一性和可链接性。

```mermaid
classDiagram
class ItemTrait {
+ident : Ident
+vis : Visibility
+generics : Generics
+supertraits : ParenthesizedGenericArguments
+items : Vec<TraitItem>
}
class TraitItem_Fn {
+attrs : Vec<Attribute>
+sig : Signature
+default : Option<Block>
}
class Signature {
+constness : Option<Token[const]>
+asyncness : Option<Token[async]>
+unsafety : Option<Token[unsafe]>
+abi : Option<Abi>
+fn_token : Token[fn]
+ident : Ident
+paren_token : token : : Paren
+inputs : Punctuated<FnArg, Comma>
+output : ReturnType
}
ItemTrait --> TraitItem_Fn : contains
TraitItem_Fn --> Signature : has
```

**Diagram sources **
- [lib.rs](file://src/lib.rs#L45-L65)

## 输入输出示例分析

考虑以下输入 trait：

```rust
#[def_interface]
trait SimpleIf {
    fn foo() -> u32;
    fn bar(&self, a: u16, b: &[u8], c: &str);
}
```

经 `def_interface` 展开后，生成如下代码：

```rust
trait SimpleIf {
    fn foo() -> u32;
    fn bar(&self, a: u16, b: &[u8], c: &str);
    #[allow(non_upper_case_globals)]
    #[doc(hidden)]
    const __MustNotAnAlias__SimpleIf: () = ();
}

#[doc(hidden)]
#[allow(non_snake_case)]
mod __SimpleIf_mod {
    use super::*;
    extern "Rust" {
        pub fn __SimpleIf_foo() -> u32;
        pub fn __SimpleIf_bar(a: u16, b: &[u8], c: &str);
    }
}
```

可以看到：
- 原始 trait 被保留并添加了防护常量
- 生成了一个名为 `__SimpleIf_mod` 的模块
- 两个方法被重命名为 `__SimpleIf_foo` 和 `__SimpleIf_bar`
- 所有方法均移除了 `&self` 参数，仅保留普通参数

**Section sources**
- [test_crate_interface.rs](file://tests/test_crate_interface.rs#L2-L10)
- [lib.rs](file://src/lib.rs#L17-L85)

## 边界情况处理

### 空 trait 处理

当 trait 不包含任何方法时（空 trait），`def_interface` 仍会正常执行：
- 成功解析 `ItemTrait`
- 方法遍历循环不产生任何 extern 函数
- 防护常量依然被注入到 trait 中
- 生成的 `extern "Rust"` 块为空，但模块结构仍然存在

这保证了语法上的合法性，尽管