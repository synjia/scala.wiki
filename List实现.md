List
===
```
package scala 
abstract class List[+T] {
  def isEmpty:Boolean
  def head:T
  def tail:List[T]
}//+协变 可以将类型为List[Int]的值赋值给List[Any]的变量

//抽象方法在子对象Nil和子类::中实现
case object Nil extends List[Nothing] {//协变Nil兼容List类型的每个实例
  override def isEmpty=true
  def head:Nothing=throw new NoSuchElementException("head of empty list")
  def tail:List[Nothing]=throw new NoSuchElementException("tail of empty list")
}
//::类 读作"cons",英文的"construct"
```