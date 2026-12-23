+++
title = "Type System"
date = 2026-12-23
draft = false
weight = 2
bookCollapseSection = false
bookHidden = false
+++

## Type 解决什么问题 {#type-解决什么问题}

```C++
int a = 10;
double b = 3.14;
bool c = true;
```

Type 规定了: <br/>

1.  值的范围 <br/>
2.  允许的操作 <br/>
3.  操作的语义 <br/>

---


## 演进 {#演进}

以 C++ 为例, 展示演进历程. <br/>

{{% steps %}}
1.  C++98/C++03: 继承并扩充 C 的类型体系 <br/>
    1.  基本类型 <br/>
        -   Void           : `void` <br/>
        -   Boolean        : `bool` <br/>
        -   Character      : `char`, `wchar_t` <br/>
        -   Integer        : (Type Specifier) `short`, `int`, `long`, `signed`, `unsigned` <br/>
        -   Floating-point : `float`, `double` <br/>
    2.  复合类型 <br/>
        -   Enumeration    : `enum` <br/>
        -   Pointer        : `int*`, `Persion*` <br/>
        -   Array          : `int[10]` <br/>
        -   Function       : `int()` <br/>
        -   REference      : `T&` <br/>
        -   Class/Union    : `Persion` <br/>
2.  C++11: 类型推导 <br/>
    新增/扩充类型: <br/>
    
    1.  Integer            : `long long` <br/>
    2.  Null Pointer       : `std::nullptr_t` <br/>
    3.  Scoped Enumeration : `enum class` <br/>
    
    类型推导: <br/>
    
    1.  auto: 根据初始化表达式推导类型 <br/>
    2.  decltype: 获取表达式的类型 <br/>
3.  C++14/C++17: 完善类型推导 <br/>
4.  C++20: Concepts <br/>
{{% /steps %}}

---


## 演进观察 {#演进观察}

1.  C++ 语言本身新增的类型很少; C++ std 中, 增加了很多代表性的类型: <br/>
    1.  智能指针: std::unique_ptr, std::shared_ptr <br/>
    2.  结果: std::optional, std::expected <br/>
2.  C++ 后面重点在演进 `类型推导` <br/>

---


## 类型推导 {#类型推导}

---


### Auto {#auto}

1.  Auto: 按值推导表达式, 忽略引用、 const 等属性 <br/>
2.  Auto&amp;: 按引用推导 <br/>
3.  Auto&amp;&amp;: 如果传入的是左值, 就是左值引用; 如果是右值, 就是右值引用 <br/>
    Auto&amp;&amp; 主要是为了完美转发. 使用场景基本在模板中. <br/>
    比如下面的例子: <br/>
    ```C++
    template<typename T>
    void wrapper(T&& value) {
      process(std::forward<T>(value));
    }
    ```
    
    1.  如果没有T&amp;&amp;, 传入的时候会丢失 T 的左值右值属性. <br/>
        但现在可以获得 T 的真实值属性 <br/>
    2.  value 是左值, 直接传递给函数, 仍然会丢失 T 的属性. <br/>
        std::forward&lt;T&gt; 可以在传递的时候, 保留 T 的属性 <br/>

---


### decltype {#decltype}

```C++
int value = 10;
decltype(value) a = 20;
decltype((value)) b = a;
```

1.  decltype(value): 表达式的类型, int <br/>
2.  decltype((value)): 表达式的类型引用, int&amp; <br/>

---


## 对比其他语言 C、Rust、Go {#对比其他语言-c-rust-go}

---


### Type 对比 {#type-对比}

不看语法差异(Type Specifier), 只去看语言中对Type 的设计. <br/>

语言的类型体系, 体现了语言设计的思想. <br/>

-   C++ 的类型体系丰富(臃肿), 既有底层内存相关, 也有类、引用等抽象机制, 还包括了一些语言本身的补丁类型(比如 Null Pointer) <br/>
-   C 的类型体系非常精简, 重点在数据表示、内存访问和函数操作. 没有C++的类类型和引用类型; <br/>
-   Rust 的类型体系强调所有权, 以及通过枚举和Trait 表达抽象 <br/>

<!--listend-->

1.  对于基础类型(Boolean, Integer, Floating-point, Character, String) 都有支持 <br/>
    C 需要自己构造; C++ 需要借助std <br/>
2.  对于基础复合类型(Array, Enumeration, Pointer, Function) 都有支持 <br/>
3.  对于引用类型, C 没有提供支持 <br/>
4.  对于类类型, C, Rust, Go 都没有提供支持 <br/>

---


### Type 推导对比 {#type-推导对比}

除了C, 其他语言都需要类型推导. <br/>
为什么都需要类型推导呢? <br/>

类型推导应该是现代语言的标配: <br/>

1.  类型推导, 可以减少重复描述, 对于程序员友好 <br/>
2.  泛型编程需要类型推导 <br/>

