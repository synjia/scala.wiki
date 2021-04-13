特质定义
---
* 特质可以做任何类中可以做的事情，除了：1.特质不能有类参数；2.类中super是静态绑定的，特质中super是动态绑定的
* 混入特质 单个可以 extends 多个 with 连接
* 特质一旦继承了X超类，那只能混入X超类的子类
* 使用标准：1.如果某个行为不会被复用，用具体的类；2.某个行为可能被用于多个互不相关的类，用特质
Ordered特质
---
```
class Rational(n:Int,d:Int) extends Ordered[Rational] {
  def compare(that:Rational) =
    (this.numer * that.denom) - (that.numer * this.denom)
}
```
特质线性化
---
* 特质super动态绑定，从右到左调用特质的方法
```
abstract class IntQueue {
  def get():Int
  def put(x:Int)
}
import scala.collection.mutable.ArrayBuffer
class BasicIntQueue extends IntQueue {
  private val buf = new ArrayBuffer[Int]
  def get() = buf.remove(0)
  def put(x:Int) = { buf += x}
}
//特质一旦继承了X超类，那只能混入X超类的子类
//abstract override修饰实现可叠加修改，这种修饰只能用于特质不能用于类
trait Doubling extends IntQueue {
  abstract override def put(x:Int) ={super.put(2 * x)}
}
trait Incrementing extends IntQueue {
  abstract override def put(x:Int) ={super.put(x + 1)}
}
trait Filtering extends IntQueue {
  abstract override def put(x:Int) ={if (x>=0) super.put(x)}
}
val queue = new BasicIntQueue with Filtering with Incrementing
queue.put(-1)//从右开始执行加 1 再过滤负数
```
***
```
class Animal 
trait Furry extends Animal
trait HasLegs extends Animal
trait FourLegged extends HasLegs
class Cat extends Animal with Furry with FourLegged
//线性化顺序
Cat -> FourLegged -> HasLegs -> Furry -> Animal -> AnyRef -> Any
```
![线性顺序图](https://github.com/synjia/scala/blob/master/%E7%89%B9%E8%B4%A8/%E7%89%B9%E8%B4%A8%E7%BA%BF%E6%80%A7%E5%8C%96.png)