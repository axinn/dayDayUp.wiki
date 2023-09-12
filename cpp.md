# cpp
* 引用对象的释放，要看引用的是谁，要看引用的源头，当前引用对象离开作用域可能并不会真正释放对象，或者说去执行对象的析构函数，因为引用仅仅是某个对象的别名，因此它的生命周期是和被引用的源头绑定在一起的。
* 拷贝构造函数的调用发生在对象拷贝的时候，可以理解为对象拷贝的瞬间，this就拷贝给了另一个对象，其实就是为另一个对象开辟了一块一样的内存空间。
* 构造顺序：基类构造->成员构造->构造函数体，多继承时，基类的初始化顺序从左到右执行。
* 析构顺序：析构函数体->成员析构->基类析构，析构和构造的顺序正好相反。
* `lvalue`. 左值，可以出现在赋值表达式左边的值，用于指定一个对象或者函数。例如指向函数或对象的指针的内容.
* `xvalue`, expring value. 将亡值，也是和某个对象相关，但是其生命周期马上进入尾声了。
* `gvalue`, generalized lvalue. 泛左值，lvalue or xvalue。
* `rvalue`. 右值，可以出现在赋值表达式的右边，可能是一个xvalue，一个临时对象，或者还未和对象关联的值。
* `prvalue`, pure rvalue. 纯右值不是xvalue的rvalue。例如非引用形式的函数返回值，字面量。
* `static_cast` 使用类型转换时优先考虑，有10种场景见cppreference文档。
* `dynamic_cast` 安全地转换继承体系中的类型(包括void*)，up or down or sideways转换指针或引用，转换失败时返回空指针(指针到指针转换时)、或者throw bad_cast(引用到引用转换时)。
* `const_cast` 
* `reinterpreter_cast`
* shared_ptr就像是直升机上用多条钢丝绳掉了一个重物，重物就是shared_ptr管理的对象，每条钢丝绳就是对一个对象的引用，钢丝绳的数量就是use_count。
* 多线程就像汽车跑在多车道的公路上，每辆汽车是一个task，公路就是thread。
* <==>: three_way_comparision, 比较运算符返回0或>0或<0，与之对应的是two_way_comparision，返回true或false.
* constexpr vs const: 
* 偏特化 vs 全特化: 
* 函数模板不能被偏特化（partially specialized）, 原因在于特化的函数模板不参与函数重载。[[why not partially specialized]](http://www.gotw.ca/publications/mill17.htm)
* 函数return是copy还是move？
> return id_expression时执行move构造函数，return function或lambda或?:时执行copy构造函数. [[id-expression]](https://timsong-cpp.github.io/cppwp/n4659/class.copy.elision#3)
* C语言中的typedef struct语法，略显clumsy，要求在使用的时候要带上struct或enum等前缀，typedef别名可以避免这种冗余。[[typedef example]](https://stackoverflow.com/questions/30370036/how-a-struct-being-typedef-ed-to-multiple-names)
* 前向声明(forward declaration)需要namespace的，且位置在全局空间。
* enum class和#define存在同名定义的时候，编译解析是有问题的，[expected identifier], 此时，宏优先被选择，EnumClass::enumName只是开了一个命名空间，宏匹配依然会匹配enumName，从这个角度看，enum class依然是“全局的”，只不过加了个namespace而已，会被全局的宏抢占的。
* constexpr，常量表达式[[https://learn.microsoft.com/en-us/cpp/cpp/constexpr-cpp?view=msvc-170]].