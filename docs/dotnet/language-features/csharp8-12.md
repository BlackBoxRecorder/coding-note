---
title: C# 各版本新特性总览
description: C# 8.0 到 12.0 各版本新特性的详细介绍索引，包含各个版本的主要特性概览和跳转链接
---

# C# 各版本新特性总览 (8.0 - 12.0)

C# 语言自 8.0 版本至 12 版本，持续引入新特性以提升开发效率、代码健壮性和语言表达能力。这些特性涵盖了空值安全、异步编程、模式匹配、数据建模、泛型编程、字符串处理、内存管理等多个方面，旨在简化常见编码模式，增强不可变性支持，并使代码更具声明性。

点击下方对应版本查看详细的特性介绍：

## 🔗 [C# 8.0 新特性](./csharp-8.0)

- 发布时间：2019年9月
- 主要特性：可空引用类型、异步流、默认接口方法、模式匹配增强、using声明、静态本地函数等
- 适配框架：.NET Core 3.0+

## 🔗 [C# 9.0 新特性](./csharp-9.0)

- 发布时间：2020年11月
- 主要特性：记录类型、init-only属性、顶级语句、模式匹配增强、目标类型的新表达式等
- 适配框架：.NET 5+

## 🔗 [C# 10.0 新特性](./csharp-10.0)

- 发布时间：2021年11月
- 主要特性：记录结构、插值字符串处理程序、global using指令、文件范围命名空间、扩展的属性模式等
- 适配框架：.NET 6+

## 🔗 [C# 11.0 新特性](./csharp-11.0)

- 发布时间：2022年11月
- 主要特性：原始字符串字面量、泛型数学支持、泛型属性、UTF-8字符串字面量、列表模式等
- 适配框架：.NET 7+

## 🔗 [C# 12.0 新特性](./csharp-12.0)

- 发布时间：2023年11月
- 主要特性：主构造函数、集合表达式、内联数组、Lambda可选参数、ref readonly参数等
- 适配框架：.NET 8+

## 🔗 [C# 13.0 新特性](./csharp-13.0)

- 发布时间：2024年11月
- 主要特性：扩展属性、any类型别名、扩展自定义运算符、params集合表达式、lock支持任意对象等
- 适配框架：.NET 9+

## 🔗 [C# 14.0 新特性](./csharp-14.0)

- 发布时间：预计2025年11月（预览版）
- 主要特性：主构造函数改进、集合表达式增强、异步流改进、泛型特性增强等
- 适配框架：.NET 10+

## 1. C# 8.0 新特性

C# 8.0 于2019年9月发布，是第一个专门面向.NET Core的C#主要版本 。该版本引入了多项重要的语言特性和增强功能，旨在提升代码的可读性、可维护性和性能。其中一些功能依赖于新的公共语言运行时 (CLR) 功能，而另一些则依赖于仅在.NET Core中添加的库类型 。C# 8.0 的新特性标志着C#语言向更现代化、更安全的编程范式迈进的重要一步，特别是在处理空值引用、异步编程和模式匹配等方面。这些特性不仅改变了开发者的编码习惯，也为构建更健壮的应用程序提供了强大的语言支持。

### 1.1 可空引用类型 (Nullable Reference Types)

**可空引用类型是C# 8.0引入的一项革命性特性，旨在帮助开发者消除空引用异常（NullReferenceException），这是.NET应用程序中最常见的错误之一** 。在C# 8.0之前，所有引用类型默认都是可空的，这意味着任何引用类型的变量都可能为`null`，而编译器无法对此进行检查。C# 8.0通过引入可空引用类型，允许开发者明确指定一个引用类型的变量是否可以为`null` 。在启用了可空注释上下文的项目中，所有引用类型的变量默认被视为不可为空引用类型。如果变量可能为`null`，则必须在类型名称后附加`?`将其声明为可为空引用类型，例如`string?` 。

编译器会利用流分析（flow analysis）来确保不可为空引用类型的变量在声明时被初始化为非空值，并且字段必须在构造函数中初始化 。如果变量没有通过任何可用的构造函数或初始化表达式设置，编译器会生成警告。此外，不能将可为空的值分配给不可为空引用类型 。对于可为空引用类型，编译器不会强制检查它们是否没有被赋予`null`值或初始化为`null`。然而，编译器会使用流分析来确保在访问可为空引用类型的变量或将其分配给不可为空引用类型之前，会对其`null`性进行检查 。这个特性通过在编译时捕获潜在的空引用错误，极大地提高了代码的健壮性。例如，如果一个方法声明返回一个不可为空的`string`，那么调用者可以确信返回值不会是`null`，从而减少了运行时检查的必要性。

### 1.2 异步流 (Asynchronous Streams)

C# 8.0引入了**异步流，允许开发者以异步方式创建和使用数据流**，这对于处理I/O密集型操作（如从数据库或网络流中读取数据）非常有用，而不会阻塞调用线程 。异步流的核心是`IAsyncEnumerable<T>`接口。返回异步流的方法需要满足三个条件：首先，它必须使用`async`修饰符声明；其次，它必须返回`IAsyncEnumerable<T>`；最后，该方法必须包含`yield return`语句来返回异步流中的连续元素 。

在消费异步流时，需要在`foreach`关键字前添加`await`关键字，例如 `await foreach (var item in asyncStream)`。这要求枚举异步流的方法本身也使用`async`修饰符声明，并返回`Task`、`Task<TResult>`、`ValueTask`或`ValueTask<TResult>`等异步方法允许的类型 。一个方法既可以消费异步流，也可以生成异步流，这意味着它可以返回`IAsyncEnumerable<T>`。异步流的引入使得处理大量异步产生的数据变得更加高效和自然，避免了传统异步方法中可能出现的回调地狱或复杂的同步逻辑。例如，可以从一个远程API分页获取数据，并通过异步流逐个返回每个页面的数据项，而调用方可以异步地处理这些数据项，而无需等待所有数据都下载完毕。

### 1.3 默认接口方法 (Default Interface Methods)

C# 8.0 引入了**默认接口方法，允许在接口中为方法提供实现**。这意味着接口可以包含具有具体实现的方法，而不仅仅是方法签名。这个特性对于API的演进非常有用，因为它允许向现有接口添加新方法，而不会破坏已经实现了该接口的现有类 。如果一个类实现了一个包含默认方法的接口，但没有为该默认方法提供自己的实现，那么该类将继承接口中的默认实现。如果类提供了自己的实现，则优先使用类中的实现。

默认接口方法需要CLR的增强功能，这些功能已在.NET Core 3.0的CLR中添加 。这个特性使得接口更像抽象类，但它们之间仍然存在关键区别，例如接口仍然不能包含实例字段（尽管可以包含静态字段）。默认接口方法的一个典型应用场景是，当一个库发布了一个接口，并且开发者已经基于该接口编写了大量代码后，库的作者希望向接口中添加新的功能（即新的方法）。在没有默认接口方法的情况下，添加新方法会强制所有实现了该接口的类进行修改以提供新方法的实现，这会导致二进制不兼容。有了默认接口方法，库作者可以为新方法提供一个默认实现，从而保持向后兼容性。例如，可以定义一个`ILogger`接口，并在后续版本中为其添加一个`LogWarning`方法，并提供一个默认实现来调用现有的`Log`方法，这样现有的`ILogger`实现类就不需要立即修改。

### 1.4 模式匹配增强 (Enhanced Pattern Matching)

C# 8.0 对模式匹配功能进行了显著增强，引入了多种新的模式类型和表达式，使得代码更简洁、更具表达力 。这些增强包括`switch`表达式、属性模式、元组模式和位置模式 。**`switch`表达式提供了一种更简洁的方式来编写基于模式匹配的`switch`语句，并且可以返回值**。属性模式允许在模式匹配中直接检查对象的属性值。元组模式使得可以基于元组的结构和内容进行匹配。位置模式则与解构函数（deconstructor）一起使用，允许根据对象解构后的值进行匹配。

这些模式匹配的增强使得处理不同类型和形状的数据变得更加容易，特别是在函数式编程风格中。例如，可以使用`switch`表达式根据对象的类型和属性值返回不同的结果，而无需编写冗长的`if-else`语句链。属性模式可以简化对复杂对象属性的检查，例如 `if (person is { Age: > 18, Name: string name }) { ... }`。元组模式可以方便地处理多个相关的值，例如 `switch (point) { case (0, 0): ...; case (var x, var y) when x == y: ...; }`。位置模式则允许像 `if (shape is Rectangle(0, 0, var width, var height)) { ... }` 这样进行匹配。这些增强共同提升了C#在处理复杂数据逻辑时的表达能力和代码可读性。

### 1.5 `using` 声明 (`using` Declarations)

C# 8.0 引入了**`using`声明，这是一种更简洁的方式来确保实现了`IDisposable`接口的对象在使用完毕后被正确处置（disposed）** 。传统的`using`语句需要一个代码块来限定资源的生命周期，而`using`声明则将其作用域限定在声明它的当前代码块内。当一个变量被声明为`using`变量时，当执行离开该变量的作用域时，编译器会自动调用其`Dispose`方法。

例如，可以这样写：

```csharp
using var file = new StreamWriter("file.txt");
file.WriteLine("Hello, World!");
// file 会在作用域结束时自动被处置
```

这比传统的`using`语句更简洁：

```csharp
using (var file = new StreamWriter("file.txt"))
{
    file.WriteLine("Hello, World!");
}
```

`using`声明特别适用于需要在一个方法内多次使用可处置资源，并且希望资源在方法执行完毕后尽快释放的场景。它减少了代码的嵌套层次，使得代码更易于阅读和维护。这个特性对于处理文件流、网络连接、数据库连接等需要及时释放的资源非常有用，有助于避免资源泄漏。

### 1.6 静态本地函数 (Static Local Functions)

C# 8.0 允许将**`static`修饰符应用于本地函数（local functions）** 。本地函数是在另一个方法内部声明的方法。将本地函数声明为`static`可以确保该本地函数不会捕获（capture）任何来自其封闭作用域（enclosing scope）的变量。这意味着静态本地函数只能访问其自身的参数和在函数内部声明的局部变量，或者静态成员。

这个特性有几个好处。首先，它可以防止意外地捕获和延长外部变量的生命周期，这在某些情况下可能导致内存泄漏或难以理解的代码。其次，由于静态本地函数不依赖于外部状态，它们的行为更容易理解和推理。编译器会进行检查，如果静态本地函数尝试访问封闭作用域中的变量，将会产生编译错误 。例如：

```csharp
public void OuterMethod()
{
    int outerVariable = 10;
    
    static void StaticLocalFunction(int param)
    {
        // Console.WriteLine(outerVariable); // 编译错误：不能访问外部变量
        Console.WriteLine(param);
    }
    
    StaticLocalFunction(20);
}
```

静态本地函数提供了一种更安全、更可控的方式来在方法内部定义辅助函数，特别是当这些函数不需要访问外部状态时。

### 1.7 可处置的 `ref struct` (Disposable ref structs)

C# 8.0 允许**`ref struct`类型实现`IDisposable`接口，这意味着它们可以被用在`using`语句或`using`声明中**，以确保资源得到及时释放 。`ref struct`是一种特殊的结构类型，它始终分配在栈上，并且不能作为类的字段或数组的元素。这使得它们非常适合用于高性能场景，例如处理内存缓冲区。

在C# 8.0之前，`ref struct`不能实现接口，因此无法直接使用`using`语句来管理其生命周期。C# 8.0解除了这个限制，允许`ref struct`实现`IDisposable`。这使得编写安全且高效的代码变得更加容易，尤其是在处理需要显式释放的非托管资源或缓冲区时。例如，可以定义一个表示内存缓冲区的`ref struct`，并在其`Dispose`方法中释放相关的资源。然后，可以使用`using`语句来确保缓冲区在使用完毕后被正确清理。这个特性增强了`ref struct`的实用性，使其在需要精细控制资源管理的场景中更加灵活。

### 1.8 索引和范围 (Indices and Ranges)

C# 8.0 引入了**索引和范围，提供了一种简洁的语法来访问序列（如数组、`Span<T>`、`string`等）中的单个元素或子范围** 。这个特性依赖于两个新类型：`System.Index` 和 `System.Range`，以及两个新运算符：`^`（索引来自末尾运算符）和 `..`（范围运算符） 。

`System.Index` 表示一个序列的索引。`^`运算符用于指定一个从序列末尾开始的索引。例如，`^1` 表示序列的最后一个元素，`^0` 等同于 `sequence.Length` 。因此，`sequence[^0]` 会抛出 `IndexOutOfRangeException`，就像 `sequence[sequence.Length]` 一样。对于任何数字 `n`，索引 `^n` 等同于 `sequence.Length - n` 。

`System.Range` 表示序列的一个子范围。范围运算符 `..` 用于指定范围的开始和结束。范围是左闭右开的，即包含起始索引的元素，但不包含结束索引的元素 `[start..end)` 。例如，`0..^0` 表示整个范围，等同于 `0..sequence.Length` 。一些特殊用法包括 `words[..]`（整个序列）、`words[..4]`（从开始到索引4，不包括4）和 `words[6..]`（从索引6到末尾）。还可以将范围存储在变量中并传递：

```csharp
Range phrase = 1..4;
var text = words[phrase];
```

索引和范围极大地简化了对序列的切片和切块操作，使得代码更简洁、更具可读性。

### 1.9 空合并赋值 (Null-coalescing Assignment)

C# 8.0 引入了**空合并赋值运算符 `??=`**。这个运算符仅在变量的值为`null`时，才将右侧表达式的值赋给该变量 。如果变量不为`null`，则不会执行赋值操作。这是一种简洁的方式来确保变量在被使用前已被初始化，或者在特定条件下被赋予一个默认值。

例如：

```csharp
string name = null;
name ??= "Default Name";
Console.WriteLine(name); // 输出: Default Name

name = "John Doe";
name ??= "Another Name";
Console.WriteLine(name); // 输出: John Doe (因为name不为null，所以赋值未发生)
```

这个运算符在处理可能为`null`的变量时非常有用，可以避免不必要的`if`语句检查。它通常用于延迟初始化字段或属性，或者在从字典等数据结构中获取值时提供回退。例如，在构建缓存时，如果缓存中不存在某个键，可以使用`??=`来设置一个默认值。这个特性有助于编写更简洁、更安全的代码，特别是在处理可选值或配置时。

### 1.10 托管构造类型 (Managed Constructed Types)

C# 8.0 引入了对**非托管构造类型（unmanaged constructed types）的支持** 。在C# 8.0之前，只有特定的内置类型（如`int`、`float`、`char`、`bool`等）以及仅包含非托管类型字段的结构体才被认为是非托管类型。非托管类型可以用于指针操作和`stackalloc`等场景。

从C# 8.0开始，如果一个结构体（`struct`）的所有字段都是非托管类型，那么即使该结构体本身是泛型类型并且其类型参数被替换为非托管类型，该结构体实例仍然被视为非托管类型。例如，可以定义一个泛型结构体 `Point<T>`，其中 `T` 可以是 `int` 或 `float`。如果 `T` 被实例化为 `int`，那么 `Point<int>` 就是一个非托管构造类型。这个特性扩展了非托管类型的定义，使得在泛型上下文中使用指针和低级内存操作更加灵活。这对于需要高性能计算或与非托管代码进行互操作的场景非常有用。

### 1.11 在嵌套表达式中的 `stackalloc` (`stackalloc` in nested expressions)

C# 8.0 允许在**更多表达式中使用`stackalloc`关键字，包括嵌套表达式** 。`stackalloc`用于在栈上分配一块内存，并返回一个指向该内存块的指针（对于非托管类型）或一个`Span<T>`（对于托管类型）。在C# 8.0之前，`stackalloc`的使用场景相对受限，通常只能在变量初始化或作为方法参数的一部分使用。

C# 8.0放宽了这些限制，允许`stackalloc`出现在更复杂的表达式中，例如作为条件运算符 (`?:`) 的一部分，或者在方法调用中作为参数进行计算。这使得在需要临时缓冲区进行快速计算的场景中，编写更紧凑和高效的代码成为可能。例如，可以根据某个条件在栈上分配不同大小的缓冲区。然而，需要注意的是，在栈上分配大量内存可能会导致栈溢出，因此`stackalloc`通常用于小块、短生命周期的内存分配。这个特性增强了C#在低级编程和性能关键型代码中的能力。

### 1.12 插值逐字字符串的增强 (Enhanced Interpolated Verbatim Strings)

C# 8.0 对**插值逐字字符串（interpolated verbatim strings）进行了一些增强，使得它们的顺序可以互换** 。在C# 8.0之前，插值逐字字符串必须以`$`符号开头，然后是`@`符号，例如 `$@"..."`。从C# 8.0开始，`$`和`@`的顺序可以颠倒，即 `@$"..."` 也是合法的。

插值逐字字符串结合了字符串插值（允许在字符串中嵌入表达式）和逐字字符串（允许字符串跨越多行并且不处理转义序列，除了双引号的转义）的优点。例如：

```csharp
string name = "Alice";
string path = $@"C:\Users\{name}\Documents"; // C# 7.0+
string path2 = @$"C:\Users\{name}\Documents"; // C# 8.0+
```

这个增强虽然看起来很小，但它提高了语言的一致性和灵活性。在某些情况下，开发者可能更倾向于将`@`符号放在前面，以更清晰地表明这是一个逐字字符串。这个改动使得代码风格的选择更加自由。

## 2. C# 9.0 新特性

C# 9.0 于2020年11月与.NET 5一同发布，带来了一系列旨在提高代码简洁性、可读性和表达力的新特性 。这些特性包括记录类型（records）、初始化器增强（init-only setters）、顶级语句（top-level statements）、模式匹配的进一步改进等 。C# 9.0 的许多特性都围绕着简化常见编码模式、增强不可变性支持以及使代码更具声明性。这些改进使得开发者能够以更少的代码完成更多的工作，同时提高代码的健壮性和可维护性。

### 2.1 记录类型 (Records)

**记录类型（Records）是C# 9.0引入的一种新的引用类型，它提供了一种简洁的方式来创建不可变的数据模型** 。记录类型默认是不可变的，这意味着一旦创建，其属性值就不能更改。它们还内置了对基于值的相等性比较的支持，这意味着两个记录实例如果其所有属性值都相等，则它们被认为是相等的 。记录类型还提供了简洁的语法用于创建和析构（deconstruction）对象。

例如，定义一个`Person`记录：

```csharp
public record Person(string FirstName, string LastName);
```

使用记录类型：

```csharp
var person1 = new Person("John", "Doe");
var person2 = new Person("John", "Doe");

Console.WriteLine(person1 == person2); // 输出: True (基于值的相等性)

var (firstName, lastName) = person1; // 析构
Console.WriteLine($"First Name: {firstName}, Last Name: {lastName}");
```

记录类型非常适合用于表示数据传输对象（DTOs）、值对象或任何需要不可变性的场景 。它们通过自动生成`Equals`、`GetHashCode`、`ToString`等方法，以及一个拷贝构造函数（用于`with`表达式），极大地减少了样板代码。`with`表达式允许基于现有记录实例创建一个新的记录实例，并可以修改部分属性值 。例如：

```csharp
var person3 = person1 with { LastName = "Smith" };
Console.WriteLine(person3); // 输出: Person { FirstName = John, LastName = Smith }
```

### 2.2 初始化器增强 (`init` 属性) (Init-only setters)

C# 9.0 引入了 **`init` 访问器，它允许在对象初始化期间设置属性值，之后属性将变为只读**。这为创建不可变对象或具有部分不可变属性的对象提供了一种更简洁的方式。在 C# 9.0 之前，要实现类似的效果，通常需要将属性设置为私有 set，并通过构造函数参数进行初始化，或者使用更复杂的模式。`init` 访问器使得属性可以在对象初始化器（object initializer）中被赋值，但在对象初始化完成后，该属性就不能再被修改。

例如，定义一个带有 `init` 访问器的 `Person` 类：

```csharp
public class Person
{
    public string FirstName { get; init; }
    public string LastName { get; init; }
    public int Age { get; set; } // 普通可读写属性
}

// 使用对象初始化器
var person = new Person { FirstName = "John", LastName = "Doe", Age = 30 };
// person.FirstName = "Jane"; // 编译错误，FirstName 是 init-only
person.Age = 31; // 正确，Age 是可读写的
```

`init` 访问器通常与记录类型一起使用，以进一步增强其不可变性。记录类型的主构造函数参数默认生成 `init` 属性。这个特性简化了创建具有不变性保证的对象的代码，使得代码更安全、更易于推理。

### 2.3 顶级语句 (Top-level statements)

**顶级语句是 C# 9.0 引入的一项简化控制台应用程序入口点代码的特性**。在传统的 C# 控制台应用程序中，程序的入口点是一个包含 `Main` 方法的 `Program` 类。对于简单的程序，这种结构可能显得冗余。顶级语句允许开发者省略 `Program` 类和 `Main` 方法的显式定义，直接在 `.cs` 文件的顶层编写执行代码。

例如，一个简单的 "Hello, World!" 程序，在 C# 9.0 之前需要这样写：

```csharp
using System;

class Program
{
    static void Main()
    {
        Console.WriteLine("Hello, World!");
    }
}
```

在 C# 9.0 及更高版本中，使用顶级语句可以简化为：

```csharp
using System;

Console.WriteLine("Hello, World!");
```

编译器会自动将这些顶级语句包装到一个生成的 `Program` 类和 `Main` 方法中。一个项目中只能有一个文件包含顶级语句。这个特性特别适用于编写小型实用程序、脚本或学习 C# 语言时，可以更快地开始编写代码，减少样板代码的干扰。它使得初学者更容易上手，并且对于快速原型开发也非常方便。

### 2.4 模式匹配增强 (Enhanced Pattern Matching)

C# 9.0 在 C# 8.0 的基础上进一步增强了模式匹配功能，引入了**逻辑模式（logical patterns）**，包括 `and`、`or` 和 `not` 模式，以及**关系模式（relational patterns）**，如 `<`、`>`、`<=`、`>=`。这些新的模式使得开发者可以编写更复杂、更具表达力的条件逻辑，而无需依赖嵌套的 `if-else` 语句或复杂的布尔表达式。

例如，使用逻辑模式和关系模式：

```csharp
public static string GetTemperatureDescription(int temperature) => temperature switch
{
    < 0 => "Freezing",
    >= 0 and < 20 => "Cold",
    >= 20 and < 30 => "Moderate",
    >= 30 => "Hot"
};

public static bool IsLetterOrSeparator(char c) => c is (>= 'a' and <= 'z') or (>= 'A' and <= 'Z') or '.' or ',';
```

在 `GetTemperatureDescription` 方法中，`and` 关键字用于组合多个关系条件。在 `IsLetterOrSeparator` 方法中，`or` 关键字用于匹配多种可能性。`not` 模式可以用于否定一个模式，例如 `if (obj is not null) { ... }`。这些增强使得模式匹配在处理更复杂的条件分支时更加灵活和强大，进一步提升了代码的可读性和简洁性。

### 2.5 目标类型的新表达式 (Target-typed new expressions)

C# 9.0 引入了**目标类型的新表达式，允许在对象创建时省略类型名称，如果可以从赋值目标的类型中推断出来的话**。这使得代码更加简洁，特别是在声明和初始化变量时，当类型名称较长或重复时尤其有用。

例如，在 C# 9.0 之前：

```csharp
Dictionary<string, List<int>> myDictionary = new Dictionary<string, List<int>>();
```

在 C# 9.0 及更高版本中，可以简化为：

```csharp
Dictionary<string, List<int>> myDictionary = new();
```

编译器会根据变量 `myDictionary` 的声明类型来推断 `new` 表达式的类型。这个特性同样适用于字段初始化和方法参数等场景。例如：

```csharp
public class MyClass
{
    private List<string> _names = new(); // 编译器推断为 List<string>
    
    public void ProcessData(List<int> data = new()) // 编译器推断为 List<int>
    {
        // ...
    }
}
```

目标类型的新表达式减少了代码冗余，使得代码更易于阅读和维护，尤其是在使用复杂泛型类型时。

### 2.6 属性模式 (Property patterns)

C# 9.0 对属性模式进行了增强，使其更易于使用。**属性模式允许在模式匹配中直接检查和匹配对象的属性**。在 C# 8.0 中已经引入了属性模式，C# 9.0 使其更加简洁，特别是在嵌套属性匹配方面。

例如，在 C# 9.0 中，可以更简洁地编写嵌套属性模式：

```csharp
public class Address { public string City { get; set; } }
public class Person { public string Name { get; set; } public Address Address { get; set; } }

Person person = new Person { Name = "John", Address = new Address { City = "London" } };

if (person is { Name: "John", Address: { City: "London" } })
{
    Console.WriteLine("John from London");
}
```

虽然这个特性在 C# 8.0 中已经存在，但 C# 9.0 的改进使得其语法更加直观和易于理解。属性模式使得模式匹配能够深入到对象的内部结构，从而更精确地描述匹配条件。

### 2.7 `null` 合并赋值运算符 (Null-coalescing assignment operator)

**C# 9.0 进一步推广了 `??=` 空合并赋值运算符的使用场景**。虽然在 C# 8.0 中引入了 `??=`，但在 C# 9.0 中，它可以与更多类型的表达式和目标一起使用，例如在 `ref` 变量或 `??=` 运算符的左侧是属性或索引器访问时。

例如，在 C# 9.0 中，可以更灵活地使用 `??=`：

```csharp
public class MyClass
{
    private List<int> _numbers;

    public List<int> Numbers
    {
        get => _numbers ??= new List<int>(); // 如果 _numbers 为 null，则初始化为新列表
    }
}

MyClass obj = new MyClass();
obj.Numbers.Add(1); // Numbers 属性会在第一次访问时被延迟初始化
```

这个特性使得 `??=` 运算符在更多场景下都能提供简洁的延迟初始化或默认值赋值功能，进一步增强了代码的简洁性和可读性。

## 3. C# 10 新特性

C# 10 作为与 .NET 6 一同发布的版本，继续致力于提升开发者的生产力、代码的简洁性和可读性。它引入了一系列新特性，其中一些是针对特定场景的优化，而另一些则具有更广泛的应用前景。这些特性覆盖了从数据建模到控制流，再到代码组织等多个方面，为开发者提供了更现代化、更高效的编程工具。

### 3.1 记录结构 (Record structs)

C# 10 引入了**记录结构（record structs），将记录类型的简洁性和不可变性（或部分不可变性）扩展到了结构体**。在 C# 9.0 中，记录类型（`record`）是引用类型。C# 10 允许使用 `record struct` 来定义值类型的记录。与 `record class` 类似，`record struct` 也默认提供基于值的相等性比较、`ToString` 方法的友好输出以及解构功能。然而，与 `record class` 默认的不可变性不同，`record struct` 中的属性默认是可变的，除非显式声明为 `readonly` 或使用 `init` 访问器。

例如，定义一个 `Point` 记录结构：

```csharp
public readonly record struct Point(int X, int Y); // 只读记录结构，属性不可变

// 或者，可变记录结构
public record struct MutablePoint(int X, int Y); // 属性默认可变
```

使用记录结构：

```csharp
var p1 = new Point(1, 2);
var p2 = new Point(1, 2);
Console.WriteLine(p1 == p2); // 输出: True (基于值的相等性)

var mutableP = new MutablePoint(3, 4);
mutableP.X = 5; // 对于可变记录结构，属性可以修改
```

记录结构为需要轻量级、基于值的数据模型提供了新的选择，特别是在性能敏感的场景中，因为它们通常分配在栈上。

### 3.2 内插字符串处理程序 (Interpolated string handlers)

C# 10 引入了**内插字符串处理程序，这是一种高性能、低分配的方式来处理字符串插值**。传统的字符串插值（`$"..."`）会创建一个中间字符串，这可能在某些性能关键的场景下产生不必要的开销。内插字符串处理程序允许库作者定义自定义的插值字符串行为，从而避免中间字符串的创建，并可以更灵活地控制最终的字符串构建过程。

例如，.NET 6 中的 `String.Create` 方法就利用了内插字符串处理程序：

```csharp
int value = 42;
string message = string.Create(null, $"The answer is {value}"); // 可能避免中间字符串分配
```

虽然普通开发者可能不直接定义自己的内插字符串处理程序，但他们会从使用这些高性能 API 中受益。这个特性使得像日志记录库、模板引擎等需要高效构建字符串的库能够提供更好的性能。

### 3.3 `global using` 指令 (`global using` directives)

C# 10 引入了**`global using` 指令，允许在单个文件中声明命名空间，使其在整个项目中的所有源文件中都可用**。这消除了在每个 `.cs` 文件中重复编写相同 `using` 指令的需要，从而简化了代码并减少了文件顶部的混乱。

例如，可以在一个名为 `GlobalUsings.cs` 的文件中（文件名不重要，但约定俗成）声明全局 `using` 指令：

```csharp
// GlobalUsings.cs
global using System;
global using System.Collections.Generic;
global using System.Linq;
```

一旦这些指令被声明，项目中的所有其他文件都可以直接使用这些命名空间中的类型，而无需显式添加 `using` 指令。`global using` 指令通常用于项目中普遍使用的命名空间，如 `System`、`System.Linq` 等。这个特性有助于保持代码整洁，并使得管理项目范围内的依赖更加容易。

### 3.4 文件范围的命名空间声明 (File-scoped namespace declarations)

C# 10 引入了**文件范围的命名空间声明，提供了一种更简洁的方式来声明整个文件都属于某个特定的命名空间**。传统的命名空间声明需要使用花括号 `{}` 来包裹文件中的所有代码。文件范围的命名空间声明使用 `namespace NamespaceName;` 的语法，并且它必须出现在文件的顶部，位于任何类型声明之前。

例如，传统的命名空间声明：

```csharp
namespace MyApplication.Models
{
    public class Person { /* ... */ }
    public class Order { /* ... */ }
}
```

使用文件范围的命名空间声明可以简化为：

```csharp
// Person.cs
namespace MyApplication.Models;

public class Person { /* ... */ }

// Order.cs
namespace MyApplication.Models;

public class Order { /* ... */ }
```

这种方式减少了代码的缩进层级，使得文件结构更加清晰，特别是对于那些一个文件只包含一个或少数几个类型的场景。它有助于提高代码的可读性，并减少了不必要的花括号嵌套。

### 3.5 扩展的属性模式 (Extended property patterns)

C# 10 对属性模式进行了扩展，允许**在属性模式中使用嵌套属性访问，并且语法更加简洁**。这使得在模式匹配中检查和匹配对象的深层嵌套属性变得更加容易和直观。

例如，在 C# 10 中，可以这样使用扩展的属性模式：

```csharp
public class Address { public string City { get; set; } }
public class Person { public string Name { get; set; } public Address Address { get; set; } }

Person person = new Person { Name = "John", Address = new Address { City: "London" } };

if (person is { Name: "John", Address.City: "London" }) // C# 10 扩展属性模式
{
    Console.WriteLine("John from London");
}
```

与 C# 9.0 及更早版本中需要显式嵌套 `{ Address: { City: "London" } }` 相比，C# 10 的语法 `Address.City: "London"` 更加简洁和易读。这个特性进一步增强了模式匹配在处理复杂对象图时的表达能力。

### 3.6 Lambda 表达式改进 (Lambda expression improvements)

C# 10 对 Lambda 表达式进行了一些改进，使其更加强大和灵活。其中包括：

1. **允许将 Lambda 表达式显式指定为 `Delegate` 类型或 `Expression` 类型**：在某些情况下，编译器可能无法推断 Lambda 表达式的确切类型。C# 10 允许开发者显式指定 Lambda 表达式是应该编译为委托还是表达式树。例如：`Func<int, int> square = x => x * x;` 和 `Expression<Func<int, int>> squareExpr = x => x * x;`。
2. **允许在 Lambda 表达式的属性上应用特性（Attributes）**：现在可以在 Lambda 表达式的参数或整个表达式上应用特性。例如：`Action<int> action = [MyAttribute] (x) => Console.WriteLine(x);`。
3. **改进了 Lambda 表达式的类型推断**：编译器在推断 Lambda 表达式的返回类型和参数类型方面变得更智能。

这些改进使得 Lambda 表达式在更多场景下都能被方便地使用，并且为元编程和更精细的控制提供了支持。例如，将特性应用于 Lambda 参数可以用于某些 AOP（面向切面编程）场景或参数验证。

## 4. C# 11 新特性

C# 11 于2022年11月8日正式发布，与.NET 7一同推出 。该版本引入了多项新特性，旨在提升开发者的生产力、代码的可读性和语言的表达能力。C# 11 专注于性能提升，某些特性据称可以带来高达73.5%的性能提升 。要使用C# 11，项目需要将 `TargetFramework` 设置为 `.NET 7.0` 或更高版本 。C# 11 得到了微软的“go-live”支持策略，意味着微软会为使用C# 11开发的生产环境应用提供积极支持 。

### 4.1 原始字符串字面量 (Raw string literals)

**原始字符串字面量是C# 11中引入的一种新的字符串表示方式，它允许开发者更方便地创建包含任意文本的多行字符串，而无需使用转义序列来处理特殊字符，如换行符、引号等** 。这对于编写包含大量文本内容（如JSON、XML、HTML模板或正则表达式）的代码非常有用，可以显著提高代码的可读性和可维护性。原始字符串字面量以至少三个双引号 (`"""`) 开始和结束。通常，字符串以一行上的三个双引号开始，并以单独一行上的三个双引号结束 。如果字符串本身包含三个或更多连续的双引号，则需要使用更多数量的双引号来界定字符串，例如四个双引号 (`""""`)。

在原始字符串字面量中，所有空白字符（包括缩进和换行符）都会按原样保留在最终的字符串值中。这意味着开发者可以按照期望的输出格式来编写字符串，而编译器会忠实地再现这种格式。例如，如果字符串内容有多行，并且每一行都有特定的缩进，那么这些缩进也会被包含在最终的字符串中。这使得生成格式化的文本（如代码块或结构化数据）变得更加直观。

原始字符串字面量也支持字符串插值。要进行插值，需要在起始引号前添加与通常的插值字符串相同数量的 `$` 符号。例如，使用 `$$"""..."""` 表示一个需要双重花括号 `{{` 和 `}}` 来进行插值的原始字符串字面量。第三个及以后重复的开闭花括号将作为字面内容包含在输出字符串中 。这种机制使得在原始字符串中嵌入表达式变得清晰且不易与字符串本身的边界或内容混淆。

**示例 1: 基本用法**

```csharp
string message = """
    This is a raw string literal.
    It can span multiple lines.
        It preserves indentation.
    It can contain "double quotes" and 'single quotes' without escaping.
    Special characters like \n and \t are treated as literal text.
    """;
Console.WriteLine(message);
```

输出:

```
This is a raw string literal.
It can span multiple lines.
    It preserves indentation.
It can contain "double quotes" and 'single quotes' without escaping.
Special characters like \n and \t are treated as literal text.
```

在这个例子中，字符串 `message` 包含了多行文本、缩进、双引号和单引号，以及通常需要转义的特殊字符序列 `\n` 和 `\t`。由于使用了原始字符串字面量，所有这些字符都按字面意义处理，无需转义。

**示例 2: 包含插值**

```csharp
string firstName = "John";
string lastName = "Doe";
string jsonMessage = $$"""
    {
        "firstName": "{{firstName}}",
        "lastName": "{{lastName}}",
        "age": 30,
        "address": {
            "street": "123 Main St",
            "city": "Anytown"
        }
    }
    """;
Console.WriteLine(jsonMessage);
```

输出:

```
{
    "firstName": "John",
    "lastName": "Doe",
    "age": 30,
    "address": {
        "street": "123 Main St",
        "city": "Anytown"
    }
}
```

这个例子演示了如何在原始字符串字面量中使用插值来生成JSON字符串。通过使用 `$$"""`，插值表达式 `{{firstName}}` 和 `{{lastName}}` 被替换为相应变量的值。字符串的格式（包括缩进和换行）被完美保留，使得生成的JSON易于阅读和调试。原始字符串字面量极大地简化了复杂字符串的创建，减少了因转义字符错误而导致的常见bug，并提升了代码的整体清晰度。

### 4.2 泛型数学支持 (Generic math support)

C# 11 引入了对**泛型数学的强大支持，允许开发者在泛型类型上执行数学运算，同时保持类型安全** 。这一特性主要通过引入一组新的接口（如 `INumber<TSelf>`）来实现，这些接口定义了各种数值类型共有的数学运算和属性。这意味着可以编写通用的数学算法，而无需为每种数值类型（如 `int`, `double`, `decimal`, `Complex` 等）编写重复的代码，也无需依赖效率较低的 `dynamic` 类型或反射。

在C# 11之前，实现通用的数学运算通常意味着要么为每种支持的数值类型编写重载方法，要么使用 `dynamic` 关键字，但这会带来运行时类型解析的开销和潜在的运行时错误风险 。泛型数学通过将数学运算的约束提升到编译时，解决了这些问题。现在，可以定义一个泛型方法，并使用 `where T : INumber<T>` 这样的约束来确保类型 `T` 支持必要的数学运算。

**示例: 泛型加法和乘法运算**

```csharp
using System;
using System.Numerics;

public static class MathOperations
{
    // 泛型方法：两数相加
    public static T Add<T>(T a, T b) where T : INumber<T>
    {
        return a + b;
    }

    // 泛型方法：两数相乘
    public static T Multiply<T>(T a, T b) where T : INumber<T>
    {
        return a * b;
    }
}

// 在 Main 方法中使用
int intResult = MathOperations.Add(10, 20);
Console.WriteLine($"Integer Addition: {intResult}"); // 输出: Integer Addition: 30

double doubleResult = MathOperations.Add(10.5, 20.3);
Console.WriteLine($"Double Addition: {doubleResult}"); // 输出: Double Addition: 30.8

Complex c1 = new Complex(1, 2);
Complex c2 = new Complex(3, 4);
Complex complexResult = MathOperations.Multiply(c1, c2);
Console.WriteLine($"Complex Multiplication: {complexResult}"); // 输出: Complex Multiplication: (-5, 10)
```

在这个例子中，`MathOperations` 类定义了两个泛型方法 `Add` 和 `Multiply`。这些方法接受任何实现了 `INumber<T>` 接口的类型 `T`。`INumber<T>` 接口本身继承自其他更基础的数学接口，如 `IAdditionOperators<TSelf, TOther, TResult>` 和 `IMultiplyOperators<TSelf, TOther, TResult>`，这些接口定义了 `+` 和 `*` 等运算符。因此，编译器可以确保传递给这些方法的类型支持这些运算符，从而在编译时捕获类型不匹配的错误，并生成高效的代码。这使得编写处理各种数值类型的通用数学库变得更加容易和安全。泛型数学支持还包括静态抽象接口成员，允许接口定义静态方法和运算符，这是实现这一功能的关键。

### 4.3 泛型属性 (Generic attributes)

C# 11 引入了**泛型属性，允许开发者定义和使用带有类型参数的属性类** 。这意味着属性现在可以更强类型化，并且可以应用于更多场景，而无需使用 `Type` 参数或进行类型转换。在C# 11之前，如果需要一个属性来接受某种类型的信息，通常的做法是在属性构造函数中传递一个 `System.Type` 对象。泛型属性通过允许属性本身是泛型的，从而简化了这种模式，并提供了更好的类型安全。

使用泛型属性，可以直接在属性声明中指定类型参数，然后在应用属性时提供具体的类型。编译器会确保类型的正确性，从而避免了在运行时因类型不匹配而导致的错误。这对于创建更灵活、更易于使用的API，特别是那些涉及反射或代码生成的API，非常有用。

**示例: 比较非泛型属性与泛型属性**

**C# 11 之前 (使用 `Type` 参数):**

```csharp
public class TypeAttribute : Attribute
{
    public TypeAttribute(Type t) => ParamType = t;
    public Type ParamType { get; }
}

// 应用属性时，需要使用 typeof 运算符
[TypeAttribute(typeof(string))]
public string Method() => default;
```

在这个旧的方法中，`TypeAttribute` 接受一个 `Type` 对象作为参数。虽然这可以实现功能，但它不是类型安全的，并且在使用时需要额外的 `typeof` 运算符。

**C# 11 (使用泛型属性):**

```csharp
public class GenericAttribute<T> : Attribute { }

// 应用属性时，直接指定类型参数
[GenericAttribute<string>()]
public string Method() => default;
```

在C# 11中，`GenericAttribute<T>` 是一个泛型类。当应用此属性时，可以直接指定类型参数（例如 `string`）。这使得代码更简洁，并且编译器可以执行类型检查。需要注意的是，并非所有类型参数都允许在泛型属性中使用。例如，可空引用类型和某些元组语法（如 `ValueTuple`）可能受到限制，而其他类型（如 `string`）则是允许的 。泛型属性为元编程和API设计提供了更强大的工具，使得代码更加健壮和易于维护。

### 4.4 UTF-8 字符串字面量 (UTF-8 string literals)

C# 11 引入了**UTF-8字符串字面量，允许开发者直接在源代码中指定UTF-8编码的字符串** 。默认情况下，C#字符串是UTF-16编码的。然而，在许多场景下，尤其是在Web开发和网络通信中，UTF-8是更常用的编码格式。为了在这些场景中减少编码转换的开销和复杂性，C# 11允许通过在字符串字面量后附加 `u8` 后缀来创建UTF-8字节序列。

当使用 `u8` 后缀时，字符串字面量不再返回一个 `string` 对象，而是返回一个 `ReadOnlySpan<byte>`，其中包含了字符串的UTF-8编码字节。这种表示形式对于需要直接处理UTF-8字节的API（例如，许多操作系统调用或网络库）非常有用。它避免了从UTF-16到UTF-8的运行时转换，从而可能提高性能并减少内存分配。

**示例: 创建UTF-8字符串字面量**

```csharp
ReadOnlySpan<byte> utf8String = "This is a UTF-8 string!"u8;
```

在这个例子中，`utf8String` 是一个 `ReadOnlySpan<byte>`，它包含了文本 "This is a UTF-8 string!" 的UTF-8编码字节。开发者可以直接将此 `ReadOnlySpan<byte>` 传递给接受UTF-8字节序列的API。需要注意的是，UTF-8字符串字面量不能与字符串插值或参数的默认值一起使用 。这个特性对于那些需要精确控制字符串编码和内存布局的应用程序来说是一个有价值的补充，它简化了与期望UTF-8输入的外部系统或库的交互。

### 4.5 字符串内插表达式中的换行符 (Newlines in string interpolation expressions)

C# 11 改进了字符串内插表达式的处理，**允许在 `{` 和 `}` 字符之间的插值表达式内部包含换行符** 。在C# 11之前，如果内插表达式需要跨越多行（例如，为了可读性而将长表达式或方法链拆分成多行），编译器会报错。这个限制有时会导致不必要的复杂代码，或者迫使开发者将表达式写在一行，降低了可读性。

C# 11放宽了这一限制，使得可以在插值表达式内部自由地使用换行符，就像在普通的C#代码块中一样。这意味着开发者可以将复杂的表达式、方法调用链或嵌套的属性访问组织成更易读的多行格式，而不会破坏字符串内插的语法。

**示例: 多行内插表达式**

```csharp
var filler = "WELCOME";
Console.WriteLine($"You are {filler.
    ToLower()} to learn C# 11.");

// 更复杂的例子，如在C# 11之前会报错
var v = $"Count is\t: { this.Is.A.Really()
                            .That.I.Should(
                                be + able)[
                                    to.Wrap()] }.";
```

在第一个例子中，`ToLower()` 方法调用被放在了新的一行，这在C# 11中是合法的。在第二个更复杂的例子中，一个包含方法调用、属性访问和运算的长表达式被格式化成了多行，这在C# 11之前会导致编译错误，但在C# 11中可以正常编译 。这个改进使得编写包含复杂逻辑的插值字符串变得更加容易和清晰，有助于保持代码的可维护性。关于此特性的详细讨论可以参考GitHub Issue #4935 。

### 4.6 列表模式 (List patterns)

C# 11 引入了**列表模式（List patterns），这是一种新的模式匹配形式，允许开发者将数组或列表与一系列模式进行匹配** 。这使得可以更简洁、更具表达力地检查和解构列表或数组的内容。列表模式不仅可以匹配列表的长度，还可以匹配列表中的特定元素，并且可以使用切片模式 (`..`) 来匹配或忽略列表中的一部分元素。

切片模式在列表模式中非常强大，它可以用来：

1. **丢弃零个或多个元素**：使用 `..` 可以匹配任意数量的元素，而不需要将它们绑定到变量。
2. 捕获零个或多个元素**：可以将切片模式捕获到一个新的列表或数组中，例如 `[1, .. var middle, 5]` 会将除首尾元素之外的所有元素捕获到 `middle` 变量中。

列表模式可以与其他模式（如常量模式、类型模式、属性模式等）结合使用，以创建非常强大的匹配逻辑。

**示例: 列表模式匹配**

```csharp
int[] numbers = { 1, 2, 3, 4, 5 };

if (numbers is [1, 2, 3])
{
    Console.WriteLine("The array starts with 1, 2, 3");
}

if (numbers is [.., 4, 5])
{
    Console.WriteLine("The array ends with 4, 5");
}

if (numbers is [1, .. var middle, 5])
{
    Console.WriteLine($"The array starts with 1, ends with 5, and the middle elements are: {string.Join(", ", middle)}");
    // 输出: The array starts with 1, ends with 5, and the middle elements are: 2, 3, 4
}

if (numbers is [var first, _, _, ..])
{
    Console.WriteLine($"The first element is {first}");
    // 输出: The first element is 1
}
```

在这个例子中：

- 第一个 `if` 语句检查数组是否精确匹配序列 `[1, 2, 3]`。
- 第二个 `if` 语句使用切片模式 `..` 忽略前面的所有元素，然后检查数组是否以 `[4, 5]` 结尾。
- 第三个 `if` 语句匹配以 `1` 开头、以 `5` 结尾的数组，并将中间的所有元素捕获到 `middle` 数组中。
- 第四个 `if` 语句匹配至少有三个元素的数组，并将第一个元素捕获到 `first` 变量中，同时忽略第二个和第三个元素。

列表模式为处理序列数据提供了一种声明式和强大的方式，可以显著简化复杂的条件逻辑，并提高代码的可读性。它们特别适用于处理递归数据结构或需要根据序列的特定形状进行分支的算法。

### 4.7 文件本地类型 (File-local types)

C# 11 引入了 `file` 访问修饰符，**允许开发者创建仅在声明它们的源文件中可见的类型**。这意味着可以使用 `file` 关键字来修饰类、结构、接口、枚举或委托，从而将这些类型的可见性限制在当前文件内部。在 C# 11 之前，所有非嵌套类型默认都是 `internal` 的（如果未指定访问修饰符），即在整个程序集内可见。这种全局可见性有时会导致命名冲突，尤其是在使用源代码生成器或大型项目中，不同开发者或组件可能无意中定义了同名的类型。文件本地类型通过将类型的范围严格限制在单个文件内，有效地避免了这类命名冲突。这对于源代码生成器作者尤其有用，他们可以生成辅助类型而不用担心与用户代码或其他生成器生成的代码发生冲突。例如，一个源代码生成器可以为某个公共 API 生成一个 `file` 修饰的辅助类，该类仅在生成的代码文件中使用，对外部完全不可见。由于 `file` 成为了一个关键字，如果之前有类型命名为 `file`，在 C# 11 及更高版本中，需要使用 `@` 符号对其进行转义，即 `@file`，才能继续将其用作类型名。文件本地类型不能与其他访问修饰符（如 `public`, `internal`, `private`, `protected`）一起使用，因为它的可见性已经由 `file` 关键字明确定义。这一特性有助于更好地组织代码，减少命名空间的污染，并提高代码的封装性和模块化程度。

### 4.8 必需的成员 (Required members)

C# 11 引入了 `required` 修饰符，**用于强制构造函数和对象初始化器必须初始化标记为必需的属性或字段**。在以往的 C# 版本中，确保对象的某些关键属性在创建时被赋值，通常依赖于构造函数参数或者在构造函数内部进行赋值。然而，对于使用对象初始化器语法的情况，编译器无法强制要求所有必要的属性都被设置。`required` 修饰符解决了这个问题，它允许类型作者明确指出哪些成员是对象有效状态所必需的。当一个属性或字段被标记为 `required` 时，任何创建该类型实例的代码（无论是通过构造函数还是对象初始化器）都必须为该成员提供一个初始值。如果调用者未能初始化所有必需的成员，编译器将产生错误。例如，可以定义一个 `Person` 类，其中 `FirstName` 和 `LastName` 属性是必需的：

```csharp
public class Person
{
    public required string FirstName { get; init; }
    public required string LastName { get; init; }
    public int Age { get; init; } // Age 不是必需的
}
```

在创建 `Person` 对象时，必须为 `FirstName` 和 `LastName` 提供值：

```csharp
var person = new Person { FirstName = "John", LastName = "Doe" }; // 正确
// var person2 = new Person { FirstName = "John" }; // 编译错误，LastName 未初始化
```

为了支持某些场景，例如反序列化或使用工厂方法，C# 11 还引入了 `SetsRequiredMembersAttribute`。可以将此特性应用于构造函数，以告知编译器该构造函数会初始化所有必需的成员，从而在调用该构造函数时，不强制要求使用对象初始化器为必需成员赋值。必需的成员特性增强了 C# 的类型系统，使得开发者能够更精确地表达对象的初始化契约，有助于在编译时捕获因未正确初始化对象而导致的潜在错误，从而提高代码的健壮性。

### 4.9 自动默认结构 (Auto-default structs)

C# 11 对结构体（`struct`）的明确赋值规则进行了调整，引入了**“自动默认结构”的概念**。在 C# 11 之前，结构体的构造函数必须显式初始化结构体的所有字段，否则会导致编译错误。这一规则旨在确保结构体实例在被创建后始终处于一个确定的状态。然而，在某些情况下，例如当一个结构体包含许多字段，而构造函数只关心初始化其中一部分时，或者当通过反射等方式创建结构体时，强制初始化所有字段可能会显得繁琐或不切实际。C# 11 放宽了这一要求：如果一个结构体的构造函数没有显式初始化所有字段，编译器会自动将这些未显式初始化的字段设置为其类型的默认值（对于数值类型是 0，对于布尔类型是 `false`，对于引用类型和可空值类型是 `null`）。这意味着结构体的构造函数现在可以只初始化部分字段，而其余字段将由编译器负责初始化为其默认值。例如，以下代码在 C# 11 中是合法的：

```csharp
public struct Point
{
    public int X;
    public int Y;

    public Point(int x)
    {
        X = x;
        // Y 会被编译器自动初始化为 0
    }
}
```

这一改变简化了结构体的定义，特别是对于那些包含大量字段但并非所有字段都需要在构造函数中特定初始化的场景。它使得结构体的行为更接近于类，因为在类中，未显式初始化的字段也会被自动赋予默认值。需要注意的是，如果结构体包含 `required` 成员，那么这些成员仍然必须被显式初始化，自动默认规则不适用于它们。自动默认结构特性减少了编写结构体时的样板代码，使得开发者可以更专注于核心逻辑，同时仍然保证了结构体实例在创建后具有确定的状态。

### 4.10 常量 `string` 上的模式匹配 `Span<char>` (Pattern match `Span<char>` on a constant `string`)

C# 11 扩展了模式匹配的能力，**允许对 `Span<char>` 或 `ReadOnlySpan<char>` 类型的变量在常量字符串上进行模式匹配**。在 C# 11 之前，可以直接对 `string` 类型的变量使用模式匹配来检查其是否等于某个常量字符串，例如 `str is "hello"`。然而，对于 `Span<char>` 或 `ReadOnlySpan<char>` 这种表示字符串切片或内存中字符序列的类型，进行类似的常量字符串匹配则不那么直接，通常需要将其转换为 `string` 或使用序列比较方法。C# 11 使得可以直接对 `Span<char>` 或 `ReadOnlySpan<char>` 实例使用与 `string` 相同的常量字符串模式匹配语法。例如，如果有一个 `ReadOnlySpan<char> span = "hello world".AsSpan();`，现在可以编写 `span is "hello"` 来进行匹配。编译器会生成高效的代码来比较 `Span<char>` 或 `ReadOnlySpan<char>` 的内容与指定的常量字符串。这一特性在处理高性能字符串操作时非常有用，尤其是在需要避免不必要的字符串分配（例如，通过 `ToString()` 方法将 `Span<char>` 转换为 `string`）的场景。它使得基于 `Span` 的字符串处理代码更加简洁和高效，并且与现有的 `string` 模式匹配语法保持了一致性。这对于编写需要解析或检查字符序列的库和应用程序来说是一个有价值的补充，因为它允许开发者利用模式匹配的表达能力，同时保持对内存使用的严格控制。

### 4.11 扩展的 `nameof` 作用域 (Extended `nameof` scope)

C# 11 扩展了 `nameof` 运算符的作用域，**允许在更多的上下文中使用 `nameof` 来获取参数名、成员名或类型名**。在 C# 11 之前，`nameof` 在某些嵌套的上下文（如属性或方法体内部的局部函数）中可能无法访问所有期望的名称。C# 11 放宽了这些限制，使得 `nameof` 在更多场景下都能正常工作，从而提高了其在生成诊断信息、日志消息或进行反射等操作时的实用性。例如，现在可以在属性初始值设定项或字段初始值设定项中更自由地使用 `nameof` 来引用当前类型的成员。这一改进虽然看起来微小，但它增强了 `nameof` 的一致性和可靠性，使得开发者可以更自信地在各种代码结构中获取名称字符串，而无需担心作用域限制。

### 4.12 数值 `IntPtr` 和 `UIntPtr` (Numeric `IntPtr` and `UIntPtr`)

C# 11 将 `nint` 和 `nuint` 类型（分别是 `System.IntPtr` 和 `System.UIntPtr` 的别名）**视为数值类型，这意味着它们可以参与泛型数学运算，并且具有更多类似其他内置数值类型的行为**。在 C# 11 之前，`IntPtr` 和 `UIntPtr` 主要用于表示指针或句柄，其算术运算能力有限，并且不能直接用作泛型数学接口的类型参数。通过将它们视为数值类型，C# 11 允许开发者编写更通用的代码来处理这些类型，例如在需要与平台相关的整数大小或进行指针算术的泛型算法中。这使得 `nint` 和 `nuint` 在需要与原生代码互操作或进行低级内存操作的场景中更加灵活和强大。例如，可以定义一个接受 `INumber<T>` 约束的泛型方法，并使用 `nint` 或 `nuint` 作为类型参数。

### 4.13 `ref` 字段和 `scoped ref` (`ref` fields and `scoped ref`)

C# 11 引入了对 `ref` 字段和 `scoped ref` 的支持，这是对 C# 引用能力的重要增强，主要面向高性能和低级编程场景。**`ref` 字段允许在 `ref struct` 类型中声明引用其他内存位置的字段**。这在以前是不允许的，因为 `ref struct` 本身是栈上分配的类型，其字段如果引用堆上的对象，可能会导致生命周期问题。通过引入 `ref` 字段，可以创建更复杂的数据结构，如链表节点或迭代器，它们可以直接引用其他数据，而无需复制。**`scoped ref` 则用于限制引用的生命周期，确保引用不会逃逸出其安全的作用域**。这有助于防止悬空引用，并使得编译器能够更安全地优化涉及引用的代码。这些特性对于编写高性能库（如 `Span<T>`的增强）和与原生代码进行更精细的互操作非常有用，但它们也增加了语言的复杂性，需要开发者对内存管理和生命周期有更深入的理解。

### 4.14 改进了方法组向委托的转换 (Improved method group conversion to delegate)

C# 11 改进了方法组向委托的转换规则，**使得在某些情况下，编译器能够更智能地选择正确的重载方法，或者在某些以前会导致歧义的情况下成功转换**。方法组是指一个方法名（可能带有类型名称限定），它可能代表多个重载方法。当将一个方法组赋值给一个委托类型时，编译器需要确定哪个重载方法与委托的签名匹配。C# 11 的改进使得这个解析过程更加健壮和准确，减少了需要显式强制转换或使用 lambda 表达式来消除歧义的情况。这使得代码更加简洁，并提高了使用委托和方法组的流畅性。例如，在某些涉及泛型或继承的复杂场景中，C# 11 可能能够更好地推断出预期的目标委托类型，从而成功编译以前会失败的代码。

### 4.15 警告波 7 (Warning wave 7)

C# 11 引入了**警告波 7（Warning wave 7），这是 C# 编译器提供的一种机制，用于逐步引入新的警告或错误，而不会立即破坏现有代码**。警告波允许编译器团队在未来的版本中启用更严格的检查，但开发者可以选择性地启用或禁用这些检查。警告波 7 包含了一些新的诊断信息，旨在帮助开发者发现潜在的问题，例如关于 `async` 方法的更好实践、`IDisposable` 模式的改进使用等。通过将新的警告放在特定的警告波中，开发者可以有时间适应这些变化，并在准备好时逐步采用更严格的代码质量标准。这有助于语言的平稳演进，同时给予开发者控制权，以管理其代码库中的警告级别。

## 5. C# 12 新特性

C# 12 作为 .NET 8 的一部分，引入了一系列旨在提升代码可读性、简化编程模型、增强类型系统以及提高开发效率的新特性。这些特性覆盖了从对象初始化、集合操作到内存管理和 lambda 表达式等多个方面，为开发者提供了更现代化、更高效的编程工具。本章节将详细介绍 C# 12 中引入的各项新特性，包括其基本概念、简单用法以及相关的代码示例，以便开发者能够快速理解并应用这些新功能。

### 5.1 主构造函数 (Primary constructors)

**主构造函数是 C# 12 中一个备受关注的特性，它最初在 C# 9 中针对记录类型（record types）引入，现在 C# 12 将此功能扩展到了所有类和结构体（class and struct）**。这一特性的主要目的是允许开发者在类或结构体的声明中直接定义构造函数参数，这些参数在整个类或结构体的主体范围内都处于作用域内，从而简化了代码，减少了样板代码的编写，特别是在需要初始化成员字段或属性的场景下。主构造函数的参数最常见的用途包括：作为基类构造函数（`base()`）调用的参数、初始化成员字段或属性，以及在实例成员中引用构造函数参数。

在 C# 12 中，声明主构造函数的方式是将参数列表直接放在类名或结构体名后面的括号中。例如，定义一个 `Person` 类，并为其添加 `name` 和 `age` 作为主构造函数参数，然后可以在类体内直接使用这些参数来初始化属性：

```csharp
public class Person(string name, int age)
{
    public string Name => name;
    public int Age => age;
}
```

在这个例子中，`name` 和 `age` 是主构造函数的参数，它们被用来初始化 `Name` 和 `Age` 这两个只读属性。这种方式相比传统的构造函数定义，代码更加简洁。传统的写法需要显式声明字段并赋值，而主构造函数则避免了这种冗余。值得注意的是，编译器仅在记录类型（`record class` 或 `record struct`）中为主构造函数参数生成公共属性。对于非记录类的类和结构体，编译器通常不会自动生成属性，除非开发者显式定义。

主构造函数的参数作用域是整个类体，这意味着它们可以在类的任何方法、属性或字段初始化器中使用。如果类中还定义了其他的显式构造函数，那么这些显式构造函数必须通过 `this()` 语法来调用主构造函数，以确保所有主构造函数参数都被明确赋值。例如：

```csharp
public class MyController(IHttpClientFactory clientFactory)
{
    public MyController() : this(CreateDefaultClientFactory())
    { }
    // ... 其他成员
}
```

在这个例子中，无参数的构造函数通过 `this(CreateDefaultClientFactory())` 调用了主构造函数，确保了 `clientFactory` 参数被初始化。此外，主构造函数也支持参数绑定到类的属性或字段，并且可以设置访问修饰符，例如 `init` 访问器，使得属性可以在对象初始化器中设置。

主构造函数在处理依赖注入场景时也显示出其优势，可以简化服务注入的代码。例如，在 ASP.NET Core 控制器中，可以直接将依赖的服务作为主构造函数的参数：

```csharp
class MyController(IHttpClientFactory clientFactory)
{
  private readonly IHttpClientFactory _clientFactory = clientFactory;
  // ... 其他成员
}
```

或者，也可以使用主构造函数参数来初始化一个属性：

```csharp
class MyController(IHttpClientFactory clientFactory)
{
    private IHttpClientFactory ClientFactory { get; } = clientFactory;
    // ... 其他成员
}
```

如果参数被传递给基类并且被基类体捕获，派生类不应在其自身体内使用该构造函数参数，因为这会导致基类和派生类各自存储参数的一个副本，编译器会对此发出 CS9107 警告。在这种情况下，派生类应该通过基类暴露的字段或属性来访问该参数。

主构造函数也支持添加特性（attributes）。默认情况下，放在类或结构体声明前的特性会作用于类型本身。如果要将特性应用于主构造函数，可以使用 `method:` 前缀。例如：

```csharp
[method: Obsolete("Use another constructor.")]
class MyController(IHttpClientFactory clientFactory)
{
    // ... 类体
}
```

这个特性表明该主构造函数已过时，并建议使用其他构造函数。主构造函数为 C# 开发者提供了一种更简洁、更具表达力的方式来定义和初始化对象，尤其适用于 DTO（数据传输对象）的设计和实现，能够提升代码的简洁性和可维护性。

### 5.2 集合表达式 (Collection expressions)

**集合表达式是 C# 12 引入的一项旨在简化集合初始化的新语法特性**。它提供了一种更简洁、更具表现力的方式来直接指定集合的元素，从而统一了不同类型集合的初始化语法，并减少了样板代码。在 C# 12 之前，初始化不同类型的集合（如数组、`List<T>`、`Span<T>`）需要使用不同的语法。集合表达式通过使用方括号 `[]` 来包围集合元素，使得初始化过程更加直观和统一。

集合表达式支持多种集合类型，包括数组类型（例如 `int[]`）、`System.Span<T>` 和 `System.ReadOnlySpan<T>`，以及支持常见集合初始值设定项的类型，如 `System.Collections.Generic.List<T>`。例如，初始化一个整数数组、一个字符串列表和一个字符 `Span` 可以分别写成：

```csharp
int[] a = [1, 2, 3, 4, 5];
List<string> b = ["one", "two", "three"];
Span<char> c = ['a', 'b', 'c', 'd', 'e'];
```

这种语法不仅简洁，而且提高了代码的可读性。集合表达式还支持嵌套，例如初始化一个二维数组或一个包含列表的列表：

```csharp
int[][] twoD = [[1, 2, 3], [4, 5, 6], [7, 8, 9]];
List<List<string>> names3 = [["one", "two"], ["three", "four"]];
```

一个非常强大的特性是使用展开运算符（spread operator）`..` 来合并多个集合中的元素到一个新的集合中。这使得从一个或多个现有集合动态创建新集合变得非常方便：

```csharp
int[] row0 = [1, 2, 3];
int[] row1 = [4, 5, 6];
int[] row2 = [7, 8, 9];
int[][] twoDFromVariables = [row0, row1, row2];

List<string> names1 = ["one", "two"];
List<string> names2 = ["three", "four"];
List<string> allNames = [..names1, ..names2, "five"];
```

在上面的 `allNames` 示例中，新的列表包含了 `names1` 和 `names2` 中的所有元素，并在末尾添加了字符串 "five"。编译器会根据目标类型和初始化表达式来优化生成的代码。

对于自定义类型，也可以通过实现一个特定的 `Create` 方法并应用 `System.Runtime.CompilerServices.CollectionBuilderAttribute` 特性来选择加入集合表达式的支持。`CollectionBuilderAttribute` 指向一个接受 `ReadOnlySpan<T>` 并从中创建集合类型的方法。例如，为一个自定义的 `LineBuffer` 类型启用集合表达式支持：

```csharp
[CollectionBuilder(typeof(LineBufferBuilder), "Create")]
public class LineBuffer : IEnumerable<char>
{
    private readonly char[] _buffer = new char[80];
    public LineBuffer(ReadOnlySpan<char> buffer) { /* ... */ }
    // ... IEnumerable<char> 的实现
}

internal static class LineBufferBuilder
{
    internal static LineBuffer Create(ReadOnlySpan<char> values) => new LineBuffer(values);
}

// 使用集合表达式创建 LineBuffer 实例
LineBuffer line = ['H', 'e', 'l', 'l', 'o', ' ', 'W', 'o', 'r', 'l', 'd', '!'];
```

通过这种方式，自定义类型也可以像内置集合类型一样使用简洁的集合表达式进行初始化。集合表达式不仅可以在变量初始化时使用，还可以作为参数传递给接受集合类型的方法，从而显著提升代码的可读性和编写效率。

### 5.3 内联数组 (Inline arrays)

**内联数组是 C# 12 引入的一项用于优化内存管理和提高性能的特性，它允许开发者在结构体（struct）类型中创建固定大小的数组**。这种特性在处理缓冲区等需要高效内存操作的场景下非常有用，例如在游戏开发中的图形渲染、数据处理中的缓冲区操作等。与传统的堆分配数组不同，内联数组是值类型，通常分配在栈上，这可以减少垃圾回收的压力并可能提高访问速度。

声明内联数组需要使用 `System.Runtime.CompilerServices.InlineArray` 特性，并指定数组的长度。例如，声明一个包含 10 个整数的内联数组：

```csharp
[System.Runtime.CompilerServices.InlineArray(10)]
public struct IntBuffer
{
    private int _element; // 这个字段是模板，实际数组元素通过索引器访问
}
```

在这个例子中，`IntBuffer` 结构体内部实际上包含了一个固定大小的连续内存块，可以存储 10 个 `int` 类型的元素。`_element` 字段在这里更像是一个占位符，编译器会根据 `InlineArray` 特性生成实际的存储布局和索引访问逻辑。需要注意的是，内联数组本身不直接提供 `Length` 属性，也不能直接使用 LINQ 方法，因为它不是一个标准的集合类型。

使用内联数组时，可以像使用普通数组一样通过索引来访问和修改元素：

```csharp
var myArray = new IntBuffer();
for (int i = 0; i < 10; i++) // 注意：这里硬编码了长度 10，实际使用时需要确保不越界
{
    myArray[i] = i; // 通过索引赋值
}

foreach (var item in myArray) // 支持 foreach 迭代
{
    Console.WriteLine(item);
}
```

内联数组的主要优势在于其内存布局的紧凑性和可能的栈上分配，这对于性能敏感的应用非常重要。然而，由于其固定大小的特性，它更适用于那些已知数据量上限且对性能有严格要求的场景。微软指出，内联数组主要由 .NET 运行时团队和库作者使用，以改进库的性能，普通开发者可能更多地是消费这些库提供的功能，而不是直接创建大量的内联数组。尽管如此，了解内联数组的原理和用法，对于理解底层性能优化和与这些高性能库的交互仍然是有益的。

### 5.4 Lambda 表达式的可选参数 (Optional parameters in lambda expressions)

C# 12 增强了 lambda 表达式的灵活性，**允许在 lambda 表达式的参数列表中定义可选参数及其默认值**。这一特性使得 lambda 表达式的行为更接近于传统的方法和局部函数，允许开发者在调用 lambda 表达式时省略部分参数，从而简化调用代码并提高代码的可重用性。在 C# 12 之前，虽然可以通过 `DefaultParameterValue` 特性实现类似效果，但新的语法更加简洁直观。

定义带有可选参数的 lambda 表达式时，只需在参数声明中为其指定默认值即可。例如，定义一个执行加法操作的 lambda 表达式，其中第二个加数 `b` 是可选的，并默认值为 1：

```csharp
var addWithDefault = (int a, int b = 1) => a + b;
```

调用这个 lambda 表达式时，可以选择只提供一个参数，此时第二个参数将使用默认值 1；也可以提供两个参数，此时第二个参数将使用传入的值：

```csharp
int result1 = addWithDefault(5);      // 结果为 6 (5 + 1)
int result2 = addWithDefault(5, 2);   // 结果为 7 (5 + 2)
```

可选参数必须放在 lambda 表达式参数列表的末尾，并且其规则与方法和局部函数中的可选参数规则相同。如果 lambda 表达式只有一个输入参数，并且该参数是可选的，或者所有参数都是可选的，则调用时可以不提供任何参数，但括号仍然是必需的（除非使用空括号 `()` 调用无参 lambda）：

```csharp
var greet = (string name = "World") => $"Hello, {name}!";
Console.WriteLine(greet());         // 输出: Hello, World!
Console.WriteLine(greet("Alice"));  // 输出: Hello, Alice!
```

这个特性在处理需要默认行为或部分参数化的场景时非常有用。例如，在创建事件处理程序或回调函数时，可以通过可选参数提供一些默认配置，使得调用方在不需要定制化行为时可以简化调用。它减少了为不同参数组合编写多个重载 lambda 表达式的需要，使得代码更加简洁和易于维护。与方法和局部函数一样，为 lambda 参数提供默认值可以增强其灵活性，使其能够适应更多样化的逻辑需求。

### 5.5 `ref readonly` 参数 (`ref readonly` parameters)

C# 12 引入了 **`ref readonly` 参数，这是一个旨在提高代码安全性和性能的特性，它允许方法接收对值类型实例的只读引用**。通过将参数声明为 `ref readonly`，开发者可以确保方法内部不会修改传入的变量值，同时避免了值类型的复制开销，这对于大型结构体尤其重要。当传递一个引用类型的变量作为 `ref readonly` 参数时，编译器会确保该引用的目标对象（如果对象本身是可变的）不会被该方法重新赋值，但对象内部状态是否可变取决于对象自身的实现。

使用 `ref readonly` 参数可以在不牺牲性能的前提下，明确表达方法的意图——即该方法不会修改传入的参数。这对于编写健壮的库代码和 API 非常有用，因为它可以防止意外的数据修改。例如，考虑一个交换两个整数的方法，如果我们只想读取它们的值进行比较或其他操作，而不想实际交换它们，可以使用 `ref readonly`：

```csharp
public void PrintValues(ref readonly int x, ref readonly int y)
{
    Console.WriteLine($"x: {x}, y: {y}");
    // x = 10; // 这会导致编译错误，因为 x 是只读的
    // y = 20; // 这会导致编译错误，因为 y 是只读的
}

int a = 5, b = 10;
PrintValues(ref a, ref b); // 注意：调用时仍然使用 ref，但方法内部是只读的
```

在上面的例子中，`PrintValues` 方法接收两个 `ref readonly int` 参数。这意味着 `x` 和 `y` 是对外部 `int` 变量的只读引用。任何尝试在方法内部修改 `x` 或 `y` 的操作都会导致编译错误。调用该方法时，仍然需要使用 `ref` 关键字传递参数，以明确表示传递的是引用。`ref readonly` 参数对于确保数据在传递过程中的不变性非常有用，尤其是在涉及大型结构体或需要高性能的场景下，因为它避免了不必要的内存复制，同时保证了数据的安全性。

### 5.6 `using` 别名指令可以别名任何类型 (Alias any type)

C# 12 扩展了 `using` 别名指令的功能，**使其不仅可以为命名空间或命名类型（如类、结构体、接口、委托和枚举）创建别名，现在还可以为几乎所有其他类型创建别名**。这包括元组类型、数组类型、指针类型以及其他不安全类型。这一增强使得开发者能够为复杂的或冗长的类型定义赋予更简洁、更具描述性的名称，从而提高代码的可读性和可维护性。

使用 `using` 别名指令可以为各种类型创建语义化的别名。例如，可以为可空值类型、数组类型甚至元组类型定义别名：

```csharp
using OptionalFloat = float?; // 别名可空浮点数
using PathOfPoints = int[];   // 别名整数数组
using DatabaseInt = int?;     // 别名可空整数，可能用于数据库交互
using Measurement = (string Units, int Distance); // 别名元组类型，并指定元素名称
```

定义了这些别名之后，就可以在代码中使用这些别名来代替原始的类型名称，就像使用任何其他类型一样：

```csharp
public void LogMeasurement(Measurement data)
{
    Console.WriteLine($"Measured {data.Distance} {data.Units}");
}

OptionalFloat temp = 36.6f;
PathOfPoints route = [10, 20, 30, 40];
DatabaseInt userId = GetUserIdFromDatabase();
LogMeasurement(("meters", 100));
```

为类型创建别名有助于抽象实际使用的类型，并为那些可能令人困惑或过长的泛型名称提供友好的替代。例如，如果一个复杂的泛型类型在代码中多次出现，为其定义一个简短的别名可以显著提高代码的清晰度。需要注意的是，`using` 别名指令不支持为可空的引用类型创建别名（例如 `string?`），但支持可空的值类型（例如 `int?`）。这个特性使得代码的组织和阅读更加方便，尤其是在处理具有复杂类型签名的 API 或数据结构时。

### 5.7 实验特性 (Experimental attribute)

C# 12 引入了对实验性特性的更明确支持，通常通过 **`System.Diagnostics.CodeAnalysis.ExperimentalAttribute` 特性来标记**。当一个类型、方法、属性或程序集被标记为 `[Experimental]` 时，它表示该功能仍处于试验阶段，其 API 或行为在未来的版本中可能会发生更改，甚至可能被完全移除。编译器会对使用这些实验性特性的代码发出警告或错误，以提醒开发者注意其不稳定性。

使用 `[Experimental]` 特性时，通常会指定一个诊断 ID，该 ID 用于标识与该实验性特性相关的编译器消息。这有助于开发者理解为什么某些代码会触发警告或错误，并可以查阅相关文档了解该实验性特性的具体情况。例如，如果一个名为 `MyExperimentalFeature` 的特性被标记为实验性的，并且其诊断 ID 为 "MYEXP001"，那么编译器会在任何使用 `MyExperimentalFeature` 的代码处生成一个与 "MYEXP001" 相关的警告或错误。开发者可以通过在项目文件中设置 `<NoWarn>` 或 `<WarningsAsErrors>` 来控制这些诊断信息的行为，或者通过 `#pragma warning disable` 指令来临时禁用特定代码行的警告。这个特性为语言设计者和库作者提供了一种机制，可以在早期向开发者社区展示和收集关于新功能的反馈，同时明确告知其潜在的不稳定性，从而帮助开发者做出明智的技术选型。

### 5.8 拦截器 (Interceptors) (预览特性)

**拦截器（Interceptors）是 C# 12 中引入的一项预览特性，它允许开发者在编译时拦截对特定方法或属性的调用，并将其重定向到自定义的实现**。这个特性主要面向高级场景，如代码生成、AOP（面向切面编程）、 mocking 框架或性能分析工具的开发。通过使用拦截器，开发者可以在不修改原始代码的情况下，动态地改变程序的行为。拦截器通过在编译时修改调用站点的 IL 代码来实现，而不是在运行时通过反射或动态代理。

要使用拦截器，开发者需要定义一个拦截器类，并在其中编写拦截逻辑。然后，通过特定的特性或约定来标记哪些方法调用应该被拦截。当编译器遇到这些标记的调用时，它会将调用重定向到拦截器类中相应的方法。例如，一个拦截器可以记录方法调用的参数和返回值，或者在方法执行前后注入额外的逻辑。由于拦截器是预览特性，并且直接操作 IL 代码，因此它需要开发者对编译过程和 IL 有较深的理解，并且使用时需要谨慎，以避免引入难以调试的问题。这个特性为构建强大的元编程工具和框架开辟了新的可能性，但它也可能被滥用，导致代码难以理解和维护。因此，它通常建议由经验丰富的开发者或库作者在特定场景下使用。
