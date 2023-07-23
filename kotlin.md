# kt
* covariant & contravariant, 协变和逆变。类型C在参数类型T上协变，或者说T是C的协变类型参数，那么C就是T的生产者，`out`; 如果T是C的逆变类型参数，那么C就是T的消费者，`in`.
* `abstract class`. 抽象类中可以有普通的属性和方法，普通的属性和方法默认不是abstract的；abstract class意味着有子类要继承它并override里边的abstract属性和方法；不能创建abstract类的实例。
* nested class & inner class: 两者的区别在于，inner class可以访问它外部类的成员，并持有外部类对象的引用，this@outerInstance。
* Enum可以实现interface, 但是不能继承class.