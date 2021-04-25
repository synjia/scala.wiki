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
final case class ::[T](hd:T,tl:List[T]) extends List[T] {
  def head = hd
  def tail = tl
  override def isEmpty:Boolean= false
}
//简化
final case class ::[T](head:T,tail:List[T]) extends List[T] {
  override def isEmpty:Boolean= false
}

//List所有其他方法都可以用这三个基本方法编写
def length:Int = if (isEmpty) 0 else 1+tail.length
def drop(n:Int):List[T]=
  if (isEmpty) Nil
  else if (n<=0) this else tail.drop(n-1)
def map[U](f:T=>U):List[U]= if (isEmpty) Nil else f(head) :: tail.map(f)

//List类中 :: 方法定义
def ::[U >: T](x:U):List[U]=new scala.::(x,this)//U必须是元素类型T的超类
```

ListBuffer类
===
